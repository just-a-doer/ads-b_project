# Building the ADS-B → DIS stack from scratch

This is a standalone build record for reproducing the stack without access to
the original repository. It describes the architecture, source-code pieces,
container images, live process wiring, and operational configuration.

The implementation has five runtime parts:

1. **RTL-SDR/readsb** receives 1090 MHz Mode-S/ADS-B.
2. **Host JSON server** serves readsb's generated `aircraft.json` internally.
3. **ADS-B bridge** reads that JSON, converts aircraft to DIS Entity State
   PDUs, and sends multicast DIS.
4. **Beast relay** forwards raw readsb Beast frames to a second multicast group.
5. **Visualizer and scenario editor** receive/display DIS and generate test DIS.

## 1. Host prerequisites

The reference deployment uses Linux, rootless Podman, Python 3, curl, and an
RTL-SDR attached by USB.

```sh
sudo dnf install podman python3 curl firewalld   # RHEL/Fedora example
sudo systemctl enable --now firewalld
```

For Debian/Ubuntu, install the equivalent packages (`podman`, `python3`,
`curl`, and `firewalld`). Rust is not needed on the host because the container
build installs Rust in its builder image.

Confirm the SDR:

```sh
lsusb
```

The reference device is a Realtek RTL2832U DVB-T receiver (`0bda:2832`). The
runtime needs access to the whole USB bus. The reference Podman command uses
rootless `--privileged` and mounts `/dev/bus/usb`.

## 2. Create the source tree

Create a project directory with this structure:

```text
disgen/
  Cargo.toml
  Cargo.lock
  Containerfile
  data/airlines.dat
  src/
    main.rs lib.rs cli.rs net.rs sim.rs web.rs visualizer.rs
    favicon.svg
    web/{index.html,app.js,style.css}
    visualizer/{index.html,app.js,style.css}
    dis/{mod.rs,header.rs,writer.rs,reader.rs,types.rs,geo.rs,
         entity_state.rs,fire.rs,detonation.rs,decode.rs}
    adsb/{mod.rs,types.rs,readsb.rs,convert.rs,database.rs,metadata.rs,
          operators.rs,sim.rs,run.rs}
    bin/adsb2dis.rs
  scripts/beast-multicast-relay.py
  start-live.sh
  start-sim.sh
  systemd/disgen-live.service
```

The source is a Rust 2021 Cargo package. The dependency set is:

```toml
[dependencies]
anyhow = "1.0"
clap = { version = "4.5", features = ["derive"] }
ctrlc = "3.4"
flate2 = "1.0"
fastrand = "2.0"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
socket2 = "0.5"
tiny_http = "0.12"
```

Use a locked `Cargo.lock` after the first `cargo generate-lockfile` or
`cargo build`.

## 3. Implement the DIS layer

Implement IEEE 1278.1 big-endian serialization first:

- `dis/writer.rs` writes unsigned integers, floats, fixed byte arrays, and
  zero-filled sections in network byte order.
- `dis/reader.rs` performs bounded big-endian reads and rejects truncation.
- `dis/header.rs` writes the 12-byte DIS header: protocol version, exercise,
  PDU type/family, timestamp, and length.
- `dis/types.rs` defines `EntityId(site, application, entity)`, entity type
  fields, markings, and munition descriptors.
- `dis/entity_state.rs` serializes the 144-byte fixed Entity State PDU and
  optional articulation records.
- `dis/fire.rs` and `dis/detonation.rs` serialize warfare PDUs.
- `dis/decode.rs` decodes Entity State, Fire, and Detonation datagrams for the
  visualizer.
- `dis/geo.rs` converts local ENU coordinates to/from ECEF and geodetic
  latitude/longitude/ellipsoid altitude.
- `dis/mod.rs` exports the modules.

Entity State contains position, velocity, orientation, appearance, marking,
and dead-reckoning metadata. The current bridge uses DIS algorithm 2 (DRM-FVB)
with current world-coordinate velocity and zero acceleration/angular velocity.
The bridge does not synthesize predicted ADS-B positions.

