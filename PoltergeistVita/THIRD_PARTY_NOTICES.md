# Third-Party Notices

`Poltergeist Vita` incorporates or links against the following third-party software and assets:

## Vendored Source & Header Components (`third_party/`)

- **imgui-vita2d & Dear ImGui** (`third_party/imgui-vita2d/`)
  - License: MIT License (`third_party/imgui-vita2d/LICENSE`)
  - Copyright (c) 2020 cy33hc; Dear ImGui Copyright (c) 2014-2020 Omar Cornut
  - Local Vita adaptations: removed `sa0:/data/font/pvf/jpn0.pvf` dependency, added native `sceIoOpen`/`sceIoRead` loading of `app0:assets/font.ttf` (`AddFontFromMemoryTTF`), and initialized `lstick_x` in `ImGui_ImplVita2D_NewFrame`.

- **phantasma-sdk-cpp** (`third_party/phantasma-sdk-cpp/`)
  - License: Apache License, Version 2.0 (`third_party/phantasma-sdk-cpp/LICENSE`)

- **RapidJSON** (`third_party/rapidjson/`)
  - License: MIT License (`third_party/rapidjson/license.txt`)
  - Copyright (c) 2011 Milo Yip

- **QR Code generator library (C++)** (`third_party/qrcodegen/`)
  - License: MIT License (`third_party/qrcodegen/qrcodegen.hpp`)
  - Copyright (c) Project Nayuki (<https://www.nayuki.io/page/qr-code-generator-library>)

- **quirc QR-code recognition library** (`third_party/quirc/`)
  - License: ISC License (`third_party/quirc/LICENSE`)
  - Copyright (c) 2010-2012 Daniel Beer

## Bundled Runtime Assets (`assets/`)

- **Roboto-Medium.ttf** (`assets/font.ttf`)
  - License: Apache License, Version 2.0 (Google / Android Design, bundled via `ocornut/imgui`)

- **Curated Root CA Bundle** (`assets/cacert.pem`)
  - Derived from Mozilla NSS CA certificates / curl `cacert.pem`
  - License: Mozilla Public License, Version 2.0 (MPL-2.0)

## Toolchain & Linked VitaSDK Libraries (`vitasdk/vitasdk`)

Linked statically at build time from VitaSDK (`vitasdk/vitasdk:latest`):

- `libvita2d` (MIT License)
- `libcurl` (curl License / MIT-style)
- `OpenSSL` (OpenSSL & SSLeay License)
- `libsodium` (ISC License)
- `zlib` (zlib License) & `zstd` (BSD-3-Clause)
- `FreeType` (FTL / GPLv2), `libpng` (libpng License), `libjpeg-turbo` (IJG / BSD)
