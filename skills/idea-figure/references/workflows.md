# End-to-End Scientific Figure Workflow (`idea-figure`, v0.7.1)

> On-demand workflow playbook for `skills/idea-figure/SKILL.md`.
> Query exact parameter schemas anytime with `idea schema "figure draw" --json` or `idea schema "figure refine" --json` (zero guesswork).

---

## Golden Playbook: LaTeX / Paper Method Section → 6 Narrative Roles → Progressive 0-Credit Refinement → Zero-Red-Flag Submission Export

### Step 1 — Local Evidence Audit & Academic Integrity Check

Before generating any figure:

1. Read the target LaTeX section (`method.tex`, `intro.tex`, `experiments.tex`) or proposal outline (`outline.md`) inside the user's authorized workspace.
2. Locate **real** experiment assets (`results/*.png`, `figures/*.png`, `metrics.csv` / `.tsv`) and exact mathematical notation (`\mathcal{L}`, module names, dimensions).
3. **Never fabricate** experimental photos, comparison patches, curves, or benchmark numbers. Never read `.git`, `.env`, `*.pem`, or `*.key`.
4. If real qualitative images are not yet ready, leave their slots open during initial drawing and fill them later at **0 credits** via `--slot`.

### Step 2 — Smart Role Selection Across 6 Scientific Narrative Roles

Choose the exact `--scenario` (`scenarioPreset`) matching the figure's narrative job (or pass `--scenario auto` for automatic classification):

| Role (`--scenario`) | Best For | Key Structural Cue |
|---|---|---|
| `teaser_abstract` | Fig.1 Teaser / Graphical Abstract | Problem pain-point vs. core insight & performance leap |
| `paper_method` | Fig.2 Method / Pipeline Architecture (default) | Faithful topology primitives (Encoder/Decoder trapezoids, U-Net skip arcs, 2.5D feature grids, operators) |
| `mechanism_device` | Bio Pathway / Catalyst / Device Mechanism | Clean vector backbone + structured mechanism stages |
| `result_compare` | Fig.3/4 Qualitative & Quantitative Comparison | Real-image `--slot` grid + `--csv` metric plots |
| `nsfc_roadmap` | NSFC / Grant Technical Roadmap | 3-swimlane Chinese roadmap, grayscale-print safe |
| `taxonomy_model` | Survey Taxonomy / SEM / CONSORT Path Model | Hierarchical tree or empirical path diagram |

Pair with target venue width (`--venue cvpr_double` | `cvpr_single` | `neurips_iclr` | `nature_double` | `nature_single`) and default `--style classic_academic_gray` (clean light-gray academic aesthetic, physical font `≥ 7.5pt` at 174–180 mm double-column width).

### Step 3 — Pre-Quote & First-Draft-First Generation (Exit Code `10` Gate)

```bash
# Optional: inspect exact enum values & flags before calling
idea schema "figure draw" --json

# 1. Dry-run quote first (0 credits)
idea figure draw \
  --from ./sections/method.tex \
  --scenario paper_method \
  --style classic_academic_gray \
  --venue cvpr_double \
  --slot slot_in=./results/sample_in.png \
  --dry-run --json

# 2. Show estimatedPoints & availablePoints to the user; after confirmation, draw:
idea figure draw \
  --from ./sections/method.tex \
  --scenario paper_method \
  --style classic_academic_gray \
  --venue cvpr_double \
  --slot slot_in=./results/sample_in.png \
  --max-points <est> --out ./figures/draft --json
```

> Note: If using `--paper ./main.tex`, the first run without `--yes` exits with code `10` (`PAPER_EXCERPT_CONFIRM_REQUIRED`) showing the extracted section preview. Show the excerpt summary to the user before confirming.

### Step 4 — Progressive Refinement (0-Credit Deterministic Ops First!)

Inspect the returned `report.json` (`missingInfoSuggestions[]`, `evidenceSlots[]`, `scientificAudit`, `preview.png`):

1. **Follow `missingInfoSuggestions[].searchHint` Locally**:
   - Search the user's authorized workspace for missing equations, hyperparameters, or real result images.
   - Apply fixes at **0 credits** via `idea figure refine`:
     ```bash
     idea figure refine <figureId> \
       --slot slot_ours=./results/ours_clean.png \
       --set node_enc.label="Multi-Scale Encoder" \
       --confirm-flag flg_op_1 \
       --out ./figures/draft --json
     ```
2. **Switch Structural Academic Styles at 0 Credits**:
   Test among the 5 structural styles without spending credits:
   - `classic_academic_gray` (default)
   - `journal_pastel_clean` (top-journal flat pastel)
   - `cvpr_vivid_dense` (CV conference vivid dense)
   - `ieee_mono_print` (IEEE monochrome line art)
   - `modern_talk_slide` (presentation / defense slide)
   ```bash
   idea figure refine <figureId> --style journal_pastel_clean --json
   ```
3. **Clear Blocking Scientific Audit Flags**:
   Ensure zero `blocking_evidence` flags remain (replace placeholder slots with real images via `--slot` and verify flags with `--confirm-flag` / `--mark-fixed`).
4. **Bounded Paid AI Refinement (Hard Circuit Breaker = Max 2 Consecutive Calls)**:
   Only if deterministic edits cannot solve a visual/layout issue, quote and apply a targeted `--instruction` (supports `@./refine.txt` or `-` stdin; triggers Exit `10` confirmation):
   ```bash
   idea figure refine <figureId> --instruction @./refine.txt --dry-run --json
   idea figure refine <figureId> --instruction @./refine.txt --max-points <est> --out ./figures/draft --json
   ```
   Rollback anytime at 0 credits with `idea figure refine <figureId> --restore <rev> --json`. Stop and ask the user if 2 paid AI refinements still do not satisfy them.

### Step 5 — Zero-Red-Flag Submission Preflight & Watermark-Free Export

```bash
# 1. Unlock & export publication master deliverables (PDF / SVG / PPTX / PNG + manifest.json)
#    Already-unlocked figures pass at 0 credits; first unlock triggers Exit 10 confirmation.
idea figure export <figureId> --unlock --max-points <est> --format pdf,svg,pptx,png --out ./figures --json

# 2. Final zero-login publication preflight check (must achieve 0 errors; --strict also checks warnings)
idea figure check ./figures/<figureId>.pdf --venue cvpr_double --strict --out-html ./figures/preflight-report.html --json
```

3. **Safe LaTeX Integration**:
   `idea figure export` prints a copyable `\includegraphics` snippet and **never edits `main.tex`**. Always show the proposed diff to the user and get explicit approval before inserting it into the manuscript.

---

## Context-Saving Tip for Figure-Only Workflows (v0.7.1)

When working purely on paper figures in Codex / Claude Code / Cursor / Orca / Trae / Antigravity / OpenClaw, mount the trimmed figure MCP module to cut ~75% of resident tool context tokens:

```bash
idea setup codex --modules figure --write --verify
# Or directly: npx -y @lyzhi/idea@latest mcp --modules figure
```