## 4. Implement the simulator and generator

`sim.rs` owns scenario entities and motion models:

- fixed/orbit/linear/waypoint motion;
- local ENU motion converted to ECEF;
- optional Fire/Detonation scheduling;
- scenario statistics and PDU selection.

`cli.rs` parses generator, web, and visualizer options. `main.rs` selects the
generator, web editor, or visualizer mode. `net.rs` owns UDP multicast,
broadcast, TTL, interface, and loopback behavior. `ctrlc` controls clean
shutdown.

## 5. Implement the ADS-B bridge

The ADS-B modules have these responsibilities:

- `adsb/types.rs`: normalized aircraft updates and validation.
- `adsb/readsb.rs`: fetch and parse readsb JSON over HTTP; reject unsafe URLs,
  invalid coordinates, and invalid speed/type values.
- `adsb/database.rs`: read the local compressed aircraft database and classify
  aircraft visually.
- `adsb/operators.rs`: bundle OpenFlights airline designators from
  `data/airlines.dat`; resolve only plausible callsign prefixes.
- `adsb/metadata.rs`: encode/decode ADS-B metadata in DIS articulation
  parameters. Missing metadata remains `null`.
- `adsb/convert.rs`: convert geodetic ADS-B position and track/speed into ECEF
  position and velocity, create Entity State PDUs, and assign DIS IDs.
- `adsb/run.rs`: poll the source, schedule output, and transmit UDP DIS.
- `adsb/bin/adsb2dis.rs`: command-line entry point for simulated or readsb
  input.

### Entity ID policy

Use site `2`, application `2` for ADS-B, separate from scenario traffic. For a
new ICAO24 address, choose:

```text
(ICAO24 % 65535) + 1
```

Track used 16-bit entity numbers in a set. If the preferred number is active,
probe forward with wraparound until a free number is found. Keep an ICAO24 to
assignment map so active aircraft retain stable IDs. Release assignments after
five minutes without updates. This permits safe reuse without a persistent
database, while avoiding entity number zero.

## 6. Implement the web interfaces

`web.rs` serves the scenario editor with embedded `include_str!` assets:

- `GET /` and `/index.html` — editor HTML;
- `GET /app.js`, `/style.css`, `/favicon.svg` — embedded assets;
- `GET /api/defaults`, `/api/status`;
- `POST /api/start`, `/api/stop`.

`visualizer.rs` receives DIS UDP, decodes PDUs, and serves:

- `GET /` — map UI;
- `GET /api/state` — current entities, events, counters;
- `GET /api/health` — health response;
- `POST /api/clear` — clear receiver state;
- embedded JS/CSS/favicon assets.

The visualizer retains current entity/event state for 120 seconds by default.
It does not retain or send flight trails. The frontend polls `/api/state` once
per second and displays the last received position.

`src/favicon.svg` is a standalone colored radar/aircraft icon linked by both
HTML pages.

## 7. Build the container images

Use a multi-stage `Containerfile`:

```dockerfile
FROM docker.io/library/rust:1-bookworm AS builder
WORKDIR /build
COPY Cargo.toml Cargo.lock ./
RUN cargo fetch --locked
COPY src ./src
COPY data ./data
RUN cargo build --release --locked --bin disgen --bin adsb2dis

FROM builder AS test
RUN cargo test --locked
CMD ["cargo", "test", "--locked"]

FROM docker.io/library/debian:bookworm-slim AS runtime
COPY --from=builder /build/target/release/disgen /usr/local/bin/disgen
USER 65532:65532
EXPOSE 3000/udp 8080/tcp
STOPSIGNAL SIGINT
ENTRYPOINT ["/usr/local/bin/disgen"]

FROM runtime AS visualizer
CMD ["--visualizer"]

FROM runtime AS adsb2dis
COPY --from=builder /build/target/release/adsb2dis /usr/local/bin/adsb2dis
EXPOSE 3000/udp
ENTRYPOINT ["/usr/local/bin/adsb2dis"]
```

