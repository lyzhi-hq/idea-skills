# Gates, Split-Flow Login, MCP vs CLI Routing & Error Recovery (v0.7.1)

> On-demand playbook for `skills/idea-studio/SKILL.md`.

---

## 1. Exit Code `10` (`CONFIRMATION_REQUIRED`) Protocol

`@lyzhi/idea` v0.7.1 separates **human confirmation gates** (Exit Code `10`) from syntax/input errors (Exit Code `2`).

### Covered Commands & Rules

- **Billable CLI commands**: `ppt draw` (non-`--dry-run`), `ppt export` (non-`--dry-run`, non-`--download-only`), `ppt redraw`, `ppt edit`, `canvas image`, `figure draw`, `figure refine`/`edit` (with paid `--instruction`), `figure export --unlock`.
- **Other confirmation gates**: `SAMPLE_CONFIRM_REQUIRED` (>2 slides before sample pages exist) and `PAPER_EXCERPT_CONFIRM_REQUIRED` (`figure draw --paper` without `--yes`).
- **Zero-cost auto pass**: If the automatic quote returns `estimatedPoints === 0` (e.g., already-converted export, deterministic 0-credit `figure refine`, already-unlocked figure), the command runs immediately without blocking.
- **When `estimatedPoints > 0` without `--max-points` / `--yes`**:
  - In `--json` or non-TTY Agent mode, CLI exits with **`10`** and emits:
    ```json
    {
      "ok": false,
      "error": true,
      "code": "CONFIRMATION_REQUIRED",
      "exitCode": 10,
      "risk": "billable",
      "action": "ppt export",
      "message": "该操作预计消耗 1800 积分（当前可用余额 3200 积分），需用户确认后执行。",
      "retryable": false,
      "nextAction": "confirm_with_user_then_retry",
      "hint": "向用户确认预估积分后，追加 --max-points 1800（推荐）或 --yes 重试",
      "suggestedCommand": "idea ppt export --max-points 1800 --wait --stream --out ./deck.pptx --json",
      "details": { "estimatedPoints": 1800, "availablePoints": 3200 }
    }
    ```
  - In MCP, calling any billable tool without `maxPoints` and without `confirm: true` (when `dryRun !== true` and `estimatedPoints > 0`) returns `isError: true` with the same `CONFIRMATION_REQUIRED` payload.

### Mandatory Agent Handling

1. **Treat Exit `10` as a pause for approval, NOT a command error.**
2. **NEVER silently append `--yes`, `--max-points`, or `confirm: true`** without explicit user consent.
3. Present `action`, `details.estimatedPoints`, and `details.availablePoints` clearly to the user.
4. Once approved, run the exact `suggestedCommand` (prefer `--max-points <est>` over `--yes` because it also locks server-side price protection).

---

## 2. Split-Flow Login & QR Code (SSH / WSL / Headless / Agent Harnesses)

Standard blocking `idea login` can hang or time out in harnesses that hide `stderr` until exit. Always use the 2-step Split-Flow:

```bash
# Step 1: Non-blocking start (returns handle + verification URL + optional terminal QR immediately)
idea login --no-wait --json --qr

# Optional: Render any URL as ASCII or SVG QR code
idea auth qr "https://idea.lyzhi.cn/auth/device?code=ABCD-1234" --ascii
idea auth qr "https://idea.lyzhi.cn/auth/device?code=ABCD-1234" --svg ./login-qr.svg --json

# Step 2: After user approves in browser, complete login with the returned handle
idea login --device-code cli_login_xxxx --json
# Or single non-blocking check:
idea login --device-code cli_login_xxxx --poll-once --json
```

In MCP, use `idea_auth_login(action="start")` → show `verificationUriComplete` & `userCode` → `idea_auth_login(action="poll", deviceCode="<handle>")`.

---

## 3. MCP vs CLI Division of Labor

