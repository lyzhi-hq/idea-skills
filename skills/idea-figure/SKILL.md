---
name: idea-figure
description: Use `@lyzhi/idea` (`idea figure <check|draw|refine|edit|export>` & MCP tools `idea_figure_*`) to run anonymous publication preflight checks on `.svg`/`.pdf` figures, generate venue-ready scientific figures (`paper_method` / `nsfc_roadmap` / `result_compare`) defaulting to `classic_academic_gray` with 5 structural academic styles (`--style`), inspect `missingInfoSuggestions` (`searchHint`) and `scientificAudit`, apply 0-credit `refine` (`--style`, `--confirm-flag`, `--restore`, `--slot`), and export watermark-free PDF/SVG/PPTX/PNG (`--unlock`) with `\includegraphics` snippet.
---

# 荔知科研矢量图 2.0 Skill (`idea figure`)

## 0. 分工与能力速览

- **你（本地编码 Agent：Codex / Claude Code / Cursor）**负责：**盘点本地真实实验证据与论文符号、用 `idea figure draw --from <file>` 快速先出图、根据返回的 `missingInfoSuggestions[].searchHint` 检索用户已授权工作区补全缺失细节、核对 `scientificAudit` 标记、在用户确认 diff 后插入 LaTeX**。
- **`@lyzhi/idea` CLI / MCP** 负责：出版规范预检（**匿名零登录可用**）、统一先出图（默认 `classic_academic_gray` 经典论文灰白风 + 2–3 个备选构图方向）、5 套真正改结构的学术语法风格 0 积分一键切换、国自然技术路线图 (`nsfc_roadmap`)、0 积分实图热替换与科学标记确认、按图解锁无水印导出（PDF / 0 告警 PPTX / SVG / PNG）。
- 核心 CLI 命令 & 对应 MCP 工具（详见 `references/figure-commands.md`）：
  - `idea figure check` / `idea_figure_check`：匿名免费预检 `.svg`/`.pdf` 或整目录，给出可照抄 `fixHint` 与 `--out-html` 报告。
  - `idea figure draw` / `idea_figure_draw`：一行先出图 `idea figure draw --from <file> [--style classic_academic_gray|...] [--scenario paper_method|nsfc_roadmap|result_compare]`，落盘三件套 `preview.png` + `outline.md` + `report.json`，并透出 `watermarkedPreviewUrl`、`unlockStatus`、`missingInfoSuggestions[]`（含 `searchHint`）与 `scientificAudit`。
  - `idea figure refine` / `idea_figure_refine`（兼容 `idea figure edit` / `idea_figure_edit`）：0 积分 `--style` / `--confirm-flag` / `--restore` / `--slot` / `--set` / `--refresh` 优先，按需 `--instruction` 局部 AI 精修。
  - `idea figure export` / `idea_figure_export`：支持 `--unlock` 按图解锁无水印全套母版，始终拉取云端最新版本落盘产物 + `manifest.json`，打印 PPT 可编辑度摘要与 `\includegraphics` 片段。

## 1. 不可违反的核心铁律与 2.0 出版规范

### 铁律 ①：绝不编造实验图与实验数据 · 真素材由作者 `--slot` 补齐（学术诚信一票否决）
- 画图前必须先扫描本地仓库真实的 `results/`、`figures/`、`.csv`/`.tsv` 与 `.tex` 文件。
- **严禁生成假实验图、假对比帧、假曲线或编造数值**。已有真实实验图时直接传 `--slot slot_in=./results/sample_in.png`（MCP 用 `slotFiles`）；缺少真实图时让槽位保持待替换状态，并按 `evidenceSlots` / `missingInfoSuggestions` 引导作者 0 积分补齐。
- 若 `scientificAudit` 报 `blocking_evidence`（实验原图缺失或被篡改），正式无水印导出会被硬拦截；必须先用真实实验图热替换解决。
- 若仅有非实验证据类智能补全/待核对项（`doubt`/`warning`），可先用 `idea figure refine <id> --confirm-flag <flagId>` 确认保留或按 `searchHint` 补全；即使暂留待核对项也允许按图解锁导出可编辑稿（暂不点亮「可投稿」绿勾）。
- 严禁上传 `.git`、`.env`、`*.pem`、`*.key` 或未授权的敏感文件。

