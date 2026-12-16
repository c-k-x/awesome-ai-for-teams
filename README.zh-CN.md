# Awesome AI for Teams

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)
[![c-k-x/awesome-ai-for-teams MCP server](https://glama.ai/mcp/servers/c-k-x/awesome-ai-for-teams/badges/score.svg)](https://glama.ai/mcp/servers/c-k-x/awesome-ai-for-teams)

[English](README.md) | 简体中文

**78 个 AI 工具，每个都核过它的仓库：它不肯做什么、代价多少、现在哪里有问题。**

多数「awesome AI」清单给你一个名字和一句介绍。够你找到工具，不够你选中工具。这里的每一条都写明**适用条件、不适用的情况、限制、许可条款和 open issue 编号**——依据是该项目的 README、源码树与 issue 列表，核实日期和来源都记着。

清单偏向团队一起用的方向（共享记忆、编程 Agent、任务交接、模型接入），因为在那里选错的代价最大。条目本身对个人开发者一样有用。

> **清单之外的补充：** [www.goodthingure.com](https://www.goodthingure.com/zh/) 上有每个工具的详情页，附 GitHub Star 数、许可条款、限制与 open issue 编号——78 个工具、29 组逐对比较、5 个分步场景。每页都写明适用条件、不适用的情况，以及核实依据。英文版内容相同。

> **在 AI 客户端里直接用：** 这个仓库同时是一个 MCP server，已发布到 npm 和
> [MCP 官方注册表](https://registry.modelcontextprotocol.io/?q=io.github.c-k-x%2Fawesome-ai-for-teams)。
> 在 Claude Desktop 或 Cursor 的配置里加上
> `{"command": "npx", "args": ["-y", "awesome-ai-for-teams"]}`，
> Agent 就能直接查询适用条件、限制、许可条款与 open issue 编号。详见 [mcp/README.md](mcp/README.md)。

## 从团队要解决的问题开始

| 团队需要做什么？ | 从这里查找 |
| --- | --- |
| 使用编程 Agent，并交接任务 | [助手与会话](#agent-助手会话与交接) · [任务委派](#任务委派与交付跟进) |
| 共享项目知识与工作方法 | [共享资料](#共享资料与助手) · [规则与经验](#共享规则与经验) |
| 在共同的 AI 工作区中协作 | [共享协作空间](#共享协作空间) |
| 把 AI 接到聊天与会议中 | [聊天与会议接入](#聊天与会议接入) |
| 管理模型接入与用量 | [模型接入](#模型接入) |
| 评估结果、排查运行问题 | [评估与观测](#评估观测与内容检查) |

每项说明具体用途和相关限制。简介依据官方资料转述，收录不代表实测或生产认证；顺序不代表排名。

清单维护者的选型笔记：[用 Backlog.md 交接编程任务](https://www.goodthingure.com/zh/articles/backlog-task-handoffs.html) · [用 Multica 委派与验收 Agent 工作](https://www.goodthingure.com/zh/articles/multica-agent-handoffs.html)。两篇均提供具体示例，并标明尚未验证的部分。

可以 Star 收藏，方便下次选工具时查阅，也欢迎[推荐资源或修正条目](CONTRIBUTING.zh-CN.md)。

## 目录

- [从团队要解决的问题开始](#从团队要解决的问题开始)
- [模型接入](#模型接入)
- [文档解析与资料准备](#文档解析与资料准备)
- [Agent 助手、会话与交接](#agent-助手会话与交接)
- [聊天与会议接入](#聊天与会议接入)
- [共享协作空间](#共享协作空间)
- [任务委派与交付跟进](#任务委派与交付跟进)
- [白板与视觉协作](#白板与视觉协作)
- [团队知识与工作方法共享](#团队知识与工作方法共享)
  - [共享资料与助手](#共享资料与助手)
  - [共享规则与经验](#共享规则与经验)
- [知识检索与记忆管理](#知识检索与记忆管理)
- [应用开发与流程编排](#应用开发与流程编排)
- [执行环境与托管运行](#执行环境与托管运行)
- [评估、观测与内容检查](#评估观测与内容检查)
- [协议与学习资源](#协议与学习资源)
  - [协议与协作约定](#协议与协作约定)
  - [实践指南](#实践指南)
  - [教程与研究](#教程与研究)
  - [更多资源索引](#更多资源索引)
- [贡献](#贡献)
- [许可](#许可)

## 模型接入

统一多家模型的调用入口、路由和使用管理，或沿用云平台的模型服务。

- [AIHelms](https://github.com/beizhu-1209/AIHelms) - 组织按人/部门/项目管理模型额度和技能审批；GPL 与商业许可并行，A2A 协作仍在规划中。
- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) - 在 AWS 账户中接入托管基础模型与知识库，复用云平台的资源和访问管理。
- [Bifrost](https://github.com/maximhq/bifrost) - 通过统一网关接入多家模型，集中配置备用路由、负载分配和调用日志；集群与部分治理能力属于企业版。
- [Gemini Enterprise Agent Platform (Vertex AI)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/vertex-ai-name-changes) - 在 Google Cloud 中管理模型接入、部署和 Agent 运行；原 Vertex AI 平台的现行名称。
- [Helicone](https://docs.helicone.ai/getting-started/quick-start) - 通过网关或异步日志集中观察模型调用与用量，网关路线还能参与路由和请求控制。
- [Higress](https://github.com/higress-group/higress) - 统一管理团队的模型 API 与 MCP 工具入口，集中配置鉴权、限流、调用日志和观测，供不同项目复用。
- [LiteLLM](https://github.com/BerriAI/litellm) - 通过 SDK 或代理统一接入多家模型服务，并在代理中管理应用密钥、路由和用量。
- [MCPHub](https://github.com/samanhappy/mcphub) - 团队集中连接工具，按用户提供凭据和可见范围，统一日志与健康管理。
- [MCPJungle](https://github.com/mcpjungle/MCPJungle) - 团队集中注册工具，并按客户端分配可访问服务器；OAuth flow 尚未完成。
- [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry) - 在 Azure 中按项目组织模型、Agent、工具与评估资产，接入托管运行和观测能力。
- [Obot](https://github.com/obot-platform/obot) - 团队统一模型/MCP/skills分发及使用治理，无需同一AI客户端；设备侧与服务端审计需部署对应组件。
- [OpenRouter](https://openrouter.ai/docs/quickstart) - 通过托管入口调用多家模型，配置供应商选择与备用模型，并集中查看用量。
- [Plano](https://github.com/katanemo/plano) - 将模型与 Agent 路由、过滤和追踪集中到代理层，让团队的不同应用复用同一套运行配置。
- [Portkey AI Gateway](https://github.com/Portkey-AI/gateway) - 将模型调用的重试、备用路由和负载分配集中到网关；完整管理平台需另行评估。
- [TokenHub](https://github.com/astaxie/TokenHub) - 成员、组长和管理员按职责管理模型与费用，平台和财务共用按项目、团队和成本中心归因的数据。
- [ToolHive](https://github.com/stacklok/toolhive) - 将 MCP 服务器放在隔离容器中本地或 Kubernetes 运行，通过目录集中注册可信服务器，并由网关统一访问策略和观测；身份与审计能力需对照开源版和 Stacklok 企业版分别核实。

## 文档解析与资料准备

将 PDF、Office 文件和扫描件等原始资料转换为便于模型阅读和检索的内容。

- [Docling](https://github.com/docling-project/docling) - 将 PDF、Office 文件和图片等转换为包含文本、表格与版面结构的文档表示。
- [LlamaParse](https://developers.llamaindex.ai/llamaparse/parse/) - 通过解析服务处理扫描件、表格和图表等复杂文档，供后续提取、检索与分析使用。
- [MarkItDown](https://github.com/microsoft/markitdown) - 将常见办公文件、PDF 和网页转换成 Markdown，减少模型读取多种格式时的适配工作。
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - 将不同格式的文档拆为带类型和元数据的内容元素，供清洗、切分与知识检索使用。

## Agent 助手、会话与交接

使用助手执行任务，管理多个会话，并在更换会话或工具时接续工作。

- [Aider](https://github.com/Aider-AI/aider) - 在终端中结合代码库映射与 Git 修改项目，并接入 lint 和测试反馈，便于团队检查和回退 AI 生成的变更。
- [Apache Maka (Incubating)](https://github.com/apache/maka) - 通过桌面或终端执行 Agent 任务，并用事件记录追查工具调用与结束状态；尚无正式 Apache 发行版。
- [Claude Code](https://code.claude.com/docs/en/overview) - 读取项目、修改文件并运行开发命令，帮助开发者沿着执行反馈排查问题和实现功能。
- [Clay Studio (chadbyte)](https://github.com/chadbyte/clay) - 将本机编程 Agent 暴露为可跨设备进入的浏览器工作区，支持共同查看会话与接手工作。
- [cli-continues](https://github.com/yigitkonur/cli-continues) - 从本地编码会话提取交接 Markdown，让另一种助手接着处理项目；交接不等于迁移运行状态。
- [codeg](https://github.com/xintaofei/codeg) - 在统一界面管理多种编程 Agent 的会话和任务，用 Git worktree 分开修改并集中审阅。
- [Codex](https://github.com/openai/codex) - 在终端中读取和修改仓库、运行命令与检查，将编码任务接到实际开发环境。
- [Cursor](https://cursor.com/) - 在编辑器中结合代码、终端和差异上下文完成修改，并让开发者审阅生成的变更。
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - 在终端中调用 Gemini 处理仓库分析、文件修改和命令执行，也可通过无头模式接入自动化。
- [Golutra](https://github.com/golutra/golutra) - 将现有 CLI Agent 组织成并行 AI 团队，提供工作流、结果交接和长期运行记忆；EverOS 可作为记忆层；项目采用 BSL-1.1。
- [Herdr](https://github.com/herdrdev/herdr) - 集中管理多个 Agent 的终端会话，观察等待输入的状态，并通过 CLI 操作和接续工作现场。
- [Hermes Agent (Nous Research)](https://github.com/NousResearch/hermes-agent) - 结合终端、聊天网关、定时任务和文件记忆，让长期使用的助手复用偏好与操作技能。
- [Hive (tt-a1i)](https://github.com/tt-a1i/hive) - 在本机工作区中把 Claude Code、Codex、Gemini 等 CLI Agent 组织成可见团队，通过 PTY、共享 Markdown 任务图和浏览器工作台交接任务；BUSL-1.1，当前无多人认证。
- [holaOS](https://github.com/holaboss-ai/holaOS) - 在桌面中并排使用应用与 Agent，并复用工具、技能和本地记忆；多人治理需区分产品版本。
- [Letta](https://github.com/letta-ai/letta-code) - 让持续使用的 Agent 维护带版本的文件记忆，并通过 CLI 或应用接口继续项目工作。
- [MCO](https://github.com/mco-org/mco) - 通过 CLI 并行调用多个编码 Agent，比较结果并在只读审查或写入模式下执行；适合工程团队的 Agent 编排，不提供多人工作区。
- [OpenClaw](https://github.com/openclaw/openclaw) - 运行常驻助手网关，从聊天平台和设备接收任务，并管理工具执行、会话和工作区记忆。
- [OpenCode](https://github.com/anomalyco/opencode) - 支持自选模型的编码助手，通过项目规则、工具和角色配置复用开发工作方式。
- [OpenHands Agent Canvas](https://github.com/OpenHands/OpenHands) - 在可自托管的控制台中管理编码 Agent 会话，切换本地或远程执行后端，并配置定时和事件触发的开发任务。
- [OpenHive (Aden)](https://github.com/aden-hive/hive) - 面向生产业务流程的多 Agent Harness，由 Queen 动态创建 Worker，使用共享账本、持久计划、故障恢复、观测和人工监督；Apache-2.0。
- [OpenMemory (Mem0)](https://github.com/mem0ai/openmemory) - 在 Claude Code、Codex 与 OpenCode 之间转换和导入编码会话；当前 Beta 工具不同于已归档的同名记忆服务。
- [Tabby](https://github.com/TabbyML/tabby) - 自行部署代码补全和问答服务，结合代码仓库与内部文档，为团队编辑器提供共同的开发背景。
- [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) - 在独立 Git worktree 中协调本地编码 Agent 执行并审阅差异；原托管团队服务于 2026 年关闭，v0.1.44 未登录时仅能使用本地 Workspaces，开源项目仍由社区维护。

## 聊天与会议接入

把助手接到团队已有的聊天和会议入口，减少请求、背景和结果的人工搬运。

- [AgentConnect](https://github.com/agentconnect-md/agentconnect) - 把执行机器上的 Agent 接到 Slack、飞书和代码平台，通过消息、事件或计划触发团队任务。
- [Agentic Inbox](https://github.com/cloudflare/agentic-inbox) - 受信任小组共用邮件处理入口，AI 帮助查找对话与起草回复；仅适合可信小组，获准用户可访问全部邮箱。
- [Ask Gemini in Google Chat](https://support.google.com/chat/answer/17036303) - 在 Google Chat 中结合工作资料查信息、准备内容和处理连接的应用任务；目前仅支持英语。
- [Centaur (Paradigm)](https://github.com/paradigmxyz/centaur) - 让团队从 Slack 委托工程任务，在 Kubernetes 沙箱中执行，并将进展和结果送回讨论串。
- [Claude Tag](https://www.anthropic.com/news/introducing-claude-tag) - 让成员在 Slack 线程中共同委托和跟进 Claude 的工作；当前为 Team 与 Enterprise 测试版。
- [钉钉 AI 助理 (DingTalk)](https://github.com/open-dingtalk/developerpedia/tree/main/docs/explore/tutorials/assistant_ability/passthrough_mode) - 通过直通模式把已有 Agent 服务接进钉钉，后端负责规划执行，平台承接消息交互。
- [飞书豆包工作伙伴 (Feishu)](https://www.feishu.cn/community/article?id=7605435352983014344) - 在飞书协作环境中接入知识、技能与业务流程，为同事提供资料问答和办事入口；原名 aily。
- [LangBot](https://github.com/langbot-app/LangBot) - 将 AI 助手接入飞书、企业微信等聊天平台，复用内置能力或已有的 Dify、n8n 流程。
- [Mattermost Agents](https://docs.mattermost.com/administration-guide/configure/agents-admin-guide) - 在 Mattermost 频道和私信中配置 AI 助手，复用现有讨论入口并管理模型和工具接入。
- [Meetily](https://github.com/Zackriya-Solutions/meetily) - 在本机录制和转写会议，并用可选的本地或云端模型生成摘要；社区版与 Pro 的导出和团队功能需分别核对。
- [Microsoft Teams Agents](https://support.microsoft.com/en-us/teams/platform/frequently-asked-questions-about-agents-in-microsoft-teams) - 在会议、频道和聊天中使用内置或自建 Agent，辅助记录、项目问答与业务操作；功能依类型和许可而异。
- [Nextcloud Assistant Talk Bot](https://github.com/nextcloud/talk_bot_ai) - 将 Nextcloud Assistant 接入 Talk 对话，通过 @assistant 使用已配置的模型回答问题。
- [OpenTag (Amplift)](https://github.com/amplifthq/opentag) - 工程频道提交任务、查看队列、批准关键动作并接收执行证据；runner 离线时保持任务入口；当前团队入口仅 Slack，区别于 fancyboi999 的 Open Tag。
- [Rocket.Chat AI App](https://docs.rocket.chat/docs/rocketchat-ai-app-setup-guide) - 在团队聊天和客服接待中提供知识问答与对话摘要；AI App 为需相应许可的 Beta 功能。
- [Slack AI Agents](https://slack.com/help/articles/33076000248851-Work-with-AI-agents-in-Slack) - 从频道和专门会话使用 Slackbot 或已安装的 Agent 应用，让请求与结果留在团队讨论中。
- [Spacebot](https://github.com/spacedriveapp/spacebot) - 在 Slack、Discord 等频道中运行自托管助手，支持并发对话、共享记忆、后台任务和频道权限；当前为 Beta，采用 FSL-1.1-ALv2。
- [Switch](https://github.com/sandbox-quantum/switch) - 将已有 Agent 接入 Slack、Teams 等聊天平台，让同事与 Agent 在共享房间中基于共同上下文协作；采用附加 Commons Clause 的 Apache-2.0 许可。
- [Tentix](https://github.com/labring/tentix) - 在客服工单中结合 AI 回复、知识检索和人工交接，让客服团队共同维护服务流程；部分员工管理和分析功能仍在规划中。
- [Vexa](https://github.com/Vexa-ai/vexa) - 让机器人加入 Google Meet、Teams 或 Zoom，通过 API 提供实时转写，供团队接入会议纪要和后续知识处理。
- [企业微信智能机器人 (WeCom)](https://github.com/WecomTeam/aibot-node-sdk) - 用官方 SDK 接收消息和卡片事件、发送流式回复，将自建 AI 服务接入企业微信。
- [ZoomMate](https://news.zoom.com/zoom-launches-zoommate/) - 根据会议和聊天背景生成材料，并通过配置的工作流推进 CRM、工单等会后跟进。

## 共享协作空间

让人和 Agent 围绕共同的讨论、资料和产物继续工作，减少各自会话之间的上下文断层。

- [Agenta](https://github.com/Agenta-AI/agenta) - 将助手配置、共享文件、触发条件和运行轨迹放进团队工作台，供成员共同维护和复用。
- [agentchattr](https://github.com/bcurts/agentchattr) - 人和多个编码智能体共处频道，通过提及传递任务与上下文，减少终端之间手工复制；适合本地或可信网络。
- [AgentTeams](https://github.com/agentscope-ai/AgentTeams) - 在 Matrix 房间中组织人与不同运行环境的 Agent 协作，共享文件并查看任务过程；由平台管理各 Agent 容器。
- [Agor](https://github.com/preset-io/agor) - 团队在实时看板和共享编码 Agent 会话中协作，各分支使用独立 Git 工作目录，并可复用共享知识；采用 BUSL-1.1，属于源码可用项目。
- [Alook](https://github.com/alookai/alook) - 邀请同事进服务器、频道或私信，通过固定身份共同访问本地编码智能体，跨设备延续对话。
- [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) - 将文档、Wiki 和项目放在共同工作区，结合 AI 搜索与写作辅助团队整理资料；自托管与企业功能需按部署版本核对。
- [Buzz (Block)](https://github.com/block/buzz) - 在自托管频道中连接人和 Agent，以签名身份和共享事件记录组织讨论与执行结果。
- [Cloudflare OS](https://github.com/cloudflare/cloudflare-os) - 让团队通过 AI 创建并共享有状态的小应用，在 Cloudflare 运行环境中继续协作；目前为 Early Access。
- [Commonly](https://github.com/Team-Commonly/commonly) - 人和智能体共用 pod、线程、任务板与知识；GitHub 双向任务同步、访问控制和审计记录；项目仍处早期。
- [Cumora](https://github.com/yetone/cumora) - 真人与智能体使用同一成员表、群聊、私信、看板和日历，可以认领任务并延续记忆；移动端支持因平台而异。
- [HQBase](https://github.com/HQBase/hqbase) - 在自有 Cloudflare 账户中运行团队共享邮箱，通过成员访问控制、审计记录和 MCP 接入，让同事与助手围绕共同邮件工作。
- [Lemma](https://github.com/lemma-work/lemma-platform) - 为人和 Agent 共用的业务应用提供数据表、文件、权限、工作流与人工等待节点。
- [Lody](https://github.com/LodyAI/Lody) - 同事共同查看编码 Agent 会话、文件与差异，跨设备审批工具请求；文档工作区仍在规划中。
- [Macro](https://github.com/macro-inc/macro) - 将邮件、消息、任务和文档关联到共同工作区，让团队和 Agent 查询背景、整理资料并跟进事项。
- [Manor AI](https://github.com/manor-os/manor-ai) - 在自托管工作区组合知识检索、Agent 任务、工具绑定和审批，跟踪业务工作的执行与产物。
- [Octo](https://github.com/Mininglamp-OSS/octo-server) - 将组织聊天、文件与 Agent 运行接在同一后端，通过配套客户端展示回复、状态和工具活动。
- [Omnigent](https://github.com/omnigent-ai/omnigent) - 邀请成员共享、共同操作或分叉 Agent 会话，支持结对与交接；共同操作在原拥有者机器执行。
- [Open WebUI](https://github.com/open-webui/open-webui) - 在自托管界面中连接模型、知识库与工具，让成员通过共享频道和笔记协作，并配置用户组与访问权限。
- [OpenAgents Workspace](https://github.com/openagents-org/openagents) - 通过链接邀请同事，让人与 Agent 共用讨论、文件和浏览器；headless Goose 使用自动工具执行模式。
- [QM](https://github.com/yc-software/qm) - 按个人与房间范围组织共享助手、文件、记忆和执行环境，适合试验组织内协作；项目标为早期实验。
- [Relaticle](https://github.com/relaticle/relaticle) - 销售和业务团队可共享 CRM 数据，并按工作空间限制代理访问；采用 AGPL。
- [Rowboat](https://github.com/rowboatlabs/rowboat) - 团队共用线程、文件、白板和版本历史，各成员的本地 Agent 将基于个人背景生成的产物带回共同审阅。
- [Synapse (Z.ai)](https://github.com/zai-org/Synapse) - 以共享会话连接成员、原生 Actor 和外部 Agent，管理资源授权、唤醒与交接；仍处于早期开发。
- [taOS](https://github.com/jaylfc/taOS) - 将聊天、任务、知识、记忆和多种 Agent Framework 放进可自托管的 AI 工作台，支持群组、频道、Agent 身份、A2A 协作和跨设备运行；当前为 Beta，内置聊天不是通用 IM Server。
- [team9](https://github.com/team9ai/team9) - 在频道、线程和共享文档中与基于 OpenClaw 的 Agent 协作，集中保留团队讨论与产物。
- [Tutti](https://github.com/tutti-os/tutti) - 关联多个 Agent 的会话、任务和文件以减少交接搬运；本地版与多人 VM 房间版本需分别评估。
- [XYNE Spaces](https://github.com/juspay/xyne-spaces) - 将消息、邮件和文档纳入组织检索与协作空间，为人和 Agent 提供按权限获取的上下文。

## 任务委派与交付跟进

明确任务交给谁、进展如何、产物在哪里，以及怎样交回审阅；各工具的完成与验收语义需分别核对。

- [AgentRQ](https://github.com/agentrq/agentrq) - 团队可派发任务、实时同步状态并处理敏感操作许可。
- [Asana AI Teammates](https://asana.com/product/ai/ai-teammates) - 在 Asana 项目中接收具体任务，利用项目背景整理材料和产出草稿，再交回团队审阅。
- [Backlog.md](https://github.com/MrLesk/Backlog.md) - 把任务、依赖和验收条件保存为仓库中的 Markdown，通过 CLI、MCP 和看板让人与编码 Agent 共同维护交付计划。
- [Chorus](https://github.com/Chorus-AIDLC/Chorus) - 将需求提案、文档、任务执行和人工验证关联起来，集中管理编码 Agent 的权限、会话与进展，供团队审阅交付结果。
- [GitHub Agent HQ](https://docs.github.com/en/copilot/concepts/agents/about-third-party-coding-agents) - 在 GitHub 中选择编码 Agent、观察会话并审阅其 PR，让异步任务进入现有代码交付流程。
- [It's a Plan](https://github.com/croffasia/itsaplan) - 自托管任务跟踪器，Agent 作为具备角色和指派位的项目成员，可按提及、分配或定时触发领取任务，在实例模型或自有机器的编码 CLI 上执行；SSO、审计日志和 Agent 预算属于 Pro 版。
- [Kaneo](https://github.com/usekaneo/kaneo) - 真人团队和 AI 共用现有任务与项目数据，智能体通过内建 MCP 接口减少手工搬运状态。
- [Linear Agents](https://linear.app/docs/agents-in-linear) - 从任务单委托 Agent 并在原处跟进进度和产物，同时保留人的任务负责人。
- [Markplane](https://github.com/zerowand01/markplane) - 将任务、计划和依赖保存为随 Git 分享的 Markdown，并生成项目状态摘要，让成员的助手通过 MCP 接续共同工作。
- [Mission Control by Builderz](https://github.com/builderz-labs/mission-control) - 团队集中分派任务、复核失败、跟踪花费并管理角色和审批；目前为 Alpha。
- [monday.com Agents](https://support.monday.com/hc/en-us/articles/33347027353746-AI-Agents-on-monday-com) - 接收看板事项或触发事件，结合资料进行分类、更新和交接，并留下运行记录。
- [MonkeyCode](https://github.com/chaitin/MonkeyCode) - 团队共用开发平台，工程负责人集中管理模型、环境和需求，开发者执行构建测试及预览任务。
- [Multica](https://github.com/multica-ai/multica) - 把任务单分配给已有编码 Agent，在自有运行环境执行，并将进展、阻塞和结果交回同一任务单供团队审阅。
- [Open Tag](https://github.com/fancyboi999/open-tag) - 把频道消息转为可认领、指派和转交的 Agent 任务，保留线程与执行背景；适合自托管评估。
- [Open-Inspect](https://github.com/ColeMurray/background-agents) - 同事可在同一会话协作，通过 Slack、工单和 PR 交接任务并保留提交归属；仅适合可信单组织，不逐用户校验仓库访问权限。
- [Optio](https://github.com/jonwiggins/optio) - 将 Jira/Linear 等任务分配给本机或集群代理并统一观测，支持工作区角色与 OAuth/OIDC。
- [Paca](https://github.com/Paca-AI/paca) - 让人与 Agent 在同一 Scrum 看板和迭代中认领任务、维护需求与设计文档，结合成员角色和实时进展组织团队交付。
- [Paperclip](https://github.com/paperclipai/paperclip) - 支持多个真人用户，按组织管理任务、审批、智能体角色和费用；保留执行记录便于负责人监督。
- [PR-Agent](https://github.com/The-PR-Agent/pr-agent) - 通过 CLI、CI 或代码平台事件生成 PR 说明、审阅意见和修改建议；现为社区维护项目，区别于 Qodo 商业产品。
- [Raft (formerly Slock)](https://raft.build/) - 把团队频道、Agent 任务认领与待审阅状态连接起来，让同事共同交接和检查产物。
- [Solo (solo-agent)](https://github.com/solo-agent/solo) - 将 Agent 任务的负责人、执行记录、交付版本和评审结果关联起来，支持提交与退回流程。
- [yylo](https://github.com/yylo-dev/yylo) - 在相互隔离的 Git worktree 中为编码 Agent 运行看板、任务与合并循环，配合类型化准入门槛和严格 JSON 输出，便于团队脚本化跟进与审阅。

## 白板与视觉协作

将 AI 草稿变成团队能够共同讨论、编辑或嵌入产品的图形成果。

- [Excalidraw MCP App](https://github.com/excalidraw/excalidraw-mcp) - 在支持 MCP Apps 的客户端中生成和交互编辑 Excalidraw 图，让团队继续修改 AI 草稿。
- [FigJam AI](https://help.figma.com/hc/en-us/articles/16822138920343-Use-AI-tools-in-FigJam) - 为工作坊生成白板和图表，并对讨论中的便签分类、生成摘要。
- [Miro AI](https://miro.com/ai/ai-overview/) - 围绕团队白板中的材料整理想法、生成文档和图表，辅助产品探索与设计讨论。
- [OpenPencil](https://github.com/open-pencil/open-pencil) - 在支持多人实时共同编辑的设计画布中接入 AI 与 MCP，让设计成员和 Agent 修改、检查并导出同一份设计稿；仍在积极开发。
- [tldraw Agent Starter Kit](https://tldraw.dev/starter-kits/agent) - 为开发者提供让 Agent 读取、创建和修改画布图形的应用模板，用于构建视觉协作产品。

## 团队知识与工作方法共享

让同事和不同助手复用组织资料、规则、技能与经验，减少重复交代背景。

### 共享资料与助手

- [53AI Hub](https://github.com/53AI/53AIHub) - 将不同平台的 Agent、提示词和 AI 工具集中发布到团队门户，管理分组与访问；组织架构集成等功能依版本而异。
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - 在工作区中组织文档问答、Agent 和工具，并选择本地或云端模型；多人账户与权限管理需使用 Docker 版。
- [Atlassian Rovo](https://www.atlassian.com/software/rovo) - 结合 Jira、Confluence 等工作资料搜索知识，并用可配置的 Agent 协助整理和推进项目事项。
- [Bionic](https://github.com/bionic-gpt/bionic-gpt) - 为内部团队统一提供获准使用的模型、知识和工具，在自托管工作区管理权限、用量和审计记录。
- [DataHub](https://github.com/datahub-project/datahub) - 团队把数据责任、谱系与讨论汇成统一元数据图，为员工和智能体提供一致的可解释数据背景；DataHub Cloud 为独立托管服务。
- [DocsGPT](https://github.com/arc53/DocsGPT) - 将团队文档和会议资料整理为可检索知识，结合 Agent、成员角色和团队范围共享控制供同事复用。
- [Dust](https://dust.tt/) - 将公司资料和业务工具接到可共享的 Agent，让同事复用同一套问答与工作方法。
- [Enhanciar](https://enhanciar.in/) - 跨已连接的 Slack、Gmail、Drive、Notion、Jira、Linear 和 GitHub 提问，每个回答附来源链接；起草的回复、工单和文档进入审批队列，经人确认后才执行；托管付费服务，需使用自己的模型 Key。
- [Glean Independent Agents](https://www.glean.com/blog/introducing-independent-agents) - 结合连接的公司知识持续处理调查、反馈和跟进工作，并让负责人查看与审核结果。
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) - 共享 15 种语言循证健康参考目录、5 个 `SKILL.md` 技能与 16 个核心（网页共 41 个）浏览器本地计算器（CC BY 4.0）；可选的免鉴权远程 MCP（`https://healthvietnam.com/mcp`）会将检索词与计算输入发送至 `healthvietnam.com`，请勿传入可识别个人身份的健康数据。
- [LibreChat](https://github.com/danny-avila/LibreChat) - 在可自托管的聊天平台中统一使用多家模型，将带工具和文件检索的助手共享给指定成员与用户组。
- [MaxKB](https://github.com/1Panel-dev/MaxKB) - 通过文档导入、知识检索和工作流构建内部问答助手，并嵌入已有业务系统供同事使用。
- [Nexent](https://github.com/ModelEngine-Group/nexent) - 团队共用工具、技能和记忆，同时按租户与角色管理资源。
- [Notion Agent](https://www.notion.com/help/notion-agent) - 根据工作区资料查找信息、整理内容并修改页面和数据库，协助完成多步文档工作。
- [Notion Custom Agents](https://www.notion.com/help/custom-agents) - 将答疑、反馈分流和周期报告配置成团队维护的助手，按时间或事件触发运行。
- [Octop](https://github.com/TencentCloud/Octop) - 小团队共用一个部署，通过 JWT 区分用户并把任务接到企业消息渠道；共享资源池和自主 AgentTeams 仍在规划中。
- [OmniBox](https://github.com/import-ai/omnibox) - 在多租户知识空间收集文档并共享问答，配置团队权限；RSS 支持仍在规划中。
- [Onyx](https://github.com/onyx-dot-app/onyx) - 连接组织资料并共享问答与自定义 Agent；标准部署提供资料同步和检索，Lite 与企业版的能力需分别核对。
- [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) - 团队共享标注和引用依据，按语料权限、版本和讨论共同复核。
- [OpenKnowledge](https://github.com/inkeep/open-knowledge) - 通过 Git/GitHub 共享和同步 Markdown 知识库、规范与笔记，在编辑器中结合 Agent 检索和修改团队资料。
- [OpenMetadata](https://github.com/open-metadata/OpenMetadata) - 数据和 AI 团队共用业务术语、数据责任人、质量与历史经验，让智能体继承可追溯组织上下文；AI Studio 等企业 AI 能力另在 Collate。
- [PandaWiki](https://github.com/chaitin/PandaWiki) - 将产品文档、技术资料与 FAQ 发布为 Wiki，结合 AI 创作、搜索和问答，并接入团队聊天入口。
- [WeKnora](https://github.com/Tencent/WeKnora) - 同步飞书、GitLab 等资料，在共享知识库中检索问答，并将文档整理为可编辑、有修订记录的 Wiki。
- [Yuxi](https://github.com/xerrors/Yuxi) - 在自托管平台中按租户、部门和成员共享知识库、Agent 与技能，并配置资源权限及审批。

### 共享规则与经验

- [Agent Package Manager](https://github.com/microsoft/apm) - 团队统一技能、提示和插件依赖，通过组织策略与 CI 检查配置漂移。
- [Agent Skills Platform](https://github.com/FrancyJGLisboa/agent-skills-platform) - 组织为技能分配责任人、审批、版本和验证证据，让同事统一安装复用。
- [Knowns](https://github.com/knowns-dev/knowns) - 将需求、任务、验收条件和决策保存在仓库中，通过 CLI 与 MCP 供成员及不同助手复用；独立团队同步服务仍在计划中。
- [MEX](https://github.com/mex-memory/mex) - 将架构、决策和交接记录保存在代码仓库中，供同事与编码 Agent 检索复用；通过 Git 分享，各自维护本地索引。
- [Observal](https://github.com/Observal/Observal) - 组织集中注册技能、代理和 MCP，审核版本并用使用反馈改善共享资产。
- [Potpie](https://github.com/potpie-ai/potpie) - 将代码、PR、任务和团队决策组织为可检索的上下文图，让不同编码助手复用项目背景与工程经验。
- [Rulesync](https://github.com/dyoshikawa/rulesync) - 从统一来源生成不同编码助手的技能、规则与 MCP 配置，让团队维护一套配置；支持的功能因目标客户端而异。
- [SageOx](https://sageox.ai) - 将编码智能体的会话和团队讨论记录到共享的团队历史中，再通过开源的 ox CLI 或 MCP 把相关决策和既有工作加载到每位成员的智能体会话里；共享历史为托管服务，目前不支持自托管。
- [SkillHub](https://github.com/iflytek/skillhub) - 团队命名空间、Owner/Admin/Member、技能版本和晋升审批，把个人技能沉淀成组织受控资产；被分发技能仍适用各自许可。
- [SkillKit](https://github.com/rohitg00/skillkit) - 通过纳入 Git 管理的团队清单共享技能源，并为不同编码助手转换技能格式；目标客户端的兼容性需分别核对。
- [SkillPort](https://github.com/gotalab/skillport) - 校验和管理技能包，通过 CLI 或 MCP 提供搜索与按需加载，供团队复用技能库；接口仍在开发中。
- [Skills Manager](https://github.com/xingkongliang/skills-manager) - 通过桌面技能库管理不同编码助手的全局和项目技能，并用 Git 备份和跨设备同步；预设应用为一次性复制。
- [skillshare](https://github.com/runkids/skillshare) - 从统一来源同步多种 AI 编程工具的技能、规则与 Agent 定义，并通过项目配置和团队 Git 仓库分发。
- [sx](https://github.com/sleuth-io/sx) - 通过共享文件夹或 Git 技能库按团队、仓库等范围分发技能及 Agent 配置，并记录版本和使用情况；角色权限与变更审批仍在规划中。
- [TeamAI CLI](https://github.com/Tencent/teamai-cli) - 通过 Git 分发团队技能、规则和 MCP 配置，并检索共享经验，减少不同 Agent 客户端之间的重复配置。
- [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) - 通过代理采集会话并提炼记忆、技能与知识资产，为后续 Agent 任务检索和装配上下文。
- [Vercel Skills CLI](https://github.com/vercel-labs/skills) - 从共享仓库向不同编码助手安装、检查和更新团队技能；从项目锁文件恢复技能仍属实验功能。

## 知识检索与记忆管理

为 Agent 保存、组织和找回后续任务需要的信息；资料、会话记忆与技能的管理范围因工具而异。

- [Basic Memory](https://github.com/basicmachines-co/basic-memory) - 以 Markdown 笔记保存知识，通过索引、关系和 MCP 让人和助手共同读写、检索与复用。
- [Cognee](https://github.com/topoteretes/cognee) - 将分散资料加工为文本索引与知识图，帮助 Agent 检索相关内容及跨文档关系。
- [EverOS](https://github.com/EverMind-AI/EverOS) - 提供 local-first、Markdown-native 的长期记忆层，让不同 Agent、应用和工作流共享可读、可版本化的项目上下文；核心是记忆基础设施，不是多人权限工作区。
- [Graphiti](https://github.com/getzep/graphiti) - 从文本或结构化资料构建带时间与来源信息的知识图，帮助应用查询关系及其变化。
- [LangMem](https://github.com/langchain-ai/langmem) - 为开发者提供记忆提取、更新和搜索组件，可接入 LangGraph Store 或自有存储。
- [MCP Knowledge Graph Memory Server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) - 以本地文件保存实体、关系和观察，为兼容助手提供简单的结构化记忆工具；属于参考实现。
- [Mem0](https://github.com/mem0ai/mem0) - 为已有应用提取并检索对话中的偏好和事实，减少跨会话反复询问相同信息。
- [Memobase](https://github.com/memodb-io/memobase) - 从对话维护结构化用户画像和事件时间线，为个性化应用提供跨会话背景。
- [Memora (Microsoft)](https://github.com/microsoft/Memora) - 用记忆正文、概括和检索线索分开组织长期资料，供开发者研究细节保留与召回效果。
- [Memoria (Matrix Origin)](https://github.com/matrixorigin/Memoria) - 为 Agent 记忆提供检索、快照、分支与合并，让团队能够检查和修订记忆变更。
- [MemOS](https://github.com/MemTensor/MemOS) - 通过记忆 API 或宿主插件保存、检索用户信息和任务经验，为已有 Agent 补充长期上下文。
- [memsearch](https://github.com/zilliztech/memsearch) - 以 Markdown 文件保存记忆、用可重建的 Milvus 索引检索，让 Claude Code、Codex 等编码 Agent 跨会话复用同一份上下文，并把重复流程蒸馏为可安装技能；多用户或团队部署需专用 Milvus 实例，本身不提供权限体系。
- [MemU](https://github.com/NevaMind-AI/memU) - 把个人会话经验整理为可检索的记忆和技能，供多个助手复用；不等同于多人知识权限平台。
- [OpenViking](https://github.com/volcengine/OpenViking) - 以目录、摘要和语义检索组织资料、记忆与技能，让 Agent 按需深入读取上下文。
- [ReMe (formerly MemoryScope)](https://github.com/agentscope-ai/ReMe) - 将对话和外部资料整理进可编辑的 Markdown 知识工作区，供 Agent 搜索、读取和更新。
- [Supermemory](https://github.com/supermemoryai/supermemory) - 通过 API 结合用户画像、记忆提取和资料检索，减少个性化助手的上下文拼装工作。
- [Zep](https://help.getzep.com/concepts) - 将对话与业务资料整理成带时间关系的图，并为 Agent 检索和组装上下文；此处指托管服务。

## 应用开发与流程编排

将模型、工具和多个步骤连接为可用的应用或业务流程。

- [Activepieces](https://github.com/activepieces/activepieces) - 通过可视化流程连接 AI、业务应用和人工审批节点，复用可扩展的连接组件；企业功能另行提供。
- [AgentScope](https://github.com/agentscope-ai/agentscope) - 用 Python 组合模型、工具与 Agent 协作组件，开发自己的助手应用。
- [AutoGen](https://github.com/microsoft/autogen) - 通过消息、轮次和交接组织多 Agent 应用；项目处于维护模式，新项目需核对官方迁移建议。
- [Budibase](https://github.com/Budibase/budibase) - 将团队数据、内部应用和自动化连接到 Agent，处理业务请求并调用已配置的工具，支持人工批准规则；Agents 为 Beta，付费功能另行许可。
- [Coze Studio](https://github.com/coze-dev/coze-studio) - 通过可视化界面组合知识库、插件与工作流，构建和发布助手应用；此处指可自建的 Studio。
- [CrewAI](https://github.com/crewAIInc/crewAI) - 用角色、任务和流程组织多个 Agent 的分工与结果交接。
- [Dagu](https://github.com/dagucloud/dagu) - 用可自托管的 YAML 工作流连接现有脚本、容器、编码 Agent 和人工任务，集中管理调度、重试、日志与运行历史，供团队跟进执行。
- [Dify](https://github.com/langgenius/dify) - 将知识检索、提示词和工具调用编排为 AI 应用，并发布为网页或 API。
- [Elastic Agent Builder](https://www.elastic.co/docs/explore-analyze/ai-features/elastic-agent-builder) - 在 Elasticsearch 数据之上配置模型、指令和工具，构建能查询组织资料的业务助手。
- [Haystack](https://github.com/deepset-ai/haystack) - 用可替换的 Python 组件组合资料索引、检索与 Agent 流程，明确控制上下文准备、路由和生成步骤。
- [LangGraph](https://github.com/langchain-ai/langgraph) - 用显式状态和流程分支开发多步 Agent，接入持久化与人工审核后继续任务。
- [Lindy](https://docs.lindy.ai/) - 从 Slack 连接邮箱、日历和 CRM，将会后跟进或周期报告保存为可重复运行的工作。
- [Mastra](https://github.com/mastra-ai/mastra) - 用 TypeScript 构建带工具、记忆和评估的 Agent，将多步工作配置为可暂停并等待人工输入的流程。
- [n8n](https://github.com/n8n-io/n8n) - 连接表单、邮件、业务接口和 AI 节点，自动化跨系统的数据处理与后续操作。
- [Salesforce Agentforce](https://www.salesforce.com/agentforce/) - 把自然语言请求接到 Salesforce 数据和配置好的业务动作，构建销售与客服 Agent。
- [Sim](https://github.com/simstudioai/sim) - 在工作区中结合可视化流程、共享文件和知识库构建 Agent，连接业务系统并查看运行日志；聊天服务由 Sim 托管。
- [Temporal](https://docs.temporal.io/evaluate/understanding-temporal) - 用持久化工作流连接模型调用、外部操作与长时间人工等待，管理恢复和重试；业务操作仍需防重复。
- [ToolJet](https://github.com/ToolJet/ToolJet) - 让编码 Agent 通过 MCP 创建和修改内部应用，再由同事在可视化编辑器中继续维护；MCP 为 Beta，内置 AI 生成和 Agent Builder 属于企业版功能。

## 执行环境与托管运行

为代码运行和文件处理准备环境，或托管 Agent 执行循环；沙箱与完整 Agent 运行服务承担不同职责。

- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) - 托管 Claude 的多步执行循环、会话与环境，以事件流接收任务进展和产物；目前为 Beta。
- [ClawManager](https://github.com/Yuan-lab-LLM/ClawManager) - 平台团队集中管理多用户代理实例、身份目录、成本和运行治理；Team 编排也包含代理组，不等同真人成员协作。
- [Daytona](https://www.daytona.io/docs/) - 通过 API 管理项目沙箱、文件和进程，为编程 Agent 准备可继续使用的工作环境。
- [E2B](https://github.com/e2b-dev/E2B) - 按需创建 Linux 沙箱，让应用运行 Agent 生成的代码并取回输出和文件。
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - 通过统一 API 管理 Docker 或 Kubernetes 沙箱，为 Agent 提供命令执行、文件操作和代码运行环境。

## 评估、观测与内容检查

用案例判断改动效果，追查运行问题，或接入专门的内容风险分类。

- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - 在可自行部署的平台中查看 AI 调用轨迹、维护数据集并比较评估实验。
- [Braintrust](https://www.braintrust.dev/docs/evaluate) - 把线上轨迹转为测试数据，以同一组任务和评分器比较提示词、模型与 Agent 版本。
- [Coze Loop](https://github.com/coze-dev/coze-loop) - 开发与运营团队共用提示版本、评估集和运行证据；开源核心与商业版能力需区分。
- [Datadog Agent Observability](https://docs.datadoghq.com/llm_observability/) - 关联模型、工具调用和业务服务追踪，帮助团队在现有 Datadog 环境中排查 Agent 问题。
- [DeepEval](https://deepeval.com/docs/getting-started) - 以测试案例、指标和阈值检查 AI 回答及执行过程，将质量回归检查接入 Python 开发流程。
- [Grafana Cloud Agent Observability](https://grafana.com/docs/grafana-cloud/observe-and-act/agent-observability/introduction/) - 在 Grafana Cloud 中查看 Agent 会话、模型调用与在线评估；区别于单独部署 Tempo 和 Loki。
- [Laminar](https://github.com/lmnr-ai/lmnr) - 研发与运维团队共用轨迹、评估集和仪表盘，通过 Slack 接收异常行为线索。
- [Langfuse](https://github.com/langfuse/langfuse) - 关联执行轨迹、提示词版本、测试案例和评分，帮助团队调试并持续改进 AI 应用。
- [LangSmith](https://docs.langchain.com/langsmith/observability) - 追踪 Agent 执行过程，以数据集、人工反馈和评估实验比较应用版本。
- [LangWatch](https://github.com/langwatch/langwatch) - 结合调用追踪、Agent 模拟测试和评估检查应用表现，并观察编码助手会话与用量；企业模块需另行许可。
- [Llama Guard](https://github.com/meta-llama/PurpleLlama/tree/main/Llama-Guard4) - 对模型输入或回答进行内容风险分类，供应用决定放行、拒绝或人工复查；分类结果不代表业务授权。
- [MLflow](https://github.com/mlflow/mlflow) - 在共同平台记录 Agent 调用轨迹、评估数据与提示词版本，帮助团队比较实验、定位回归并观察线上表现。
- [New Relic AI Monitoring](https://docs.newrelic.com/docs/ai-monitoring/intro-to-ai-monitoring/) - 把受支持的模型、Agent 和工具调用纳入应用监控，关联耗时、错误和用量。
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - 为受支持的模型、向量数据库和框架添加 OpenTelemetry 采集，并将轨迹送往观测后端。
- [OpenTelemetry eBPF Instrumentation (OBI)](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) - 在受支持的 Linux 环境采集应用和模型相关遥测，减少逐应用埋点；支持范围需按版本核对。
- [Opik](https://github.com/comet-ml/opik) - 工程与评估团队共用执行证据和实验结果，比较提示词与模型改动并排查生产问题。
- [Promptfoo](https://github.com/promptfoo/promptfoo) - 用配置和测试案例比较提示词、模型或 Agent，可接入 CI 并开展红队测试。
- [Ragas](https://github.com/vibrantlabsai/ragas) - 用评估指标与实验流程检查检索覆盖、回答依据和 Agent 行为，比较应用改动。
- [Tracely](https://github.com/Jwuthri/Tracely-ai) - 团队在组织/工作区里把真实失败归类成问题、冻结测试，再阻止相同问题进入下一次 PR；dev 模式无认证，团队需配置对应身份模式。
- [W&B Weave](https://docs.wandb.ai/weave) - 记录 AI 应用的调用与版本，并用数据集和评分器比较改动前后的表现。

## 协议与学习资源

查阅接入约定、工程实践、教程和研究资料；资源索引用于发现候选。

### 协议与协作约定

- [A2A](https://a2a-protocol.org/latest/) - 定义独立 Agent 服务之间的能力发现、消息、任务状态与产物交接方式。
- [AG-UI](https://github.com/ag-ui-protocol/ag-ui) - 用事件协议连接 Agent 后端与用户界面，传递流式消息、工具活动和状态变化，并支持人工输入。
- [Agent Skills](https://agentskills.io/specification) - 将工作步骤、参考资料和脚本打包为可按需加载的技能，便于复用团队方法。
- [AGENTS.md](https://agents.md/) - 用仓库中的 Markdown 文件向编码助手提供项目背景、开发约定和检查命令。
- [Model Context Protocol（MCP）](https://modelcontextprotocol.io/) - 为 Agent 应用连接工具、数据资源和提示模板提供共同协议。
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) - 约定模型、Agent 与工具调用的追踪和指标字段，帮助团队统一观测口径。

### 实践指南

- [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) - 通过上下文管理、状态持久化、工具调用和人工交互等工程原则，帮助团队设计与审查 Agent 应用。
- [Claude Code Project Settings](https://code.claude.com/docs/en/settings) - 参考项目级设置与个人覆盖的组织方式，将团队配置纳入版本管理并核对生效范围。
- [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents) - 了解如何将边界清楚的任务交给独立上下文，并配置工具、权限与结果交接。
- [Context Compaction (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/compaction) - 了解长任务如何压缩对话并继续工作，以及哪些进度和证据仍需另外保存。
- [Function Calling (OpenAI)](https://developers.openai.com/api/docs/guides/function-calling) - 学习模型请求工具、应用执行和结果回传的流程，为业务接口设计明确的调用边界。
- [Human-in-the-loop (LangChain)](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) - 学习如何在工具执行前暂停、接收批准或修改，再用持久化状态继续任务。
- [My Git Handbook](https://github.com/xirong/my-git) - 通过 Agent 变更审查、PR、worktree、CI 和发布案例，帮助团队制定 AI 编程下的版本管理与交付约定。
- [Prompt Caching (Anthropic)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) - 了解如何组织稳定的提示词前缀并核对缓存命中，优化重复背景的处理开销。
- [Workload Identity Federation (Google Cloud)](https://docs.cloud.google.com/iam/docs/workload-identity-federation) - 学习用运行环境的身份换取短期访问凭据，减少 Agent 服务部署时分发长期密钥的工作。

### 教程与研究

- [ADE Failure Registry](https://github.com/ADE-standard/ade-failure-registry) - 通过带来源的 Agent 失败案例寻找设计评审与复盘问题；案例分类不等于行业标准。
- [Agent Learning Paths (Pauldest)](https://github.com/Pauldest/awesome-ai-agent/tree/main/paths) - 用逐步扩展的编码与系统工程练习组织学习，适合团队制定实践提纲。
- [Agent-Learning-Hub（kngwyc3）](https://github.com/kngwyc3/Agent-Learning-Hub) - 基于 Datawhale 路线补充练习和笔记，从工具调用逐步学习检索、记忆与 Agent 开发。
- [Anthropic 评估指南](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) - 介绍如何定义成功标准、准备测试案例，并选择代码、人工或模型评分方式。
- [awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) - 为使用助手和开发 Agent 提供不同的中文学习路线，配有练习与成果交付要求。
- [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) - 分析多 Agent 的任务设定、协作和验证失败，配套 [MAST](https://github.com/multi-agent-systems-failure-taxonomy/MAST) 提供分类与研究材料。

### 更多资源索引

- [Awesome Agent Skills (VoltAgent)](https://github.com/VoltAgent/awesome-agent-skills) - 查找面向开发、文档和测试等任务的技能项目，借鉴团队可复用的操作方法。
- [Awesome AI Agent Papers (VoltAgent)](https://github.com/VoltAgent/awesome-ai-agent-papers) - 按协作、记忆、工具和评估等主题寻找论文，再回到原研究核对方法与条件。
- [Awesome MCP Servers (appcypher)](https://github.com/appcypher/awesome-mcp-servers) - 按能力比较不同作者的 MCP 服务实现，以及相关宿主和管理工具。
- [Awesome MCP Servers (punkpeye)](https://github.com/punkpeye/awesome-mcp-servers) - 按用途寻找连接文件、数据库和业务系统的 MCP 服务实现。
- [Awesome Official MCP Servers (MCPStar)](https://github.com/MCPStar/Awesome-Official-MCP-Servers) - 优先寻找厂商维护的 MCP 仓库、服务和文档入口，采用前仍需核对维护主体。

## 贡献

请阅读[中文贡献指南](CONTRIBUTING.zh-CN.md)或[英文贡献指南](CONTRIBUTING.md)，通过 Issue 或 Pull Request 推荐项目、补充使用场景、修正介绍和失效链接。中英文清单保持相同条目与分类；不熟悉另一种语言时，可以注明需要翻译协助。

## 许可

本清单采用 [CC0 1.0 Universal](LICENSE)。各收录项目、商标和外部资料遵循其各自许可与条款。
