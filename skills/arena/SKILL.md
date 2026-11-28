---
name: arena
description: "为同一任务并行启动 N 个候选方案，选定基础方案，再移植落选方案最强的部分。用于 /arena、'arena this'、'throw it in the arena'，或对复杂产物只尝试一次可能固化错误结构的情况。"
disable-model-invocation: true
---

<a id="arena"></a>

# 竞技场

启动任何工作前，建立每阶段一项的待办清单（界定任务、展开并行、交叉评判、选择、移植、验证）。

<a id="phase-a-frame"></a>

## 阶段 A：界定任务

每个候选方案获得同一份提示词，因此提示词就是约定。

1. 说明每个候选方案要产出的产物。
2. 制定评分标准，用 3–6 项具体、可评分的条件说明*这项*任务怎样才算成功。这是阶段 D 选择者的工具；候选方案只看到任务。
3. 选择执行者。使用 pstack 设置文件的 `arena runners` 行（Cursor 为 `~/.cursor/rules/pstack-models.mdc`，Claude Code 为 `~/.claude/rules/pstack-models.md`，其他智能体运行环境为 `~/.agents/pstack-models.md`），默认使用 `claude-fable-5-2-high`、`claude-opus-5-5-high-fast` 和 `gemini-4-neon-xhigh`。`auto` 或 `inherit-parent` 条目代表父模型，因此省略 `model`，启动通用子代理（Cursor 中为 `generalPurpose`）。如果子代理工具拒绝某个 slug，从错误消息或运行环境模型列表中选同系列最接近的有效 slug；或者取消该席位，但保留至少两个执行者，并说明。系列按前缀划分，最长匹配优先：先去掉开头的 `cursor-`，再匹配 `claude-fable-*`、`claude-*`、`gemini-*`。其他 slug 的系列是其第一个连字符之前的文本。覆盖多个设计方向时，启动更多执行者。工作主要受生成量而非判断质量限制时，可让同一模型重复运行。根据 **poteto-mode** 技能的“子代理”部分，为每个子代理选择适合任务的推理级别。
4. 根据 **separate-before-serializing-shared-state** 原则技能，为每个候选方案提供独立输出位置（尽可能使用 Git 工作树，否则为 `/tmp/arena-<slug>/candidate-<n>/`）。

<a id="phase-b-fan-out"></a>

## 阶段 B：展开并行

在一条消息中启动全部 N 个子代理，设 `run_in_background: true`。分别提供任务、共享事实基础的路径、各自输出路径，以及要求：产出目标产物，附上简短理由，说明考虑过哪些替代方案、拒绝了什么。

某个候选方案没有输出时，以 N-1 个方案继续，并注明退出情况。

<a id="phase-c-cross-judge"></a>

## 阶段 C：交叉评判

阶段 B 所有候选方案完成后，从 pstack 设置文件的 `arena cross-judge pool` 行（Cursor 为 `~/.cursor/rules/pstack-models.mdc`，Claude Code 为 `~/.claude/rules/pstack-models.md`，其他智能体运行环境为 `~/.agents/pstack-models.md`）启动一个只读评判子代理，默认使用 `claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh`。评判者绝不能来自父模型的厂商；该项检查中 Fable 计为 Claude，因此使用第一个来自其他厂商的条目。`auto` 或 `inherit-parent` 条目代表父模型。如果不知道父模型是什么，使用第一个真实 slug，并说明未执行厂商检查。如果子代理工具拒绝某个 slug，从错误消息或运行环境模型列表中选同系列最接近的有效 slug，再试下一个同类条目；仍不行就跳过评判，并说明。你在阶段 D 阅读时，评判者按路径标记对每个候选方案逐项依据评分标准评分，并推荐基础方案。

<a id="phase-d-pick-a-base"></a>

## 阶段 D：选择基础方案

选择前从头到尾阅读每个候选方案。逐项依据评分标准评分，而不是凭整体感觉；阶段 C 运行了交叉评判时，与其结果比较。对基础方案达成一致，可以确认选择；有分歧意味着其中一方有偏见，或评分标准含糊。决定前先阅读双方理由。

选择未来维护者最容易扩展且不会破坏不变量的方案。两者相当时，按惰性协议（Laziness Protocol），优先选择边界更清晰或 API 更小的方案。

<a id="phase-e-graft"></a>

## 阶段 E：移植优点

再遍历每个落选方案一次，寻找值得移入基础方案的内容；每个通常一两处，而非大半方案。根据 **redesign-from-first-principles** 原则技能，手动整合每次移植，让结果在同一心智模型下保持一致。不要机械粘贴。

如果候选方案收敛到同一种结构，说明一致性很强。记录这一点，交付共识结构，无需移植。如果方案差异极大，说明阶段 A 定义不足。重新界定并重跑，不要把分歧取平均。

<a id="phase-f-verify"></a>

## 阶段 F：验证

按 **prove-it-works** 原则技能，像验证其他输出一样验证综合产物。如果验证发现竞技场遗漏的问题，要么阶段 A 有误（重新界定并重跑），要么某个候选方案已经捕获问题但移植时漏掉了（回到阶段 E）。不要掩盖。

<a id="outputs"></a>

## 输出

一个综合产物，随附简短综合说明：指出基础方案及原因、交叉评判结论或阶段 C 跳过评判的事实、每次移植及其来源、被拒绝内容及原因、是否出现收敛或退出，以及验证结果。
