# End-to-End Golden Workflows (`idea-studio`, v0.7.1)

> On-demand workflow playbooks for `skills/idea-studio/SKILL.md`.
> Before invoking any unfamiliar subcommand, query its exact parameter schema via `idea schema "<cmd>" --json` (zero guesswork).

---

## Workflow 1: Large Document (Up to 200 MB Proposals / Theses) → Mode A 2-Page Trial → Full Deck & Left/Right Refinement

### Stage 1 — Local AI Preprocessing (NEVER Blind-Upload Raw Oversized Files)

Cloud upload limits are `50` files and `300 MiB` per project (single `.pdf ≤ 49 MB`, `.docx ≤ 100 MB`). For large proposals, business plans, or theses (e.g., 50–200 MB):

1. **Inspect & Distill Locally First**:
   - Scan the user's authorized folder (`ls` / document outline / chapter headings) without touching `.env`, `.git`, `.ssh`, `*.pem`, or `*.key`.
   - Extract key chapters, quantitative metrics, and tables into clean structured `.md` / `.txt` briefing files (typically `< 500 KB`), preserving verbatim numbers and citations.
   - Extract real product/lab/prototype photos into a dedicated `./materials/photos/` folder (keep original high-res PNG/JPG/WebP ≤ 20 MB each for Route 4 passthrough).
2. **Pre-Create Inventory Check (Gate 0)**:
   - Count real photos vs. text documents. If **0 real photos** exist, explicitly remind the user: *"当前 0 张实拍图，建议补 2–5 张产品/实验实拍走原图直通，或先出纯示意/原生图表稿."*

### Stage 2 — Deep Clarifying Questions Before Cloud Submission

Before calling `idea project create`, clarify these 5 high-leverage decisions with the user in one concise round:

1. **Audience & Scenario (`--scenario` / `--mode`)**: e.g. `competition_net_review` (网评密排) vs `competition_roadshow` (路演答辩) vs `academic_report` vs `vc_bp`.
2. **Page Count & Ratio**: `--pages` (1–50) and `--ratio 16:9` (or `4:3`).
3. **Core Storyline & Must-Show Evidence**: Which 3–5 numbers, experimental charts, or real photos MUST appear verbatim?
4. **Visual Bans & Editorial Rules**: Any strict taboos (e.g. "不要分子球/发光渐变", "不要自曝短板") → save immediately with `idea project prefs add` (0 credits).
5. **Light-First Style Preset (Gate 0)**: Run `idea style-presets --json` (light surfaces listed first: `preset_editorial_white`, `preset_teal_fresh`, `preset_tech_blue_light`; dark tech `preset_tech_blue_dark` only for hardcore hardware/chip/compute) and let the user pick or explicitly skip.

### Stage 3 — Project Creation, Safe Upload & Outline Confirmation (Gates 1 & 2)

```bash
# 1. Create & link workspace (.idea-workspace.json)
idea project create --title "<标题>" --scenario competition_net_review --mode net_review \
  --style-preset preset_editorial_white --pages 15 --ratio 16:9 --link --json

# 2. Save persistent visual/editorial rules (0 credits)
idea project prefs add --category visualBans --text "不要装饰性光晕或无关气泡" --json

# 3. Preview upload manifest first (Gate 1), confirm with user, then upload & auto-parse (0 credits)
idea asset upload ./materials --recursive --dry-run --json
idea asset upload ./materials --recursive --auto-read --wait --stream --json
idea asset upload ./materials/photos --recursive --role raw_evidence --json

# 4. Plan outline, inspect concisely, apply 0-credit surgical patches, bind real photos (Gate 2)
idea ppt plan --wait --stream --json
idea ppt outline --concise --json
idea ppt outline-patch --expected-content-revision <rev> --page 2 --replace "旧表述==>99.2% 实测精度" --json
idea ppt bind-asset --asset <assetId> --page 5 --slot right --crop-mode contain --caption "实测样机" --json
```

### Stage 4 — Mode A 2-Page Diagnostic Trial & Full Deck Generation (Gate 3)

Never draw all pages blindly on the first run. Use **Mode A 2-Page Diagnostic Trial** (automatically chooses Cover + densest inner slide, with **1 free dual-style preview comparison per project**):

