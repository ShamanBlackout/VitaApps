# Poltergeist RS (`PoltergeistVitaRust`)

Pure-Rust PS Vita port of **PoltergeistLite** for the **Phantasma** blockchain, targeting real PlayStation Vita hardware (`PGRS00001`).

## Key Capabilities

- **100% Pure-Rust Cryptography & Keystore Compatibility (`src/crypto/phantasma.rs`)**
  - Ed25519 key generation & signing (`ed25519-dalek`)
  - Bitcoin-style Base58Check WIF import/export (`0x80 || seed32 || 0x01`)
  - Phantasma `P` / `S` / `X` addresses & 32-byte Carbon account keys
  - Wire-compatible `EncryptedKeyPair` storage (`A<addr>S<salt16>N<nonce24>K<secretbox>_<sha256>`) using **Argon2id** (`16 MiB`, `3` iterations, `p=1`) + **XSalsa20-Poly1305**
- **Phantasma RPC v2 & Transaction Engines (`src/wallet/client.rs`)**
  - Pure-Rust TLS via `ureq` + `rustls` + `webpki-roots` + `ring` (zero `sa0:` / `vs0:` OS cert dependencies)
  - Supports **Carbon Native v2** (`TxMsgTransferFungible` + exact v1/v2 `FeeEstimator`) and **Legacy VM `ScriptBuilder`** (`AllowGas`, `TransferTokens`, `TransferBalance`, `Stake`, `Unstake`, `Claim`, `MasterClaim`, `SpendGas`)
  - Pre-transaction fee breakdown & confirmation dialog (`sendCarbonTransaction` / `sendRawTransaction`)
- **Security & Local Storage (`ux0:data/PoltergeistRs/`)**
  - Atomic JSON persistence (`wallets.json`, `settings.json`, `boot.log`)
  - **6-digit Quick PIN** unlock & signing with automatic 5-strike lockout wipe
  - Watch-only accounts, optional per-transaction auth prompt, configurable inactivity auto-lock (`Off / 1 / 5 / 15 min`), and secure overwrite-wipe for `import_wif.txt` / `export_wif.txt`
- **Gamified Cyber-HUD & Vita Hardware Integration (`src/ui/`, `src/vita/`)**
  - Over `libvita2d.a` FFI (`960x544`) with 5 tabs (**Balances**, **Send**, **Stake**, **History**, **Wallets**) + **Settings** (`Start`)
  - **SOUL Core** 6-tier rank progression (`LV.1 DRIFTER` -> `LV.6 SOUL MASTER`) and **KCAL Reactor** gauge
  - Full control parity: **1-finger touchscreen tap & drag scroll**, **Left Analog Stick virtual cursor**, **D-Pad spatial focus navigation**, **`[L]/[R]` tab switching**, and system-respecting **`X`/`O`** Confirm/Cancel buttons
  - Built-in **QR Generator** (`qrcode`) and **Live 640x480 CDRAM Camera QR Scanner** (`SceCamera` + `rqrr`)

## Building in Docker (`vitasdk-rs`)

From Windows PowerShell:

```powershell
pwsh -File build.ps1
```

Or Linux / macOS / WSL:

```bash
./build.sh
```

Output VPK: `dist/PoltergeistRs.vpk` (Title ID: `PGRS00001`).

## Hardware Installation

1. Transfer `dist/PoltergeistRs.vpk` to `ux0:` via VitaShell USB/FTP and install.
2. Verify system Date & Time are accurate (required for TLS verification and transaction expiry).
3. Optional bulk WIF import: create `ux0:data/PoltergeistRs/import_wif.txt` with one entry per line (`Label,WIF` or bare `WIF`, `#` comments and blank lines ignored), then choose **From import_wif.txt** in **Wallets** (or **Load from import_wif.txt** on first launch). When all lines succeed, the app securely overwrites and deletes `import_wif.txt`.
