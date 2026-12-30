# AI Slop UI Linter & WCAG Contrast · DomCraft

[![gifts1912/DomCraft MCP server](https://glama.ai/mcp/servers/gifts1912/DomCraft/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/DomCraft) [![DSH Market](https://raw.githubusercontent.com/2BingLing/dsh-market/master/assets/readme/badge-listed-en.svg)](https://dsh.market/) [![GitHub stars](https://img.shields.io/github/stars/gifts1912/frontend-ui-design-linter-domcraft?style=social)](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)

⭐ If DomCraft caught AI slop in your UI, please [star the repo](https://github.com/gifts1912/frontend-ui-design-linter-domcraft) so other frontend developers can find it. / 如果 DomCraft 帮你查出了 UI 里的 AI 味，欢迎[点个 Star](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)，让更多前端同学搜到它。

![DomCraft Demo](assets/demo-domcraft-en.gif)

> **Eliminate AI-slop UIs locally with zero LLM cost: 72 deterministic anti-slop & WCAG contrast rules, exact HTML/JSX/Vue/CSS source coordinates (`file:line:col`), 10 commercial design systems, and `<domcraft_patch>` diffs for Cursor, Claude Code, Codex, DeepSeek Harness, VS Code, and Antigravity.**

## Why DomCraft?

AI-generated UIs frequently ship with recognizable clichés: generic purple/indigo gradients, multi-layer neon box-shadows, failing text contrast, arbitrary `13px`/`19px` off-grid spacing, inconsistent border radii, missing `:focus-visible` states, and missing accessibility labels.

DomCraft runs deterministically on Node.js (`>= 24`) with **zero cloud API or LLM cost**, keeping your HTML, JSX/TSX, Vue SFC, and CSS files strictly local.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-domcraft
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y domcraft-mcp@latest install --hosts claude-code
npx -y domcraft-mcp@latest install --hosts codex
npx -y domcraft-mcp@latest install --hosts cursor
npx -y domcraft-mcp@latest install --hosts antigravity
```

### VS Code / Cursor / Windsurf / TRAE

Install **AI Slop UI Linter & WCAG Contrast · DomCraft** (`inkmap.domcraft-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.domcraft-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/domcraft-vscode).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download `domcraft-chatgpt-plugin.zip` from [GitHub Releases](https://github.com/gifts1912/frontend-ui-design-linter-domcraft/releases/latest) and click **Add → Upload plugin archive**.
- **Codex CLI & Enterprise GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/frontend-ui-design-linter-domcraft
```

## Features

- **72 rules & `0–100` UI Craft Score**, no LLM calls:
  - **57 read the source**: stock AI looks (purple gradients, neon glow, gradient text, side-stripe cards, nested cards, icon tiles), stock copy in English and Chinese, exact sRGB `WCAG_CONTRAST_LOW` (`>= 4.5:1` normal / `>= 3.0:1` large) including Tailwind classes and inherited colors, 4px grid spacing, line height, letter spacing, text size, heading order, accessibility labels, broken images and hover jumps.
  - **4 compare the code with `DESIGN.md`** when the project has one: fonts, colors, radii and font sizes.
  - **11 check the rendered page** when you give a URL: script errors, content that never appears, covered or overflowing text, text against the screen edge, long lines and lone last words. They use the Chrome or Edge already on your machine, headless, with a temporary profile. Findings point back to the source line when it can be identified.
  - 63 of them are decided by the open source [Impeccable](https://github.com/pbakaus/impeccable) detection engine (Apache-2.0), bundled as WebAssembly. Tailwind classes are resolved with the official [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss) compiler (MIT). License texts are in `THIRD_PARTY_NOTICES.txt`.
  - Rules that did not run are listed as not checked, never as passed. Keep something on purpose with a `domcraft-ignore RULE_ID` comment.
- **DOM-to-Source Locator**: Maps CSS selectors (`.hero-cta`, `#submit`, `[role=button]`) or visible text queries across HTML, JSX/TSX, Vue SFCs, and CSS directly to `file:line:col` and matching stylesheet declarations.
- **10 Commercial Design Systems & `DESIGN.md`**: Extract existing repository tokens or apply `linear-dark`, `stripe-clean`, `vercel-geist`, `apple-hig`, `notion-warm`, `github-primer`, `supabase-emerald`, `raycast-obsidian`, `figma-canvas`, or `editorial-serif`.
- **`<domcraft_patch>` Diff Compiler**: Compiles visual style, contrast, and spacing adjustments into exact `file:line` unified diffs ready for your coding agent.
- **Dual-Surface DeepSeek Harness Integration (`dsh-domcraft`)**: Provides both the right-sidebar Visual UI Studio (`Try Demo` / workspace audit) and a bundled `domcraft` agent skill that invokes the local CLI deterministically.

## Example

Run a local audit, locate a CTA button, and generate a commercial `DESIGN.md`:

```bash
npx -y domcraft-mcp@latest audit ./my-app --json
npx -y domcraft-mcp@latest locate ".hero-cta" --repo ./my-app
npx -y domcraft-mcp@latest design-md --preset supabase-emerald --repo ./my-app
```

Sample `<domcraft_patch>` output compiled for your coding agent:

```xml
<domcraft_patch preset="supabase-emerald">
--- a/src/styles/hero.css:28
+++ b/src/styles/hero.css:28
-  background: linear-gradient(135deg, #6366f1 0%, #a855f7 100%);
+  background: var(--dc-accent, #10b981);
-  padding: 13px 19px;
+  padding: 12px 20px;
</domcraft_patch>
```

## Configuration

Add the DomCraft stdio MCP server directly to `mcp.json`:

```json
{
  "mcpServers": {
    "domcraft": {
      "command": "npx",
      "args": ["-y", "domcraft-mcp@latest", "mcp"]
    }
  }
}
```

Or launch the standalone Visual UI Studio directly in your browser:

```bash
npx -y domcraft-mcp@latest serve --open
```

## Pricing

DomCraft Pro is a one-time purchase with lifetime access: **¥19.9** in mainland China (WeChat Pay) or **$5** elsewhere (card), with no recurring subscription.

- **Which price you see**: the edition follows your computer's language and time zone. A Chinese system shows the Chinese Studio, ¥19.9 one-time lifetime and WeChat Pay; any other system shows the English Studio, $5 one-time lifetime and card payment. Set `DOMCRAFT_LOCALE=zh` or `DOMCRAFT_LOCALE=en` to choose.
- **Free, with no sign-in**: auditing your own code (Studio, `audit` command, `domcraft_audit` tool, VS Code command) with all 72 rules, the 0–100 score, contrast results and suggested fixes. The built-in example ("Try example") also shows the source locator and a generated DESIGN.md.
- **Needs Pro**: the source locator, DESIGN.md with the 10 design systems, reskin preview and the patch compiler, on your own code. Without Pro, `locate` and `design-md` (CLI: exit code 2 and a line on stderr) and the three matching MCP tools say so; the Studio opens so you can sign in or buy, and `version`, `--help`, `install` and `uninstall` always work. Your sign-in is kept in `~/.domcraft` (set `DOMCRAFT_HOME` to use another folder).
- **File size**: each source file is audited up to 512 KB. Larger files are skipped and named in the result ("Not audited: …"), never treated as clean.

## Links

- Homepage: https://zhiyuanv.com/domcraft.html
- Issues & Support: https://github.com/gifts1912/frontend-ui-design-linter-domcraft/issues
- Privacy Policy: https://zhiyuanv.com/software.html#domcraft-privacy

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass
- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
