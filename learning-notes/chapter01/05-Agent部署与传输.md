# Agent 的部署架构与传输协议

> 以 Java Web（jar + 服务器 + Nginx）为锚点的工程对照。

## 部署：Agent = 换了芯的后端服务

| Java Web | Agent 世界 |
|---|---|
| Spring Boot jar | Python（FastAPI/Flask）打包，主流 Docker 镜像 |
| Tomcat | uvicorn / gunicorn |
| Nginx 反代 | 还是 Nginx/网关（**要支持 SSE/WebSocket**） |
| Controller | **Agent Loop**：调 LLM → 解析 → 调工具 → 观察 → 再调 LLM |
| MySQL | MySQL + 向量库（记忆） |
| Session 外置 Redis | 对话历史外置 Redis/DB（同一思路） |
| 下游微服务 | **LLM API + 工具服务（MCP）** |

```
用户 → Nginx/网关（SSE）→ Agent 服务（Docker）
                         ├─ Agent Loop
                         ├─→ LLM API（又慢又贵的"超级数据库"）
                         ├─→ 工具服务 MCP（第十章）
                         ├─→ 向量库/记忆（第八章）
                         └─→ MySQL
```

## 三个本质差异（逼你改架构习惯）

1. **请求毫秒变分钟**：同步等返回死路 → **流式 SSE**（打字机不是炫技是被逼的）或**异步任务**（task_id + 轮询/Webhook，= MQ 玩法）
2. **无状态变有状态**：第 3 轮请求必须带前 2 轮上下文 → 状态外置，任何实例都能"捞回"会话续上，实例仍可无状态扩
3. **算力大头不在你机器**：烧的是 LLM 供应商 GPU，你的服务只做"编排"（orchestrator）→ **限流是防破产不是防雪崩**（按用户配额、按会话设预算）

生产化三件新功课：观测（Trace 每步 Thought/Action/Observation）、护栏（agent 执行代码，权限严一个量级）、评估（十二章）。

**非典型形态**：CLI 本地 agent（Claude Code/ZCode——跑在用户机器，工具=shell+文件系统，无"部署"概念）；平台托管（Dify/Coze，第五章）。

## 传输：SSE vs WebSocket

**选型判据：通信形状。** LLM 对话 = "用户说一句 → agent 滥滔滔一大段" = 天然单向为主 → SSE。

| | SSE | WebSocket |
|---|---|---|
| 方向 | 单向（服务器推） | 全双工，双方随时开口 |
| 本质 | 赖着不关的 HTTP 响应（`text/event-stream`） | 先 HTTP 握手（`Upgrade` → **101 Switching Protocols**）后换帧协议 |
| 基础设施 | Nginx/CDN 天然认识，零改动 | 要配 Upgrade 转发、调超时，全家桶动手术 |
| 保活/重连 | EventSource 自带重连 | 心跳 ping/pong 自己发，重连自己写 |
| 何时用 | 文字 chat、流式输出 | **语音 agent（用户打断）、多智能体操控台、协作编辑** |

- 轮次之间不需要长连接：新一轮 = 新 HTTP 请求 = 新 SSE 流；状态在服务端外置，连接随手断
- 帧协议：2-14 字节小头、文本/二进制、分片
- Java 对照：`@ServerEndpoint`/Spring WebSocketHandler；几万长连接要 NIO/Netty（BIO 一连接一线程会爆）；多实例要 Redis pub/sub 广播（用户 A 在实例 1、B 在实例 2）
- OpenAI Realtime API（实时语音）就是 WebSocket

**口诀：单向流选 SSE（白嫖 HTTP 设施），真双向才上 WS；省的协议开销值不值多扛的运维，就是选型全部。**
