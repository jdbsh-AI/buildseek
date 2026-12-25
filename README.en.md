<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/brand-dark-320.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/brand-source-320.png" />
    <img src="assets/brand/brand-source-320.png" alt="BuildSeek (BS) Logo" width="144" />
  </picture>
</p>

<h1 align="center">BuildSeek Engineering Documentation Suite</h1>

<p align="center">
  <strong>An AI-native engineering documentation, BOQ/WBS, and inspection-lot workbench plugin for DeepSeek Harness (DSH)</strong>
</p>

<p align="center">
  <a href="README.md">简体中文</a> · English
</p>

<p align="center">
  <a href="https://github.com/jdbsh-AI/buildseek/releases/tag/bs-0.1.0-rc.1"><img src="https://img.shields.io/badge/Release-bs--0.1.0--rc.1-1f6feb?style=flat-square" alt="Release bs-0.1.0-rc.1" /></a>
  <a href="https://www.npmjs.com/package/buildseek"><img src="https://img.shields.io/badge/npm-buildseek%400.1.0--rc.1-cb3837?style=flat-square" alt="npm buildseek@0.1.0-rc.1" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2da44e?style=flat-square" alt="License MIT" /></a>
  <img src="https://img.shields.io/badge/DSH-0.3.0--rc.4%20(%3E%3D0.3.0--rc.1%20%3C0.4.0)-6e7781?style=flat-square" alt="DSH Compatibility" />
</p>

---

**BuildSeek** (**BS**) brings local project folder management, deterministic Bill of Quantities (BOQ) and WBS structuring, standards reference retrieval, deterministic draft generation, and sidebar Office preview into one unified workflow inside **DeepSeek Harness (DSH)**. **AI handles natural-language understanding, fact gathering, and guided follow-ups, while deterministic rules and state machines own BOQ attribution, header write-back, gap closeout, and output verification—keeping professional review, sign-off, and filing firmly in human hands.**

