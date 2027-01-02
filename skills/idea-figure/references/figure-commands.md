# `@lyzhi/idea` Scientific Figure 2.0 Command & MCP Reference (v0.7.1)

> On-demand reference for `skills/idea-figure/SKILL.md`.
> REST namespace: `/api/v1/cli/figure/*` · Output contract: pure JSON to `stdout` (`ok: true/false`) when `--json` is set; progress logs go to `stderr`.
> Multi-line text flags (`--prompt`, `--instruction`, `--style`) support `@./file.txt` and `-` (stdin; max 1 flag per call).
> Billable calls without `--max-points`/`--yes` (or MCP `maxPoints`/`confirm: true`) exit with code **`10`** (`CONFIRMATION_REQUIRED`) and an exact quote when estimated points `> 0`; 0-credit deterministic ops pass automatically.

---

## 1. CLI Commands (`idea figure <check|draw|refine|edit|export>`)

### 1.1 `idea figure check <files-or-dirs...>` (Anonymous OK · Risk: `read`)

Runs publication preflight checks on `.svg` / `.pdf` files or directories without requiring `idea login`.

```bash
idea figure check <files-or-dirs...> \
  [--venue cvpr_double|cvpr_single|neurips_iclr|nature_double|nature_single] \
  [--width <mm>] \
  [--delivery-spec pure_vector|paper_mixed] \
  [--out-html <report.html>] \
  [--strict] \
  [--json]
```

### 1.2 `idea figure draw` (Risk: `billable`)

Ergonomic one-liner entry point for generating a complete first draft (default `--style classic_academic_gray`):

```bash
idea figure draw \
  [--from <method.tex|outline.md|notes.txt>] \
  [--scenario auto|teaser_abstract|paper_method|mechanism_device|result_compare|nsfc_roadmap|taxonomy_model] \
  [--style classic_academic_gray|journal_pastel_clean|cvpr_vivid_dense|ieee_mono_print|modern_talk_slide] \
  [--scene-type method_overview|result_compare|nsfc_roadmap] \
  [--prompt <text|@file|-> | --prompt-file <path> | --paper <main.tex> --yes] \
  [--direction <ideaId>] \
  [--slot slotId=localFilePath]... \
  [--csv ./results/metrics.csv] \
  [--formula "eq_1=\mathcal{L}=\dots"] \
  [--venue cvpr_double] [--width <mm>] [--language en|zh] \
  [--dry-run] [--max-points <n>] [--yes] [--out <dir>] [--idempotency-key <key>] [--json]
```

- **Confirmation Gate (Exit `10`)**:
  - `--paper <main.tex>` without `--yes` exits with code `10` (`PAPER_EXCERPT_CONFIRM_REQUIRED`) showing the extracted section preview.
  - Non-`--dry-run` draw with `estimatedPoints > 0` without `--max-points` or `--yes` exits with code `10` (`CONFIRMATION_REQUIRED`) with exact quote & `suggestedCommand`.
- **Returned JSON & `report.json` 2.0 fields**:
  - `watermarkedPreviewUrl`, `unlockStatus` (`preview_watermarked` | `unlocked`), `directionIdeas[]`, `missingInfoSuggestions[]` (with `searchHint`), `scientificAudit`.

### 1.3 `idea figure refine <figureId>` (alias `idea figure edit <figureId>` · Risk: `billable` only with `--instruction`)

Unified refinement & scientific checkpoint resolution command prioritizing 0-credit deterministic ops:

```bash
idea figure refine <figureId> \
  [--style classic_academic_gray|journal_pastel_clean|cvpr_vivid_dense|ieee_mono_print|modern_talk_slide] \
  [--confirm-flag <flagId>]... \
  [--mark-fixed <flagId>]... \
  [--restore <rev>] \
  [--slot <slotId=localPath>]... \
  [--set <nodeId.field=value>]... \
  [--instruction <text|@file|->] \
  [--region x,y,w,h] \
  [--base-revision <n>] [--dry-run] [--max-points <n>] [--yes] [--out <dir>] [--json]
```

- 0-credit deterministic ops (`--style`, `--confirm-flag`, `--mark-fixed`, `--restore`, `--slot`, `--set`, `--refresh`, `--select`) pass immediately with 0 confirmation friction.
- Paid `--instruction` without `--max-points` or `--yes` exits with code `10` (`CONFIRMATION_REQUIRED`) when estimated points `> 0`.

### 1.4 `idea figure export <figureId>` (Risk: `billable` when `--unlock` charges points)

```bash
idea figure export <figureId> \
  [--unlock] \
  [--format pdf,svg,pptx,png] \
  [--out ./figures] \
  [--revision <n>] \
  [--max-points <n>] [--yes] \
  [--json]
```

- `--unlock`: Unlocks watermark-free full deliverables (`POST /api/v1/cli/figure/figures/:figureId/unlock`) before exporting; triggers Exit `10` quote confirmation when unlock cost `> 0` and neither `--max-points` nor `--yes` is passed (0-credit already-unlocked exports pass automatically).
- Writes `<figureId>.<format>` + `manifest.json` and prints copyable `\includegraphics`. **Never modifies `main.tex`.**

---

## 2. MCP Tools (`npx -y @lyzhi/idea@latest mcp --modules figure` — 4 Figure Tools + 5 Base Core Tools)

| Tool | Auth | Key 2.0 Inputs |
|---|---|---|
| `idea_figure_check` | Optional (Anonymous OK) | `files`, `venue`, `widthMm`, `deliverySpec`, `outHtml`, `strict` |
| `idea_figure_draw` | Required | `fromFile`, `scenarioPreset`, `stylePreset`, `directionIdeaId`, `prompt`, `slotFiles`, `csvFiles`, `dryRun`, `maxPoints`, `confirm` |
| `idea_figure_refine` | Required | `figureId`, `stylePreset`, `confirmFlags`, `markFixedFlags`, `restoreRevision`, `slotFiles`, `set`, `instruction`, `region`, `dryRun`, `maxPoints`, `confirm` (legacy alias `idea_figure_edit` also accepted) |
| `idea_figure_export` | Required | `figureId`, `unlock`, `formats`, `outDir`, `revision`, `maxPoints`, `confirm` |
