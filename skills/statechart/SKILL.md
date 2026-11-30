---
name: statechart
description: "检查 TLA+ 模型或 Lean 4 证明，并绘制为 Mermaid 图。对 TLA+，用 TLC 检查规则并展示最短缺陷路径。对 Lean 4，以通俗英文绘制引理依赖和证明树，标出未证明缺口、失败步骤、原生代码和自定义公理。用于 /statechart。"
disable-model-invocation: true
---

<a id="statechart"></a>

# 状态图

图表用操作者的语言展示 TLA+ 系统如何在状态之间转换，或 Lean 4 定理如何被证明。由这位必须判定行为或证明是否正确的操作者作决定。

<a id="run"></a>

## 运行

`scripts/statechart.ts` 是 TypeScript，因此使用能执行 TypeScript 的运行时。`scripts/statechart` 是 POSIX shell 脚本，负责选择 Node 22.18 至 22.x、Node 23.6 及更高版本、Bun 1.1.5 及更高版本，或 Deno 2.0 及更高版本。在原生 Windows 上，使用 Node 22.18 至 22.x 或 Node 23.6 及更高版本，运行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。

CLI 根据第一个位置参数自动分派。

<a id="tla-models"></a>

### TLA+ 模型

在仓库外的临时目录工作。编写 TLA+ 规格及配置，然后运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

首次 TLA+ 运行会通过 mise 安装 TLC 和 Java，需要网络。`--tactics` 仅适用于 `.lean` 文件，对 `.tla` 输入以退出码 2 结束。

<a id="lean-4-proofs"></a>

### Lean 4 证明

对固定为 Lean `v4.34.1` 的任何 `.lean` 文件（或没有 `lean-toolchain` 的独立 `.lean` 文件）运行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 接受完整声明名，或 `FILE.lean` 中唯一的点分后缀。不安全声明和非定理定义以退出码 2 结束。
- 把 `--out` 指向仓库外的临时目录，让生成的图表不进入你的检出。不带 `--out` 时，输出写入 `FILE.lean` 旁边的 `<short-theorem>-proof`。目录必须是新建或空的。
- `--view FILE` 对 `lemmas.mmd` 和 `proof.mmd` 应用通俗英文视图模块。
- `--tactics` 为 Lean 作者把原始 Lean 策略行加回 `proof.mmd` 方框内。不带它时，方框显示断言、新增局部假设、调用的引理和证明结果，`report.md` 则保留完整假设和策略脚本。
- `--config` 仅适用于 TLA+ 规格，对 `.lean` 输入以退出码 2 结束。
- 工具链查找先检查 `LEAN_SYSROOT`，再从包根目录起检查 `PATH` 上的 `lean` 和 `lake`，最后检查为 `v4.34.1` 固定的 `mise` `http:lean` 安装。每个解析到的二进制都必须报告 `v4.34.1`；其他任何固定版本或二进制版本以退出码 2 结束。
- 交互式运行会就地调用 `lake setup-file`，写入被 gitignore 的 `.lake/` 目录，包没有 `lake-manifest.json` 时还可能创建它。测试把包复制到临时目录，保持检出干净。

<a id="tla-workflow"></a>

## TLA+ 工作流

<a id="write-the-spec"></a>

### 编写规格

- 操作者同意的每条规则都写成 INVARIANT。规则可以涉及屏幕、结果、存储值或消息。如果模型没有表示某条规则的变量，就增加变量。绝不能削弱规则来使其成立。
- 把 `Next` 写成动作的析取，例如 `YouPressPlay \/ YouPressStop`。否则 TLC 会将每一步都命名为 `Next`。
- 没有出边的状态会违反 `NoDeadlock`，即使它是正确的终止状态。已有 INVARIANT 或 PROPERTY 使用该名称时，规则名改为 `CHECK_DEADLOCK`。向 `Next` 增加一个仅在终止状态成立、且不改变任何值的动作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 中给它标签。

<a id="pick-the-tla-chart"></a>

### 选择 TLA+ 图表

需要判断的工作由你完成：每个状态和箭头的措辞、阶段及其颜色、标题，以及面向操作者的报告。将这些工作放进 view 模块，用 `--view` 提供。

为了展示操作者的语言，view 导出 `state(vars)`。`state()` 返回值决定图表形式：

- 字符串生成扁平图：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 数组生成父级状态：`export const state = (v) => v.main.split(".");`
- 对象为每个键生成一个并行区域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

给状态使用操作者可见或关心的标签，例如“正在付款”或“已持有租约，等待写入”。标签不使用变量名。在 `vars` 中，TLA+ 序列是键从 1 开始的对象，因此 `v.pc[1]` 对应 `pc[1]`；集合是数组。

view 还可以导出 `step(action, from, to)`。它接收 TLC 动作名及步骤前后的值，返回箭头标签。每个步骤标签都按操作者看到的发生过程来写，例如“你按下播放”或“连接失败”。不要使用代码或 TLA+ 动作名称。在图上以相同方式结束的两个动作使用同一标签，从而共享一条箭头。

