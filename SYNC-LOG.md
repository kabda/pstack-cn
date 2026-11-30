<a id="sync-log"></a>

# 同步日志

记录每次对 [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) 的检查，最新在前。上游没有变化时也记录。

| 日期 | 上游 | 结果 |
|---|---|---|
| 2026-11-29 | 0.15.49 @ `4d5593e` | 已同步。`/statechart` 现在还能检查 Lean 4 证明，并把引理与证明树绘制为 Mermaid 图。上游在 `scripts/lean/` 下新增 Lean 流水线和测试语料，并更新了 statechart 的 SKILL.md、render.md、poteto-help、指南和 README。干净合并，无 Cursor 专属措辞。statechart 除 Codex 文件外仍与上游一致，且仍不调用其他技能，因此 README 不变。skills CLI 找到 59 个技能。statechart 测试：339 通过、17 失败。新增失败是本 Mac 已有的同类导入图与 `fast-check` 失败的 Lean 版本，并非合并导致。无新 issue 或 PR。#25 自我们请求更小版本以来已九天无回复。#18 仍为草稿。 |
| 2026-11-28 | 0.15.48 | pstack 无变化。上游仓库 HEAD 为 `b7b93c3`，与昨天相同。无新 issue 或 PR。#27 已回复并关闭，无后续。#25 自我们请求更小版本以来已八天无回复。#18 仍为草稿。我们关注的上游 PR 均仍未关闭。 |
| 2026-11-27 | 0.15.48 | pstack 无变化。上游仓库 HEAD 为 `b7b93c3`。新 issue #27（airclear）询问动画 README 头图由哪个技能生成。已回复（没有用技能：Claude Code 用 CSS keyframes 手写了 SVG）并关闭。#25 自我们请求更小版本以来已七天无回复。#18 仍为草稿。我们关注的上游 PR 均仍未关闭。 |
| 2026-11-25 | 0.15.48 | pstack 无变化。上游仓库 HEAD 为 `41e4009`。无新 issue 或 PR。#25 自我们请求更小版本以来已五天无回复。#18 仍为草稿（2026-11-11 以来无活动）。我们关注的上游 PR 均仍未关闭。 |
| 2026-11-24 | 0.15.48 | pstack 无变化。上游仓库 HEAD 为 `ca782ed`。无新 issue 或 PR。#25 自我们请求更小版本以来已四天无回复。#18 仍为草稿。我们关注的上游 PR 均仍未关闭。 |
| 2026-11-23 | 0.15.48 | 今日第二次检查。pstack 无变化。上游仓库 HEAD 为 `96af3b7`，与上次同步相同。无新 issue 或 PR。#25 自我们请求更小版本以来无回复。#18 仍为草稿。我们关注的上游 PR 均仍未关闭。 |
| 2026-11-23 | 0.15.48 @ `9e278fe` | 已同步 0.15.47 和 0.15.48。新技能 `reframe` 教授所构建事物的专家术语，再用这些术语重写你的描述。它也加入了 poteto-help 和 poteto-mode 指南。干净合并，无 Cursor 专属措辞。`reframe` 加入 README 的独立技能列表（它不调用其他技能），`codex-policy.py` 为其生成了 Codex 文件（现有 58 个仅显式调用技能）。skills CLI 找到 59 个技能。无新 issue 或 PR。#25 自我们请求更小版本以来无回复。#18 仍为草稿。 |
| 2026-11-23 | 0.15.46 | pstack 无变化。上游仓库 HEAD 为 `7a58391`。新 issue #26（SamuelZ12）：Codex 忽略 `disable-model-invocation: true`，导致全部 57 个仅显式调用技能进入 Codex 启动提示词。请求镜像为这些技能添加带 `allow_implicit_invocation: false` 的 `agents/openai.yaml`。已采纳：`mirror-assets/codex-policy.py` 为全部 57 个带标记技能写入该文件，并成为 MIRROR.md 的同步步骤和 README 镜像部分的一行。在 Codex 0.165 中验证：带该文件的技能离开启动提示词，不带文件的仍保留。#25 自我们请求更小版本以来无回复。#18 仍为草稿。 |
| 2026-11-20 | 0.15.46 | 今日第二次检查。pstack 无变化。上游仓库 HEAD 为 `aaeb0ea`。无新 issue 或 PR。#25 自我们请求更小版本以来无回复或新提交。#18 仍为草稿。上游 cursor/plugins#1194（#24 修复的来源）仍未关闭。 |
| 2026-11-20 | 0.15.46 @ `0b46ec3` | 已同步 0.15.45 和 0.15.46。Gemini 审查小组席位现运行 `gemini-4-neon-xhigh`（arena、poteto-mode、setup-pstack、Claude Code 运行环境文档）。上游修复了 Windows 上的 statechart（cursor/plugins#1292），镜像因此放弃自己的 #17 补丁，原样采用上游文件。从 README 修复列表移除 #17 一行。README 镜像部分其余不变。statechart 测试：与之前相同的 10 个失败，均源于本 Mac 环境。上游新的 Windows 行尾测试通过。以社区修复合并 #24（watch-pr fork 与控制字符修复，原样应用 Cursor 未关闭的 cursor/plugins#1194，56 个测试通过）并添加其 README 一行。就 #25（Devin 支持）请求更小版本：`docs/harness/devin.md` 加 poteto-mode 运行环境（Harness）部分一行。#18 仍为草稿。 |
| 2026-11-19 | 0.15.44 @ `e58dd04` | 已同步。上游在 arena、poteto-mode、setup-pstack、README 和 Claude Code 运行环境文档中，把 Gemini 审查小组席位从 Gemini 4 Carbon 换成 Gemini 4 Neon。采用新模型名和 setup-pstack 替换旧 Gemini 审查小组条目的新步骤，按镜像其余部分的写法写作“设置文件”。README 镜像部分不变。此处无新 issue 或 PR。#18 仍为草稿。新上游 PR cursor/plugins#1287 修复 #17 的 CRLF 部分。镜像已包含该修复。 |
| 2026-11-18 | 0.15.43 | 今日第二次检查。pstack 无变化。上游仓库 HEAD 为 `35a9094`。无新 issue 或 PR。#18 仍为草稿。#17 没有新回复。上游 PR cursor/plugins#1147、#1151、#848 和 #1234 仍未关闭。 |
| 2026-11-18 | 0.15.43 | pstack 无变化。上游仓库 HEAD 为 `93b916d`。新 PR #23 添加四个新技能（bet-* 和 bookie），等待决定。其作者自行打开又关闭了 #21 和 #22。#18 仍为草稿。#17 没有新回复。 |
| 2026-11-17 | 0.15.43 @ `e1cc031` | 已同步。更短的技能文本、供 poteto-mode 启动的智能体使用的新 `worker.md`，以及上限 xhigh 的 Opus 优先路由。上游删除了 Orchestrate 操作手册、`check-plan` 及 architect 和 reflect 的参考文件，镜像随之放弃对它们的编辑。保留 #14 和 #17 修复。更新 README 安装表：`why` 和 `architect` 不再需要 `how`。 |
| 2026-11-16 | 0.15.42 | pstack 无变化。上游仓库 HEAD 为 `b63c29f`。#18 仍为草稿。#17 没有新回复。cursor/plugins#1147 仍未关闭。 |
| 2026-11-15 | 0.15.42 @ `bf0c7cd` | 已同步。新默认模型（Fable 5.2、Opus 5.5、Gemini 4 Carbon）。`how` 和 `why` 现在各为一个文件。statechart 更好地报告 SANY 错误。上游现在让任何未知模型前缀自成一家族，镜像因此放弃 #19 的 `gpt-*` 一行，改用上游规则。保留 #14 和 #17 修复。本 Mac 上 10 个 statechart 测试失败，纯上游同样如此。 |
| 2026-11-14 | 0.15.36 | pstack 无变化。上游仓库 HEAD 为 `3dbd22f`。关闭 PR #20，其作者在上游以 cursor/plugins#1234 重新打开。#18 仍为草稿。#17 没有新回复。cursor/plugins#1147 仍未关闭。 |
| 2026-11-13 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `3dbd22f`. 新增 PR #20（`unslop` 风格规则），等待决定。 #18 仍为草稿。 #17 没有新回复。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-11 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `5866df5`. 新增 issue #19（Arena 没有 GPT 模型家族）及草稿 PR #18（GitHub 计算可合并状态期间，`watch-pr` 等待），两者均等待决定。 #17 没有新回复。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-10 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `de8ee15`. #17 没有新回复。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-09 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `236e548`. #17 没有新回复。 cursor/plugins#1147 仍未关闭。 另外，赞助卡片现已使用新的玻璃质感 Plannotator 图标（0b239bb）。 |
| 2026-11-08 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `6b03002`，与上次检查相同。 #17 没有新回复。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-07 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `6b03002`. #17 没有新回复。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-06 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `2776ddd`. #17 的报告者尚未回复。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-05 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `2776ddd`. 修复 #17 补丁遗漏：每个块的最后一行仍保留 `\r`。 cursor/plugins#1147 仍未关闭。 |
| 2026-11-04 | 0.15.36 | 第二次检查：pstack 无变化。 上游仓库 HEAD 为 `bb68f23`. 携带 #17 的 Windows 补丁（06572d2），#17 因第 4、5 项仍保持打开。 cursor/plugins#1147 和 #1151 仍未关闭。 |
| 2026-11-04 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `bb68f23`. 新增 issue #17：statechart 在 Windows 上失败。上游在 cursor/plugins#1170 跟踪，修复 PR #1147 尚未合并。 |
| 2026-11-03 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `ae5650f`. |
| 2026-11-02 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `ae5650f`. |
| 2026-11-01 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `ae5650f`. |
| 2026-10-31 | 0.15.36 | pstack 无变化。 上游仓库 HEAD 为 `4dd1d05`. |
| 2026-10-29 | 0.15.36 | pstack 无变化。 已拉取在 GitHub 上编辑的 README。 |
| 2026-10-28 | 0.15.36 @ `0f77cd5` | 已同步。上游删除 orch 脚本，将 Orchestrate 改为由智能体执行，因此去掉 #15 的 `--base` 修复。Interrogate 现在通过 Arena 运行。 |
| 2026-10-27 | 0.15.34 @ `519d36a` | 已同步。Statechart 重写为 TypeScript 编译器。 |
| 2026-10-25 | 0.15.32 | pstack 无变化。 |
| 2026-10-24 | 0.15.32 | pstack 无变化。 |
| 2026-10-23 | 0.15.32 @ `e73df47` | 已同步。 |
| 2026-10-19 | 0.15.28 @ `d457567` | 已同步。 |
| 2026-10-15 | 0.15.25 @ `e5136d8` | 已同步。 |
| 2026-10-13 | 0.15.23 @ `837067b` | 已同步。 |
| 2026-10-12 | 0.15.20 @ `1b6d44f` | 已同步。 |
| 2026-10-07 | 0.15.15 @ `ccb5507` | 已同步。 |
| 2026-10-04 | 0.15.9 @ `e43c7ee` | 已同步。 |
