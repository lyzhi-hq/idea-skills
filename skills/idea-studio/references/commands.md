# 荔知科研 Idea CLI (`@lyzhi/idea` v0.7.1 / `idea`) Command & 36-Tool MCP Reference

Invoke via global `idea <cmd>` (`npm install -g @lyzhi/idea`) or zero-install `npx -y @lyzhi/idea@latest <cmd>`.
Base endpoint defaults to `https://idea.lyzhi.cn` (override with `IDEA_API_BASE_URL` or `--api-base`).
All commands accept `--json` (pure JSON on `stdout` with top-level `ok: true/false`; logs & `--stream` NDJSON on `stderr`), `--no-notice` (or `IDEA_NO_UPDATE_NOTIFIER=1`), `--project-id <id>`, and `--config-dir <path>`.
Zero-guessing parameter discovery: `idea schema "<cmd>" --json` (or `idea schema --list --json`) lazy-loads exact JSON Schema, enums, required fields, risk level, and examples; `idea <group> [cmd] --help` prints human help.
Multi-line input: `--instruction`, `--requirements`, `--prompt`, `--topic`, `--style`, `--text`, `--ops`, and `--patch` all natively support `@./path` (blocked on `.env`/`.ssh`/`.git`/`*.pem`/`*.key`/symlinks) and `-` (read from stdin; max 1 flag per call).

## Exit Codes & Self-Healing Error Envelope

Every `--json` error and MCP `isError: true` response returns:
`{ ok: false, error: true, code, exitCode, risk?, action?, message, retryable, nextAction, hint?, suggestedCommand?, details? }`

| Code | Meaning | `retryable` | Agent Action (`nextAction`) |
|---|---|---:|---|
| `0` | Success (`ok: true`; optional `_notice`) | — | Continue workflow (check `nextStep`, `warnings`, `_notice`) |
| `10` | Confirmation gate (`CONFIRMATION_REQUIRED`, `SAMPLE_CONFIRM_REQUIRED`, `PAPER_EXCERPT_CONFIRM_REQUIRED`) | `false` | **Pause & ask user** — show `details.estimatedPoints` / `availablePoints`, then retry with `suggestedCommand` (`--max-points <est>` or `--yes`). Never silently bypass. |
| `1` | Transient server/network/poll timeout | `true` | Retry with the same `--idempotency-key` or poll `jobId` |
| `2` | Invalid input / guardrail 409 / 422 (`PROJECT_NOT_LINKED`, `REVISION_CONFLICT`, `OUTLINE_PATCH_REJECTED`, `PRICE_EXCEEDED_MAX_POINTS`, `EXPORT_REQUOTE_REQUIRED`, `CLI_UPGRADE_REQUIRED`, `INVALID_LAYOUT_REFERENCE`, `CHANNEL_CAPABILITY_UNSUPPORTED`) | `false` | **Stop** — execute `suggestedCommand` (refresh revision, fix patch ops, `idea update`, or re-quote with `--dry-run`) |
| `3` | Not logged in / revoked (`AUTH_REQUIRED`) | `false` | Run Split-Flow `idea login --no-wait --json --qr` |
| `4` | Insufficient credits (`INSUFFICIENT_QUOTA`) | `false` | Share `details.rechargeUrl` and required vs available points |
| `5` | Active job exists (`JOB_IN_PROGRESS`) | `false` | Poll `idea ppt status <details.jobId> --wait --stream --json` |
| `6` | Burst rate limit (`RATE_LIMITED`) | `true` | Wait `details.retryAfterSec` seconds, then retry once |

## Onboarding, Schema Discovery, Auto-Update, Doctor, Skills & Workspace Context (v0.7.1)

