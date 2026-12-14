# prompt-optimizer

把零散想法、口语需求或一段旧提示词，整理成一份可以直接复制使用的模型指令。也可以带着错误输出修提示词，或将指令迁移到另一个模型。默认用中文，原任务留给收到提示词的模型执行。

## 试一下

```text
$prompt-optimizer 给我一句提示词。我想把我附的订单表按月算实收，退款不算，缺金额不能当零。只留月份、实收金额两列。
```

一次可能的输出

```text
仅依据随附的订单表，排除退款订单，按月汇总实际到账金额，缺失金额不得视为零，结果只输出“月份”和“实收金额”两列。
```

## 安装到当前项目

在项目根目录运行以下命令，确保目标目录还不存在。

```sh
git clone --depth 1 https://github.com/Haoshudi/prompt-optimizer.git .agents/skills/prompt-optimizer
```

也可以[下载 ZIP](https://github.com/Haoshudi/prompt-optimizer/archive/refs/heads/main.zip)，解压后将目录重命名为 `prompt-optimizer`，放入项目的 `.agents/skills/`。确认主文件位于 `.agents/skills/prompt-optimizer/SKILL.md`，然后在该项目中打开 Codex，用 `$prompt-optimizer` 加上需求调用。参见 [Codex Skills 文档](https://developers.openai.com/codex/skills/)。

## 什么时候会展开流程

| 模式 | 典型任务 | 生成内容 |
| --- | --- | --- |
| Quick | 一句提问、压缩、改格式 | 只保留动作、对象、必要限制和结果形式 |
| Standard | 科研验证、修改代码、写作 | 写清输入、边界、交付物与验收方法 |
| Advanced / AFP | 分阶段核证、审批、可恢复的工作流 | 区分固定规则与本次输入，按依赖组织阶段、异常处理和终点 |

明确只要一句就保持简短。只改某一条时保留其余条款。遇到无法从上下文解决、且会改变任务的关键歧义时，最多问一个问题。

## 已有提示词怎么改

| 你碰到的问题 | 可以直接这样问 |
| --- | --- |
| 结果不能被程序读取 | `$prompt-optimizer 我的指令是“读发货单提取编号和数量”。模型会吞掉订单号前导零，空数量也变成零。下游只接受 JSON，字段 order_id 和 qty，数量缺失要用 null。帮我修，别改接口。` |
| 本周要用，以后还要复用 | `$prompt-optimizer 每周给主管写一句会员环比。本周 8 人，上周 0 人，帮我做成可重复用的提示词。` |
| 换到离线模型 | `$prompt-optimizer 把“读共享盘里两份报价，选便宜的”改成离线模型能用的指令。我会依次粘贴两份报价，只看含税总价。` |
| 只想找问题 | `$prompt-optimizer 只评审不改写。帮我找出这段指令里相互矛盾的条件，按影响排序。` |

对“本周要用”的例子，成稿会把 0 和 8 放进可替换的输入区。下周只改这两个值，计算规则不需要跟着改。示例数据与实际输入分开处理。

## 科研叙事

“把课题的故事讲清楚”通常指解释研究动机与论证关系。技能会区分受众、文体和阅读难度，帮助用户把背景和具体挑战引向同行进展、研究缺口、研究方法及可检验的贡献。明确要求儿童科普时，保留指定受众和类比。

- [主指令](SKILL.md) · [领域策略](references/domains.md) · [工作流选择](references/workflows.md)
- [语义辨析与科研叙事](references/academic-narrative.md) · [资料提炼](references/principles.md)
- [五类优化前后对比](tests/cases.md) · [交互边界](tests/boundaries.md) · [科研与跨领域回归](tests/academic-narrative.md)
- [针对性优化](references/optimization.md) · [接口与迁移测试](tests/optimization.md)
- [验证说明](REPORT.md) · [公开技能来源及取舍](references/upstream.md)
