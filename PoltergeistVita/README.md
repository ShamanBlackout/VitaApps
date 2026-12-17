# \# Poltergeist Vita

# 

# Native C++17 \*\*Phantasma\*\* wallet built for homebrew-enabled \*\*PlayStation Vita 1000 / 2000\*\* consoles (`960 × 544`), powered by \*\*VitaSDK\*\*, \*\*libvita2d + Dear ImGui (`imgui-vita2d`)\*\*, \*\*libcurl + OpenSSL\*\*, \*\*libsodium\*\*, and \*\*phantasma-sdk-cpp\*\*.

# 

# \---

# 

# \## Features

# 

# \- \*\*Accounts \& Key Security\*\*

# &#x20; - Create new Ed25519 wallets or import an existing \*\*WIF\*\* private key via the Vita on-screen keyboard (`SceImeDialog`) or from `ux0:data/PoltergeistVita/import\_wif.txt` (with optional zero-overwrite deletion after import).

# &#x20; - Add \*\*Watch-Only\*\* (`P2K...`) addresses with no private key stored on device.

# &#x20; - Non-blocking background \*\*Argon2id\*\* (`16 MiB`, `ops=3`) key derivation + \*\*XSalsa20-Poly1305\*\* authenticated encryption on a dedicated worker thread (`"Deriving encryption key..."`), seeded via `sceKernelGetRandomNumber`.

# &#x20; - View WIF backups (after password verification) with optional `Save to export\_wif.txt` and zero-overwrite `Delete export\_wif.txt` controls.

# &#x20; - Configurable inactivity \& standby auto-lock (`Off`, `1m`, `5m`, `15m`; default `5m`) plus `Ask password on every transaction`.

# 

# \- \*\*Balances, Tokens \& History\*\*

# &#x20; - Displays liquid balances across tokens (scrollable token selector in \*\*Send\*\*), NFT count, staked SOUL, Soul Master status (`>= 50,000 SOUL`), unclaimed KCAL, and recent transaction history.

# &#x20; - Saved Recipient address book persisted locally in `settings.json`.

# 

# \- \*\*Transactions \& Staking\*\*

# &#x20; - Uses \*\*Carbon\*\* fungible transfers by default (automatic VM fallback if a token lacks a `carbonId`, plus a manual `"Use VM scripts instead of Carbon transfers"` toggle in Settings).

# &#x20; - Supports \*\*Send Token\*\*, \*\*Stake SOUL\*\*, \*\*Unstake SOUL\*\* (with 60s stake cooldown check), \*\*Claim KCAL\*\*, and \*\*Claim Soul Master Reward\*\*.

# &#x20; - Numeric decimal keypad (`SCE\_IME\_TYPE\_EXTENDED\_NUMBER`) for token/SOUL amounts and URL keypad (`SCE\_IME\_TYPE\_URL`) for custom RPC endpoints.

# 

# \- \*\*Network \& Bundled Assets\*\*

# &#x20; - Built-in presets for \*\*Mainnet\*\* (`https://pharpc1.phantasma.info/rpc/v2`), \*\*Testnet\*\* (`https://testnet.phantasma.info/rpc/v2`), and \*\*Custom\*\* RPC/nexus URLs.

# &#x20; - Bundles a curated WebPKI root CA bundle (`app0:assets/cacert.pem`) attached directly via OpenSSL `SSL\_CTX\_set1\_cert\_store` (no `iTLS-Enso` plugin required).

# &#x20; - Bundles `Roboto-Medium.ttf` (`app0:assets/font.ttf`, rendered at `16px` with automatic `ProggyClean` fallback).

# 

# \---

# 

# \## Controls

# 

# \- \*\*Front Touchscreen\*\*: Tap buttons, lists, and text fields directly (`SceImeDialog` opens for text, password, numeric decimal, and URL fields).

# \- \*\*D-Pad + Action Buttons\*\*: Full Dear ImGui gamepad navigation (`ImGuiConfigFlags\_NavEnableGamepad`). Confirm/Cancel automatically match the Vita's regional \*\*Enter Button\*\* system setting (`Cross` or `Circle`).

# \- \*\*Left Analog Stick + L / R Triggers\*\*: Analog pointer control (`ImGui\_ImplVita2D\_MouseStickUsage`).

# \- \*\*`L` / `R` Shoulder Buttons\*\* \*(outside modals/OSK)\*: Switch between `Balances`, `Send`, `Stake`, `History`, and `Accounts`.

# \- \*\*`Start`\*\* \*(outside modals/OSK)\*: Trigger RPC sync (`RefreshAsync`).

# 

# \---

# 

# \## Data \& Diagnostic Files on Vita

# 

# All runtime data is stored under `ux0:data/PoltergeistVita/`:

# 

# | File | Purpose |

# | --- | --- |

# | `wallets.json` | Encrypted account records (`EncryptedKeyPair` blobs) and active account selection |

# | `settings.json` | Network preset, RPC URL, nexus name, Carbon/VM toggle, password/auto-lock preferences, saved recipients, and `verboseBootLog` flag |