某步骤仅在部分条件下发生时，以操作者的语言在标签末尾用方括号注明条件，例如 `you press play [while the file loads]`（你按下播放［文件仍在加载时］）。区域图中，命令会用其他区域的标签语言，把这些区域上的条件写在箭头上，例如 `[when Offline]`（离线时）。你写的方括号会替代它，导致同一状态发出的两条箭头可能看起来一样。因此在区域图中，不要为另一区域上的条件写方括号。如果某个未在标签中显示的值决定步骤去向，就在标签中写出结果，例如“读取名单失败”。

view 还可导出：

- `group(vars)`：返回阶段名。每个图表状态采用所属组的颜色。一个图表状态背后若包含不同组的模型状态，它就不着色。
- `colors`：为每个组名指定颜色 class。
- `title`：图表顶部显示的字符串。

命令对每个模型状态最多调用一次 `state()`、一次 `group()`，对每个步骤最多调用一次 `step()`。图表和报告共同使用这些结果。每个函数都只依赖自身参数。

图表不会绘制起点和终点标签相同的步骤。操作者必须看到这一步时，拆分标签。

尽量控制在约 20 条或更少箭头，因为更繁忙的图难以阅读。先让 `state()` 返回更粗粒度的标签。行为相同的值用同一标签，省略操作者不需要的细节，例如返回时不改变任何内容的进行中调用。保留缺陷路径的每个状态，以及每个标记。合并把 `breaks` 状态变为 `mayBreak` 时，会掩盖规则在哪被违反。不要合并违反不同规则的两个状态，否则操作者看不出哪条规则在哪失效。如果图仍过于繁忙，让 `step()` 对操作者不需要的步骤返回 `null`，例如每个状态都有的重置，或箭头信息与其他箭头重复的步骤。隐藏步骤时遵守：

- 保持每个图表状态都能从起始状态沿箭头到达。
- 模型中有出边步骤的每个图表状态，至少保留一条出边。
- 一条箭头对应的所有步骤要么全部隐藏，要么全部保留。只隐藏其中一部分，会缩小它的条件。
- 交接时说明图表隐藏了哪些步骤。

<a id="read-the-tla-report"></a>

### 阅读 TLA+ 报告

- 图中违反规则的状态使用 `breaks` class。如果背后仅部分模型状态违反规则，则使用 `mayBreak`。图例说明每种标记涉及哪些规则。两条规则被违反时，两者会写在一个标记上，因此交接时要说明哪个状态违反哪条规则。区域图中，如果包含某区域状态的每种区域状态组合都可能违反规则，该状态会得到标记。如果某组合可能违反规则、但组合中没有状态已有标记，则给该组合的每个状态都加标记。
- TLC 会继续探索违反规则的状态之后，因此图会显示缺陷之后的状态。
- 由于 TLC 会越过缺陷继续探索，无状态数量限制的模型可能无限运行。保持常量较小，或增加 CONSTRAINT。
- 使用 VIEW 或 SYMMETRY 时，TLC 将其视为相同的状态只计一次，图也绘制该单一状态。箭头可能指向它，而非该步骤真正到达的状态；报告会说明这一点。
- TLC 会检查越过 CONSTRAINT 或 ACTION_CONSTRAINT 的每个状态中的规则，但不会探索该状态，也不检查它是否死锁。当某规则的 TLC 最短路径在这种状态结束时，图会绘出该状态，报告给出路径。图不绘制越界的其他状态。这种状态中的死锁不会显示。TLC 也会检查被 ACTION_CONSTRAINT 排除的每步之后的规则，即使通过其他方式已到达下一状态。当某规则的 TLC 最短路径以这样的步骤结束时，图会绘出该步。
- 命令以原配置、一个工作者运行 TLC 检查规则。某条规则被违反时，移除它并再次运行 TLC，直到没有规则被违反。首次违规之后，每次运行在 100,000 个不同状态处停止，避免大型模型无限运行。达到该边界或因错误停止时，报告在 “Rules not checked”（未检查规则）下列出尚未检查的规则，图不标记它们。未检查规则可能成立，也可能被违反。要检查它，从配置移除已违反的规则，或缩小模型。状态边界会增加一个模块，改变 TLC 的变量顺序，因此对于性质，TLC 可能发现与无边界运行不同的反例。
- `tlc.out` 是 TLC 使用原配置打印的输出。如果图未显示某条违规规则的缺陷路径，`tlc-RULE.out` 是找到该路径那次运行的 TLC 输出。TLC 重复首条警告时，普通 TLC 打印两次，`tlc.out` 却只显示一次，因为 TLC 从本命令读取的输出中省略了第二份。只有 Java 使用 `-XX:+UseParallelGC` 时才会如此；否则 TLC 首条警告是建议传入该参数，并且只打印一次。

<a id="lean-4-workflow"></a>

## Lean 4 工作流

一条命令对 `FILE.lean` 做一次 elaboration（精化），最多向 `--out` 写入四个文件：

