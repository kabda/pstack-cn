<a id="opening-a-pr"></a>

### 创建 PR

在其他每份操作手册末尾调用。

从主干派生的 Git 工作树中开展工作，无关工作不放入其中。rebase 成小而可落地的提交。提交前对 diff 运行 `cursor-team-kit` 的 `/deslop`。

标题：`type(scope): subject`，有真实符号承载变化时点名它。正文：40 行以内的一分钟简报，按以下顺序使用这些 `##` 标题，空章节省略：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写审查者原本会追问的已拒绝方案）、`## Blast Radius`、`## Verification`。

后续 PR 按基线分支堆叠。以就绪状态创建 PR，通过运行环境的 PR 工具并设 `draft: false`。没有该工具时，用不带 `--draft` 的 `gh pr create`；Origin CLI 能解析仓库时用 `origin pr create --status open`。创建 PR 不启动 babysit。
