[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md)

# BS Engineering Documentation Suite

BS (BuildSeek) is an engineering documentation plugin for DeepSeek Harness (DSH). Document controllers and project teams use the workbench to manage files and the engineering chat to organize information, check supporting references, and prepare drafts using the project's selected templates.

**BuildSeek v0.1.0-rc.5** supports DeepSeek Harness (DSH) `>=0.4.0-rc.1 <0.5.0-0`. We verified compatibility and ran end-to-end tests on the main branch with DSH `0.4.0-rc.2` on physical Apple silicon Macs and Windows 11 x64 PCs. **If you use DSH 0.3.x, stay on BuildSeek `0.1.0-rc.3`.**

All three `v0.1.0-rc.5` offline packages passed automated regression tests, SHA-256 checks and offline native module checks. We have not repeated manual installation acceptance testing on a physical Windows 11 PC with these specific archives.

## Getting started

On your first visit, a seven-step tour uses straight arrows to point out the workbench controls. Open or create a project to continue the tour. Choose `重看新手引导` to replay it. Once you finish the tour, updates highlight only new features.

Open `插件 → BS工程资料系统 → 模板包管理` to refresh the online catalog or import an offline ZIP under `已安装`. The public Tencent Cloud COS catalog offers two official packs with **2,059 standard construction forms** in total.

- Guangdong building construction (`gd-building-2024@0.3.9`), 840 forms.
- Guangdong municipal infrastructure (`gd-municipal-2019@0.1.0`), 1,219 forms.

Select a pack under `项目用包`. To look up standards, download a RAG knowledge pack from the public catalog and enable it for your project. Check the source text and its applicability before relying on a result.

## Reviewing facts and form headers

- Native confirmation cards use a fact key for each sentence to avoid repeated prompts for the same facts. BuildSeek checks for missing required inputs before processing confirmations. For example, a daily log can retain both the count and length in “installed five 6-metre galvanized steel pipes.”
- If your wording identifies exactly one unit project, BuildSeek links it to the matching work breakdown structure (WBS) node. When only the unit project is known, BuildSeek prefills header fields only if the standard form has a single classification. The checklist marks the source as `表式标准归属预填（待复核）` so you can verify it against project records.

![BS Engineering Workbench showing requests, AI assistance, and human review](assets/readme/bs-01-ai-native-hero.gif)

## What you can do

- **Manage project documents.** Link a local project folder and categorize source documents. Open existing Word (.docx) or Excel (.xlsx) files from the source documents or final outputs group to preview and edit them in the Document Desk (`资料处理台`). Batch drafts appear in their own group.
- **Template Workbench and standards references.** Open the Template Workbench (`表式工作台`) in the right sidebar to filter the project's selected templates by form category or search by form number or name. Preview a form in the Document Desk or choose Apply Template (`应用模板`) to select the form for this conversation. Use the selected RAG content packs to find standards references and check their sources and applicability.
- **Prepare draft documents.** Once you select a project workspace, BS can read relevant supported files in that workspace for the conversation, including unregistered XLSX, DOCX, and PDF files. It organizes known facts and asks about missing or ambiguous details. After you review the details and explicitly ask BS to generate, it produces previewable drafts for supported templates.
- **Review generation history.** Open the Document Generation Calendar (`资料生成日历`) from the project menu to see which files BS generated on a given day and read their summaries.

## Workflow

1. **Set up the project.** Link a local folder, check the selected template and RAG content packs, and review the project header after the first scan. Rescan from Project Information (`项目信息`) when source documents change.
2. **Choose how to start.** Describe the date, location, activity, quantity and unit in engineering chat. Give each material its own statement and include the relevant lot numbers. Select forms on the review card. To start with a single form, choose Apply Template (`应用模板`) in the Template Workbench and enter the facts in chat. Choose `取消选用` to clear the selection.
3. **Review the draft.** Preview batch workbooks in `成果文件·初稿`. Use the checklist (`一页纸收口单`) to resolve missing or conflicting details. Enter one correction per line, then choose `保存补录`. You can also save and accept edits in the Document Desk. For a single form with only a heading, the review card lets you complete the body or intentionally leave it blank.
4. **Confirm the result.** Choose `核对收口单并确认` when the batch is ready, then check the candidates in `成果文件·终稿`. These files still require professional review. Asking for another set starts a new review.

![Workflow from project materials to a draft document](assets/readme/bs-02-document-workflow.gif)

