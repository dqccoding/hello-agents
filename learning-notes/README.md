# Hello-Agents 学习笔记

> 跟随 Datawhale《Hello-Agents：从零开始构建智能体》的学习沉淀。
> 产物全部提交在 `learning` 分支；`main` 分支保持跟踪上游教程更新。

## 进度总览

| 章节 | 状态 | 笔记 |
|---|---|---|
| 第一章 初识智能体 | ✅ 完成（正文+习题2/3/6+代码实战） | [chapter01/](./chapter01/) |
| 第二章 智能体发展史 | ⏳ 待开始 | — |
| 第三章 大语言模型基础 | ⬜ | — |

第一章遗留：习题 1（四 case 分类）、习题 4（旅行助手改造）、习题 5（系统 1/2 场景）。

## 学习环境恢复指南（换电脑时看这里）

```bash
# 1. 克隆自己的 fork 并切到学习分支
git clone https://github.com/dqccoding/hello-agents.git
cd hello-agents && git switch learning

# 2. 重建 chapter1 运行环境
cd code/chapter1
python3 -m venv .venv
.venv/bin/pip install requests tavily-python openai python-dotenv

# 3. 重建 .env（密钥不入库，每台电脑都要单独填一次！）
#    需要四个值：API_KEY / BASE_URL / MODEL_ID（OpenAI 兼容网关）
#               TAVILY_API_KEY（app.tavily.com，免费 1000 次/月）

# 4. 试跑
.venv/bin/python run_first_agent.py
```

**铁律：`.env`（密钥）和 `.venv` 永远被 gitignore，绝不入库。**

## 与上游教程同步

```bash
git remote add upstream https://github.com/datawhalechina/hello-agents.git  # 一次性
git switch main && git pull upstream main
git switch learning && git rebase main   # 学习成果"长"在新版教程之上
```
