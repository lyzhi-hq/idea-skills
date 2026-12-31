# `@lyzhi/idea`

Official zero-dependency Codex-Native CLI, Local Stdio MCP Server (34 typed tools, dual-chunk lazy-loaded), and Agent Skills (`idea-studio` + `idea-figure`) for **荔知科研** (`https://idea.lyzhi.cn`).

> **One-line Agent Onboarding**: Tell Codex, Claude Code, Cursor, Trae, Orca, or Antigravity:
> `Read https://idea.lyzhi.cn/install.md and set up Idea CLI for me.`

## 10-Second Setup for Codex / Claude Code / Cursor

```bash
# 1. Preview safe incremental MCP + Skill setup (no files modified)
npx -y @lyzhi/idea setup codex --dry-run

# 2. Apply safely & verify local config + MCP lazy-load (preserves existing TOML/JSON sections & installs idea-studio + idea-figure Skills)
npx -y @lyzhi/idea setup codex --write --verify

# 3. One-time browser device authorization (90-day sliding refresh)
npx -y @lyzhi/idea login

# 4. Run 6-point environment & MCP self-check
npx -y @lyzhi/idea doctor --json
```

Supports `codex`, `claude`, and `cursor` (add `--project` for project-scoped config).

## Install CLI

```bash
npm install -g @lyzhi/idea
# Or run directly without global install:
npx -y @lyzhi/idea --help
```

Requires Node.js ≥ 18. Works out-of-the-box on Windows (PowerShell / CMD), macOS, and Linux.

> Upgrading from legacy `@aiwelink/idea`? Run `npm uninstall -g @aiwelink/idea && npm install -g @lyzhi/idea` (existing login credentials and cloud projects carry over).

## Quick Start (v0.5.1 Codex-Native Workflow)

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
idea ppt outline-patch --expected-content-revision 1 --page 2 --replace "原指标==>实测精度 99.2%" --json

# 5. Pull entire workspace (MANIFEST.md overview, outline.md, JSONs & incremental cached slides/*.png) in 1 command
idea pull --dir ./.idea-work --json
# Force full re-download of all slide previews if needed:
idea pull --dir ./.idea-work --force --json

# 6. 0-credit deck diagnosis, layout-ref swap, 2-page style try-on & targeted local edit
idea ppt diagnose --json
idea layout-refs --track competition --json
idea ppt edit --slide 2 --layout-ref <layoutId> --preserve-composition=false --instruction "采用左右双栏数据卡" --expected-source-revision 1 --dry-run --json
idea ppt draw --try-on --style-preset modern_tech --dry-run --json
idea ppt edit --slide 1 --mode local_composite --region 0.1,0.1,0.4,0.3 --instruction "放大实测数据标签" --expected-source-revision 1 --max-points 100 --wait --stream --json

# 7. 0-credit surgical SlideDocumentV1 text/table patch & editable PPTX export
idea ppt doc --slide 1 --expected-doc-revision 1 --patch-text "tb_title=2026 全国总决赛路演方案" --json
idea ppt export --dry-run --json
idea ppt export --max-points <est> --wait --stream --out ./final.pptx --json
```

For a layout sketch, use `idea ppt sketch --ratio 16:9` or `--ratio 4:3` (`--no-open`, `--json`, and MCP `idea_ppt_sketch` only return `webUrl` offline without uploading or charging credits).

## Direct Local Images → Editable PPTX (`idea ppt import-images`)

```bash
# 1. Dry-run preflight (0 uploads, 0 projects created: validates PNG/JPG/WebP, filters .git/.env/non-images -> skipped[], quotes 150 credits/page + free 3-page trial)
idea ppt import-images ./slides --recursive --dry-run --json

# 2. Auto-create an image_import project & upload via S3 presign (natural-sorted)
idea ppt import-images ./slides --recursive --title "汇报稿" --ratio 16:9 --json