```bash
idea setup codex|claude|cursor|orca|trae|antigravity|openclaw [--modules core|ppt|canvas|figure|all] [--project] [--write] [--dry-run] [--verify] [--command <bin>] [--json]
idea doctor [--offline] [--fix] [--json]              # --offline skips all network calls for ms-level Node/creds/version/Skill/MCP verification
idea schema [<cmd> | --list] [--json]                 # zero-guess parameter self-discovery (lazy-loaded JSON Schema, enums, required fields & examples)
idea mcp [--modules core|ppt|canvas|figure|all]       # local Stdio MCP server (default 36 tools; --modules figure exposes 9 trimmed tools, saving ~75% context tokens)
idea update [--check] [--skills-only] [--rollback] [--off] [--on] [--json]  # pure-Node verified self-update + auto-sync installed Skills; rollback or toggle background auto-update
idea skill list [--json]                              # list bundled official Skills & references (from active running version)
idea skill read <idea-studio|idea-figure>[/<relPath>] [--json]  # read version-matched Skill/reference directly (works in bare npx)
idea skill install [--target auto|claude|codex|cursor|trae|orca|antigravity|all] [--sync-installed] [--project] [--dir <path>] [--json]
idea skill status [--project] [--json]
idea link <projectId> [--save-dir ./.idea-work] [--title "<title>"] [--json]
idea unlink [--json]
idea status [--json]
idea pull [projectId] [--dir ./.idea-work] [--slides 1,2] [--variant source|converted|both] [--skip-images] [--force] [--json]
```

## Account, Split-Flow Login, QR Code & Discovery

```bash
# Non-blocking Split-Flow login (preferred for SSH, WSL, headless & AI agents)
idea login --no-wait --json [--qr] [--ascii] [--svg ./login-qr.svg] [--no-browser]
idea login --device-code <handle-or-code> [--poll-once] [--json]
idea auth login|status|logout [--verify] [--no-wait] [--device-code <id>] [--qr] [--json]
idea auth qr <url> [--ascii] [--svg <path>] [--json]  # zero-dependency UTF-8 half-block / ASCII / SVG QR
idea logout [--json]
idea whoami [--json]
idea quota [--json]
idea capabilities [--json]
idea style-presets [--json]                           # 12 built-in style presets (0 credits)
idea layout-refs [--track <t>] [--q "<kw>"] [--limit 20] [--offset 0] [--json]
```

## Projects & Preference Memory (0 Credits)

```bash
idea project create --title "<title>" [--creation-type topic|image_import] [--topic <text|@file|->] [--scenario <scenario>] [--mode net_review|roadshow] [--ratio 16:9|4:3] [--pages <1-50>] [--style-preset <id>] [--style <text|@file|->] [--link] [--json]
idea project update [projectId] [--title "<title>"] [--topic <text|@file|->] [--style-preset <id|none>] [--style <text|@file|->] [--ratio 16:9|4:3] [--scenario <scenario>] [--mode net_review|roadshow] [--requirements <text|@file|->] [--expected-content-revision <n>] [--expected-tokens-revision <n>] [--json]
idea project prefs [projectId] list [--json]
idea project prefs [projectId] add --category visualBans|editorialRules|stylePreferences|toneRules --text <text|@file|-> [--page N] [--expected-dossier-revision <n>] [--json]
idea project prefs [projectId] toggle <id> (--enable | --disable) [--expected-dossier-revision <n>] [--json]
idea project prefs [projectId] remove <id1,id2> [--expected-dossier-revision <n>] [--json]
idea project list [--concise] [--json]
idea project show [projectId] [--concise] [--json]
idea project open [projectId] [--no-browser|--no-open] [--json]
```

## Assets, Recursive Upload & Auto-Read (0 Credits)

Limits: max `50` files and `300 MiB` per project (SHA-256 deduplicated, per-file status).

```bash
idea asset upload [projectId] ./materials --recursive --dry-run --json
idea asset upload [projectId] ./materials --recursive --auto-read --wait --stream [--role raw_evidence] [--json]
idea asset list [projectId] [--concise] [--json]
idea asset read [projectId] [--retry] [--asset-id <id>] [--json]
idea asset evidence [projectId] (--query "<keywords>" | --text <text|@file|->) [--asset-ids id1,id2] [--limit 12] [--json]
idea asset role [projectId] <assetId> (--role <role> | --clear-role) [--json]
idea asset download [projectId] <assetId> --out ./.idea-work/fig.jpg [--json]
```

## PPT Outline, Diagnosis, Try-On, Refinement & Export

