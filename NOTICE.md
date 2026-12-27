# BuildSeek 工程资料系统 notices

This distribution consolidates the BuildSeek engineering documentation modules into one DeepSeek Harness (`>=0.4.0-rc.1 <0.5.0-0`) installation bundle.

* EDP, Engineering Kernel, GenChain and Workbench: Copyright (c) 2026 BuildSeek contributors.
* RAG: Copyright (c) 2026 BuildSeek.
* OAG: Copyright (c) 2026 jbwu091-jdbsh and contributors.
* Office sidebar preview: Copyright (c) 2026 jbwu091-jdbsh.

The module licenses and third-party notices remain under `node_modules/` in the installation archive. The suite does not replace or shadow the DeepSeek Harness SDK, does not bundle a second DSH runtime, and does not ship legacy DSH 0.2 UI compatibility overlays. DSH, its SDK, Cordis and React 19 remain host-provided shared instances (`uiCompatibility: native-dsh-0.4`).

Platform-specific archives (`darwin-arm64` and `win32-x64`) ship the matching OAG native module (`.node`) for their target platform; the `universal` archive carries both `darwin-arm64` and `win32-x64` native modules and selects the matching binary at runtime. Installation does not depend on `postinstall`; the official host CLI can install the archive with `--ignore-scripts`.

The suite bundles `pdfjs-dist` (Apache-2.0) for bounded, data-only text PDF parsing; its original LICENSE remains inside the installation archive. `fflate` (MIT) and `saxes` (ISC) retain their respective licenses. Neither dependency replaces the official DSH Office renderer.

The Office preview module retains its Workbench capability and respects the official DSH preview defaults (`shadowOfficialPreviews: false`).

## Original content and runtime components

* Original engineering practice cards (原创工程实务卡) © 2026 BuildSeek contributors. References identify standards for independent verification. Copyright in the referenced standards remains with their respective rights holders.
* Runtime dependencies include koffi and its platform bindings (MIT), zod (MIT), semver (ISC), and xmlchars (MIT).
* The Engineering Kernel ships a selected PDF.js runtime in `assets/pdf-runtime/`. Its Helvetica aliases load the four unmodified Liberation Sans 2.1.5 faces (Regular, Bold, Italic, Bold Italic) from the LibreOffice distribution under SIL OFL-1.1. Digitized data © 2010 Google Corporation. © 2012 Red Hat, Inc. See `standard_fonts/LICENSE_OFL`. Foxit standard fonts from PDFium use BSD-3-Clause terms in `standard_fonts/LICENSE_FOXIT`.
* Decoder licenses in `wasm/` cover PDFium JBIG2 (BSD-3-Clause), OpenJPEG (BSD-2-Clause), and qcms (MIT). See LICENSE_JBIG2, LICENSE_OPENJPEG and LICENSE_QCMS. The corresponding PDF.js integration notices are LICENSE_PDFJS_JBIG2 (Apache-2.0), LICENSE_PDFJS_OPENJPEG (BSD), and LICENSE_PDFJS_QCMS (MIT), including applicable JavaScript fallback code.

## 广东统表非官方独立数字化声明

基于广东省住建厅公开印发的粤建质函〔2024〕23号统表样式独立数字化制作，仅作工程资料排版填写辅助，非官方出品或授权版本，竣工归档以官方文本为准。
