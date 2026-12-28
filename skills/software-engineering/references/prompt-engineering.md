# 提示词与 Agent 行为设计

来自对 Anthropic、OpenAI、DeepSeek 官方文档与 DeepSeek Harness 工具设计说明的整理，以及 PM Bot 摄像头目录查询案例。只保留能改变决策的判断与清单，不记录完整案例。

## 先定位失败在哪一层

拿到真实失败样本和工具轨迹，再判断该改什么：

1. **成功标准与评测**：怎么算成功？有没有覆盖真实表达和保留集？
2. **上下文与数据**：模型是否拿到了完成任务所需的最小事实？
3. **工具契约**：参数是否在逼模型猜业务结构？空结果/歧义时有没有可纠偏的返回？
4. **提示词 / few-shot**：领域概念和规则是否清楚？示例是否教了可迁移的模式？
5. **反馈回路**：失败后模型能否拿到候选，继续查询或向用户确认？
6. **权限与执行**：最终匹配、写入和权限是否由服务端把关？

提示词不是所有失败的解药。先改上下文、工具契约或代码，有时比改文案更直接。

## 设计提示词

- **先写领域概念，再给例子。** 说清对象、层级、字段含义与边界；模型不知道数据模型时，再多示例也只是在猜。
- **few-shot 教模式，不教别名表。** 2～4 个覆盖不同结构的正例，加 1～2 个反例；反例要覆盖“过度拆分”和歧义。不要把全部项目名/别名写进提示词。
- **工具描述也是提示词。** 参数语义、格式、示例和边界放在工具/参数描述附近；系统提示词只留跨工具的简短原则；每条事实只说一次。
- **示例不是测试集。** 用示例之外的表达做保留集；Anthropic 和 OpenAI 的提示词文档都建议用评测集验证示例效果，而不是只看例子里那几句好不好用。
- **启发式优先于规定动作。** 规则说明目的和边界，让模型在没见过的场景里也能判断；不要把某个案例的拆法写成所有情况都必须遵守的口令。
- **给够上下文，但不要倒全量数据。** 返回有界摘要、相关候选和继续查询的路径；省略/截断要显式标记。
- **动态事实走运行时上下文。** 日期、用户状态、目录快照放在动态区；稳定指令放前面，便于提供方缓存。

## 工具与反馈契约

- 模型输出是查询提示，不是事实或授权。确定性匹配、权限过滤与歧义处理放在服务端；多项目重名不静默合并、不替用户选择。
- 区分 `no_match`（筛选未匹配）、`ambiguous`（多个候选）、`empty_permission`（无可见数据）与目录本身为空。不要把“未匹配”说成“不存在”。
- 空结果/歧义时返回：状态、已解析范围（如有）、可见总量、有界候选（项目/区域/摄像头）和下一步提示；前端给候选与“查看全部/清除范围”，不要锁死空范围。
- 模型可以先传用户原话，服务端做通用解析/归一化；不要为覆盖所有情况枚举别名或拆分规则。
- 先用小改动验证：领域概念 + few-shot + 空结果候选；评测仍失败，再加中文数字/繁简归一化、通用“项目前缀 + 区域后缀”拆分或别名数据。
- **UI 不是查询的副作用。** 可能需要多步探索、纠错或出现空结果的工具只返回数据；要展示组件时用独立的显式渲染动作，只对已确认且有结果的视图渲染；未匹配、歧义、空可见目录不渲染兜底卡片，返回候选并让模型提问。界面边界见[生成式 UI 与工具驱动组件](generative-ui.md)。

## few-shot 示例骨架（替换为实际领域）

```text
摄像头目录分两层：
- project：项目/园区名称，可能带编号，例如“啟航1331”。
- location：项目内的区域、楼栋、楼层、门岗或摄像头名称，例如“1區”“北门”“1_10_1F_01”。

用户可能把“项目简称 + 区域”连写：
✅ “启航1区有哪些摄像头？” → project="启航", location="1区"
✅ “啟航1331 1區有哪些摄像头？” → project="啟航1331", location="1區"
✅ “啟航1331 有哪些摄像头？” → project="啟航1331", location=""
❌ “启航1区” → project="启航1区", location=""
❌ “啟航1331” → project="启航", location="1331"

只说了“1区”而不知道属于哪个项目，或不确定怎么拆时：
留空不确定的参数，先查看目录或向用户确认，不要猜。
```

（示例里 `project="启航"` 能生效，是因为当前服务端对项目名做子串匹配；改成规范名精确匹配时，先取目录中的规范名。）

## 评测清单

- **拆分正确率**：项目/区域是否落到实际目录范围。
- **假“没有”率**：空结果是否被说成“不存在”。
- **歧义处理**：跨项目重名时给候选，而不是合并或猜选。
- **工具调用次数与延迟**：提示词改动有没有引入多余轮次。
- **保留集**：简称、连写、繁体、空格、摄像头代号、纯项目名带数字、不存在的范围；再留几条示例之外的新表达验证泛化。
- 解析器/规则用合成目录做确定性单测；模型行为用少量真实调用评测，记录模型、配置、输入与工具轨迹。

## 参考

- Anthropic：[Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) · [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- OpenAI：[Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) · [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- DeepSeek：[Tool Calls](https://api-docs.deepseek.com/zh-cn/guides/tool_calls/) · [Thinking Mode](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/)
- DeepSeek Harness：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)；本机 0.4.0-rc.1 的工具设计说明
