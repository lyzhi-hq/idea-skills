---
name: idea-figure
version: 0.7.1
description: Use `@lyzhi/idea` (`idea figure <check|draw|refine|edit|export>` & MCP `idea_figure_*`) for anonymous `.svg`/`.pdf` publication preflight checks, venue-ready scientific figures across 6 narrative roles (`teaser_abstract`, `paper_method`, `mechanism_device`, `result_compare`, `nsfc_roadmap`, `taxonomy_model` + `auto`) defaulting to `classic_academic_gray` with 5 structural styles, `missingInfoSuggestions` (`searchHint`) + `scientificAudit`, 0-credit `refine`, and watermark-free PDF/SVG/PPTX/PNG export (`--unlock`). 不负责：PPT 演示文稿制作与本地截图转可编辑 PPTX（走 `idea-studio`）。
---

# 荔知科研矢量图 2.0 Skill (`idea figure`, v0.7.1)

## 0. 强触发参考索引、分工路由与禁止盲猜铁律

| 触发条件 | 动作 |
|---|---|
| 执行端到端论文图剧本（LaTeX/方法段 → 6 角色选型 → 先出图 0 积分精修 → 投稿预检零红标导出） | **必须**阅读 `references/workflows.md` |
| 需要完整 CLI 参数、退出码或 MCP `idea_figure_*` Schema | 阅读 `references/figure-commands.md` |
| 不确定某命令精确参数、枚举值或必填项 | 运行 `idea schema "figure draw" --json` 或 `idea figure <cmd> --help`（**严禁猜参**） |

- **你（本地编码 Agent）**负责：盘点本地真实实验证据与论文符号、用 `idea figure draw --from <file>` 快速先出图、按 `missingInfoSuggestions[].searchHint` 检索用户已授权工作区补全缺失细节、核对 `scientificAudit` 标记、在用户确认 diff 后插入 LaTeX。
- **`@lyzhi/idea` CLI / MCP** 负责：出版规范预检（**匿名零登录可用**）、统一先出图（默认 `classic_academic_gray` 经典论文灰白风）、5 套结构级学术风格 0 积分一键切换、国自然技术路线图 (`nsfc_roadmap`)、0 积分实图热替换与科学标记确认、按图解锁无水印导出（PDF / PPTX / SVG / PNG）。
- **MCP vs CLI 路由**：已挂载 MCP（推荐纯绘图宿主使用 `npx -y @lyzhi/idea@latest mcp --modules figure` 省掉 ~75% 常驻上下文 Token）时常规调用优先用 `idea_figure_*`；裸终端/CI/脚本或需要 `@file` / `-` stdin 传长描述时用 CLI。
- **禁止盲猜参数**：调任何不熟的 `figure` 子命令前，先运行 `idea schema "figure <cmd>" --json` 或 `idea figure <cmd> --help`。
- **多行长文本免疫**：`--prompt` 与 `--instruction` 原生支持 `@./prompt.txt` 与 `-`（stdin），避免 PowerShell/CMD 引号换行炸雷。

## 1. 不可违反的核心铁律与 2.0 出版规范

### 铁律 ①：绝不编造实验图与实验数据 · 真素材由作者 `--slot` 补齐（学术诚信一票否决）
- 画图前必须先扫描本地仓库真实的 `results/`、`figures/`、`.csv`/`.tsv` 与 `.tex` 文件。
- **严禁生成假实验图、假对比帧、假曲线或编造数值**。已有真实实验图时直接传 `--slot slot_in=./results/sample_in.png`（MCP 用 `slotFiles`）；缺少真实图时让槽位保持待替换状态，并按 `evidenceSlots` / `missingInfoSuggestions` 引导作者 0 积分补齐。
- 若 `scientificAudit` 报 `blocking_evidence`，正式无水印导出会被硬拦截；必须先用真实实验图热替换解决。
- 严禁上传或通过 `@file` 读取 `.git`、`.env`、`*.pem`、`*.key` 或未授权敏感文件。

### 铁律 ②：统一先出图 · 学科语义零失真红线 · 默认 `classic_academic_gray` 与 5 套结构级学术风格
- **默认风格为 `classic_academic_gray`（经典论文灰白）**：白底浅灰极简架构、直角折线与细括号分组、去 BP 味，缩排至 174–180mm 双栏时物理字号 `≥ 7.5pt`（兼容 `--palette` / `--density` 参数）。
- **学科语义零失真红线**：保留真实拓扑原语（Encoder/Decoder 梯形、U-Net 沙漏与 Skip 弧线、2.5D 特征网格、小波子带与圆形算子），严禁用普通矩形糊弄核心结构。
- 随时 0 积分切换 5 套真正改变结构语法的风格（`idea figure refine <id> --style <preset>`）：
  1. `classic_academic_gray`（默认）：经典论文灰白
  2. `journal_pastel_clean`：顶刊柔彩扁平
  3. `cvpr_vivid_dense`：CV 顶会鲜明
  4. `ieee_mono_print`：IEEE 黑白线稿
  5. `modern_talk_slide`：现代汇报 / 答辩
