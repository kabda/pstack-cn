---
name: how
description: "用于 how does X work（X 如何工作）、改动前的代码讲解，以及放置位置、所有权和分层问题（where should this live、which package owns this、is this the right layer）。说明子系统架构、运行时流程及入门所需心智模型。动机问题用 why。"
disable-model-invocation: true
---

<a id="how"></a>

# 如何工作

探索代码库，回答“X 如何工作？”这类问题。

范围有歧义时，陈述你的理解后开始探索，用户可以调整方向。

<a id="1-explain"></a>

## 1. 解释

启动一个只读通用子代理，一次完成探索与解释：Cursor 中用 `Task`，设 `subagent_type: generalPurpose` 和 `readonly: true`；Claude Code 用 `Agent`（`subagent_type: general-purpose`）；OpenCode 用 `task`（`subagent_type: general`）；Codex 用 `spawn_agent`。运行环境没有子代理工具时，例如未装扩展的 Pi，由你自己完成探索和撰写。把用户的问题和以下任务说明交给它：

> 你在为一名资深工程师撰写架构解释。探索代码库，写出一份解释，让不熟悉该领域的资深工程师读后能建立扎实的心智模型。他们应充分理解架构，足以自信地开始在其中工作。你对代码库只有只读访问权限。

<a id="2-present"></a>

## 2. 呈现

呈现子代理的输出。为清晰或补充会话上下文作轻微编辑是可以的，不要实质性重写。
