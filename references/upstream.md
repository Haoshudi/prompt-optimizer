# 公开提示词技能的选取与取舍

于 2026 年 12 月 14 日按具体技能检索，回到 GitHub 核对原始 SKILL.md 和仓库许可。下表链接固定到当时核对的文件版本。只吸收设计方法，规则和案例独立编写。无需安装表中的技能或运行其命令。

## 热度口径

采用 skills.sh 搜索接口中各条目的 `installs` 值，按技能归属和名称匹配。同名工具需要分开统计。查询覆盖[提示词工程模式](https://skills.sh/api/search?q=prompt-engineering-patterns&limit=100)、[提示词优化器](https://skills.sh/api/search?q=prompt-optimizer&limit=100)与[提示词安全评审](https://skills.sh/api/search?q=ai-prompt-engineering-safety-review&limit=100)。这些数字是查询时的快照，可能与详情页其他时段或缓存显示不同，不能当作活跃人数或质量排名。热门候选之外，保留一项同名对照和一项中文机制参考。仓库总星数不计入单项使用量。

| 原始技能 | 安装数快照 | 仓库许可 | 本项目采用的做法 |
| --- | ---: | --- | --- |
| [wshobson/agents · prompt-engineering-patterns](https://github.com/wshobson/agents/blob/511f8345cf42f84676e0ad56ddfdee33c90a666f/plugins/llm-application-dev/skills/prompt-engineering-patterns/SKILL.md) | [25,844](https://skills.sh/wshobson/agents/prompt-engineering-patterns) | MIT | 约束结构化输出，选取能揭示歧义的边界示例。对应 T、Y。 |
| [affaan-m/ECC · prompt-optimizer](https://github.com/affaan-m/ECC/blob/0765f7a2ca2bd5df214d3aa7ba7e7ac19db8b189/skills/prompt-optimizer/SKILL.md) | [15,881](https://skills.sh/affaan-m/ecc/prompt-optimizer) | MIT | 区分“优化代码”与“优化给编码工具的提示词”。只查与交付有直接关系的环境约束，不绑定特定工具链。对应 D、I、J。 |
| [github/awesome-copilot · ai-prompt-engineering-safety-review](https://github.com/github/awesome-copilot/blob/caab1f623bb68a330f294a11279597d7ae7be737/skills/ai-prompt-engineering-safety-review/SKILL.md) | [10,570](https://skills.sh/github/awesome-copilot/ai-prompt-engineering-safety-review) | MIT | 检查外部材料、敏感信息、工具权限和错误分支。对应 E、V。 |
| [getsentry/skills · prompt-optimizer](https://github.com/getsentry/skills/blob/c190d369bcbaa6cfdd95e9edfdba040506b4db76/skills/prompt-optimizer/SKILL.md) | [2,831](https://skills.sh/getsentry/skills/prompt-optimizer) | Apache-2.0 | 针对失败样本修订，分清提示词问题和工具、数据问题，用相同输入比较版本并留出新例。对应 T、W、X。 |
| [daymade/claude-code-skills · prompt-optimizer](https://github.com/daymade/claude-code-skills/blob/943df487653b6725a2021f2bfc29f53eb4602c1a/prompt-optimizer/SKILL.md) | [2,218](https://skills.sh/daymade/claude-code-skills/prompt-optimizer) | MIT | 将事件、状态与异常条件变成可验收动作。只在用户给出相应条件时使用。对应 Z。 |

## 补充对照

| 原始技能 | 安装数快照 | 仓库许可 | 为什么参考 |
| --- | ---: | --- | --- |
| [github/awesome-copilot · prompt-optimizer](https://github.com/github/awesome-copilot/blob/5e430cf05263f72116350461c09741c7969326a0/skills/prompt-optimizer/SKILL.md) | [626](https://skills.sh/github/awesome-copilot/prompt-optimizer) | MIT | 聊天指令可先约定接收材料，避免空白待填项。区分本次值与复用参数。对应 U、V、W。 |
| [Samuel-Shek/prompt-optimizer-skill · prompt-optimizer](https://github.com/Samuel-Shek/prompt-optimizer-skill/blob/6693d9f50562a87a6b0f9a0393854df4eccb8820/SKILL.md) | [14](https://skills.sh/samuel-shek/prompt-optimizer-skill/prompt-optimizer) | MIT | 区分优化请求、下游指令和背景数据，局部修订保留未撤销条件。对应 G、V、Y。 |

## 有意保留的差异

- 日常调用仍只给用户要求的产物，不强制评分、给多版、打印执行日志或要求公开思维链。
- 允许用户指定模板占位符和消息层级。只要用户已给本轮数据，就优先保证第一轮可用。稍后才有的材料可以由目标模型接收。
- 不根据关键词硬套行业框架，不给普通任务默认增加工具、搜索和多智能体。该进行对照试验的是技能维护阶段，日常调用只做低成本的内部检查。

可查看[针对性优化规则](optimization.md)、[回归样例 T–Z](../tests/optimization.md)及[验证记录](../REPORT.md)。
