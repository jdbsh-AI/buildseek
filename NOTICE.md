# BuildSeek Engineering Documentation Suite — Third-Party & Module Notices

This distribution consolidates the BuildSeek engineering documentation modules into one DeepSeek Harness (`>=0.3.0-rc.1 <0.4.0`) installation bundle.

* EDP, Engineering Kernel, GenChain, and Workbench: Copyright (c) 2026 BuildSeek contributors.
* RAG: Copyright (c) 2026 BuildSeek.
* OAG: Copyright (c) 2026 jbwu091-jdbsh and contributors.
* Office sidebar preview: Copyright (c) 2026 jbwu091-jdbsh.

The module licenses and third-party notices remain under `node_modules/` in the installation archive. BuildSeek does not replace or shadow the DeepSeek Harness SDK, does not bundle a second DSH runtime, and does not ship legacy compatibility overlays. DSH, its SDK, Cordis, and React 19 remain host-provided shared instances (`uiCompatibility: native-dsh-0.3`).

Platform-specific archives (`darwin-arm64` and `win32-x64`) ship the matching OAG native module (`.node`) for their target platform; the `universal` archive carries both `darwin-arm64` and `win32-x64` native modules and selects the matching binary at runtime. Installation does not depend on `postinstall`; the official host CLI can install the archive with `--ignore-scripts`.

The suite bundles `pdfjs-dist` (Apache-2.0) for bounded, data-only text PDF parsing; its original LICENSE remains inside the installation archive. `fflate` (MIT) and `saxes` (ISC) retain their respective licenses. Neither dependency replaces the official DSH Office renderer.

The Office preview module retains its Workbench capability and respects the official DSH preview defaults (`shadowOfficialPreviews: false`).