# | `import\_wif.txt` | Optional temporary plaintext WIF import source (can be wiped and deleted automatically after import) |

# | `export\_wif.txt` | Optional user-triggered WIF backup export (can be wiped and deleted from the backup modal) |

# | `cacert.pem` | Optional user override CA bundle (falls back to bundled `app0:assets/cacert.pem`) |

# | `boot.log` | Boot, TLS CA store, and curl/RPC error log (`Verbose boot.log diagnostics` in Settings adds per-sync trace lines) |

# 

# \---

# 

# \## Building the `.vpk` (Docker + VitaSDK)

# 

# Docker Desktop (or a local `$VITASDK` toolchain installation) is all that is required.

# 

# From \*\*PowerShell\*\* on Windows:

# 

# ```powershell

# .\\build.ps1

# ```

# 

# From \*\*bash\*\* on Linux/macOS/WSL:

# 

# ```bash

# ./build.sh

# ```

# 

# Both scripts configure a Release CMake build using `$VITASDK/share/vita.toolchain.cmake` inside `vitasdk/vitasdk:latest` (unless `$VITASDK` is already active locally) and produce:

# 

# \- `build/PoltergeistVita.vpk`

# 

# \---

# 

# \## Installing \& Testing on PS Vita 1000 / 2000

# 

# 1\. Copy `build/PoltergeistVita.vpk` to `ux0:` using \*\*VitaShell\*\* (USB or FTP).

# 2\. In \*\*VitaShell\*\*, select `PoltergeistVita.vpk` and confirm installation.

# 3\. Ensure the Vita's \*\*Date \& Time\*\* is set accurately via \*\*Settings → Date \& Time → Set Automatically\*\* (required for TLS certificate checks and Phantasma transaction expiration timestamps).

# 4\. Recommended first-run check: open \*\*Accounts\*\*, select \*\*Testnet\*\*, create or import a test wallet (`import\_wif.txt` or OSK), and verify RPC sync and a small Testnet send before switching to \*\*Mainnet\*\*.

# 

# \---

# 

# \## Architecture \& VitaSDK Implementation Notes

# 

# \- \*\*Project Layout\*\*:

# &#x20; - `src/main.cpp` — Vita heap/stack sizing (`96 MiB` newlib heap, `256 KiB` main \& default pthread stacks), `vita2d` + `imgui-vita2d` loop, IME polling, and idle/RTC-resume auto-lock tracking.

# &#x20; - `src/vita/VitaPlatform.\*` — `SceAppUtil`, `SceCommonDialog`, `SceNet` / `SceNetCtl`, hardware RNG bridge for libsodium \& OpenSSL (`RAND\_seed`), shared OpenSSL `X509\_STORE` cache, `SceImeDialog` wrappers, atomic file I/O, and `boot.log`.

# &#x20; - `src/wallet/WalletStore.\*` — Local JSON persistence (`wallets.json`, `settings.json`) and secure `import\_wif.txt` / `export\_wif.txt` wipe-and-delete helpers.

# &#x20; - `src/wallet/PhantasmaWalletClient.\*` — `512 KiB`-stack background `pthread` worker running libcurl RPC sync, Carbon/VM fee estimation, signing, broadcast, and Argon2id key operations with lock-free `SnapshotVersion()` change detection.

# &#x20; - `src/wallet/VitaCurlClient.h` — libcurl adapter for `phantasma-sdk-cpp` using OpenSSL `CURLOPT\_SSL\_CTX\_FUNCTION` (`AttachSharedCaStore`) and diagnostic failure logging.

# &#x20; - `src/ui/WalletUi.\*` — `960 × 544` Dear ImGui tabbed wallet interface and modal workflows.

# &#x20; - `third\_party/` — Vendored `imgui-vita2d` (patched to read `app0:assets/font.ttf` natively via `sceIoOpen` without touching `sa0:/`), `phantasma-sdk-cpp`, and `rapidjson`.

# 

# \---

# 

# \## Troubleshooting

# 

# \- \*\*Missing or incorrect Date \& Time\*\*: HTTPS RPC calls and Phantasma transactions will fail if the Vita clock is unset; sync time over the Internet in Vita Settings.

# \- \*\*RPC or TLS diagnostics\*\*: Inspect `ux0:data/PoltergeistVita/boot.log` via VitaShell, or enable \*\*Verbose boot.log diagnostics\*\* in \*\*Accounts → Network \& Wallet Settings\*\* for detailed refresh and heap telemetry.

# \- \*\*Rebuilding from clean state\*\*: Delete `build/` and re-run `.\\build.ps1` (or `./build.sh`).

# 

# \---

# 

# \## Security Notice

# 

# A homebrew-enabled PS Vita lacks modern OS app sandboxing, hardware keystore enclaves, and active OS security updates. Treat any console wallet as a hot/experimental wallet for modest amounts rather than primary cold storage, and always delete plaintext `import\_wif.txt` / `export\_wif.txt` files immediately after use.



