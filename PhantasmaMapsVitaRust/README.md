# PhantasmaMaps RS (`PhantasmaMapsRs.vpk`)

Pure-Rust PlayStation Vita (`armv7-sony-vita-newlibeabihf`) rebuild of **PhantasmaMaps**, built using the [`vita-rust`](https://github.com/vita-rust) Docker toolchain (`ghcr.io/vita-rust/vitasdk-rs:latest`) and `cargo-vita`.

- **Title ID:** `PMPR00001` (`PhantasmaMaps RS`, can live side-by-side with C++ `PhantasmaMaps`)
- **TLS / HTTP:** Pure Rust `ureq` (`2.12.1`) + `rustls` + `webpki-roots` (`vita-rust/ring` `v0.17.14-vita` branch) — zero OpenSSL PEM/CA-bundle heap issues
- **Renderer & Input:** Pure-Rust immediate-mode Cyber-HUD over `libvita2d.a` FFI (`font.ttf` embedded in binary memory via `vita2d_load_font_mem`), supporting direct 1-finger touch tap/drag scroll/pan + Left-Stick cursor + D-Pad focus nav + `SceImeDialog` OSK
- **QR Display & Camera Scan:** Pure-Rust `qrcode` generator + live `SceCamera` preview decoded by pure-Rust `rqrr` (`0.11`)
- **Local Cache & Persistence:** `ux0:data/PhantasmaMapsRs/` (`settings.json`, `watchlist.json`, `cache_<TOKEN>.json`, `boot.log`)

## Controls (PS Vita 1000 / 2000)

- **L / R:** Switch tabs (`Map` / `Holders` / `Analytics` / `Trace`)
- **Touchscreen:** Tap bubbles, rows, buttons, 1-finger drag to pan graphs / scroll lists, or 2-finger pinch to zoom constellation & ego graphs
- **Left Stick + X (or O on JP enter button systems):** Move cursor and select / activate
- **D-Pad:** Navigate focused buttons and rows inside panels/modals
- **Right Stick:** Pan constellation / ego graph or scroll lists
- **Square:** Enter Phantasma address via Vita OSK (`SceImeDialog`)
- **Triangle:** Force live resync of active token or traced address
- **Select:** Cycle node color mapping (`Tier` / `Role` / `Cluster`)
- **Start:** Open Settings modal (Theme, Node Density, Labels, Edges, Synth Grid FX)

## Build VPK in Docker

From this folder (`f:\PhantasmaRepositories\VitaApps\PhantasmaMapsVitaRust`):

```powershell
.\build.ps1
```

Or on Linux/macOS/Git Bash:

```bash
./build.sh
```

Output VPK is written to `dist/PhantasmaMapsRs.vpk`. Install on PS Vita via VitaShell, then launch **PhantasmaMaps RS**.
