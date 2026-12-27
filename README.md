# drone-sim

<!-- product-intro-video -->
<a href="https://github.com/awdemos/drone-sim/releases/download/intro-video/awdemos-drone-sim-intro.mp4?v=3"><img src="https://github.com/awdemos/drone-sim/releases/download/intro-video/awdemos-drone-sim-preview.gif?v=3" alt="Drone Sim intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/drone-sim/releases/download/intro-video/awdemos-drone-sim-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/drone-sim/releases/download/intro-video/awdemos-drone-sim-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


A 3D drone flight simulator written in Rust with Bevy, built around real-world GPS coordinates and optional large language model (LLM) pilots. It records simulation events and LLM reasoning to JSON so runs can be evaluated afterwards.

## What it does

- Renders a 3D scene with Bevy 0.14 and an immediate-mode GUI via `bevy_egui`.
- Places the simulation at a real-world origin using WGS84 (the GPS latitude/longitude/altitude standard) and converts to an ENU (East-North-Up) local frame with `geographiclib-rs` geodesy.
- Generates terrain and buildings procedurally, and can import OpenStreetMap (OSM) data instead.
- Runs one or more drones, each with its own camera rendered to a texture.
- Optionally sends camera frames and telemetry to an LLM and acts on the JSON decisions it returns.
- Records events, telemetry, metrics and reasoning traces for later analysis.

## Requirements

- Rust 1.75 or newer (the crate declares `rust-version = "1.75"`, edition 2021).
- A working GPU driver and the usual platform graphics and audio libraries that Bevy needs on Linux. The project builds from source with Cargo on the usual desktop platforms; no prebuilt binaries are published here.
- Optional: `protoc` if you enable the OSM Protocolbuffer (PBF) import path. That dependency is currently commented out in `Cargo.toml`, so PBF import is disabled by default. `protoc` ships with the Protocol Buffers compiler packages for your OS (for example `apt install protobuf-compiler` on Debian/Ubuntu, `brew install protobuf` on macOS). `scripts/download_osm.sh` is provided for fetching OSM extracts.

## Quick start

```bash
# Generate default configuration
cargo run -- --gen-config

# Run with 3 drones at San Francisco coordinates
cargo run -- --drones 3 --lat 37.7749 --lon -122.4194

# Run with LLM enabled (requires Ollama running locally)
cargo run -- --llm --provider ollama --drones 1

# Run with OpenAI
cargo run -- --llm --provider openai --drones 1
```

Run `cargo run -- --help` for the full list of command-line options the binary accepts; the argument parsing lives in `src/main.rs`.

### Build features

`Cargo.toml` defines three features:

- `llm-local` (default): build for a locally served model.
- `llm-api`: build for hosted API providers.
- `dev`: turns on Bevy dynamic linking, which speeds up debug rebuilds.

```bash
cargo run --features llm-api
cargo run --features dev
```

## Controls

### Drone control (when selected)
- `W/S` - Forward/Backward
- `A/D` - Left/Right
- `Space/Shift` - Ascend/Descend
- `Q/E` - Yaw Left/Right

### Flight modes
- `1` - Manual
- `2` - Stabilize
- `3` - AltHold
- `4` - Guided
- `5` - Auto
- `6` - RTL (Return to Launch)
- `7` - Land

The simulator also documents Loiter as a flight mode in its mode list.

### Camera
- `Arrow Keys` - Move viewport camera
- `Page Up/=` / `Page Down/-` - Zoom in/out

## Configuration

The shipped defaults are in [`config/sim.toml`](config/sim.toml), and the struct definitions that read them are in `src/core/config.rs`. Read those two files for the authoritative list of keys; the settings cover window size, world origin and terrain, drone spawn and camera parameters, LLM provider and prompt, and evaluation output.

An example mission file is in [`examples/mission.json`](examples/mission.json).

## LLM setup

The simulator reads API keys from the environment. The crate depends on `dotenvy`, so a `.env` file in the working directory is loaded at runtime; exporting the variables in your shell works too. No key is included in this repository, so create your own.

### Ollama (local models)

```bash
ollama pull llava:13b
ollama serve
```

LLaVA is an open vision-language model; the point of using one is that the drone camera frame can be sent along with the prompt.

### OpenAI

```bash
export OPENAI_API_KEY=...
cargo run -- --llm --provider openai --drones 1
```

### Moonshot / Kimi (月之暗面)

```bash
export MOONSHOT_API_KEY=...
cargo run -- --llm --provider moonshot --drones 1
```

Or use the `kimi` alias (same backend):

```bash
export KIMI_API_KEY=...
cargo run -- --llm --provider kimi --drones 1
```

Default model: `moonshot-v1-8k`. Default endpoint: `https://api.moonshot.cn/v1/chat/completions`.

The original documentation also mentions Anthropic-compatible APIs. Check `src/llm/client.rs` for the provider list compiled into your build.

## Evaluation and traces

The evaluation code in `src/eval/` and the exporters in `src/export/` write JSON event traces, telemetry snapshots and captured camera frames to the output directory configured under the evaluation settings. Traces include drone spawn and destroy events, flight mode changes, waypoint reaches, LLM decisions with confidence scores, obstacle and collision events, and sensor snapshots.

## Layout

```
drone-sim/
├── src/
│   ├── main.rs        # entry point and CLI
│   ├── core/          # config, GPS and Mercator conversion, shared types
│   ├── world/         # terrain, DEM, OSM loading, buildings, satellite backdrop
│   ├── drone/         # physics, controller, sensors, camera, visual capture
│   ├── llm/           # provider client and reasoning capture
│   ├── eval/          # metrics and trace collection
│   ├── export/        # trace and reasoning export
│   ├── faa/           # airspace and obstacle data (CSV, GeoJSON, TFR fetch)
│   ├── flight/        # flight logic
│   ├── mission/       # mission handling
│   ├── scenario/      # scenario setup
│   ├── telemetry/     # telemetry stream
│   ├── replay/        # replay support
│   ├── hud/           # heads-up display
│   ├── ui/            # egui panels and map tiles
│   ├── camera.rs, events.rs, splash.rs
├── config/            # sim.toml
├── examples/          # mission.json
├── scripts/           # download_osm.sh
└── assets/            # blue_marble.jpg
```

Trace output is written at runtime and is not part of the repository.

## Key dependencies

- `bevy` 0.14 and `bevy_egui`: 3D engine, entity component system, GUI
- `geographiclib-rs`, `geo`: geodesy and geospatial types
- `nalgebra`, `parry3d`: linear algebra and 3D geometry queries
- `tokio`, `reqwest`: async runtime and HTTP client for LLM APIs
- `serde`, `serde_json`, `toml`, `csv`: serialization
- `clap`: command-line parsing
- `image`: image handling for visual LLM input
- `chrono`, `uuid`, `tracing`: timestamps, identifiers, logging

## License

MIT OR Apache-2.0
