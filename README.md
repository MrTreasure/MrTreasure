<div align="center">

# Hi, I'm 骏良

**Agent Engineer · Vibe Coding · Developer Tools**

Building agents that turn ideas into working applications.

[简历 / Resume](https://resume.mrtreasure.cc/) · [Email](mailto:treasurewmj@foxmail.com)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Pi](https://img.shields.io/badge/Pi-6C5CE7?style=flat-square)

</div>

## About me

我是骏良，目前在 **蚂蚁集团 · 支付宝体验技术部**从事 Agent 工程，参与 **QMuse · AI 应用创作与发布平台**建设。从前端与业务架构走向 Agent 工程，我关注如何把自然语言需求变成可运行、可迭代、可发布的产品。

- **Agent orchestration** — Pi / pi-agent-core、Plan Mode 与 Tool Calling；重构 LangGraph 核心链路，定制上下文压缩与 interrupt 中断协议，兼顾执行效率和原有项目无感升级。
- **Sandbox & Harness** — 环境初始化、隔离执行、状态保持、资源回收与 Workspace LRU 调度。
- **Vibe Coding** — 生成原生代码，支持 Web、H5、PPT 和小程序；独立负责基于 Taro 的微信 / 支付宝小程序生成与提审链路。
- **Reliability & observability** — 关注首 Token 响应、执行性能、纠错效果与 Token 消耗，让工程优化有据可查。

也喜欢把真实需求做成工具：文档处理工作流、浏览器里的编程 Agent 工作台，以及战争雷霆玩家工具。

## Selected projects

| Project | Key engineering |
| --- | --- |
| QMuse · AI 应用创作与发布平台 | **Pi 架构重构与 Agent 执行基础设施**：使用 Pi 架构重构原 LangGraph 核心链路，有效减少工具调用次数与 Token 消耗；基于 pi-agent-core 重新定制上下文压缩与 interrupt 中断协议，支持原 LangGraph 项目无感升级。同时建设沙箱 / Harness、Workspace LRU 调度与运行观测，并基于 Taro 打通双端小程序生成与提审。 |
| [文档 Agent 工作台](https://github.com/MrTreasure/document-agent-workbench) | **可追溯的 AI 数据流水线**：将文档处理拆为可观测的工作流节点，通过来源校验、持久缓存与节点事件追踪输入输出；结合翻译和语境词义处理生成结构化学习数据，以 JSONL 导出与无密钥离线演示支持复现。 |
| [CloudCLI · NAS 扩展](https://github.com/MrTreasure/cloudcli) | **编程 Agent 的会话接入与调度**：基于开源 CloudCLI / Claude Code UI 扩展 NAS 自托管能力，接入 Codex 原生会话协议；结合持久队列与运行中输入追加机制，协调多轮对话、任务执行和会话恢复。 |
| [战争雷霆研发工作台](https://github.com/MrTreasure/war-thunder-workbench) | **官方 API 整合与 AI 决策分析**：整合官方 API 接口及游戏数据，将玩家战绩与载具研发信息关联分析；使用 AI 提炼玩家人群画像、识别玩法偏好与能力特点，结合当前研发进度给出针对性的载具选择与研发路线建议。 |

## Experience

- **2020.10 — 至今 · 蚂蚁集团** — Agent 工程、业务架构与前端架构；目前专注 QMuse 的 Agent 核心能力和运行基础设施。
- **2018.09 — 2020.10 · 阿里本地生活** — 中后台工程、可视化报表与大数据筛选平台。

## Languages & tools

**Engineering:** TypeScript · JavaScript · Go · Node.js · React · Vue · Taro  
**Agent systems:** LangChain · Pi · LangGraph · Tool Calling · RAG · Skills · Context Management  
**Delivery:** Docker · Nginx · PostgreSQL · Cloudflare

---

我关心 Agent 能否持续、稳定地产出可用结果。更多经历与项目细节见 [个人简历](https://resume.mrtreasure.cc/)。