The workbench manages projects and files. RAG retrieves references, template semantics validate form fields, the documentation module generates files, and the Document Desk lets you review and edit them. The animation shows how these components work together.

![How the engineering documentation components work with the AI agent](assets/readme/bs-03-plugin-collaboration.gif)

The animations illustrate the product and workflow. Available forms, formats, and features depend on the installed version and content packs.

## Downloads and project information

[GitHub Releases](https://github.com/jdbsh-AI/buildseek/releases) · [Changelog](CHANGELOG.md) · [Contributing](https://github.com/jdbsh-AI/buildseek/blob/main/CONTRIBUTING.md) · [Report a security issue](https://github.com/jdbsh-AI/buildseek/blob/main/SECURITY.md)

## Disclaimer

- **Ownership of generated documents.** As between BS and the user, the engineering documents generated using BS belong to the user. BS claims no rights in the documents by virtue of providing the plugin. Applicable law and relevant agreements determine ownership where employment, commissioned work, or third-party rights are involved. Third-party templates, standards text, and other materials included in the documents remain subject to their respective rights and licenses.
- **Professional review before project use.** BS assists with preparing engineering documents. AI output, generated files, and any revisions are subject to review. Before using BS output on a real project, the user must have qualified engineering documentation personnel verify the project facts, data, templates, the currency and applicability of standards, and cited sources, and obtain any signatures, stamps, or approvals required by law or by the project. The documents must pass review and complete all required procedures before use in construction, formal submission, acceptance, filing, or any other official purpose.
- **Provided as is, with no guarantees.** The plugin, examples, and generated documents are provided as is. To the extent permitted by applicable law, BS makes no express or implied warranty or promise about accuracy, completeness, compliance, fitness for any purpose, or the outcome of any review or acceptance process. Plugin output does not constitute professional engineering advice, a formal assessment, or approval. See the [LICENSE](LICENSE) for software licensing terms.
- **Responsibility for actual use.** The user decides whether to use the plugin or its output and is responsible for review, revision, signing, submission, and actual use. To the extent permitted by applicable law, the user bears the consequences of using or relying on the output, including errors, rework, rejected submissions, failed acceptance, delays, losses, and disputes. BS, its developers, and its maintainers are not liable for resulting damages. Liability that applicable law prohibits excluding or limiting remains governed by that law.

## Privacy

- **Project documents and outputs.** BS saves generated files in the project folder on the device running DSH. When you run DSH on your computer, those files stay on your computer. BS does not automatically upload outputs or project data to a BS service. BS maintainers do not use the plugin to access or collect your project files, project names, folder paths, conversations, or other private project information.
- **Diagnostic bundles.** Use **Settings → BS工程资料系统 → 下载诊断包** to export local diagnostics. The bundle contains version and runtime details, available sanitized events from the last 72 hours, error codes, timings, coverage information, and a fault summary. Project, folder, and session references use pseudonyms. The bundle excludes project document content, chat transcripts, prompts, and credentials. Downloading creates a local ZIP file. BS does not upload it automatically. We receive it only if you send it to BS maintainers, who use it to diagnose problems, check compatibility, and handle your support request.
- **Online content packs.** Refreshing or installing packs online connects the DSH host to Tencent Cloud COS or a configured fallback source. The server can receive standard request metadata such as your IP address, request time and resource path.
- **AI chats and external services.** Depending on your DSH, model, and tool configuration, what you enter, attach, or authorize AI to read for a conversation may be sent to the corresponding services. Those services handle and retain the information under their own privacy policies and terms. BS maintainers do not receive that conversation data. Check that you have permission to share the information and comply with confidentiality and personal data requirements before submitting it or granting access. You are responsible for assessing and accepting the risks of using external services. BS remains responsible for its obligations under applicable law.

## Copyright and reuse

Software and accompanying documentation already licensed under MIT are governed by the [LICENSE](LICENSE). Keep the applicable copyright and license notices when copying, distributing, or using those materials commercially, as required by the license. Third-party software and materials are governed by their own licenses. See [NOTICE.md](NOTICE.md).

Unless permitted by law, BS names and marks, brand assets, product illustrations, animations, videos, and promotional copy owned by the project's rights holders and not separately licensed require prior written permission for republication, adaptation and republication, bundled distribution, sale, advertising, paid training, or other commercial use. Credit and attribution do not replace permission. Do not use the project name or marks without permission in a way that implies an official BS release, partnership, or endorsement.

For permission, contact the maintainers through this repository and identify the materials, intended use, publication channels, and proposed duration.