Build and test:

```sh
podman build --target test -f Containerfile .
podman build -t localhost/disgen:latest -f Containerfile .
podman build --target visualizer -t localhost/disgen-visualizer:latest -f Containerfile .
podman build --target adsb2dis -t localhost/disgen-adsb2dis:adsb-readsb -f Containerfile .
```

Pull the external decoder image separately:

```sh
podman pull docker.io/blackoutsecure/readsb:latest
```

## 8. Implement the live process wiring

`start-live.sh` should:

1. Stop old containers and host helper processes.
2. Create the readsb data directory and `data` symlink.
3. Start readsb on host networking with USB access:

   ```text
   --net --device-type rtlsdr
   --net-bind-address 127.0.0.1 --net-bo-port 30006
   --write-json /config/readsb --write-json-every 0.5
   ```

4. Copy `aircraft.csv.gz` from readsb for local classification.
5. Serve the data directory using:

   ```sh
   python3 -m http.server 8082 --bind 127.0.0.1 --directory "$DATA_DIR"
   ```

6. Start `adsb2dis` on host networking with the readsb URL, `--rate 2`, and
   DIS destination `239.1.1.1:3000`.
7. Start the visualizer on `0.0.0.0:8081` and the scenario editor on
   `0.0.0.0:8080`.
8. Start the raw Beast relay.

The relay connects to readsb's local TCP Beast output, buffers TCP bytes until
complete escaped `0x31`, `0x32`, or `0x33` Beast frames are available, and
sends one frame per UDP datagram to `239.1.1.2:30005`. It reconnects if readsb
disconnects.

Default environment values:

```text
READSB_JSON_EVERY=0.5
DIS_RATE=2
DIS_GROUP=239.1.1.1
DIS_PORT=3000
ADSB_BEAST_GROUP=239.1.1.2
ADSB_BEAST_PORT=30005
ADSB_BEAST_SOURCE_PORT=30006
ADSB_BEAST_TTL=4
VISUALIZER_HISTORY=120
WEB_BIND=127.0.0.1
```

For remote access, intentionally launch with `WEB_BIND=0.0.0.0` and open
TCP 8080/8081 plus UDP 3000/30005 in the active firewall zone. Do not expose
the internal JSON server or readsb Beast TCP source unnecessarily.

## 9. Systemd startup

Create a user service with the new machine's absolute checkout path:

```ini
[Unit]
Description=Live RTL-SDR ADS-B to DIS stack
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/absolute/path/to/disgen
Environment=WEB_BIND=0.0.0.0
ExecStart=/absolute/path/to/disgen/start-live.sh
ExecStop=/absolute/path/to/disgen/start-live.sh --stop
TimeoutStartSec=90
TimeoutStopSec=30

[Install]
WantedBy=default.target
```

Install it with:

```sh
mkdir -p ~/.config/systemd/user
cp systemd/disgen-live.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now disgen-live.service
sudo loginctl enable-linger "$USER"
```

## 10. Firewall and verification

```sh
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=8081/tcp
sudo firewall-cmd --permanent --add-port=3000/udp
sudo firewall-cmd --permanent --add-port=30005/udp
sudo firewall-cmd --reload

podman ps
curl -fsS http://127.0.0.1:8081/api/health
curl -fsS http://127.0.0.1:8082/data/aircraft.json | jq .
podman inspect readsb --format '{{json .Config.Cmd}}'
ss -ltnp | grep -E ':8080|:8081|:30006'
ss -lunp | grep ':3000'
```

Expected visualizer health is `{"ok":true}`. A local Beast source check
should begin with `1a 31`, `1a 32`, or `1a 33`:

```sh
timeout 5 nc 127.0.0.1 30006 | head -c 64 | xxd -g1
```