### 铁律 ②：统一先出图 · 学科语义零失真红线 · 默认 `classic_academic_gray` 与 5 套结构级学术风格
- **默认风格为 `classic_academic_gray`（经典论文灰白，像 Transformer / NeurIPS 原图）**：白底浅灰极简架构、直角折线与细括号分组、去 BP 味（零深色标题横幅、渐变与阴影），缩排至 174–180mm 双栏时物理字号 `≥ 7.5pt`（兼容 `--palette` / `--density` 参数）。
- **学科语义零失真红线**：保留真实拓扑原语（Encoder/Decoder 梯形、U-Net 沙漏与 Skip 弧线、2.5D 特征网格、小波子带与圆形算子），严禁用普通矩形糊弄核心结构。
- 随时 0 积分切换 5 套真正改变结构语法的风格（`idea figure refine <id> --style <preset>`）：
  1. `classic_academic_gray`（默认）：经典论文灰白（像 Transformer / NeurIPS 原图）
  2. `journal_pastel_clean`：顶刊柔彩扁平（像 Nature / GQA 原图）
  3. `cvpr_vivid_dense`：CV 顶会鲜明（像 CVPR / ICCV 原图）
  4. `ieee_mono_print`：IEEE 黑白线稿（黑白打印 100% 可辨）
  5. `modern_talk_slide`：现代汇报 / 答辩（PPT/海报深色标题带）
- **双首发场景**：AI 顶会方法图 (`paper_method`)、国自然技术路线图 (`nsfc_roadmap`)、结果对比拼版 (`result_compare`)。

### 铁律 ③：利用 `missingInfoSuggestions[].searchHint` 精准补全，严控付费精修次数
- `draw` / `refine` 返回的 `missingInfoSuggestions[]` 最多包含 3 条高价值补全建议；若带有 `searchHint`，优先在用户已授权的本地论文/代码库中检索对应原文片段或实图路径，再在下一轮精准传入 `refine`。
- **付费前先 `--dry-run` 预报价**并锁定 `--max-points`；**0 积分确定性修改优先**：切风格 (`--style`)、确认标记 (`--confirm-flag`)、回滚修订 (`--restore`)、热替换实图 (`--slot`)、改字 (`--set`) 均 0 积分。
- **付费 AI 精修硬熔断**：连续自动调用付费 AI 精修（`--instruction`）**最多 2 次**；达到 2 次仍未满意必须立刻停下来展示 `preview.png` 与 `webEditUrl` 询问用户。
- 遇 `409 REVISION_CONFLICT` 或退出码 `2/3/4/5`，禁止盲目重试。

### 铁律 ④：绝不私自改写 `main.tex`（先给用户看 diff）
- `idea figure export` 只打印可复制的 `\includegraphics` 片段，**绝不修改任何 `.tex` 文件**。
- 向 `main.tex` 插入或更新 `\includegraphics` 前，必须先向用户展示完整 diff 并获得明确同意。

## 2. 三个开箱即用的 2.0 示例

### 示例 A：一行先出 AI 顶会方法图（默认 `classic_academic_gray`）
```bash
idea figure draw --from ./method.tex --scenario paper_method --style classic_academic_gray --venue cvpr_double --json

# 0 积分切换风格 + 确认科学标注 + 按图解锁无水印导出：
idea figure refine <figureId> --style journal_pastel_clean --confirm-flag flg_op_1 --json
idea figure export <figureId> --unlock --format pdf,svg,pptx,png --out ./figures --json
```

### 示例 B：国自然三泳道技术路线图 (`nsfc_roadmap`)
```bash
idea figure draw \
  --from ./nsfc_outline.md \
  --scenario nsfc_roadmap \
  --style classic_academic_gray \
  --language zh \
  --json
```

### 示例 C：结果对比拼版（真实验图 + CSV + 0 积分热替换）
```bash
idea figure draw \
  --scenario result_compare --style cvpr_vivid_dense --venue neurips_iclr \
  --slot slot_gt=./results/s1_gt.png --slot slot_ours=./results/s1_ours.png \
  --csv ./results/metrics.csv \
  --prompt "Qualitative comparison paired with quantitative PSNR/LPIPS chart from metrics.csv." \
  --json
```

## 3. 退出码速查（遇 `2/3/4/5` 严禁盲目重试）

| 退出码 | 含义 | 处理策略 |
|---|---|---|
| `0` | 成功（`check` 无 error；`--strict` 下无 warn） | 继续下一步 |
| `2` | 预检未通过 / 参数错误 / `REVISION_CONFLICT` / 需 `--yes` 确认 | 读 `fixHint` 或 `suggestedCommand`，**不盲目重试** |
| `3` | 未登录（仅 `draw`/`refine`/`edit`/`export` 需要；`check` 可匿名） | 提示用户运行 `idea login` |
| `4` | 积分不足（HTTP 402） | 告知余额与充值链接，**停止调用** |
| `5` | 同资源在途冲突 | 等待当前任务完成 |
| `6` / `1` | 限流（429）或瞬时故障（5xx） | 等待后携同一 `--idempotency-key` 安全重试 |
