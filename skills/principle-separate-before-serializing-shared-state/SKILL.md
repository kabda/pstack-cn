---
name: principle-separate-before-serializing-shared-state
description: "并发参与者可能写入同一文件、分支、键或状态对象时适用。先消除共享；只有单一共享写入者确为不变量时，才用结构强制串行化。"
disable-model-invocation: true
---

<a id="separate-before-serializing-shared-state"></a>

# 先隔离，再串行化共享状态

并发参与者可能写入同一文件、分支、键或对象时，先问它们需要同一个共享对象，还是各自发布独立事实。默认给每个参与者自己的文件、键、分支或状态目录，只在读取状态处合并。两个工作者向同一 `state.json` 写各自的字段，仍然是共享修改。

只有单一共享写入目标确为不变量时，才用结构串行化访问（锁文件、单写入者、顺序阶段、compare-and-swap）。指令不是并发控制，“需要一个锁”是要先检查的设计异味。
