---
name: unslop
description: 去除任何文字中暴露 AI 写作痕迹的表达。
disable-model-invocation: true
---

<a id="unslop"></a>

# 去除 AI 腔

编辑文字，移除 AI 写作模式。扫描下列模式再重写，保留含义，匹配预期语气。

规则编号是其他技能引用的稳定 ID。删除规则后保留编号空缺。

3. 不用不添加事实的尾部 "-ing" 短语（"highlighting..."、"ensuring..."）。
5. 不用含糊归因（"experts believe"）。明确指出来源，否则删除。
7. 不用 AI 常用词：additionally、crucial、delve、enhance、foster、landscape、pivotal、showcase、testament、underscore、vibrant。
8. 直接说 "is" 或 "has"，不用 "serves as"、"stands as"、"boasts"、"features"。
9. 不用“不仅是 X，更是 Y”。直接陈述观点。
10. 不要强凑三项。
11. 一个事物一个名称，重复使用。
12. X 与 Y 不在真实尺度上时，不用“从 X 到 Y”。
13. 不用长破折号（em dash）、短破折号（en dash）或冒充破折号的连字符，也不用括号替代。使用句号或逗号。
14. 冒号用在列表或示例前，绝不当句中连接符。
15. 不要把每个专名或缩略词都加粗。
16. 不用重复后文的加粗标签加冒号（“**性能：**性能得到提升……”）。以句号结束并补充新细节的加粗引导语没有问题。
17. 英文标题采用句首大写。
18. 不用装饰性 emoji。
19. 使用直引号。
20. 不用聊天机器人套话（“希望这有帮助！”“如果……请告诉我”）。
22. 不用赞美或附和开场。直接回应。
23. 删去填充。"In order to" 改为 "to"。删除 "it is important to note that"。
24. 最多一层保留语气："may"。
25. 不用空泛结论。写具体计划或事实。
26. 不用抽象隐喻名词：substrate、wedge、vector、nexus、primitive、harness、surface、scaffolding、paradigm、ratchet、north star、flywheel。使用具体词。
27. 说清它做什么，而非感觉如何。点明机制或数值。能原封不动放进另一个项目文档的句子，删除。
28. 一句一个意思。读者需要重读的句子要拆。
29. 主动语态。明确行动者，除非未知或不重要。
30. 删除副词或改用更有力的动词。给出数值。
31. 用平实词："use"，而非 "utilize" 或 "leverage"。
32. 有直白说法时，不用隐喻、警句、拟人化代码或比喻动词。
33. 使用带完整冠词和动词的句子，把箭头与缩略语写清楚。
