<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/brand-dark-320.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/brand-source-320.png" />
    <img src="assets/brand/brand-source-320.png" alt="BuildSeek (BS) Logo" width="144" />
  </picture>
</p>

<h1 align="center">BuildSeek 工程资料系统</h1>

<p align="center">
  <strong>运行在 DeepSeek Harness（DSH）中的 AI 工程资料与工程量清单 / WBS / 检验批工作台插件</strong>
</p>

<p align="center">
  简体中文 · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/jdbsh-AI/buildseek/releases/tag/bs-0.1.0-rc.1"><img src="https://img.shields.io/badge/Release-bs--0.1.0--rc.1-1f6feb?style=flat-square" alt="Release bs-0.1.0-rc.1" /></a>
  <a href="https://www.npmjs.com/package/buildseek"><img src="https://img.shields.io/badge/npm-buildseek%400.1.0--rc.1-cb3837?style=flat-square" alt="npm buildseek@0.1.0-rc.1" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2da44e?style=flat-square" alt="License MIT" /></a>
  <img src="https://img.shields.io/badge/DSH-0.3.0--rc.4%20(%3E%3D0.3.0--rc.1%20%3C0.4.0)-6e7781?style=flat-square" alt="DSH Compatibility" />
</p>

---

**BuildSeek**（简称 **BS**）面向工程资料员与项目团队，将本地工程目录管理、工程量清单结构化、规范依据检索、候选资料确定性生成与文档侧栏预览整合到同一工作流中：**AI 负责理解需求、归纳事实与交互引导，确定性规则与状态机负责清单归属、抬头写盘、缺口收口与文件校验，最终的专业核对、签认与归档责任始终归人。**

