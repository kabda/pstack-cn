# 上游同步状态

- 上游：https://github.com/backnotprop/pstack（main）
- 已同步 commit：3d02484fd5f14d624160d7b07cefbffd5e667550
- 上游版本：0.15.49
- 最近检查：2026-11-30

## 检查记录（最新在前）

| 日期 | 上游 HEAD | 版本 | 结果 |
|---|---|---|---|
| 2026-11-30 | 3d02484fd5f14d624160d7b07cefbffd5e667550 | 0.15.49 | 已同步。区间 10a2937→3d02484，共 98 项变更：91 保留类原字节采用（3 修改 + 88 新增，含 Lean 流水线脚本、7 个测试文件与 10 组测试语料），逐文件 sha256、blob ID 与可执行位核验通过；7 翻译类三方对照处置（statechart SKILL.md 重写与 render.md 颜色章节重组、SYNC-LOG 新增 2 行、指南新增 1 句、poteto-help 表格 1 行、两个 plugin.json 版本号）。术语裁定：operator 在 statechart 两文件统一译「操作者」（取代旧译「读者」），non-math readers 与指南中上游仍用的 reader 保留「读者」；lemma=引理、proof tree=证明树、unproven gap=未证明缺口、failing step=失败步骤、custom axiom=自定义公理、native code=原生代码、tactic=策略、soundness=健全性、plain English=通俗英文。2 个未参与翻译的子代理独立审校 7 个译文文件与 2 处本地元信息刷新，全部通过，无审校后修正；SKILL.md 两个 sh 围栏与 render.md 的 css 围栏均与上游逐字节一致。变更文件相对链接与锚点检查通过（203 条），全仓无旧锚点残留引用。组件按每批少于 1000 行分 16 批提交，Extract.lean（1466 行）与 lean-live.test.ts（1023 行）为单个大型保留类文件各成一批。README 顶部与 wiki 入口已更新为 3d02484 / 0.15.49 / 2026-11-30。 |
| 2026-11-28 | 10a29379878504c75efb8ccefa8a2c06d2376341 | 0.15.48 | 已同步。区间 9cd6939→10a2937，共 179 项变更：77 保留类原字节采用（15 修改 + 62 新增，含 58 个机器生成的 `agents/openai.yaml`），逐文件 sha256 与可执行位核验通过；78 翻译类三方对照处置（76 修改 + 新增 `skills/poteto-mode/worker.md`、`skills/reframe/SKILL.md`）；24 删除。4 个未参与翻译的子代理独立审校全部通过，审校后修正：feature.md 漏删的「Comments」引用一句、25 个文件末尾换行、3 处措辞统一（阶段 A、基底分支过期、审查小组席位）。变更文件相对链接与锚点检查通过，全仓无指向已删除文件的残留引用。 |

## 说明

- 本次上游主题：statechart 新增 Lean 4 证明检查——引理依赖流程图与证明树、未证明缺口／失败步骤／原生代码／自定义公理审计、退出码与信任边界、面向非数学背景读者的 `--view` 健全性规则；全文 reader 术语改为 operator；render.md 新增 Lean 证明图明暗配色。上游新增 `scripts/lean/` 流水线（Extract.lean 与 TypeScript 前后端、pass）及 10 组测试语料。
- `docs/localization/` 既有验收档案保持冻结；validate.py 以初译基线为对照，同步后报错属预期，门禁以本文件记录的检查为准。
- README 顶部中文说明与 wiki/index.html 的 commit、版本、日期引用已更新为本次同步值。