> **Current Public Release**: **`bs-0.1.0-rc.1`** (package version `0.1.0-rc.1`, released `2026-12-25`)  
> **Official Distribution Channels**: [npm (`buildseek`)](https://www.npmjs.com/package/buildseek) · [GitHub Releases (`bs-0.1.0-rc.1`)](https://github.com/jdbsh-AI/buildseek/releases/tag/bs-0.1.0-rc.1) · Official read-only Tencent Cloud COS catalog (Template Pack `gd-building-2024@0.3.8` / National Standards RAG Pack `2026.11-r3`)  
> **Repository Scope**: This repository (`jdbsh-AI/buildseek`) hosts BuildSeek's public documentation, official release artifacts (Releases), and community issue tracking (Issues). Core plugin source code is not published here. Feel free to report bugs, request BOQ/regional form adaptations, or share feedback in [Issues](https://github.com/jdbsh-AI/buildseek/issues).

![BuildSeek AI-Native Workspace: submit a task, AI agent organizes and prepares drafts, humans verify and accept outputs](assets/readme/bs-01-ai-native-hero.gif)

---

## Core Capabilities

- **Deterministic BOQ-to-WBS Attribution & Batch Merge**
  - Parses multi-workbook, multi-sheet, dual-code, and uncoded Bills of Quantities deterministically—resolving unit works, divisional works, and sub-divisional works from headers and code hierarchies while preserving spanning headers, item specifications, and isolating summary or non-line-item rows.
  - Provides a virtualized tree for thousand-node WBS hierarchies, unassigned-sheet isolation, sheet-level evidence retention, and batch WBS merge with undo so line-item details are never silently dropped or misassigned.
- **WYCIWYS Project Baseline Confirmation**
  - Scans a linked local project folder to extract project names, participating organizations, BOQ files, and WBS trees, letting you review and fine-tune the baseline before confirmation and incrementally rescan when source documents change.
  - Writes verified project headers (unit/divisional/sub-divisional works, locations, inspection lots) deterministically into candidate spreadsheets to cut down repetitive manual entry.
- **Confirm-on-Doubt Native Cards & Draft Deletion Guard**
  - When a field description includes unstarted work, unverified claims, negations, or mixed multi-trade / multi-location statements in one sentence, BuildSeek pauses with a native DSH confirmation card rather than polluting construction logs or fabricating formal records.
  - Enforces indoor/outdoor spatial isolation, plumbing/drainage subsystem form ranking, colloquial area-unit normalization, cross-turn quote checks, and explicit human confirmation before deleting or clearing saved drafts.
- **One-Page Closeout Sheet, Clean Export & Document Desk Preview**
  - Previews and edits `.xlsx` and `.docx` files directly inside the DSH sidebar **Document Desk (`资料处理台`)**, supporting multi-sheet switching and live sync with external saves.
  - Automatically summarizes true missing required fields in a **One-Page Closeout Sheet (`一页纸收口单`)** with exact sheet/row/column coordinates (filtering out decorative cells and index columns), writes line-by-line backfills directly back into `.xlsx` cells, exports placeholder-free **clean working drafts (`净表工作稿`)**, promotes verified batches to final outputs (`成果文件·终稿`), and tracks history in the **Document Generation Calendar (`资料生成日历`)**.
- **Online & Offline Template Packs and Standards RAG Packs**
  - Ships with a built-in national building standards excerpt base pack and lets you anonymously install the latest regional template packs (currently `gd-building-2024@0.3.8`, covering Guangdong building construction management and inspection-lot forms plus field semantics and routing catalogs) and standards RAG packs (currently `2026.11-r3`) from the official Tencent Cloud COS read-only catalog, or import offline ZIP packs locally.
  - Verifies byte size, SHA-256 digest, archive path safety, and member integrity on every download and import while keeping existing projects pinned to their original pack versions.

---

## Workflow & Architecture

### How a Candidate Document Comes Together

Create a project in the **Engineering Workbench (`工程资料工作台`)**, link your local project folder, review the assigned template and RAG packs under **Project Packs (`项目用包`)**, and confirm the scanned **Project Baseline (`工程基线`)**. Whenever source files are added or updated in the folder, trigger an incremental rescan from **Project Information (`项目信息`)**.

![Five-step document workflow: project materials to structured facts, standards matching, template selection, and initial draft](assets/readme/bs-02-document-workflow.gif)

### Two Generation Paths: Natural Description vs. Template Workbench

![Two generation workflows: describe field progress directly or pre-select a form in the Template Workbench before review and output](assets/readme/bs-04-generation-workflows.gif)

- **Describe progress directly**: State the date, location, trade/activity, and actual quantities in engineering chat (separate materials into distinct sentences with specifications, batch numbers, and units). Confirm the suggested forms on the native card to generate batch drafts.
- **Pre-select a form in the Template Workbench**: Browse by category or search by form code/title in the right sidebar **Template Workbench (`表式工作台`)**, preview the form, click **Apply Template (`应用模板`)**, and provide the field facts in chat. Click **Clear Selection (`取消选用`)** anytime to return to free form selection.
- **Close out gaps & promote to final outputs**: Fill genuine missing fields line by line in the **One-Page Closeout Sheet (`一页纸收口单`)** and click **Save Backfill (`保存补录`)** to write directly into the `.xlsx` workbook, or edit and accept changes in the **Document Desk**. Once verified, click **Confirm Closeout (`核对收口单并确认`)** to promote outputs to `成果文件·终稿`, or export a clean working draft.

### Five Modules, One Integrated Workflow

One single package bundles five cooperating modules—**Workbench** (project & file management), **RAG** (standards retrieval), **OAG** (engineering semantics & field validation), **EDP** (deterministic document generation), and **Office** (sidebar preview & editing)—operating natively inside DSH with humans always in the review loop.

![Five modules, one workflow: AI Agent working with RAG, OAG, EDP, Workbench, and Office preview](assets/readme/bs-03-plugin-collaboration.gif)

> The animations above are illustrative product and workflow concept diagrams (showing Chinese UI labels; not live screen recordings). Exact available forms, formats, and features depend on the installed BuildSeek release and active template/RAG packs.

---

## Supported Environments & Current Boundaries

| Item | Requirement / Verification Status |
| --- | --- |
| **Host (DSH)** | DeepSeek Harness `0.3.0-rc.4` (compatible range `>=0.3.0-rc.1 <0.4.0`), supporting DSH Web, CLI, and Desktop |
| **Node.js Runtime** | `^24.22.3 \|\| >=26.13.1` (reuses the host runtime with built-in SQLite and FTS5 support) |
| **macOS (Apple Silicon `arm64`)** | Local build, packaged native load & query smoke (`PASS_PACKAGED_NATIVE_LOAD_AND_QUERY`), and 57-check LibreOffice PDF print readback gate verified |
| **Windows (`x64`)** | Targets Windows 11 on local fixed NTFS drives; Windows Server 2022 x64 CI build, packaged native OAG/Koffi load & query smoke (`PASS_PACKAGED_NATIVE_LOAD_AND_QUERY`), and universal archive assembly verified; **full end-to-end human acceptance on a real Windows 11 Desktop machine remains pending** |

### Known Boundaries

- **No scanned image / PDF OCR**: Automatic reading supports `.xlsx`, `.docx`, and text-based `.pdf` files inside the linked project workspace. OCR for scanned images or image-only PDFs is not currently supported.
- **Candidate drafts do not replace professional review**: All AI outputs, drafts, and final exports are drafting aids. Qualified engineering documentation personnel must verify every fact, quantity, template, and current standard before construction, formal submission, acceptance, or archival.
- **Regional & discipline pack coverage**: Available templates and standards references depend on installed template and RAG packs. If your region or discipline is not yet covered, please open a [BOQ / Regional Template Request](https://github.com/jdbsh-AI/buildseek/issues/new?template=boq-template-request.yml).

---

## Installation & Quick Start

### Option 1: Install from npm (Recommended — Universal Package for macOS arm64 & Windows x64)

BuildSeek publishes only official external releases to npm (the `latest` dist-tag currently points to `buildseek@0.1.0-rc.1`):

1. Open **Plugins** in DSH → Add / Install Plugin;
2. Enter the package name `buildseek` and install;
3. Restart DSH when prompted.

Or install via the DSH CLI (replace `desktop` if you use another profile):

```bash
dsh plugin --profile desktop add buildseek@0.1.0-rc.1 --ignore-scripts
```

### Option 2: Download Offline Archives from GitHub Releases (with SHA-256 Verification)

Download the archive for your platform along with [`SHA256SUMS.txt`](https://github.com/jdbsh-AI/buildseek/releases/download/bs-0.1.0-rc.1/SHA256SUMS.txt) from [GitHub Releases (`bs-0.1.0-rc.1`)](https://github.com/jdbsh-AI/buildseek/releases/tag/bs-0.1.0-rc.1):

| Archive | Target Platform | Size | SHA-256 Checksum |
| --- | --- | --- | --- |
| `buildseek-0.1.0-rc.1.tgz` | Universal (macOS arm64 + Windows x64) | 13,526,059 B | `a9f8488b9a2449cc94fb71ef9196444bf7d2ec9ba3b0f35e7d789d0613a65244` |
| `buildseek-0.1.0-rc.1-darwin-arm64.tgz` | macOS Apple Silicon (arm64) | 10,435,396 B | `8adce68514e95e34f1c4337f1ada7c2ae10c8f3b4bc010c964e9b59e9e92d6c0` |
| `buildseek-0.1.0-rc.1-win32-x64.tgz` | Windows (x64) | 10,978,617 B | `333d24ed19484edf64355147a37c19d6f943c28c885d3b27eb754ad2c1d7f6af` |

Verify the SHA-256 checksum before installing:

```bash
# macOS / Linux
shasum -a 256 buildseek-0.1.0-rc.1-darwin-arm64.tgz
```

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 "buildseek-0.1.0-rc.1-win32-x64.tgz"
```

After verification, install the local `.tgz` path in the DSH **Plugins** page or via CLI:

```bash
dsh plugin --profile desktop add "./buildseek-0.1.0-rc.1.tgz" --ignore-scripts
```

> Installation reuses the existing DSH runtime, does not rely on `postinstall` scripts, and does not modify your system Node installation or host application directory.

### First-Time Setup

1. Restart DSH and open **Plugins → BS工程资料系统**;
2. Under **Template Pack Management → Online Template Catalog**, refresh and install the latest template pack (currently `gd-building-2024@0.3.8`, served anonymously read-only via Tencent Cloud COS with no account or token required; offline ZIP import is also supported). Confirm or update the latest standards RAG pack (currently `2026.11-r3`) under **RAG Pack Management** as needed;
3. Open **工程资料** in the left navigation bar, create a project, and link your local project folder;
4. Verify the template and RAG packs under **Project Packs (`项目用包`)**, run the initial scan, and confirm the project name, participating entities, and WBS tree under **Project Baseline (`工程基线`)**;
5. Describe field dates, locations, trades, and quantities directly in engineering chat (or pre-select a single form in the **Template Workbench**), complete verification and backfills via the native confirmation card and **One-Page Closeout Sheet**, and confirm final outputs.

---

## Feedback & Community Collaboration

Please submit bugs, BOQ/form mapping edge cases, or feature suggestions through [Issues](https://github.com/jdbsh-AI/buildseek/issues) using the appropriate template:

- [Bug Report](https://github.com/jdbsh-AI/buildseek/issues/new?template=bug-report.yml)
- [BOQ / Industry / Regional Standard Template Request](https://github.com/jdbsh-AI/buildseek/issues/new?template=boq-template-request.yml)
- [UX & Feature Feedback](https://github.com/jdbsh-AI/buildseek/issues/new?template=feature-feedback.yml)

> **Privacy & Sanitization Notice**: Before opening an issue, remove real project names, owner/contractor/supervisor organization names, personal contact information, full original BOQ files, and any keys or credentials. When troubleshooting runtime issues, export a local diagnostic ZIP from **Settings → BS工程资料系统 → 下载诊断包** (contains only sanitized error codes and runtime summaries from the last 72 hours). See [SECURITY.md](SECURITY.md) and [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## Disclaimer, Privacy & Intellectual Property Notice

### Disclaimer

1. **Ownership of Generated Documents**: As between BuildSeek and the user, engineering documents generated with this plugin belong to the user, and BuildSeek claims no rights in those outputs by virtue of providing the plugin. Where employment, commissioned work, or third-party rights are involved, ownership is governed by applicable law and relevant agreements. Third-party templates, standards text, and other materials included in generated documents remain subject to their respective rights and licenses.
2. **Mandatory Professional Review Before Project Use**: BuildSeek is a drafting assistance tool; all AI outputs, generated files, and revisions require human review. Before using any output on a real project, the user must have qualified engineering documentation personnel verify every project fact, quantity, form structure, standard currency and applicability, and cited reference, and complete all signatures, stamps, and approvals required by law, contract, and project procedures. Outputs must not be used for construction, formal submission, acceptance, archival, or any other official purpose until reviewed and duly authorized.
3. **No Professional Engineering, Supervision, or Legal Advice**: Nothing produced by BuildSeek or its content packs constitutes professional engineering design, technical advice, supervision evaluation, plan-review findings, compliance certification, or legal advice, nor does it substitute for the statutory quality and documentation responsibilities of any project party.
4. **Timeliness of Standards and Regional Templates**: National standards, industry codes, local documentation regulations, and authority-prescribed form layouts are revised, superseded, or repealed over time. Online and offline template packs and RAG packs reflect static release snapshots only and may lag behind newly enacted regional or project-specific requirements. Users must independently verify the latest effective versions enforced by the relevant jurisdiction and supervisory authority.
5. **Provided "As Is" and Limitation of Liability**: To the extent permitted by applicable law, the software, examples, content packs, and generated outputs are provided **"AS IS"** without express or implied warranty of accuracy, completeness, compliance, fitness for a particular purpose, or review/acceptance outcome. Users decide whether to adopt the plugin or its outputs and bear full responsibility for verification, editing, signing, submission, and actual use. To the extent permitted by applicable law, BuildSeek and its developers and maintainers are not liable for errors, rework, rejected submissions, failed acceptance, schedule delays, losses, or disputes arising from use of or reliance on generated outputs. Liability that applicable law prohibits excluding or limiting remains governed by that law.
6. **Local Data and Project Directory Backups**: BuildSeek reads source files and writes drafts, final outputs, and project state inside the local project directory you authorize. You are strongly advised to maintain independent backups of original project documents and directories before batch generation, overwriting, manual editing, or cleanup operations.

### Privacy

- **Local-First Storage**: Project directories, bindings, WBS fact stores, and generated outputs stay on the local device running DSH. BuildSeek does not automatically upload project files, project names, directory paths, or chat histories to BuildSeek services, and maintainers do not remotely access or collect your project data through the plugin.
- **Anonymous Read-Only Content Pack Downloads**: When you explicitly check for or install template or RAG packs, the client makes anonymous read-only HTTPS requests to the official public Tencent Cloud COS catalog and verifies file size and SHA-256 locally. No account, login token, project metadata, or usage telemetry is uploaded.
- **Sanitized Diagnostic Bundles**: You may export local diagnostics via **Settings → BS工程资料系统 → 下载诊断包**. The resulting local ZIP contains only version and runtime summaries, sanitized error codes, timings, coverage metrics, and fault summaries from the last 72 hours (project, folder, and session identifiers are pseudonymized). It excludes document contents, chat transcripts, prompts, and credentials, and is never uploaded automatically—maintainers receive it only if you choose to share it for troubleshooting.
- **AI Chats and External Model Services**: Information you enter in chat, attach, or authorize AI to read is transmitted to the external model or tool providers configured in DSH under their own privacy policies and terms. BuildSeek maintainers do not receive those conversation payloads. Before submitting data or granting access, confirm that you have proper confidentiality and personal-data authorization and assess the risks of external services. Obligations that applicable law assigns to BuildSeek remain governed by that law.

### Open-Source License, Third-Party Notices & Brand Rights

- Software packages and accompanying documentation distributed under the MIT License are governed by [LICENSE](LICENSE). Retain the applicable copyright and license notices when copying, distributing, or using them commercially. Third-party software and components remain subject to their respective licenses as listed in [NOTICE.md](NOTICE.md).
- Unless permitted by law, **BuildSeek / BS** names and marks, brand visuals, product illustrations, animations, videos, and official promotional copy owned by the project's rights holders and not separately licensed may not be republished, adapted and redistributed, bundled, sold, or used for advertising, paid training, or other commercial purposes without prior written permission. Attribution does not substitute for permission. Do not use the project's name or marks without permission in any manner that implies an official BuildSeek release, partnership, or endorsement.
- To request permission for brand or visual assets, contact the maintainers through this repository specifying the assets, intended use, distribution channels, and proposed duration.
