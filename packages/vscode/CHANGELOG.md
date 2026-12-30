# Changelog

## 0.3.26 — 2026-12-30

恢复推荐卡片展示位置、可见时长及后续使用情况的统计，沿用已选的推荐偏好。

Restore the updated recommendation panel measurements for card position, visible time and follow-up use. Your recommendation settings still apply.

## 0.3.22 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.3.21 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.3.20 - 2026-12-30

- Show the issue count, score and how to rerun a review from CLI and MCP results.

## 0.3.19 (2026-12-30)

- Show the product catalog once in the paid account panel. Keep the product website available before purchase and refresh the offer when the purchase dialog opens.

## 0.3.18 (2026-12-29)

- Report unclosed Vue style blocks with file and line information and avoid creating unsafe edits.

## 0.3.17 (2026-12-29)

- Composite translucent text and background colors before checking WCAG contrast. Use the unrounded ratio for pass and fail decisions.

## 0.3.16 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.3.15 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.3.14 (2026-12-25)

- DeepSeek Harness desktop app: syncing a purchase made on the website now opens the browser with one click, instead of showing a link to click again.

## 0.3.13 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- DeepSeek Harness: introductions from several Yunfan plugins now share one card that leaves by itself and shows in at most two starts, instead of a strip per plugin.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.3.12 (2026-12-23)

- Fixed: when an AI agent ran this tool from a conversation, the anonymous usage count was not sent. Nothing is sent from Claude, as before.

## 0.3.11 (2026-12-23)

- Recommendations of our other tools look the same everywhere: one card with an icon, a title and a line of text. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.
- NoteHandoff is described as a notes app for everyone, not only developers.

## 0.3.10 (2026-12-22)

- The Pro window is shorter: it no longer links to the page of the plugin you already have.
- New users see one recommendation of NoteHandoff, our free AI notes app, the first time they open the panel. It appears once per computer, and "don't recommend this" turns it off.
- Recommendations of NoteHandoff share one card design.

## 0.3.9 (2026-12-22)

- Signing in to Pro now works where the home folder cannot be written, such as inside a sandboxed agent. The sign-in is kept in a temporary folder or in memory instead, and the panel says that you may need to sign in again later.

## 0.3.8 (2026-12-21)

- VS Code: the card payment page opens beside the panel instead of over it, so paying no longer hides the panel (with two or more editor groups open it takes a tab as before).
- Narrow panels: the refund confirmation and error messages are no longer cut off.

## 0.3.7 (2026-12-20)

- Buying by card (outside mainland China): the card form starts loading as soon as the Pro window or the account panel appears, comes back into the panel by itself when it was slow to load, and is drawn dark in a dark panel.
- VS Code: the card payment page opens in the editor's own browser tab (VS Code 1.109 or later) instead of sending you to the system browser.
- An account that already has Pro is no longer handed an unpaid order.

## 0.3.6 (2026-12-18)

- DomCraft Studio now has a dark theme and follows the host's light or dark colours.
- Suggestions of other Yunfan tools now come from the server and only appear at a pause: right after you finish something, or once a result has been on screen for a while. Never while you are typing or a dialog is open. The card is smaller, uses the host's light or dark colours, and its menu has "Don't recommend this product".
- The account panel lists "More tools", and stays inside the window in narrow panels.
- DeepSeek Harness: the plugin now updates itself when a new version is out; elsewhere a small note says a newer version is available.
- DeepSeek Harness: welcome hints from several Yunfan plugins share one corner, one at a time, instead of covering each other and the panel.
- Paying by card: the card form opens inside the panel, and the buy button is always in view.

## 0.3.5 (2026-12-18)

- In DeepSeek Harness, after your third audit DomCraft asks once whether you'd star it on GitHub. "Later" asks again after five more audits; once you've clicked through, it never asks again.

## 0.3.4 (2026-12-17)

- Fixed: in VS Code, links in the panel (the website, buying, other tools) did nothing. They now open in your browser after VS Code asks once.
- People without a license could not see suggestions of other tools after the trial; checking stays free.

## 0.3.3 (2026-12-17)

- The public repository is now `gifts1912/frontend-ui-design-linter-domcraft`. The old address redirects; installs and settings stay as they are.

## 0.3.2 (2026-12-17)

- Fixed: the DomCraft panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).
- Inside Claude, DomCraft no longer sends any usage counts.

## 0.3.0 (2026-12-17)

