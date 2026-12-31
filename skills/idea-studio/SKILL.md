---
name: idea-studio
version: 0.6.0
description: Use `@lyzhi/idea` (`idea` CLI & 34-tool Stdio MCP) for PPT slide decks, local image-to-editable-PPTX conversion (`ppt import-images`), material OCR/VLM parsing, 0-credit deck diagnosis, slide refinement, canvas image/cutout (`remove_bg`), and editable `.pptx`/`.pdf` export on 荔知科研 (https://idea.lyzhi.cn). 不负责：学术论文矢量图、国自然技术路线图或投稿图预检（走 `idea-figure`）；纯本地文本或代码修改无需云端渲染时勿调用。
---

# 荔知科研 Idea CLI & MCP Workflow (v0.6.0)

## 1. Strong-Trigger Reference Index (Read On Demand Only)

| Trigger Condition | Action |
|---|---|
| Need full CLI flags, subcommand syntax, or 34 MCP tool schemas | Read `references/commands.md` |
| Hit Exit Code `10` (`CONFIRMATION_REQUIRED`), `AUTH_REQUIRED` (headless/SSH), `REVISION_CONFLICT`, `OUTLINE_PATCH_REJECTED`, or choosing MCP vs CLI | **MUST** read `references/gates-and-errors.md` |
| Unsure of any single command's flags, risk level (`read`/`write`/`billable`), or examples | Run `idea <group> <cmd> --help` (**never guess flags**) |
| User asks for scientific paper figures, NSFC roadmaps, or `.svg`/`.pdf` submission preflight | Switch to companion Skill `idea-figure` (`idea skill read idea-figure`) |

## 2. Role Division & MCP vs CLI Routing

- **You (coding agent)** are the **Lead Designer & Story Writer**: research, narrative structure, copy polish, preference rules, and visual QC.
- **`@lyzhi/idea` v0.6.0** is your **Cloud Rendering, Diagnosis, Refinement & Editable PPTX Engine**.
- **MCP vs CLI Routing**:
  - **Prefer MCP** (`npx -y @lyzhi/idea@latest mcp`) when mounted for routine structured calls (zero shell-escaping issues, 25s bounded waits, inline image previews).
  - **Prefer CLI** (`idea <cmd> --json`) for setup/diagnostics/updates (`setup`, `doctor`, `update`), long-running `--wait --stream` jobs, workspace sync (`pull`), or shell-only hosts.
- **Zero-Guessing & Token Discipline**:
  - **Never guess flags** — check `idea <group> <cmd> --help` before calling unfamiliar commands.
  - Pass `--concise --json` on `project list/show`, `asset list`, `ppt outline/slides/diagnose` to cut 60%–80% tokens.
  - For multi-line Chinese/Markdown `--instruction`, `--requirements`, `--prompt`, `--topic`, `--style`, `--text`, `--ops`, or `--patch`, pass `@./file.txt` or `-` (stdin) to avoid PowerShell/CMD escaping bugs.
  - All success JSON outputs include top-level `ok: true`; progress logs & `--stream` NDJSON go to `stderr`.

## 3. 10-Second Onboarding, Split-Flow Login & Workspace Binding

1. **Setup & Health Check**:
   - `idea setup codex --write --verify --json` (also supports `claude` / `cursor`, `--project`; writes `npx -y @lyzhi/idea@latest mcp`).
   - `idea doctor --json` (add `--fix` to sync outdated local Skills) · `idea update [--check|--skills-only] --json`.
2. **Non-Blocking Split-Flow Login (Required for SSH / WSL / Agent Harnesses)**:
   - Never block on `idea login` in non-interactive shells. Run `idea login --no-wait --json --qr`, show the user `verificationUriComplete` + `userCode` (or QR), then complete with `idea login --device-code <handle> --json`.
3. **Bind Workspace & 1-Command Sync**:
   - `idea project create --title "<title>" --scenario competition_net_review --link --json` or `idea link <projectId> --json` (writes `.idea-workspace.json`, never stores tokens).
   - `idea pull --dir ./.idea-work --json` (0 credits, incremental image cache) writes `MANIFEST.md` (read this first!), `outline.md`, JSON metadata, and `slides/slide-XX.png`.
4. **Offline Sketch & Direct Local Images → Editable PPTX**:
   - Layout sketch board (offline, 0 credits): `idea ppt sketch --ratio 16:9 --json` / `idea_ppt_sketch`.
   - Direct images → editable PPTX: `idea ppt import-images ./slides --recursive --dry-run --json` → confirm with user → `idea ppt import-images ./slides --recursive --title "<title>" --json` → `idea ppt export --dry-run --json` → `idea ppt export --max-points <est> --wait --stream --out ./editable.pptx --json`.

## 4. Mandatory Confirmation Gates (Exit Code `10` = `CONFIRMATION_REQUIRED`)

- **Gate 1 — Safe Upload**: Preview `idea asset upload ./materials --recursive --dry-run --json`, show target (`荔知科研 · https://idea.lyzhi.cn`), files, and `skipped[]` to user, then run `idea asset upload ./materials --recursive --auto-read --wait --stream --json`. Tag real photos with `--role raw_evidence`.
- **Gate 2 — Outline & Real Photos**: Plan (`idea ppt plan --wait --stream --json`), apply 0-credit surgical patches (`idea ppt outline-patch --expected-content-revision <rev> ...`), bind real photos (`idea ppt bind-asset`), and confirm outline with user before drawing.
- **Gate 3 — 2-Page Sample / Try-On & Diagnosis**: Quote 1–2 pages first (`idea ppt draw --slides 1,2 --dry-run --json`), draw with `--max-points <est>`, pull previews locally (`idea pull`), run 0-credit `idea ppt diagnose --concise --json`, then draw remaining pages (`--missing-only` or `--apply-remaining`).
- **Gate 4 — Decoupled Export & Zero-Cost Download**: Quote `idea ppt export --dry-run --json` (`--slides` subset requires `format="pptx"`), submit with `--max-points <est>`, poll `idea ppt status <jobId> --wait --stream --json`, and download at 0 credits via `idea ppt export-download`.
- **Exit Code `10` Iron Rule**: Billable CLI commands (`ppt draw/export/redraw/edit`, `canvas image`) and billable MCP tools return `CONFIRMATION_REQUIRED` (Exit `10`) when estimated points `> 0` and neither `--max-points`/`--yes` (CLI) nor `maxPoints`/`confirm: true` (MCP) was passed (0-credit ops pass automatically). **Exit `10` is NOT a bug — never silently append `--yes` or `--max-points`; show the exact quote & balance to the user first.**

## 5. Cost-Ladder Refinement Decision Tree

1. **Level 0 (0 credits — TRY FIRST)**: `idea ppt diagnose --concise --json` → fix text/tables/layers on converted slides via `idea ppt doc --slide <N> --expected-doc-revision <rev> --patch-text "<id>=<text>" --json` → 0-credit re-download.
2. **Level 1 (100 credits/image)**: Layout swap (`idea layout-refs --json` → `idea ppt edit --slide <N> --layout-ref <id> --preserve-composition=false --expected-source-revision <rev> --dry-run --json`), regional edit (`--mode local_composite --region x,y,w,h`), or cutout (`idea canvas image --mode remove_bg --source-asset <id> --dry-run --json`).
3. **Level 2 (100 credits/page)**: Full redraw (`idea ppt redraw --slide <N> --instruction @./note.txt --dry-run --json`) only for full visual redesign.

## 6. Exit Codes Summary (See `references/gates-and-errors.md` for Playbooks)

- `0`: Success (`ok: true`; watch optional `_notice` for CLI/Skill updates).
- `10` (`CONFIRMATION_REQUIRED`, `SAMPLE_CONFIRM_REQUIRED`, `PAPER_EXCERPT_CONFIRM_REQUIRED`): Ask user to confirm estimated points/action, then retry with `--max-points <est>` or `--yes`.
- `2`: Input or guardrail error (`REVISION_CONFLICT`, `OUTLINE_PATCH_REJECTED`, `PRICE_EXCEEDED_MAX_POINTS`, `CLI_UPGRADE_REQUIRED`) — follow `suggestedCommand`, never blind-retry.
- `3` (`AUTH_REQUIRED`): Run Split-Flow `idea login --no-wait --json --qr`.
- `4` (`INSUFFICIENT_QUOTA`): Share balance & `details.rechargeUrl`.
- `5` (`JOB_IN_PROGRESS`): Poll `details.jobId`.
- `6` (`RATE_LIMITED`) / `1` (transient): Safe to retry with same `--idempotency-key`.