- `lemmas.mmd`：视角一定理依赖流程图（`flowchart TD`），上限 60 个节点。默认每个引理在短名上方以文档字符串摘要开头（按词或子句边界截断），图例注明 `Arrows mean uses`（箭头表示使用）。实线边只穿过编译器辅助声明。虚线 `via def` 边穿过用户定义、opaque 声明或归纳类型。粗线边追踪最短未证明路径。
- `proof.mmd`：视角二证明树（`flowchart TD`），在定理有策略步骤时写入，上限 40 个块。默认方框省略类型与绑定器前导部分、省略原始策略脚本、把标准 Lean 分支标签（`mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true`、`false`）译为通俗英文、去除嵌套拆分中重复的父级前缀（如 `mp.`），并显示断言、新增局部假设、调用的引理和结果（`Proven`、`Unproven gap (sorry)`、`Failing step`、`Depends on unproven gap`）。传入 `--tactics` 可在方框内显示原始策略行。
- `report.md`：审计结论、最短未证明路径、完整公理列表、每块未截断的假设、目标和策略脚本、引理陈述，以及限定于目标定理的 Lean 诊断。
- `facts.json`：由 `scripts/lean/Extract.lean` 写入的带版本 JSON（`format: 1`）。

<a id="write-a-lean---view-for-non-math-readers"></a>

### 为非数学背景读者编写 Lean `--view`

对于不是 Lean 作者的操作者，以通俗英文的 `lemmas.mmd` 图为主，把 `proof.mmd` 作为可选的深入查看。把通俗英文的标题、断言摘要、组名和分支描述放进 `--view FILE` 模块：

- `title`：字符串，或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)`：返回通俗英文字符串、`{ label, group?, hide? }`、`null`（隐藏干净的底层辅助引理）或 `undefined`。
- `group(info)`：返回通俗英文子图标题（替代原始模块名）、`null` 或 `undefined`。
- `branch(info)`：为证明树节点返回通俗英文字符串或 `{ label, detail? }`。`info` 携带稳定的 `id`（`"root"`、`"root.0"`、……）、`goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。当 `times > 1` 折叠了目标不同的分支时，`info.goal` 为 `""`，`info.newHyps` 为空。
- `caseLabel(tag, info)`：为拆分分支返回通俗英文边标签，或 `undefined`。

编译器强制执行的健全性规则：

- 视图绝不能隐藏目标定理、任何带 `sorry` 的节点、任何带失败步骤的节点、任何自定义公理、任何原生计算节点，或任何依赖未证明缺口或公理的引理。试图隐藏会以退出码 2 结束。
- 视图绝不能改变信任类别，或把未证明分支变绿。状态 class、红色或琥珀色形状、粗线边和信任徽章始终来自 Lean 事实。
- 视图隐藏干净的支撑引理时，编译器会跨过它桥接传递依赖边，保留全部公理使 `checkAxioms` 仍与 `Lean.collectAxioms` 一致，并在图例和 `report.md` 中注明隐藏数量。交接时说明视图隐藏了哪些支撑引理。

<a id="exit-codes-and-trust-boundary"></a>

### 退出码与信任边界

- 退出 `0`：至多依赖 `propext`、`Classical.choice` 和 `Quot.sound` 的封闭证明。
- 退出 `1`：审计发现（`sorry`、目标定理中的失败步骤、未闭合目标、未经检查的原生代码如 `native_decide` 或 `Lean.ofReduceBool`，或自定义公理）。
- 退出 `2`：参数无效、`--view` 导出错误或违反健全性规则、不支持的 Lean 固定版本、带 `module` 头的文件、定理缺失或有歧义，或硬性不变量失败（`checkAxioms` 或 `checkTree`）。
- 退出 `130` 或 `143`：`SIGINT` 或 `SIGTERM` 停止了运行，终止工作者进程组，且未写入任何内容。

由于策略提取会对包代码做 elaboration（精化），Lean 图表用于解释证明，不能替代独立构建或公理验证门禁。

<a id="show-the-chart"></a>

## 展示图表

以 `mermaid` 代码块向操作者展示 `chart.mmd`（TLA+），或 `lemmas.mmd`（面向非数学背景读者时优先）和 `proof.mmd`（Lean 4）。TLA+ 的图表预算为 500 个状态，以 TLC 原配置计数为准。超过后，图只绘出到达违规规则的路径；若没有规则被违反，命令不会写入 `chart.mmd`。它仍检查每条规则，报告给出状态数量和每条缺陷路径。要查看完整图，缩小模型。

用 Pele 渲染图表。操作者要求图片，或图过大而难以阅读文本时，遵循 `references/render.md`。除非操作者要求，否则不要使用其他渲染器。

<a id="hand-off"></a>

## 交接

将每份图表及 Mermaid 文本交给必须作决定的操作者。TLA+ 每个缺陷增加一行：规则、操作者对规则的表述，以及报告中的路径编号。说明模型未包含什么。Lean 4 以通俗英文引理图为主，把 `proof.mmd` 作为可选的深入查看，列出 `report.md` 中的每条未证明路径和退出结论，并注明 `--view` 隐藏的支撑引理。给出重新生成文件的命令，使用新的 `--out` 目录。

TLA+ 模型描述代码时，在真实代码上以测试或实际复现逐步重放每条缺陷路径，每个动作一步。如果缺陷未出现，先认为模型有误，直到证明不是如此。