```bash
# 0. Sketch board (offline, 0 credits) & direct local images -> editable PPTX
idea ppt sketch [--ratio 16:9|4:3] [--no-open] [--json]
idea ppt import-images ./slides --recursive --dry-run --json
idea ppt import-images ./slides --recursive --title "汇报稿" --ratio 16:9 --json

# 1. Plan, inspect (--concise), or apply atomic incremental outline patches (0 credits)
idea ppt plan [projectId] [--pages <1-50>] [--scenario <scenario>] [--mode net_review|roadshow] [--requirements <text|@file|->] [--dry-run] [--wait] [--stream] [--json]
idea ppt outline [projectId] [--concise] [--json]
idea ppt outline-patch [projectId] --expected-content-revision <rev> (--ops <json|@file|-> | --ops-file ./ops.json | --page <N> (--set-title "<t>" | --replace "old==>new" | --set-bullet "0=text" | --append-bullet "text" | --remove-bullet <idx>)) [--json]
idea ppt outline-update [projectId] --mode replace --file ./outline.json [--expected-content-revision <rev>] [--json]

# 2. Real-photo binding & 0-credit deck diagnosis
idea ppt bind-asset [projectId] --asset <assetId> --page <N> [--slot right|left|center|bottom_strip|auto] [--crop-mode contain|cover|smart_cover] [--layout-mode hybrid|full_bleed_evidence] [--caption "<text>"] [--expected-meta-revision <n>] [--replace] [--json]
idea ppt bind-asset [projectId] --unbind --page <N> [--expected-meta-revision <n>] [--json]
idea ppt diagnose [projectId] [--focus all] [--slides 1,3,5] [--concise] [--json]

# 3. Mode A 2-page diagnostic trial (1 free dual-style compare), sample draw & local preview persistence (billable: --max-points <est> or --yes; else Exit 10)
idea ppt trial status [projectId] [--json]
idea ppt trial start [projectId] [--style-preset preset_editorial_white] [--compare-style-preset preset_tech_blue_dark --free-compare] [--dry-run] [--max-points <n>] [--yes] [--wait] [--json]
idea ppt trial adopt [projectId] --variant <variantId> [--continue-remaining=true|false] [--dry-run] [--max-points <est>] [--yes] [--wait] [--json]
idea ppt draw [projectId] --slides 1,2 --dry-run --json
idea ppt draw [projectId] --slides 1,2 --max-points 200 --wait --stream --json
idea ppt draw [projectId] --try-on --style-preset <id> [--style <text|@file|->] [--target-bg #FAF6EE] [--max-points 200] --dry-run --json
idea ppt draw [projectId] --apply-remaining --anchor-slides 1,2 --max-points <est> --wait --stream --json
idea ppt slides [projectId] [--slides 1,2] [--save-dir ./.idea-work/slides] [--variant source|converted|both] [--concise] [--json]

# 4. 0-credit slide revision compare/rollback & surgical SlideDocumentV1 read/patch (supports --patch @file/-)
idea ppt revisions list [projectId] (--slide <N> | --slide-id <id>) [--json]
idea ppt revisions decision [projectId] --slide <N> --candidate <revId> --decision adopt|keep_previous [--comparison <cmpId>] [--json]
idea ppt revisions switch [projectId] --slide <N> --revision <revId> [--json]
idea ppt doc [projectId] --slide <N> [--include-full] [--json]
idea ppt doc [projectId] --slide <N> --expected-doc-revision <rev> [--patch-text "tb_1=新标题"] [--patch-table "tbl_1:0,1=99.4%"] [--delete-layer sh_9] [--patch <json|@file|->] [--patch-file ./patch.json] [--json]

# 5. Single-slide 4-mode edit (with 6 structure primitives & --preserve-previous), redraw & decoupled export/download
idea ppt edit [projectId] --slide <N> --structure-preset editorial_composite_table --preserve-previous --instruction <text|@file|-> --expected-source-revision <rev> --dry-run --json
idea ppt edit [projectId] --slide <N> --layout-ref <layoutId> --preserve-composition=false --instruction <text|@file|-> --expected-source-revision <rev> --dry-run --json
idea ppt edit [projectId] --slide <N> --mode local_composite --region 0.6,0.2,0.35,0.4 --instruction @./edit.txt --expected-source-revision <rev> --max-points 100 --wait --stream --save-dir ./.idea-work/slides --json
idea ppt edit list|cancel|reconcile [projectId] ... [--json]
idea ppt redraw [projectId] --slide <N> --instruction <text|@file|-> [--style <text|@file|->] [--dry-run] [--max-points <n>] [--yes] [--wait] [--stream] [--json]
idea ppt export [projectId] [--slides 1,2] [--format pptx] --dry-run --json
idea ppt export [projectId] [--slides 1,2] [--format pptx] --max-points <est> [--yes] [--expected-revision <rev>] [--expected-slide-ids id1,id2] [--wait] [--stream] [--out ./deck.pptx] [--json]
idea ppt export-download [projectId] --out ./deck.pptx [--format pptx|pdf] [--job-id <jobId>] [--selection-ref <ref>] [--slides 1,2] [--json]
idea ppt status <jobId> [--selection-ref <ref>] [--wait] [--stream] [--json]
```

