# `@lyzhi/idea`

Official zero-dependency Agent-Native CLI, Local Stdio MCP Server (36 typed tools, lazy-loaded chunks), and Agent Skills (`idea-studio` + `idea-figure`) for **荔知科研** (`https://idea.lyzhi.cn`).

> **One-line Agent Onboarding**: Tell Codex, Claude Code, Cursor, Trae, Orca, or Antigravity:
> `Read https://idea.lyzhi.cn/install.md and set up Idea CLI for me.`

## 10-Second Setup for Codex / Claude Code / Cursor / Orca / Trae / Antigravity / OpenClaw

```bash
# 1. Preview safe incremental MCP + Skill setup (no files modified)
npx -y @lyzhi/idea@latest setup codex --dry-run

# 2. Apply safely & verify local config + MCP lazy-load (writes npx -y @lyzhi/idea@latest mcp & installs official Skills)
npx -y @lyzhi/idea@latest setup codex --write --verify
# Trim MCP tools on demand to save 70%–80% context tokens (e.g. figure-only or ppt+figure):
npx -y @lyzhi/idea@latest setup orca --modules figure --write --verify

# 3. Non-blocking Split-Flow login + zero-dependency terminal QR (works in SSH / WSL / Agent harnesses)
npx -y @lyzhi/idea@latest login --no-wait --json --qr
npx -y @lyzhi/idea@latest login --device-code <handle> --json

# 4. Run millisecond offline check or full 6-point check + zero-guess schema discovery
npx -y @lyzhi/idea@latest doctor --offline --json
npx -y @lyzhi/idea@latest doctor --json
npx -y @lyzhi/idea@latest schema "figure draw" --json
```

Supports `codex`, `claude`, `cursor`, `orca`, `trae`, `antigravity`, and `openclaw` (add `--project` for project-scoped config, `--modules <list>` to trim MCP tools).

## Install & Upgrade CLI

```bash
npm install -g @lyzhi/idea
# Or run directly without global install:
npx -y @lyzhi/idea@latest --help

# Built-in pure-Node background auto-update + manual controls:
idea update --check --json
idea update              # Foreground verified self-update + auto-sync installed Skills (no npm needed)
idea update --rollback   # Instant rollback to previousVersion + restore Skills
idea update --off        # Disable background auto-update (or --on to re-enable; IDEA_AUTO_UPDATE=0)
```

Requires Node.js ≥ 18. Zero runtime dependencies. Works out-of-the-box on Windows (PowerShell / CMD), macOS, and Linux.

> Upgrading from legacy `@aiwelink/idea`? Run `npm uninstall -g @aiwelink/idea && npm install -g @lyzhi/idea` (existing login credentials and cloud projects carry over).

## What's New in v0.7.1

- **Zero-Guessing Parameter Self-Discovery (`idea schema <cmd> [--list] [--json]`)**: Lazy-loads exact JSON Schema, enum values, required fields, risk levels, and CLI examples directly from the MCP chunk (0 core bloat) so AI agents never guess flags.
- **Offline Millisecond Diagnostics (`idea doctor --offline --json`) & 7-Host One-Command Setup**: Skips all network calls to verify Node, credentials, bundled vs. cached runtime, managed Skill consistency, and local MCP handshake in milliseconds; `idea setup` now covers `codex | claude | cursor | orca | trae | antigravity | openclaw` (with optional `--modules <list>`).
- **On-Demand MCP Module Trimming (`idea mcp --modules <list>`)**: Default exposes all 36 tools (100% backward compatible); pass `--modules figure` (9 tools: 5 base core + 4 figure tools) or `--modules ppt,figure` / `--modules core,ppt` to cut ~70%–80% resident context tokens for focused workflows.
- **End-to-End Golden Workflow Playbooks (`references/workflows.md`)**: Shipped inside both `idea-studio` (200 MB-class large document local preprocessing → Mode A 2-page trial → left/right refinement; screenshots/PDF → editable PPTX) and `idea-figure` (LaTeX → 6 roles → 0-credit progressive refinement → zero-red-flag submission export).
- **Built on v0.7.0 Pure-Node Silent Auto-Update**: Thin `< 8 KB` immutable launcher (`bin/idea.mjs`), SHA-512 verified pure-JS tar extraction, atomic `current.json` switch, auto-sync of installed official Skills, and instant `idea update --rollback`.

## Quick Start (v0.7.1 Agent-Native Workflow)