# 3. Quote & convert to editable PPTX, then download at 0 extra credits
idea ppt export <projectId> --dry-run --json
idea ppt export <projectId> --max-points <est> --wait --stream --out ./editable.pptx --json
```

## Scientific Figure 2.0 (`idea figure <check|draw|refine|edit|export>`)

```bash
# 1. Anonymous zero-login publication preflight check (supports single file, multi-file, or directory)
npx -y @lyzhi/idea figure check ./figures/ --venue cvpr_double --out-html ./check-report.html

# 2. One-liner draw defaulting to classic_academic_gray (5 structural academic styles; supports paper_method / nsfc_roadmap / result_compare)
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --dry-run --json
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --slot slot_in=./results/in.png --max-points 150 --json

# 3. 0-credit deterministic refine: switch style, confirm scientificAudit flags, restore revision, or hot-swap real images (--slot)
idea figure refine <figureId> --style journal_pastel_clean --confirm-flag flg_op_1 --slot slot_in=./results/in_v2.png --json
idea figure refine <figureId> --restore 1 --json
idea figure refine <figureId> --refresh --json

# 4. Unlock watermark-free master deliverables & export latest cloud revision (PDF/SVG/PPTX/PNG + manifest.json + \includegraphics snippet; never modifies main.tex)
idea figure export <figureId> --unlock --format pdf,svg,pptx,png --out ./figures --json
```

`draw` and `refine` persist `preview.png`, `outline.md`, and `report.json` (including `watermarkedPreviewUrl`, `unlockStatus`, `missingInfoSuggestions[].searchHint`, and `scientificAudit`). Legacy alias `idea figure edit` remains supported.

## Local Stdio MCP Server (34 Typed Tools)

Connect Codex, Cursor, Claude Code, Cherry Studio, Trae, or Orca via standard Stdio MCP (`bin/idea-mcp.mjs` is lazy-loaded only when running `idea mcp`):

```toml
# ~/.codex/config.toml
[mcp_servers.idea]
command = "npx"
args = ["-y", "@lyzhi/idea", "mcp"]
```

Tools (34):
- **Auth & discovery (4)**: `idea_auth_status`, `idea_auth_login`, `idea_capabilities`, `idea_layout_references`
- **Projects & preferences (4)**: `idea_project_list`, `idea_project_create` (`creationType`), `idea_project_update`, `idea_project_prefs`
- **Assets & reading (3)**: `idea_asset_upload` (`recursive`/`autoRead`/`dryRun`), `idea_asset_list`, `idea_asset_read`
- **Sketch & direct image import (2)**: `idea_ppt_sketch`, `idea_ppt_import_images` (local PNG/JPG/WebP → `image_import` project → editable PPTX)
- **Outline, diagnosis & real photos (8)**: `idea_ppt_plan`, `idea_ppt_outline_get`, `idea_ppt_outline_update`, `idea_ppt_outline_set`, `idea_ppt_outline_patch`, `idea_ppt_diagnose`, `idea_ppt_asset_bind`, `idea_ppt_slide_assets`
- **Draw, try-on, preview & refinement (6)**: `idea_ppt_draw` (`tryOnMode`/`layoutReferenceId`/`stylePresetId`), `idea_ppt_slides_preview`, `idea_ppt_redraw`, `idea_ppt_slide_edit` (`layoutReferenceId`/`preserveComposition`), `idea_canvas_image`, `idea_ppt_slide_doc`
- **Export & status (3)**: `idea_ppt_export`, `idea_ppt_export_download`, `idea_job_status`
- **Scientific Figure 2.0 (4)**: `idea_figure_check` (anonymous OK), `idea_figure_draw` (`fromFile`/`scenarioPreset`/`stylePreset`/`dryRun`/`maxPoints`), `idea_figure_refine` (0-credit `stylePreset`/`confirmFlags`/`markFixedFlags`/`restoreRevision`/`slotFiles`/`set`/`swap`/`refresh`/`selectCandidateId` + AI `instruction`; legacy alias `idea_figure_edit` also accepted), `idea_figure_export` (`unlock:true` for watermark-free deliverables)

## Install Official Agent Skill

```bash
idea skill install --target auto
# Or via the skills registry:
npx skills add lyzhi-hq/idea-skills
```