## Canvas 7-Mode Image & Cutout Engine (Billable: `--max-points` or `--yes`)

```bash
idea canvas image [projectId] --mode remove_bg --source-asset <assetId> --dry-run --json
idea canvas image [projectId] --mode remove_bg --source-asset <assetId> --max-points 100 --wait --save-dir ./.idea-work/canvas --json
idea canvas image [projectId] --mode generate --prompt @./prompt.txt --max-points 100 --wait --json
idea canvas image status|cancel|reconcile [projectId] ... [--json]
```

## Scientific Figure 2.0 — 6 Narrative Roles (See Companion `idea-figure` Skill)

```bash
idea figure check ./figures/ --venue cvpr_double [--out-html ./check-report.html] [--strict] [--json]
idea figure draw --from ./method.tex --scenario auto|teaser_abstract|paper_method|mechanism_device|result_compare|nsfc_roadmap|taxonomy_model --style classic_academic_gray [--prompt <text|@file|->] [--slot slotId=path]... [--dry-run] [--max-points <n>] [--yes] [--json]
idea figure refine <figureId> [--style <preset>] [--confirm-flag <flagId>]... [--restore <rev>] [--slot slotId=path]... [--set nodeId.field=val] [--refresh] [--instruction <text|@file|->] [--max-points <n>] [--yes] [--json]
idea figure export <figureId> [--unlock] [--format pdf,svg,pptx,png] [--out ./figures] [--max-points <n>] [--yes] [--json]
```

## Local Stdio MCP Server (`npx -y @lyzhi/idea@latest mcp` — 36 Typed Tools)

Includes `idea_ppt_diagnostic_trial` and `idea_ppt_slide_revisions` for Mode A. Billable MCP tools (`idea_ppt_draw`, `idea_ppt_diagnostic_trial`, `idea_ppt_export`, `idea_ppt_redraw`, `idea_ppt_slide_edit`, `idea_canvas_image`, `idea_figure_draw`, `idea_figure_refine`, `idea_figure_export` with `unlock: true`) accept `maxPoints` or `confirm: true` and return `isError: true` + `CONFIRMATION_REQUIRED` when unconfirmed and estimated points `> 0`. `idea_capabilities` and `idea_auth_status` pass through lightweight `updateNotice` when drift is detected.

## Key Error Envelope Details (`--json`)

- **`CONFIRMATION_REQUIRED` (exit `10`)**: returns `risk: "billable"`, `action`, `hint`, `suggestedCommand`, `details.estimatedPoints`, and `details.availablePoints`.
- **`EXPORT_REQUOTE_REQUIRED` / `PRICE_EXCEEDED_MAX_POINTS` (exit `2`)**: returns `details.estimatedPoints`, `details.maxPoints`, `nextAction: "requote_with_dry_run"`, and `suggestedCommand`.
- **`REVISION_CONFLICT` (exit `2`)**: returns current revision (`currentContentRevision` / `currentDossierRevision` / `currentSourceRevision` / `currentDocRevision`) and refresh command.
- **`OUTLINE_PATCH_REJECTED` (exit `2`)**: returns `details.currentSlide` with `[0]` numbered bullets and `failedOpIndex` with 0 writes.
