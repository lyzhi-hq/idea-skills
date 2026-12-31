# `@lyzhi/idea` Scientific Figure 2.0 Command & MCP Reference

> On-demand reference for `skills/idea-figure/SKILL.md`.
> REST namespace: `/api/v1/cli/figure/*` · Output contract: pure JSON to `stdout` when `--json` is set; progress logs go to `stderr`.

---

## 1. CLI Commands (`idea figure <check|draw|refine|edit|export>`)

### 1.1 `idea figure check <files-or-dirs...>` (Anonymous OK)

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

### 1.2 `idea figure draw`

Ergonomic one-liner entry point for generating a complete first draft (default `--style classic_academic_gray`):

```bash
idea figure draw \
  [--from <method.tex|outline.md|notes.txt>] \
  [--scenario paper_method|nsfc_roadmap|result_compare] \
  [--style classic_academic_gray|journal_pastel_clean|cvpr_vivid_dense|ieee_mono_print|modern_talk_slide] \
  [--scene-type method_overview|result_compare|nsfc_roadmap] \
  [--prompt "<text>" | --prompt-file <path> | --paper <main.tex> --yes] \
  [--direction <ideaId>] \
  [--slot slotId=localFilePath]... \
  [--csv ./results/metrics.csv] \
  [--formula "eq_1=\mathcal{L}=\dots"] \
  [--venue cvpr_double] [--width <mm>] [--language en|zh] \
  [--dry-run] [--max-points <n>] [--out <dir>] [--idempotency-key <key>] [--json]
```

- **Default style**: `classic_academic_gray` (Classic Academic Gray / NeurIPS & Transformer style).
- **Scenarios (`--scenario`)**:
  - `paper_method`: AI / top-conference method & architecture overview (`method_overview`)
  - `nsfc_roadmap`: NSFC three-lane technical roadmap (`nsfc_roadmap`)
  - `result_compare`: Qualitative + quantitative comparison plates (`result_compare`)
- **Returned JSON & `report.json` 2.0 fields**:
  - `watermarkedPreviewUrl`: Free lightweight-watermarked preview URL (when Pay-on-Export is active)
  - `unlockStatus`: `preview_watermarked` | `unlocked`
  - `directionIdeas[]`: 2–3 companion narrative direction thumbnails
  - `missingInfoSuggestions[]`: Up to 3 actionable fill/replace items (including `searchHint` for local agent workspace lookup)
  - `scientificAudit`: `{ scienceStatus, printStatus, submissionReady, flags[], summaryText }`

### 1.3 `idea figure refine <figureId>` (and compatible alias `idea figure edit <figureId>`)

Unified refinement & scientific checkpoint resolution command prioritizing 0-credit deterministic ops:

```bash
idea figure refine <figureId> \
  [--style classic_academic_gray|journal_pastel_clean|cvpr_vivid_dense|ieee_mono_print|modern_talk_slide] \
  [--confirm-flag <flagId>]... \
  [--mark-fixed <flagId>]... \
  [--restore <rev>] \
  [--slot <slotId=localPath>]... \
  [--set <nodeId.field=value>]... \
  [--instruction "<refinement prompt>"] \
  [--region x,y,w,h] \
  [--base-revision <n>] [--dry-run] [--max-points <n>] [--out <dir>] [--json]
```

- `--style <preset>` -> `{ op: "set_style", stylePreset }` (0 credits)
- `--confirm-flag <flagId>` -> `{ op: "resolve_science_flag", flagId, resolution: "confirm_keep" }` (0 credits)
- `--mark-fixed <flagId>` -> `{ op: "resolve_science_flag", flagId, resolution: "mark_fixed" }` (0 credits)
- `--restore <rev>` -> `{ op: "restore_revision", targetRevision: rev }` (0 credits)
- If both deterministic ops and `--instruction` are passed together, deterministic ops execute first and `--instruction` runs on the resulting revision.

### 1.4 `idea figure export <figureId>`

```bash
idea figure export <figureId> \
  [--unlock] \
  [--format pdf,svg,pptx,png] \
  [--out ./figures] \
  [--revision <n>] \
  [--json]
```

- `--unlock`: Unlocks watermark-free full deliverables (`POST /api/v1/cli/figure/figures/:figureId/unlock`) before exporting when Pay-on-Export is enabled (gracefully falling back when Pay-on-Export is off).
- Writes `<figureId>.<format>` + `manifest.json` (including `unlockStatus` and `scientificAudit`) and prints copyable `\includegraphics`. **Never modifies `main.tex`.**

---

## 2. MCP Tools (`idea mcp` — 34 Tools Total, 4 Figure Tools)

| Tool | Auth | Key 2.0 Inputs |
|---|---|---|
| `idea_figure_check` | Optional (Anonymous OK) | `files`, `venue`, `widthMm`, `deliverySpec`, `outHtml`, `strict` |
| `idea_figure_draw` | Required | `fromFile`, `scenarioPreset`, `stylePreset` (default `classic_academic_gray`), `directionIdeaId`, `prompt`, `slotFiles`, `csvFiles`, `dryRun`, `maxPoints` |
| `idea_figure_refine` | Required | `figureId`, `stylePreset`, `confirmFlags`, `markFixedFlags`, `restoreRevision`, `slotFiles`, `set`, `instruction`, `region`, `dryRun`, `maxPoints` (legacy alias `idea_figure_edit` also accepted) |
| `idea_figure_export` | Required | `figureId`, `unlock`, `formats`, `outDir`, `revision` |