> **当前公开发布版本**：**`bs-0.1.0-rc.1`**（包版本 `0.1.0-rc.1`，发布日期 `2026-12-25`）  
> **官方发布渠道**：[npm (`buildseek`)](https://www.npmjs.com/package/buildseek) · [GitHub Releases (`bs-0.1.0-rc.1`)](https://github.com/jdbsh-AI/buildseek/releases/tag/bs-0.1.0-rc.1) · 腾讯云 COS 官方只读在线资料库（模板包 `gd-building-2024@0.3.8` / 规范 RAG 包 `2026.11-r3`）  
> **仓库定位**：本仓库（`jdbsh-AI/buildseek`）为 BuildSeek 的公开说明、正式版本发布（Releases）与社区问题反馈（Issues）仓库；核心插件源码暂不在此公开。欢迎通过 [Issues](https://github.com/jdbsh-AI/buildseek/issues) 提交缺陷反馈、清单/表式适配需求与体验建议。

![BS 工程资料工作台：提出任务，Agent 整理与处理，人来核对确认和验收成果](assets/readme/bs-01-ai-native-hero.gif)

---

## 核心能力

- **全类型工程量清单确定性 WBS 归属与批量归并**
  - 支持多工作簿、多工作表、双编码与无编码工程量清单的结构化解析；按表头与编码层级确定单位工程、分部工程与分项工程归属，保留跨段表头与项目特征信息，隔离汇总行与非明细条目。
  - 支持千级 WBS 节点虚拟树浏览、未归属工作表隔离、工作表级证据留存、WBS 节点批量归并与撤销操作，避免工程量明细丢失或误挂。
- **所见即所得工程基线确认（WYCIWYS）**
  - 绑定本机工程目录后自动扫描工程名称、参建单位、工程量清单与 WBS 结构，支持确认前直观核对与微调工程基线，并在目录增改原件后复用已核定结构进行增量补扫。
  - 核定后的单位、分部、分项、部位等抬头信息可确定性写入候选表式，减少人工重复录入。
- **Confirm-on-Doubt 原生确认卡与防误删保护**
  - 面对口述中包含未施工、待核实、否定陈述或同一句混合多工序 / 多工点的场景，系统在存在不确定性时通过 DSH 原生确认卡交由人工核准，阻止未确认内容误写入正式施工记录或污染施工日志原话。
  - 针对室内外空间隔离、给排水子系统选表、口语面积计量单位与跨轮原文引用提供确定性校验，并对初稿/成果文件的删除清理执行严格人工确认保护。
- **一页纸收口单、净表导出与文档侧栏预览**
  - 在 DSH 侧栏「资料处理台」直接预览和编辑本机工程目录内的 `.xlsx`、`.docx` 文件（支持多工作表切换与外部保存联动刷新）。
  - 生成初稿后自动汇总「一页纸收口单」，只报告真实必填缺口（过滤序号列、装饰格等非必填项）并给出表、行、栏定位；支持逐行补录并真实回写至 `.xlsx` 单元格，支持导出剥离占位提示的「净表工作稿」、「核对收口单并确认」进入终稿，以及通过「资料生成日历」回溯历史生成记录。
- **模板包与规范 RAG 资料包管理（在线与离线）**
  - 插件内置全国房屋建筑规范摘录基础包，并支持在插件管理页从腾讯云 COS 官方只读目录匿名安装或通过本地 ZIP 离线导入最新地区/专业模板包（当前在线最新版：`gd-building-2024@0.3.8`，覆盖广东省房屋建筑项目施工管理与检验批质量验收表式及配套字段语义与选表目录）及规范 RAG 资料包（当前在线最新版：`2026.11-r3`）。
  - 所有资料包在下载与导入阶段均校验字节大小、SHA-256 摘要、压缩包安全边界与成员完整性，历史工程继续保留原版本引用。

---

## 工作流程与模块协作

### 一份候选工程资料是如何形成的

在「工程资料工作台」新建工程并绑定本机工程文件夹，核对「项目用包」中的模板包与 RAG 资料包，完成首次扫描并确认「工程基线」（工程名称、参建单位、清单与 WBS 结构）。目录新增或修改原件时，可在「项目信息」点击「刷新扫描」执行增量补扫。

![一份工程资料如何形成：工程材料 → 整理事实 → 匹配依据 → 选择模板 → 形成初稿](assets/readme/bs-02-document-workflow.gif)

### 两条出表流程：直接口述 vs 表式工作台

![工程资料的两条出表流程：直接口述或先在表式工作台选表，经核对补录生成候选文件](assets/readme/bs-04-generation-workflows.gif)

- **直接口述**：在工程对话中说明日期、施工部位、工序与实际数量（不同材料建议分句并写明规格、批号及单位），在原生选表/确认卡上核准后即可生成批次初稿。
- **表式工作台先选单表**：在右侧「表式工作台」按类别筛选或按表号/表名搜索，预览表式后点击「应用模板」锁定目标单表，再在对话中补充现场事实与填写要求；需要恢复自由选表时点击「取消选用」。
- **核对收口与确认终稿**：在「一页纸收口单」逐行补录真实缺项并点击「保存补录」真回写工作簿，也可在「资料处理台」直接编辑并接纳修改；核对无误后点击「核对收口单并确认」归入「成果文件·终稿」，或按需导出「净表工作稿」。

### 五个模块，一套工作流

一个安装包内置工程工作台（Workbench）、规范检索（RAG）、工程语义与本体校验（OAG）、工程资料确定性生成（EDP）以及侧栏文档预览（Office）五个协作模块，围绕 DSH 原生能力按需启停、统一受人核对。

![五个模块，一套工作流：AI Agent 与 RAG、OAG、EDP、Workbench 及 Office 文档预览协作](assets/readme/bs-03-plugin-collaboration.gif)

> 以上四组动图均为产品概念与工作流示意（非实机录屏），具体可用表式、格式与功能范围以所安装的 BuildSeek 版本及模板包 / RAG 资料包为准。

---

## 适配环境与当前边界

| 项目 | 要求 / 验证状态 |
| --- | --- |
| **宿主环境（DSH）** | DeepSeek Harness `0.3.0-rc.4`（兼容范围 `>=0.3.0-rc.1 <0.4.0`），支持 DSH Web、CLI 与 Desktop |
| **Node.js 运行时** | `^24.22.3 \|\| >=26.13.1`（复用宿主运行环境，需具备内置 SQLite 与 FTS5 支持） |
| **macOS（Apple 芯片 `arm64`）** | 已完成本地构建、原生加载与查询冒烟（`PASS_PACKAGED_NATIVE_LOAD_AND_QUERY`）及 57 项 LibreOffice PDF 打印回读门禁核验 |
| **Windows（`x64`）** | 目标环境为 Windows 11 固定 NTFS 磁盘；已完成 Windows Server 2022 x64 CI 构建、原生 OAG/Koffi 加载与查询冒烟（`PASS_PACKAGED_NATIVE_LOAD_AND_QUERY`）及双端通用包组装校验；**Windows 11 Desktop 真人实机全流程验收仍单列待完成** |

### 当前已知边界

- **不支持图片 / 扫描件 OCR**：工程基础资料自动读取支持工作区内的 `.xlsx`、`.docx`、文本型 `.pdf` 文档，暂不支持扫描件或图片 OCR 识别。
- **候选资料不替代专业审核**：AI 输出与生成的初稿 / 终稿均属于编制辅助成果，用于施工、报审、验收或归档前，必须由具备相应专业能力的工程资料人员逐项核对事实、数据、模板及现行规范有效性，并完成规定签认手续。
- **地区与专业资料包覆盖范围**：可用表式与规范检索范围取决于已安装并启用的模板包与 RAG 资料包版本；如你所在地区或专业尚未覆盖，欢迎提交 [清单与表式适配需求](https://github.com/jdbsh-AI/buildseek/issues/new?template=boq-template-request.yml)。

---

## 安装与上手指南

### 方式一：通过 npm 安装（推荐，通用包支持 macOS arm64 与 Windows x64）

BuildSeek 仅通过 npm 发布正式对外版本（当前 `latest` 标签已指向 `buildseek@0.1.0-rc.1`）：

1. 打开 DSH「插件」管理页 → 添加/安装插件；
2. 输入包名 `buildseek` 并安装；
3. 安装完成后按宿主提示重启 DSH。

或使用 DSH CLI 安装（以下示例使用默认 Profile `desktop`，如使用其他 Profile 请替换该名称）：

```bash
dsh plugin --profile desktop add buildseek@0.1.0-rc.1 --ignore-scripts
```

### 方式二：从 GitHub Releases 下载离线安装包（含 SHA-256 校验）

前往 [GitHub Releases（`bs-0.1.0-rc.1`）](https://github.com/jdbsh-AI/buildseek/releases/tag/bs-0.1.0-rc.1) 下载对应安装包与 [`SHA256SUMS.txt`](https://github.com/jdbsh-AI/buildseek/releases/download/bs-0.1.0-rc.1/SHA256SUMS.txt)：

| 安装包 | 适用平台 | 大小 | SHA-256 校验摘要 |
| --- | --- | --- | --- |
| `buildseek-0.1.0-rc.1.tgz` | 通用包（macOS arm64 + Windows x64） | 13,526,059 B | `a9f8488b9a2449cc94fb71ef9196444bf7d2ec9ba3b0f35e7d789d0613a65244` |
| `buildseek-0.1.0-rc.1-darwin-arm64.tgz` | macOS Apple 芯片（arm64） | 10,435,396 B | `8adce68514e95e34f1c4337f1ada7c2ae10c8f3b4bc010c964e9b59e9e92d6c0` |
| `buildseek-0.1.0-rc.1-win32-x64.tgz` | Windows（x64） | 10,978,617 B | `333d24ed19484edf64355147a37c19d6f943c28c885d3b27eb754ad2c1d7f6af` |

安装前请核对本地文件的 SHA-256 摘要：

```bash
# macOS / Linux
shasum -a 256 buildseek-0.1.0-rc.1-darwin-arm64.tgz
```

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 "buildseek-0.1.0-rc.1-win32-x64.tgz"
```

校验一致后，在 DSH「插件」页填入本地 `.tgz` 路径安装，或在安装包所在目录执行 CLI 安装：

```bash
dsh plugin --profile desktop add "./buildseek-0.1.0-rc.1.tgz" --ignore-scripts
```

> 安装过程复用现有 DSH 运行时，不依赖 `postinstall` 脚本，不会修改系统全局 Node 或宿主安装目录。

### 首次使用步骤

1. 重启 DSH 后，打开「插件 → BS工程资料系统」；
2. 在「模板包管理 → 在线模板库」点击刷新并安装最新模板包（当前为 `gd-building-2024@0.3.8`，由腾讯云 COS 官方只读目录匿名提供，无需账号或 Token；也可展开「导入本地模板包（ZIP）」导入离线包）；按需在「RAG 资料包管理」中确认或更新最新规范资料包（当前为 `2026.11-r3`）；
3. 点击左侧导航「工程资料」，新建工程并绑定本机工程文件夹；
4. 核对「项目用包」中的模板包与 RAG 资料包，完成首次扫描并在「工程基线」确认工程名称、参建单位与 WBS 结构；
5. 在当前工程对话中直接口述施工日期、部位、工序与实际工程量（或在「表式工作台」先选定目标单表），按原生确认卡与「一页纸收口单」完成核对补录，确认生成终稿。

---

## 问题反馈与协作

如遇到缺陷、表式映射差异、清单解析边界或功能建议，欢迎在本仓库 [Issues](https://github.com/jdbsh-AI/buildseek/issues) 按模板提交：

- [缺陷反馈（Bug Report）](https://github.com/jdbsh-AI/buildseek/issues/new?template=bug-report.yml)
- [清单样式 / 行业专业 / 地方标准表式适配需求](https://github.com/jdbsh-AI/buildseek/issues/new?template=boq-template-request.yml)
- [体验优化与功能建议](https://github.com/jdbsh-AI/buildseek/issues/new?template=feature-feedback.yml)

> **隐私与脱敏提醒**：提交 Issue 前请务必去除真实项目名称、建设/施工/监理单位名称、个人联系方式、完整原始清单文件及任何密钥/凭据。如需排查运行异常，可在「设置 → BS工程资料系统 → 下载诊断包」导出仅含近 72 小时脱敏错误码与环境摘要的本地 ZIP。详见 [安全与隐私反馈指引](SECURITY.md) 与 [社区协作指南](CONTRIBUTING.md)。

---

## 免责声明、隐私与权利说明

### 免责声明

1. **成果归属**：就 BuildSeek 与使用方之间而言，使用本插件生成的工程资料成果归使用方所有，BuildSeek 不因提供插件而主张成果权利。涉及职务成果、委托成果或第三方权利的，按适用法律和相关约定确定归属。成果中使用的第三方模板、标准文本及其他素材，仍受各自权利和许可约束。
2. **工程使用前须经专业审核**：BuildSeek 为工程资料编制辅助工具，AI 输出、生成文件及其修改版本均须人工核验。在实际工程中采用任何输出前，使用方须安排具备相应专业能力的工程资料人员逐项核对项目事实、工程量数据、表式结构、规范现行有效性、适用范围及引用依据，并完成法律、合同与项目要求的签署、盖章或审批。未通过审核并履行规定手续前，不得将成果用于施工、报审、验收、归档或其他正式用途。
3. **不构成专业意见或审批结论**：本插件及其配套资料包输出的任何内容均不构成工程设计、施工技术、监理评估、审图意见、合规鉴定或法律意见，亦不替代项目参建各方的法定质量与资料管理责任。
4. **规范与地方表式时效风险**：国家标准、行业规范、地方工程资料规程及主管部门表格样式可能随时修订、替代或废止。在线及离线模板包、RAG 资料包仅反映其对应发布版本的静态快照，可能滞后于最新生效的地区或项目专项要求；使用方须自行核实项目所在地及主管机构当前执行的最新有效版本。
5. **按现状提供与责任边界**：在适用法律允许的范围内，软件、示例、资料包及生成成果均按现状（"AS IS"）提供，BuildSeek 不对准确性、完整性、合规性、特定用途适用性或能否通过审查验收作出任何明示或默示保证。使用方自行决定是否采用本插件及其成果，并对审核、修改、签署、提交与实际使用承担责任；因使用或依赖生成成果导致的错误、返工、报审退回、验收未通过、工期延误、损失或争议，由使用方依法承担相应后果，BuildSeek 及其开发与维护方不承担由此产生的赔偿责任。法律规定不得免除或限制的责任，依照法律规定处理。
6. **本地数据与项目目录备份建议**：本插件会在你授权绑定的本机工程目录内读取原件并写入初稿、终稿及项目状态文件。建议在执行批量生成、覆盖写入、人工编辑或清理操作前，独立备份原始工程资料与项目目录，避免因误操作、磁盘异常或第三方软件锁定导致数据损失。

### 隐私说明

- **本地优先存储**：工程目录、绑定关系、WBS 事实库与生成成果均保存在运行 DSH 的本机设备上；BuildSeek 不会自动将工程文件、项目名称、目录路径或对话内容上传至 BuildSeek 服务，维护方亦不通过插件远程访问或主动收集你的工程与项目隐私信息。
- **在线资料包匿名只读拉取**：当你主动检查或安装模板包、RAG 资料包时，客户端仅向腾讯云 COS 官方公开只读目录发起匿名 HTTPS 下载请求，并在本地执行字节大小与 SHA-256 校验；该过程不要求账号或 Token，不会上传你的工程目录、项目名称或使用遥测。
- **脱敏诊断包**：你可在「设置 → BS工程资料系统 → 下载诊断包」导出本机诊断 ZIP。包内仅包含版本与运行环境、近 72 小时脱敏错误码、耗时、覆盖范围及故障摘要（工程、目录与会话均使用脱敏代号），不包含工程资料正文、聊天记录、提示词或凭据。导出只生成本地文件，BuildSeek 不会自动上传；仅当你主动提交给维护方时，才用于定位故障与排查兼容性。
- **AI 对话与外部模型服务**：你在对话中主动输入的内容、上传附件或授权 AI 读取的信息，将按 DSH 及你所选模型/工具服务的配置发送至对应服务提供方，其处理与留存规则以相应服务的隐私政策和条款为准；BuildSeek 维护方不接收这些对话数据。请在提交或授权读取前确认已获相应保密与个人信息授权，并自行评估外部服务风险。依法应由 BuildSeek 承担的责任，仍依适用法律处理。

### 开源许可与品牌视觉权利保留声明

- 本仓库按 MIT 许可发布的软件安装包及已随软件授权的文档，依照 [LICENSE](LICENSE) 使用；复制、分发或商用时须按该许可保留适用的版权和许可声明。第三方软件与组件适用各自的许可，相关声明见 [NOTICE.md](NOTICE.md)。
- 对项目权利人享有且未另行许可的 **BuildSeek / BS** 名称与标识、品牌视觉、产品演示图、动图、视频及官方宣传文案，除法律允许的情形外，未经权利人事先书面授权，不得自行转载、改编发布、打包分发、出售，或用于广告、收费培训等商业用途；署名和注明来源不能替代授权。未经许可，不得使用项目名称或标识使他人误认为相关产品或服务由 BuildSeek 官方发布、合作或背书。
- 如需申请品牌或视觉素材授权，可通过本仓库联系维护者，说明拟使用的素材、用途、发布渠道及使用期限。