```bash
# 1. Create & bind workspace (.idea-workspace.json) — omit <projectId> on all subsequent commands
idea project create --title "国创赛智能水质监测路演" --scenario competition_net_review --mode net_review --ratio 16:9 --pages 12 --link --json
idea status --json

# 2. Preview & upload local folder recursively + auto OCR/VLM read + NDJSON streaming progress
idea asset upload ./materials --recursive --dry-run --json
idea asset upload ./materials --recursive --auto-read --wait --stream --json

# 3. Persist project visual bans & editorial rules (0 credits)
idea project prefs add --category visualBans --text "不要分子球和悬浮气泡" --json
idea project prefs add --category editorialRules --text "不要自曝短板，突出实测数据" --json

# 4. Plan outline & apply token-saving atomic patches (0 credits)
idea ppt plan --wait --stream --json
idea ppt outline --concise --json
idea ppt outline-patch --expected-content-revision 1 --page 2 --replace "原指标==>实测精度 99.2%" --json

# 5. Pull entire workspace (MANIFEST.md overview, outline.md, JSONs & incremental cached slides/*.png) in 1 command
idea pull --dir ./.idea-work --json

# 6. 0-credit deck diagnosis, layout-ref swap, 2-page style try-on & targeted local edit
idea ppt diagnose --concise --json
idea layout-refs --track competition --json
idea ppt edit --slide 2 --layout-ref <layoutId> --preserve-composition=false --instruction @./edit.txt --expected-source-revision 1 --dry-run --json
idea ppt draw --try-on --style-preset modern_tech --dry-run --json
idea ppt edit --slide 1 --mode local_composite --region 0.1,0.1,0.4,0.3 --instruction "放大实测数据标签" --expected-source-revision 1 --max-points 100 --wait --stream --json

# 7. 0-credit surgical SlideDocumentV1 text/table patch & editable PPTX export
idea ppt doc --slide 1 --expected-doc-revision 1 --patch-text "tb_title=2026 全国总决赛路演方案" --json
idea ppt export --dry-run --json
idea ppt export --max-points <est> --wait --stream --out ./final.pptx --json
```

## Direct Local Images → Editable PPTX (`idea ppt import-images`)

```bash
idea ppt import-images ./slides --recursive --dry-run --json
idea ppt import-images ./slides --recursive --title "汇报稿" --ratio 16:9 --json
idea ppt export <projectId> --dry-run --json
idea ppt export <projectId> --max-points <est> --wait --stream --out ./editable.pptx --json
```

## Scientific Figure 2.0 (`idea figure <check|draw|refine|edit|export>`)

```bash
# 1. Anonymous zero-login publication preflight check
npx -y @lyzhi/idea@latest figure check ./figures/ --venue cvpr_double --out-html ./check-report.html

# 2. One-liner draw defaulting to classic_academic_gray (supports @file / - stdin)
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --dry-run --json
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --slot slot_in=./results/in.png --max-points 150 --json

# 3. 0-credit deterministic refine: switch style, confirm scientificAudit flags, restore revision, or hot-swap real images (--slot)
idea figure refine <figureId> --style journal_pastel_clean --confirm-flag flg_op_1 --slot slot_in=./results/in_v2.png --json

# 4. Unlock watermark-free master deliverables (Exit 10 confirmation gate when unlock costs >0 points)
idea figure export <figureId> --unlock --yes --format pdf,svg,pptx,png --out ./figures --json
```

## Local Stdio MCP Server (36 Typed Tools)

Connect Codex, Cursor, Claude Code, Cherry Studio, Trae, Orca, Antigravity, or OpenClaw via standard Stdio MCP (`bin/idea-mcp.mjs` is lazy-loaded only when running `idea mcp`):

```toml
# ~/.codex/config.toml (full 36 tools; append "--modules", "figure" to trim to 9 tools and save ~75% context tokens)
[mcp_servers.idea]
command = "npx"
args = ["-y", "@lyzhi/idea@latest", "mcp"]
```

Tools (36):
- **Auth & discovery (4)**: `idea_auth_status`, `idea_auth_login`, `idea_capabilities`, `idea_layout_references`
- **Projects & preferences (4)**: `idea_project_list`, `idea_project_create` (`creationType`), `idea_project_update`, `idea_project_prefs`
- **Assets & reading (3)**: `idea_asset_upload` (`recursive`/`autoRead`/`dryRun`), `idea_asset_list`, `idea_asset_read`
- **Sketch & direct image import (2)**: `idea_ppt_sketch`, `idea_ppt_import_images`
- **Outline, diagnosis & real photos (8)**: `idea_ppt_plan`, `idea_ppt_outline_get`, `idea_ppt_outline_update`, `idea_ppt_outline_set`, `idea_ppt_outline_patch`, `idea_ppt_diagnose`, `idea_ppt_asset_bind`, `idea_ppt_slide_assets`
- **Draw, Mode A trial, revisions, preview & refinement (8)**: `idea_ppt_draw`, `idea_ppt_diagnostic_trial`, `idea_ppt_slide_revisions`, `idea_ppt_slides_preview`, `idea_ppt_redraw`, `idea_ppt_slide_edit`, `idea_canvas_image`, `idea_ppt_slide_doc`
- **Export & status (3)**: `idea_ppt_export`, `idea_ppt_export_download`, `idea_job_status`
- **Scientific Figure 2.0 — 6 roles (4)**: `idea_figure_check` (anonymous OK), `idea_figure_draw`, `idea_figure_refine` (legacy alias `idea_figure_edit`), `idea_figure_export`

## Official Agent Skills (`idea-studio` + `idea-figure`)

```bash
idea skill list --json
idea skill read idea-studio
idea skill install --target auto
idea skill install --sync-installed
# Or via the skills registry:
npx skills add lyzhi-hq/idea-skills
```