| Scenario | Recommended Channel | Why |
|---|---|---|
| Routine structured project/outline/figure calls when MCP is mounted | **MCP** (`npx -y @lyzhi/idea@latest mcp`) | Zero shell escaping issues, typed schemas, 25s bounded wait, inline image previews |
| Host setup, doctor, self-upgrade, Skill reading | **CLI** (`setup`, `doctor`, `update`, `skill read`) | Local filesystem & process management |
| Long-running generation/export with live progress | **CLI** (`--wait --stream --json`) | Emits real-time NDJSON progress on `stderr` until completion |
| Workspace sync (`MANIFEST.md` + cached PNGs) | **CLI** (`idea pull --dir ./.idea-work --json`) | Single-command incremental local mirror |
| Multi-line prompts/patches in Windows PowerShell/CMD | **CLI `@file` / `-` stdin** or **MCP** | Avoids shell quote/newline mangling (`--instruction @./edit.txt` or `--ops -`) |

---

## 4. Error Recovery Playbooks (`retryable: false` → Never Blind-Retry)

| Code | Exit | Recovery Playbook |
|---|---:|---|
| `CONFIRMATION_REQUIRED` | `10` | Show `estimatedPoints` & `availablePoints` to user; retry with `suggestedCommand` (`--max-points <est>` or `--yes`) after approval. |
| `SAMPLE_CONFIRM_REQUIRED` | `10` | Draw 1–2 sample pages first (`idea ppt draw --slides 1,2 --dry-run --json`), inspect locally, then draw remaining pages. |
| `PAPER_EXCERPT_CONFIRM_REQUIRED` | `10` | Show `details.matchedSection` & `details.excerptChars` to user; retry with `--yes` after approval. |
| `REVISION_CONFLICT` | `2` | Refresh latest revision (`idea ppt outline --json` / `idea ppt doc` / `idea ppt slides` / `idea project prefs list` / `idea figure export`), merge changes, retry. |
| `OUTLINE_PATCH_REJECTED` | `2` | Read `details.currentSlide` numbered bullets (`[0]`, `[1]`, ...) and `details.failedOpIndex`; fix ops and retry (0 writes occurred). |
| `PRICE_EXCEEDED_MAX_POINTS` / `EXPORT_REQUOTE_REQUIRED` | `2` | Re-run `--dry-run --json`, show updated quote to user, and confirm new `--max-points`. |
| `CLI_UPGRADE_REQUIRED` | `2` | Run `idea update` (or `npx -y @lyzhi/idea@latest <cmd>`). |
| `AUTH_REQUIRED` | `3` | Run Split-Flow `idea login --no-wait --json --qr`. |
| `INSUFFICIENT_QUOTA` | `4` | Stop immediately; show balance and `details.rechargeUrl`. |
| `JOB_IN_PROGRESS` | `5` | Do NOT resubmit; poll `idea ppt status <details.jobId> --wait --stream --json`. |
| `RATE_LIMITED` / `TRANSIENT_ERROR` | `6` / `1` | `retryable: true` — wait `details.retryAfterSec` (if rate-limited) and retry with the **same `--idempotency-key`**. |

## 5. Silent Background Auto-Update, Rollback & Passive `_notice`

- **Built-in Silent Background Auto-Update**: `@lyzhi/idea` v0.7.1 automatically checks npmmirror/npmjs in a detached zero-window background Node process (throttled to 12h, SHA-512 verified, pure-JS safe tar extraction, atomic `current.json` switch) and auto-syncs already-installed official Skill directories — taking effect cleanly on the next run without blocking or polluting `stdout`/`stderr`.
- **Controls**:
  - `idea update --check --json` — inspect bundled vs cached version, latest release, auto-update state, and Skill drift.
  - `idea update` — run foreground verified self-update and sync installed Skills immediately (no external `npm` required).
  - `idea update --rollback` — atomically switch back to `previousVersion` and restore its official Skills.
  - `idea update --off` / `idea update --on` — persist background auto-update toggle (also disabled automatically in `CI=true` or when `IDEA_AUTO_UPDATE=0`; set `IDEA_AUTO_SYNC_SKILLS=0` to skip Skill auto-sync).
- CLI `--json` responses may still include a non-breaking `_notice: { update?, skills? }` object (0ms local cache check; mute with `--no-notice` or `IDEA_NO_UPDATE_NOTIFIER=1`).
