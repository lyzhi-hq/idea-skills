---
name: idea-studio
version: 0.7.1
description: Use `@lyzhi/idea` (`idea` CLI & 36-tool Stdio MCP) for PPT slide decks, Mode A 2-page diagnostic trial with 1 free dual-style comparison (`ppt trial`), 6 structure primitives (`--structure-preset`), left/right slide revision compare & 0-credit rollback (`ppt revisions`), local image-to-editable-PPTX conversion (`ppt import-images`), material OCR/VLM parsing, 0-credit deck diagnosis, slide refinement, canvas image/cutout (`remove_bg`), and editable `.pptx`/`.pdf` export on 荔知科研 (https://idea.lyzhi.cn). 不负责：学术论文矢量图、国自然技术路线图或投稿图预检（走 `idea-figure`）；纯本地文本或代码修改无需云端渲染时勿调用。
---

# 荔知科研 Idea CLI & MCP Workflow (v0.7.1)

## 1. Strong-Trigger Reference Index (Read On Demand Only)

| Trigger Condition | Action |
|---|---|
| Running an end-to-end large-document (up to 200 MB) → Mode A 2-page trial → left/right refinement deck, or local screenshots/PDF → editable PPTX | **MUST** read `references/workflows.md` |
| Need full CLI flags, subcommand syntax, or 36 MCP tool schemas | Read `references/commands.md` |
| Hit Exit Code `10` (`CONFIRMATION_REQUIRED`), `AUTH_REQUIRED` (headless/SSH), `REVISION_CONFLICT`, `OUTLINE_PATCH_REJECTED`, or choosing MCP vs CLI | **MUST** read `references/gates-and-errors.md` |
| Unsure of any single command's exact parameters, enums, required fields, or risk level | Run `idea schema "<cmd>" --json` or `idea <group> <cmd> --help` (**never guess flags**) |
| User asks for scientific paper figures, NSFC roadmaps, or `.svg`/`.pdf` submission preflight | Switch to companion Skill `idea-figure` (`idea skill read idea-figure`) |

## 2. Role Division & MCP vs CLI Routing

- **You (coding agent)** are the **Lead Designer & Story Writer**: research, local preprocessing of large documents, narrative structure, copy polish, preference rules, and visual QC.
- **`@lyzhi/idea` v0.7.1** is your **Cloud Rendering, Diagnosis, Refinement & Editable PPTX Engine** (with built-in pure-Node silent background auto-update & automatic local Skill sync).
- **MCP vs CLI Routing**:
  - **Prefer MCP** (`npx -y @lyzhi/idea@latest mcp`, or trimmed `--modules ppt` / `--modules ppt,figure` to save resident context tokens) when mounted for routine structured calls.
  - **Prefer CLI** (`idea <cmd> --json`) for setup/diagnostics/schema/updates (`setup`, `doctor --offline`, `schema`, `update`), long-running `--wait --stream` jobs, workspace sync (`pull`), or shell-only hosts.
- **Zero-Guessing & Token Discipline**:
  - **Never guess flags** — run `idea schema "<cmd>" --json` (or `idea <group> <cmd> --help`) before calling unfamiliar commands.
  - Pass `--concise --json` on `project list/show`, `asset list`, `ppt outline/slides/diagnose` to cut 60%–80% tokens.
  - For multi-line Chinese/Markdown `--instruction`, `--requirements`, `--prompt`, `--topic`, `--style`, `--text`, `--ops`, or `--patch`, pass `@./file.txt` or `-` (stdin) to avoid PowerShell/CMD escaping bugs.
  - All success JSON outputs include top-level `ok: true`; progress logs & `--stream` NDJSON go to `stderr`.

## 3. 10-Second Onboarding, Split-Flow Login & Workspace Binding

1. **Setup & Health Check**:
   - `idea setup codex --write --verify --json` (supports `codex | claude | cursor | orca | trae | antigravity | openclaw`, `--project`, and `--modules <list>` to trim MCP tools; writes `npx -y @lyzhi/idea@latest mcp`).
   - `idea doctor --offline --json` (0-network millisecond local check of Node, credentials, bundled/cached runtime, Skills & MCP) · `idea doctor --json` (full 6-point check; `--fix` syncs outdated local Skills) · `idea update [--check|--skills-only|--rollback|--off|--on] --json`.
2. **Non-Blocking Split-Flow Login (Required for SSH / WSL / Agent Harnesses)**:
   - Never block on `idea login` in non-interactive shells. Run `idea login --no-wait --json --qr`, show the user `verificationUriComplete` + `userCode` (or QR), then complete with `idea login --device-code <handle> --json`.
3. **Pre-Create Inventory, Style Selection & Workspace Binding (Gate 0)**:
   - First scan local materials (documents vs. real photos); if 0 real photos exist, remind the user they can add 2–5 product/lab photos for Route 4 passthrough or proceed with pure conceptual/native-chart slides.
   - Run `idea style-presets --json` (13 presets, light surfaces listed first with `[浅底]`/`[深底]`: prefer `preset_editorial_white` pure-white editorial, `preset_teal_fresh`, or `preset_tech_blue_light`; offer `preset_tech_blue_dark` for hardcore hardware/chip/compute) and let the user pick a preset (or explicitly skip) BEFORE calling `idea project create --title "<title>" --scenario competition_net_review --style-preset <id> --link --json` or `idea link <projectId> --json` (writes `.idea-workspace.json`, never stores tokens).
   - `idea pull --dir ./.idea-work --json` (0 credits, incremental image cache) writes `MANIFEST.md` (read this first!), `outline.md`, JSON metadata, and `slides/slide-XX.png`.
4. **Offline Sketch & Direct Local Images → Editable PPTX**:
   - Layout sketch board (offline, 0 credits): `idea ppt sketch --ratio 16:9 --json` / `idea_ppt_sketch`.
   - Direct images → editable PPTX: `idea ppt import-images ./slides --recursive --dry-run --json` → confirm with user → `idea ppt import-images ./slides --recursive --title "<title>" --json` → `idea ppt export --dry-run --json` → `idea ppt export --max-points <est> --wait --stream --out ./editable.pptx --json`.

## 4. Mandatory Confirmation Gates (Exit Code `10` = `CONFIRMATION_REQUIRED`)

- **Gate 0 — 建项前盘点与风格确认**: ① 先扫描本地目录文档数与图片/实拍图数量，若 **0 张实拍图**必须提醒用户「可补 2–5 张产品/实验实拍走 Route 4，或先出纯示意/原生图表稿」；② 调用 `idea style-presets --json`（或 MCP `idea_project_update({ listStylePresets: true })`，浅底优先推荐 `preset_business_minimal` / `preset_teal_fresh` / `preset_tech_blue_light`，硬核装备/芯片算力可选 `preset_tech_blue_dark`），**必须让用户显式选定风格（或明确跳过）后再执行 `idea project create --style-preset <id> --link`**（未传 `--style-preset` / `--style` 时会返回非阻断 `warnings[]` 提示）。
- **Gate 1 — Safe Upload**: Preview `idea asset upload ./materials --recursive --dry-run --json`, show target (`荔知科研 · https://idea.lyzhi.cn`), files, and `skipped[]` to user, then run `idea asset upload ./materials --recursive --auto-read --wait --stream --json`. Tag real photos with `--role raw_evidence`.
- **Gate 2 — Outline & Real Photos**: Plan (`idea ppt plan --wait --stream --json`), apply 0-credit surgical patches (`idea ppt outline-patch --expected-content-revision <rev> ...`), bind real photos (`idea ppt bind-asset`), and confirm outline with user before drawing.
- **Gate 3 — Mode A 2-Page Diagnostic Trial & Free Dual-Style Compare**: Inspect `idea ppt trial status --json` (auto-selects cover + densest inner slide), quote & start (`idea ppt trial start --style-preset preset_editorial_white --dry-run --json`), optionally run the 1-per-project free preview comparison (`idea ppt trial start --compare-style-preset preset_tech_blue_dark --free-compare --wait --json`), then adopt (`idea ppt trial adopt --variant <id> --max-points <est> --wait --json` — reuses the 2 chosen slides and only charges the remaining `N - 2` pages). Or use `idea ppt draw --slides 1,2 --dry-run --json` + `idea ppt diagnose --concise --json`.
- **Gate 4 — Decoupled Export & Zero-Cost Download**: Quote `idea ppt export --dry-run --json` (`--slides` subset requires `format="pptx"`), submit with `--max-points <est>`, poll `idea ppt status <jobId> --wait --stream --json`, and download at 0 credits via `idea ppt export-download`.
- **Exit Code `10` Iron Rule**: Billable CLI commands (`ppt draw/export/redraw/edit`, `canvas image`) and billable MCP tools return `CONFIRMATION_REQUIRED` (Exit `10`) when estimated points `> 0` and neither `--max-points`/`--yes` (CLI) nor `maxPoints`/`confirm: true` (MCP) was passed (0-credit ops pass automatically). **Exit `10` is NOT a bug — never silently append `--yes` or `--max-points`; show the exact quote & balance to the user first.**

## 5. Cost-Ladder Refinement Decision Tree

1. **Level 0 (0 credits — TRY FIRST)**: `idea ppt diagnose --concise --json` & `idea ppt revisions list --slide <N> --json` (check `fidelityWarnings` & `pendingComparison`, decide via `idea ppt revisions decision --slide <N> --candidate <revId> --decision adopt|keep_previous`, or rollback via `idea ppt revisions switch --slide <N> --revision <revId>`) → fix text/tables/layers via `idea ppt doc --slide <N> --expected-doc-revision <rev> --patch-text "<id>=<text>" --json` → 0-credit re-download.
2. **Level 1 (100 credits/image)**: Structure primitive swap (`idea ppt edit --slide <N> --structure-preset editorial_composite_table --preserve-previous --expected-source-revision <rev> --instruction "..." --dry-run --json`), layout swap (`idea layout-refs --json` → `--layout-ref <id> --preserve-composition=false`), regional edit (`--mode local_composite --region x,y,w,h`), or cutout (`idea canvas image --mode remove_bg --source-asset <id> --dry-run --json`).
3. **Level 2 (100 credits/page)**: Full redraw (`idea ppt redraw --slide <N> --structure-preset <id> --preserve-previous --instruction @./note.txt --dry-run --json`) only for full visual redesign.

## 6. Exit Codes Summary (See `references/gates-and-errors.md` for Playbooks)

- `0`: Success (`ok: true`; watch optional `_notice` for CLI/Skill updates).
- `10` (`CONFIRMATION_REQUIRED`, `SAMPLE_CONFIRM_REQUIRED`, `PAPER_EXCERPT_CONFIRM_REQUIRED`): Ask user to confirm estimated points/action, then retry with `--max-points <est>` or `--yes`.
- `2`: Input or guardrail error (`REVISION_CONFLICT`, `OUTLINE_PATCH_REJECTED`, `PRICE_EXCEEDED_MAX_POINTS`, `CLI_UPGRADE_REQUIRED`) — follow `suggestedCommand`, never blind-retry.
- `3` (`AUTH_REQUIRED`): Run Split-Flow `idea login --no-wait --json --qr`.
- `4` (`INSUFFICIENT_QUOTA`): Share balance & `details.rechargeUrl`.
- `5` (`JOB_IN_PROGRESS`): Poll `details.jobId`.
- `6` (`RATE_LIMITED`) / `1` (transient): Safe to retry with same `--idempotency-key`.
