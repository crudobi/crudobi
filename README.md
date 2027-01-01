# Crudobi

Local-first builder. My hardware, my builds, no hosted anything. I ship systems that survive being killed: crash-only services, mesh networks, and one universal engine underneath it all.

## What I'm building

- **CrashLab** — SSH wargame for production engineering: 25 levels (L0–L24) of broken systems you fix the crash-only way under a kill-chaos judge, from atomic writes to load shedding and canary deploys. Playable at [crashproof.press](https://crashproof.press/).
- **Gonas** — local agent brain: orchestration, scheduling, and escalation for the fleet, running on my own hardware with local models.
- **CrashDock** — crash-only fleet control plane and agents; the mesh that keeps every box honest.
- **Crechecore** — browser game built on the engine below; playable builds at [crashproof.press/projects](https://crashproof.press/projects/).
- **Longtable** — peer-to-peer tabletop: direct connections, no server in the middle.
- **Roku channels** — Sortit Affair, NumberPick, and a live camera channel, built and sideloaded locally.
- **wasm3d** — universal engine: pure-Rust compute core, typed 2D/3D render-command protocols, device interconnect traits (Wi-Fi / Bluetooth / LoRa / camera). Every project's logic ports here.
- **Mesh Sim** — high-fidelity mesh network simulator: PHY, MAC, L3/L4, Bluetooth, LoRa, dynamic topology editing.
- **Mesh Registry** — browser-only distributed registry over a WebSocket mesh, CRDT state sync.
- **Kria** — line-rate NIC firmware and driver work: counted, sustained throughput or it doesn't count.
- **Protoworm** — whole-organism *C. elegans* modeling: connectome-scale simulation, validated against published data.
- **NewsCruise** — tunable news and trading feed.
- **Local Events Map** — local-first events map, Rust/WASM clustering.

Live projects: [crashproof.press/projects](https://crashproof.press/projects/)

## How I build

- **Local only** — everything builds and runs on machines I own.
- **Crash-only design** — durable state lives outside the process; SIGKILL is a normal event, recovery is the only startup path.
- **Engine computes, hosts render** — heavy math and untrusted-data parsing go to the WASM engine layer, fail-closed; hosts own input and I/O.
- **No divergent implementations** — one engine, every project ports to it.
- **Verified, not asserted** — counted outcomes on the real path, gates that don't weaken to ship.
