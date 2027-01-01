# Crudobi

Local-first builder. My hardware, my builds, no hosted anything. I ship systems that survive being killed: crash-only services and mesh networks.

## What I'm building

- **CrashLab** — SSH wargame for production engineering: 25 levels (L0–L24) of broken systems you fix the crash-only way under a kill-chaos judge, from atomic writes to load shedding and canary deploys. Playable at [crashproof.press](https://crashproof.press/).
- **Crechecore** — browser game; playable builds at [crashproof.press/projects](https://crashproof.press/projects/).
- **Mesh Sim** — high-fidelity mesh network simulator: PHY, MAC, L3/L4, Bluetooth, LoRa, dynamic topology editing.
- **Mesh Registry** — browser-only distributed registry over a WebSocket mesh, CRDT state sync.
- **NewsCruise** — tunable news and trading feed.
- **Local Events Map** — local-first events map, Rust/WASM clustering.
- **Sortit Affair** — Roku channel; listing at [crashproof.press/projects/roku](https://crashproof.press/projects/roku/).

Live projects: [crashproof.press/projects](https://crashproof.press/projects/)

## Areas of work

- Local agent orchestration and fleet automation, running on my own hardware with local models
- Fleet control planes and crash-only agents
- Peer-to-peer networking — direct connections, no server in the middle
- Networking drivers and line-rate NIC firmware — counted, sustained throughput or it doesn't count
- Network operating systems
- Embedded and streaming-device channels, built and sideloaded locally
- Whole-organism and connectome modeling, validated against published data

## How I build

- **Local only** — everything builds and runs on machines I own.
- **Crash-only design** — durable state lives outside the process; SIGKILL is a normal event, recovery is the only startup path.
- **Verified, not asserted** — counted outcomes on the real path, gates that don't weaken to ship.
