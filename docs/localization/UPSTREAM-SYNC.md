# 上游同步状态

- 上游：https://github.com/backnotprop/pstack（main）
- 已同步 commit：10a29379878504c75efb8ccefa8a2c06d2376341
- 上游版本：0.15.48
- 最近检查：2026-11-28

## 检查记录（最新在前）

| 日期 | 上游 HEAD | 版本 | 结果 |
|---|---|---|---|
| 2026-11-28 | 10a29379878504c75efb8ccefa8a2c06d2376341 | 0.15.48 | 已同步。区间 9cd6939→10a2937，共 179 项变更：77 保留类原字节采用（15 修改 + 62 新增，含 58 个机器生成的 `agents/openai.yaml`），逐文件 sha256 与可执行位核验通过；78 翻译类三方对照处置（76 修改 + 新增 `skills/poteto-mode/worker.md`、`skills/reframe/SKILL.md`）；24 删除。4 个未参与翻译的子代理独立审校全部通过，审校后修正：feature.md 漏删的「Comments」引用一句、25 个文件末尾换行、3 处措辞统一（阶段 A、基底分支过期、审查小组席位）。变更文件相对链接与锚点检查通过，全仓无指向已删除文件的残留引用。 |

## 说明

- 本次上游主题：how 技能路由大量移除（改为追踪代码）、速度句式删除、模型默认改为 Opus 5.5 xhigh 上限与 Fable 5.2 / Opus 5.5 / Gemini 4 Neon 审查小组、orchestrate 操作手册与 check-plan 脚本及多个 references 删除、技能文本大幅精简、新增 reframe 技能与 worker.md、watch-pr 拒绝 fork PR 并清理控制字符。
- `docs/localization/` 既有验收档案保持冻结；validate.py 以初译基线为对照，同步后报错属预期，门禁以本文件记录的检查为准。
- README 顶部中文说明与 wiki/index.html 的 commit、版本、日期引用已更新为本次同步值。