- **6 大科研叙事角色（`--scenario` / `scenarioPreset`，亦支持 `auto` 自动判定）**：
  1. `teaser_abstract`：Fig.1 精华门面图 / Graphical Abstract（痛点 vs 核心洞察与跃迁反差）
  2. `paper_method`：方法架构 / 流程图（Fig.2 Method / Pipeline，默认）
  3. `mechanism_device`：机理通路 / 结构器件图（Bio Pathway / Catalyst / Device，透明 3D 部件与矢量骨架混排）
  4. `result_compare`：实验结果对比拼版（Fig.3/4 Qualitative & Quantitative，实图槽位 + CSV 指标）
  5. `nsfc_roadmap`：国自然 / 基金技术路线图（三泳道富图绘，黑白打印安全）
  6. `taxonomy_model`：综述分类树 / 实证路径模型（Survey Taxonomy / SEM / CONSORT）
- **本地 AI 协同补料指引**：出图返回 `missingInfoSuggestions[]`（含 `searchHint`）与 `evidenceSlots[]` 时，由你按 `searchHint` 在用户授权工作区内检索对应公式、数据表或真实实验图，确认后用 `idea figure refine <id> --slot ... --set ...` 0 积分补齐，严禁自行编造。

### 铁律 ③：Exit Code `10` 确认门禁 & 严控付费精修次数
- **Exit Code `10`（`CONFIRMATION_REQUIRED` / `PAPER_EXCERPT_CONFIRM_REQUIRED`）不是报错**：
  - `figure draw`、`figure draw --paper`、带付费 `--instruction` 的 `figure refine`、以及 `figure export --unlock` 在预估积分 `> 0` 且未传 `--max-points`/`--yes`（MCP 未传 `maxPoints`/`confirm: true`）时，以 **Exit `10`** 退出并给出精确预估积分与 `suggestedCommand`（0 积分确定性 `refine` 与已解锁导出自动放行不拦截）。
  - **严禁静默追加 `--yes`/`--max-points` 重试**：必须先向用户展示预估积分或论文节选范围，经用户同意后再重试。
- **0 积分确定性修改优先**：切风格 (`--style`)、确认标记 (`--confirm-flag`)、回滚修订 (`--restore`)、热替换实图 (`--slot`)、改字 (`--set`) 均 0 积分。
- **付费 AI 精修硬熔断**：连续自动调用付费 AI 精修（`--instruction`）**最多 2 次**；达到 2 次仍未满意必须停手展示 `preview.png` 与 `webEditUrl` 询问用户。
- **无阻塞 Split-Flow 登录**：遇 `AUTH_REQUIRED`（Exit `3`）时，不要卡死在阻塞登录，执行 `idea login --no-wait --json --qr` 将链接/二维码发给用户，确认后执行 `idea login --device-code <handle> --json`。

### 铁律 ④：绝不私自改写 `main.tex`（先给用户看 diff）
- `idea figure export` 只打印可复制的 `\includegraphics` 片段，**绝不修改任何 `.tex` 文件**。向 `main.tex` 插入前必须展示完整 diff 并获同意。

## 2. 三个开箱即用的 2.0 示例

```bash
# 示例 A：匿名预检 + 一行先出 AI 顶会方法图（默认 classic_academic_gray）
npx -y @lyzhi/idea@latest figure check ./figures/ --venue cvpr_double --json
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --dry-run --json
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --max-points <est> --json

# 0 积分切风格 + 确认科学标注 + 解锁无水印导出（确认积分后传 --max-points 或 --yes）：
idea figure refine <figureId> --style journal_pastel_clean --confirm-flag flg_op_1 --json
idea figure export <figureId> --unlock --yes --format pdf,svg,pptx,png --out ./figures --json

# 示例 B：国自然三泳道技术路线图（支持 @file 传长需求）
idea figure draw --from ./nsfc_outline.md --scenario nsfc_roadmap --style classic_academic_gray --language zh --dry-run --json

# 示例 C：结果对比拼版（真实验图 + CSV）
idea figure draw --scenario result_compare --style cvpr_vivid_dense --venue neurips_iclr \
  --slot slot_gt=./results/s1_gt.png --slot slot_ours=./results/s1_ours.png \
  --csv ./results/metrics.csv --prompt @./fig_prompt.txt --dry-run --json
```

## 3. 退出码速查（遇 `10/2/3/4/5` 严禁盲目重试）

| 退出码 | 含义 | 处理策略 |
|---|---|---|
| `0` | 成功（`ok: true`；`check` 无 error；`--strict` 下无 warn） | 继续下一步 |
| `10` | 确认门禁（`CONFIRMATION_REQUIRED` / `PAPER_EXCERPT_CONFIRM_REQUIRED`） | 向用户展示预估积分或节选摘要，经同意后追加 `--max-points <est>` 或 `--yes` 重试 |
| `2` | 预检未通过 / 参数错误 / `REVISION_CONFLICT` / `CLI_UPGRADE_REQUIRED` | 读 `fixHint` 或 `suggestedCommand`（旧版运行 `idea update`），**不盲目重试** |
| `3` | 未登录（仅 `draw`/`refine`/`edit`/`export` 需要；`check` 可匿名） | 走 Split-Flow：`idea login --no-wait --json --qr` → `idea login --device-code <handle>` |
| `4` | 积分不足（HTTP 402） | 告知余额与充值链接，**停止调用** |
| `5` | 同资源在途冲突 | 等待当前任务完成 |
| `6` / `1` | 限流（429）或瞬时故障（5xx） | 等待后携同一 `--idempotency-key` 安全重试 |
