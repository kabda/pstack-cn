---
name: principle-type-system-discipline
description: "设计类型、审查函数签名，或使用任何静态类型语言编写代码时适用。让非法状态无法表达，为有语义的原始类型加品牌，在边界解析外部数据，穷尽变体，并从权威 schema 派生类型。"
disable-model-invocation: true
---

<a id="type-system-discipline"></a>

# 类型系统纪律

让编译器拒绝不可能状态、不匹配原始类型和未处理变体。

- **为有语义的原始类型加品牌。** 两个参数原始类型相同但含义不同，就给它们各自的类型。创建时校验一次。
- **外部数据在解析前都是无类型的。** JSON、RPC 载荷、CLI 参数、配置、环境变量、数据库行，都经过边界处返回类型化模型的解析函数。
- **从权威 schema 派生类型。** schema 文件拥有某种形态时，从它派生类型，而非手工编写并行类型。

TypeScript 语法见 **typescript-best-practices** 技能。