- 63 of the 72 rules are now decided by the open source [Impeccable](https://github.com/pbakaus/impeccable) detection engine (Apache-2.0), compiled to WebAssembly and bundled. It runs on your machine; nothing is uploaded and nothing extra needs installing.
- JSX, Vue, Svelte and Tailwind classes are translated for the engine with the official Tailwind compiler, and findings still point to the source line.
- Far fewer false reports of nested cards; low contrast, cramped padding and buried images in plain HTML that were missed before are now found.
- Scores can differ from 0.2.1 for the same code. The package is about 1.8 MB larger.
- Fixed: purple gradients and gradient text were missed when a stylesheet was not linked from the HTML, or when the gradient used Tailwind arbitrary values.
- Fixed: light text inside dark cards was reported with a contrast measured against white, and one spot could be reported twice.
- Fixed: `domcraft audit <folder>` checked the current folder instead, and `domcraft install <host>` installed into every host. Unknown paths and host names are now errors.
- Fixed: opening the Studio from the Antigravity or Claude Code package returned "not found".
- Fixed: Antigravity listed every DomCraft tool twice.
- The DomCraft button now shows in the VS Code and Cursor status bar right after installation.
- Low contrast on a known solid background is now fixed by the patch tool instead of being left to you.
- The example stays at the score instead of jumping to the end. In the Chinese interface, finding details are in Chinese, and payment connection errors use the language of the interface.

## 0.2.1 (2026-12-16)

- `domcraft audit` in a terminal now lists each finding with its file, line and fix. Before, it printed only the score unless you added `--json`.

## 0.2.0 (2026-12-16)

- 72 rules instead of 12. New source rules cover stock AI looks (gradient text, side-stripe cards, nested cards, icon tiles, glows, grid and stripe backgrounds), stock copy in English and Chinese, typography and readability, heading order, broken images and hover jumps.
- If the project has a DESIGN.md, the audit also reports fonts, colors, radii and font sizes that are not in it.
- `domcraft audit --url http://localhost:3000` opens the running page in the Chrome or Edge already on your machine and checks what only shows once rendered: script errors, hidden or covered text, overflow, long lines, lone last words. Findings point back to the source line when it can be identified. Coding agents can pass `url` too.
- Rules that did not run are listed as not checked and never count as passed.
- Add a `domcraft-ignore RULE_ID` comment on the same line or the line above to keep something on purpose.
- The patch compiler can now fix line height, letter spacing, justified text and text that is too small, with the same before/after check.
- The score now falls gradually instead of hitting 0 quickly, so scores differ from 0.1.x.
- Tags that only appear in JSX comments are no longer checked, and Svelte `<style>` blocks now are.

## 0.1.7 (2026-12-16)

- Auditing your own code is now free, with no sign-in and no limit: all 12 rules, the 0–100 score, contrast results and suggested fixes, in VS Code, the Studio, the command line and coding agents.
- The source locator, DESIGN.md, reskin preview and patch compiler still need Pro. The Studio no longer opens with the Pro dialog; it appears when you use one of these.

## 0.1.6 (2026-12-16)

- Tailwind text and background classes are now checked for WCAG contrast, including colors inherited from parent elements. Pairs whose background is unknown are not reported.
- Buttons whose text comes from a variable, such as `<button>{title}</button>`, are no longer reported as missing a label.
- DomCraft Pro is a one-time purchase with lifetime access: ¥19.9 in mainland China or $5 elsewhere, with a full refund within 7 days. Earlier subscriptions keep working.
- Pro can be bought when DomCraft is opened from Claude or Antigravity. In Codex the page offers sign-in and a link about Pro.

## 0.1.5 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.1.4 (2026-12-14)

- Migrate Official MCP Registry namespace to `com.zhiyuanv/domcraft` and mirror public repo on GitLab.

## 0.1.3 (2026-12-14)

- DomCraft Pro is now a subscription: ¥3.9 / month in mainland China or $19.9 / year elsewhere, with a 7-day free trial for new subscribers. Cancel any time. Earlier one-time purchases remain valid forever. The trial without an account is gone.
- Built-in example results can now be viewed without a subscription.

## 0.1.2 (2026-12-12)

- The first paid command says the trial has started. Color fixes stay in the patch, both reserve buttons are found, and stylesheets over 512 KB name that limit.

## 0.1.1 (2026-12-11)

- New store title "AI Slop UI Linter & WCAG Contrast · DomCraft", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.
- Empty input no longer audits the built-in example, and a design-system patch never lowers text contrast.

## 0.1.0

- Initial release of Visual UI Editor & Design System · DomCraft (`inkmap.domcraft-vscode`).
- Added 12 deterministic anti-AI-slop & exact sRGB WCAG 2.1 contrast rules.
- Added HTML/JSX/Vue/CSS DOM-to-source component locator (`file:line:col`).
- Added 10 commercial design system presets, `DESIGN.md` generator, `<domcraft_patch>` compiler, and bilingual Studio webview.
