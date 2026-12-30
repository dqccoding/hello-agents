# 实战：ELIZA 跑通与验尸报告

> 2026-12-30，code/chapter2/ELIZA.py，纯标准库（re+random），无需 API key。

## 测试对话设计（每句一颗子弹）

| 输入 | 回应 | 命中的局限 |
|---|---|---|
| I am feeling sad today | How long have you been feeling sad today? | （正常） |
| I am not happy | Did you come to me because you are not happy? | **否定盲区**：not happy 被当字符串照收 |
| My name is Tom | Let's change focus... Tell me about your family. | **规则盲区**：无姓名规则→通配兜底 |
| What is my name? | Can you elaborate on that? | **无记忆**：三秒前的 Tom 立刻忘了 |
| My mother always says I am lazy | How long have you been lazy? | **规则冲突靠撞大运**：同时命中 I am 和 mother，字典顺序先到先得 |

## 两个深一层的心得

1. **模板弹性=理解假象的机制**（ELIZA 效应核心）："Did you come to me because you are not happy?" 居然语法通顺——不是它懂了，是模板像宽松的衣服什么身材都套得进去。1966 年用户与今天部分 ChatGPT 用户被同一件衣服骗到。
2. **教程与代码的出入**：2.2.2 讲"关键词优先级"机制，简化代码实为字典遍历顺序冒充——真 ELIZA 有显式优先级表。发现"教程说的"和"代码做的"有出入是高价值阅读时刻。

## 与旅行助手对照（60 年差距的本质）

| 维度 | ELIZA | 旅行助手 |
|---|---|---|
| 理解 | 正则匹配字符串 | 语义理解 |
| 记忆 | 无状态 | prompt_history 全程携带 |
| 行动 | 只会回话 | 调真工具 |
| 失败处理 | 概念不存在 | 重试+优雅降级 |
| 知识来源 | 8 条手写规则 | 万亿文本预训练 |

差距不在"更会聊天"（只提问不回答至今仍是好策略），而在**理解+记忆+行动**三件套——对应接力表最后两棒的跨越。

## 运行命令

```bash
cd code/chapter2 && python3 ELIZA.py           # 交互式
printf "I am sad\nquit\n" | python3 ELIZA.py   # 管道喂话（脚本化测试）
```