```bash
# 1. Inspect diagnostic trial candidates (0 credits)
idea ppt trial status --json

# 2. Quote 2-page trial first, confirm Exit 10 quote with user, then start
idea ppt trial start --style-preset preset_editorial_white --dry-run --json
idea ppt trial start --style-preset preset_editorial_white --max-points <est> --wait --json

# 3. Optional: use the 1-per-project 0-credit free dual-style comparison
idea ppt trial start --compare-style-preset preset_tech_blue_dark --free-compare --wait --json

# 4. Pull previews locally for visual QC (0 credits, incremental cache -> ./.idea-work/MANIFEST.md)
idea pull --dir ./.idea-work --json

# 5. Adopt chosen variant -> reuses the 2 trial slides and ONLY charges the remaining (N - 2) pages!
idea ppt trial adopt --variant <variantId> --dry-run --json
idea ppt trial adopt --variant <variantId> --max-points <est> --wait --json
```

### Stage 5 — Cost-Ladder & Left-Old / Right-New Single-Slide Refinement + Export (Gate 4)

```bash
# 1. 0-credit whole-deck diagnosis
idea ppt diagnose --concise --json

# 2. Level 0 (0 credits): fix text/tables directly on SlideDocumentV1 layers
idea ppt doc --slide 3 --json
idea ppt doc --slide 3 --expected-doc-revision <rev> --patch-text "tb_title=2026 核心指标实测" --json

# 3. Level 1 (Left-Old / Right-New safe refinement with --preserve-previous & structure primitives)
idea ppt edit --slide 4 --structure-preset editorial_composite_table --preserve-previous \
  --expected-source-revision <rev> --instruction @./slide4-edit.txt --dry-run --json
idea ppt edit --slide 4 --structure-preset editorial_composite_table --preserve-previous \
  --expected-source-revision <rev> --instruction @./slide4-edit.txt --max-points <est> --wait --json

# 4. Inspect side-by-side revisions (0 credits) -> adopt new OR keep previous / instant rollback
idea ppt revisions list --slide 4 --json
idea ppt revisions decision --slide 4 --candidate <revId> --decision adopt --json
# Rollback anytime at 0 credits:
idea ppt revisions switch --slide 4 --revision <oldRevId> --json

# 5. Decoupled export quote -> convert -> 0-credit download (Gate 4)
idea ppt export --dry-run --json
idea ppt export --max-points <est> --wait --stream --out ./final-deck.pptx --json
```

---

## Workflow 2: Local Slide Screenshots / PDF → Native Editable PPTX

Use this fast path when the user already has slide images (`.png` / `.jpg` / `.webp`) or a slide-deck `.pdf` and wants an **editable `.pptx`** with real text boxes, tables, and visual elements:

1. **Prepare Slide Images Locally**:
   - If the user provides a `.pdf`, rasterize each page locally at crisp 16:9 resolution (e.g., 1920×1080 PNG, named `01.png`, `02.png`, ... so lexical sort matches page order; max 50 pages per project).
   - If the user already has slide screenshots in `./slides/`, verify naming order and file sizes (`≤ 20 MB` each).
2. **Dry-Run Preview & Confirm Manifest**:
   ```bash
   idea ppt import-images ./slides --recursive --dry-run --json
   ```
   Show the user the exact target (`荔知科研 · https://idea.lyzhi.cn`), ordered file list, and any `skipped[]` files before uploading.
3. **Import Into an `image_import` Project**:
   ```bash
   idea ppt import-images ./slides --recursive --title "可编辑转换稿" --ratio 16:9 --json
   ```
   (MCP equivalent: `idea_ppt_import_images(files, dryRun: true)` → confirm → `idea_ppt_import_images(files, title)`.)
4. **Quote & Export Editable PPTX (Gate 4)**:
   ```bash
   idea ppt export <projectId> --dry-run --json
   # After user approves estimatedPoints:
   idea ppt export <projectId> --max-points <est> --wait --stream --out ./editable.pptx --json
   ```
   If the job completes in the background, retrieve the file at 0 credits via `idea ppt export-download <projectId> --job-id <jobId> --out ./editable.pptx --json`.
5. **Optional 0-Credit Layer Polish**:
   If any OCR text or table cell needs minor correction after conversion, patch directly with `idea ppt doc <projectId> --slide <N> --expected-doc-revision <rev> --patch-text "<id>=<text>" --json` (0 credits) and re-download at 0 credits.

---

## Utility Shortcuts (v0.7.1)

- **Zero-guess parameter discovery**: `idea schema "ppt draw" --json` · `idea schema --list --json`
- **Millisecond offline health check (0 network calls)**: `idea doctor --offline --json`
- **Context-token-saving MCP**: Configure `npx -y @lyzhi/idea@latest mcp --modules ppt` (or `idea setup codex --modules ppt --write --verify`) when only PPT tools are needed.
