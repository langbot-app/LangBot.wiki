## LangBot Documentation

[Home](Home)

<details open>
<summary><strong>简体中文</strong></summary>

<details open>
<summary>指南</summary>

- **快速开始**
  - [欢迎访问 LangBot 文档](zh-insight-guide)
  - [故障排查](zh-insight-troubleshooting)
  - [特性规格](zh-insight-features)
  - [社区资源](zh-insight-community)
  - [数据收集政策](zh-insight-data-collection-policy)
- **安装部署**
  - [使用包管理器部署](zh-deploy-langbot-package)
  - [Docker部署](zh-deploy-langbot-docker)
  - [Kubernetes 部署](zh-deploy-langbot-kubernetes)
  - [1Panel部署](zh-deploy-langbot-one-click-1panel)
  - [宝塔面板部署](zh-deploy-langbot-one-click-bt)
  - [手动部署](zh-deploy-langbot-manual)
  - [系统环境设置](zh-deploy-settings)
  - [更新 LangBot](zh-deploy-update)
  - [命令](zh-deploy-command)
- **配置机器人**
  - [机器人 (Bots)](zh-usage-platforms-readme)
  - **企业微信**
    - [企业微信](zh-usage-platforms-wecom-wecom)
    - [企业微信客服](zh-usage-platforms-wecom-wecomcs)
    - [企业微信智能机器人](zh-usage-platforms-wecom-wecombot)
  - **微信**
    - [个人微信（OpenClaw）](zh-usage-platforms-wechat-weixin)
    - [个人微信（WeChatPadPro）](zh-usage-platforms-wechat-wechatpad)
  - **QQ 官方机器人**
    - [QQ 官方机器人 API（Webhook）](zh-usage-platforms-qq-official_webhook)
    - [QQ 官方机器人 API（WebSocket）](zh-usage-platforms-qq-official)
  - **QQ (OneBot v11)**
    - [NapCat](zh-usage-platforms-qq-aiocqhttp-napcat)
    - [Lagrange](zh-usage-platforms-qq-aiocqhttp-lagrange)
    - [LiteLoaderQQNT](zh-usage-platforms-qq-aiocqhttp-llonebot)
  - [飞书](zh-usage-platforms-lark)
  - [钉钉](zh-usage-platforms-dingtalk)
  - [微信公众号](zh-usage-platforms-wxoa)
  - [KOOK](zh-usage-platforms-kook)
  - **Satori (QQ 等多平台)**
    - [Lucky Lilla Desktop](zh-usage-platforms-satori-llonebot)
  - [Discord](zh-usage-platforms-discord)
  - [Telegram](zh-usage-platforms-telegram)
  - [Slack](zh-usage-platforms-slack)
  - [Mattermost](zh-usage-platforms-mattermost)
  - [LINE](zh-usage-platforms-line)
  - [页面机器人](zh-usage-platforms-webpage)
  - [HTTP 通用接入](zh-usage-platforms-http-bot)
- **配置 AI 能力**
  - [模型 (Models)](zh-usage-models-readme)
  - [对话流水线 (Pipelines)](zh-usage-pipelines-readme)
  - **Agent 平台**
    - [在 LangBot 上使用 Dify](zh-usage-pipelines-dify)
    - [在 LangBot 上使用 n8n](zh-usage-pipelines-n8n)
    - [在 LangBot 上使用 Langflow](zh-usage-pipelines-langflow)
    - [在 LangBot 上使用 TBox（蚂蚁百宝箱）](zh-usage-pipelines-tbox)
    - [接入 Coze API](zh-usage-pipelines-coze)
    - [在 LangBot 上使用 WeKnora](zh-usage-pipelines-weknora)
    - [在 LangBot 上使用 DeerFlow](zh-usage-pipelines-deerflow)
  - [知识库 (Knowledge Base)](zh-usage-knowledge-readme)
  - [MCP 服务器](zh-usage-mcp-readme)
  - **沙箱**
    - [沙箱 (Sandbox)](zh-usage-sandbox-readme)
    - [运行时与扩展关系](zh-usage-sandbox-runtime-relationships)
    - [沙箱配置](zh-usage-sandbox-config)
  - [技能 (Skills)](zh-usage-skills-readme)
- **进阶运维**
  - [配置 HTTP 反向代理或通过网关访问 LangBot](zh-workshop-production-proxy-and-ssl)
  - [网络配置详解](zh-workshop-network-details)
  - [MCP 生态详解](zh-workshop-mcp-details)
  - [各消息平台特性支持性](zh-insight-platform-features)
  - **第三方模型接入**
    - [LangBot 接入 New API](zh-workshop-newapi-integration)
    - [接入来自胜算云的模型](zh-workshop-shengsuanyun-integration)
    - [接入来自小马算力的模型](zh-workshop-tokenpony-integration)
    - [接入 PPIO 派欧云 API 的模型](zh-workshop-ppio-integration)
    - [接入 302.AI 的模型](zh-workshop-302ai-integration)
- **插件使用**
  - [LangBot 插件](zh-plugin-plugin-intro)
  - [系统兼容处理](zh-plugin-compatibility)
- **企业支持**
  - [企业支持订阅](zh-enterprise-overview)
  - [服务范围与响应说明](zh-enterprise-service-scope)
  - [提交支持工单](zh-enterprise-submit-ticket)
  - [采购与开通](zh-enterprise-procurement)

</details>

<details>
<summary>开发者</summary>

- **插件开发**
  - [插件开发教程](zh-plugin-dev-tutor)
  - [完善配置信息](zh-plugin-dev-basic-info)
  - [插件权限](zh-plugin-dev-permissions)
  - [插件目录规范](zh-plugin-dev-directory-structure)
  - **组件开发**
    - [添加组件](zh-plugin-dev-components-add)
    - [组件：运行器](zh-plugin-dev-components-runner)
    - [组件：事件监听器](zh-plugin-dev-components-event-listener)
    - [组件：命令](zh-plugin-dev-components-command)
    - [组件：工具](zh-plugin-dev-components-tool)
    - [组件：知识引擎](zh-plugin-dev-components-knowledge-engine)
    - [组件：解析器](zh-plugin-dev-components-parser)
    - [组件：页面](zh-plugin-dev-components-page)
  - [代码规范指南](zh-plugin-dev-style)
  - [认证插件与共享运行](zh-plugin-certified-plugins)
  - **发布插件**
    - [发布插件到插件市场](zh-plugin-dev-publish-market)
    - [通过 GitHub 分发插件](zh-plugin-dev-publish-github)
  - [迁移指南](zh-plugin-dev-migration)
- **插件 SDK API**
  - [上下文 API](zh-plugin-dev-apis-agent-run)
  - [LangBot API](zh-plugin-dev-apis-common)
  - [工作区 API](zh-plugin-dev-apis-workspace)
  - [LLM 请求配置](zh-plugin-dev-apis-llm-requests)
  - [平台 API](zh-plugin-dev-apis-platform)
  - [流水线事件和 API](zh-plugin-dev-apis-pipeline-events)
  - [消息平台实体](zh-plugin-dev-apis-messages)
  - [插件技术细节](zh-plugin-dev-apis-tech-details)
- **核心开发**
  - [AI 助手开发上下文](zh-develop-agent-context)
  - [开发配置](zh-develop-dev-config)
  - [调试插件运行时、CLI、SDK](zh-develop-plugin-runtime)
  - [组件架构](zh-develop-comp-arch)
  - [实现一个消息平台适配器](zh-workshop-impl-platform-adapter)
  - **Discord 适配器**
    - [Discord 适配器文档](zh-develop-adapter-discord-README)
    - [Discord 适配器快速入门](zh-develop-adapter-discord-quick_start)
    - [Discord 适配器架构设计](zh-develop-adapter-discord-design)
    - [Discord 适配器 API 参考](zh-develop-adapter-discord-api_reference)
    - [Discord 适配器故障排除](zh-develop-adapter-discord-troubleshooting)

</details>

<details>
<summary>文章</summary>

- **浏览**
  - [LangBot 文章](zh-articles-index)
- **产品动态**
  - [LangBot 4.11：从消息回复走向事件驱动智能体](zh-articles-langbot-v411-event-driven-agents)
  - [LangBot Cloud 新版上线：多用户 Workspace 也来到开源版](zh-articles-langbot-cloud-multi-user-workspaces)
- **技术解析**
  - [LangBot v4.10.0：Agent 沙箱与技能——让 Agent 真正像开发者一样工作](zh-articles-langbot-v4100-sandbox-skills)
  - [LangBot v4.9.0：知识库全面插件化——RAG 引擎、解析器与无边界知识架构](zh-articles-langbot-v490-rag-plugin-architecture)
  - [深入 LangBot 插件系统：进程隔离、事件驱动与组件化架构](zh-articles-langbot-plugin-system-deep-dive)
- **教程与集成**
  - [在飞书里查询 GitHub 更新：Dify Workflow + GPT-6 Astra + LangBot 实战](zh-articles-dify-langbot-github-release-briefing)
  - [让客服问题走对分支：Dify + LangBot 钉钉、企业微信机器人实战](zh-articles-dify-langbot-support-triage)
  - [把群公告交给 Dify：用 GPT-6 Astra 和 LangBot 搭建 QQ、飞书写作助手](zh-articles-dify-langbot-writing-assistant)
  - [LangTARS：开源 AI Agent 远程控制电脑 — 支持接入 Dify 和 n8n 工作流](zh-articles-langtars-remote-pc-control-dify-n8n)
  - [5分钟将 DeepSeek R1 接入微信、企业微信与 Discord (免费教程)](zh-articles-connect-deepseek-to-wechat)
  - [5 分钟部署你的 AI 机器人到 Discord、Telegram 和微信](zh-articles-deploy-ai-bot-in-5-minutes)
  - [终于让 Dify Agent 在 Discord、Telegram 和 Slack 上跑起来了](zh-articles-dify-agent-discord-telegram-slack)
  - [用 Langflow 拖拽式工作流构建多平台 AI 机器人](zh-articles-langflow-drag-and-drop-ai-bot)
  - [用 n8n 和 LangBot 构建多平台 AI 聊天机器人](zh-articles-n8n-multi-platform-ai-chatbot)
  - [LangBot 4.6.0 外部知识库教程：集成 Dify 实现 RAG 对话](zh-articles-dify-langbot-rag-knowledge-base)
  - [Telegram：体验 LangBot 沙箱 Agent](zh-articles-langbot-telegram-sandbox-agent)
  - [LangBot 公众号：体验基础 AI 问答](zh-articles-langbot-wechat-official-account)
  - [企业微信客服：体验 LangBot 知识库](zh-articles-langbot-wecom-customer-service-knowledge-base)
- **公告**
  - [LangBot 博客正式上线](zh-articles-welcome)

</details>

<details>
<summary>API 参考</summary>

- **Service API**
  - [Service API 概述](zh-tags-readme)
  - [Webhooks](zh-tags-webhook)

</details>

<details>
<summary>Other pages</summary>

- [组件：知识检索器](zh-plugin-dev-components-knowledge-retriever)
- [企业支持与采购咨询](zh-tob-contact)
- [规模使用和商用指南](zh-tob-index)
- [消息平台稳定性](zh-tob-platform)
- [AI 内容合规性](zh-tob-provider)

</details>

</details>

<details>
<summary><strong>English</strong></summary>

<details>
<summary>Guides</summary>

- **Quick Start**
  - [Welcome to LangBot Documentation](en-insight-guide)
  - [Troubleshooting](en-insight-troubleshooting)
  - [Features](en-insight-features)
  - [Community Resources](en-insight-community)
  - [Data Collection Policy](en-insight-data-collection-policy)
- **Installation**
  - [Deploy with Package Manager](en-deploy-langbot-package)
  - [Docker Deployment](en-deploy-langbot-docker)
  - [Kubernetes Deployment](en-deploy-langbot-kubernetes)
  - [1Panel Deployment](en-deploy-langbot-one-click-1panel)
  - [aaPanel Deployment](en-deploy-langbot-one-click-bt)
  - [Manual Deployment](en-deploy-langbot-manual)
  - [System Environment Settings](en-deploy-settings)
  - [Update LangBot](en-deploy-update)
  - [Command](en-deploy-command)
- **Configure Bots**
  - [Bots](en-usage-platforms-readme)
  - [Discord](en-usage-platforms-discord)
  - [Telegram](en-usage-platforms-telegram)
  - [Slack](en-usage-platforms-slack)
  - [Mattermost](en-usage-platforms-mattermost)
  - [LINE](en-usage-platforms-line)
  - [Web Page Bot](en-usage-platforms-webpage)
  - [HTTP Bot](en-usage-platforms-http-bot)
  - [KOOK](en-usage-platforms-kook)
  - [Feishu](en-usage-platforms-lark)
  - [DingTalk](en-usage-platforms-dingtalk)
  - [WeChat Official Account](en-usage-platforms-wxoa)
  - **QQ (OneBot v11)**
    - [NapCat](en-usage-platforms-qq-aiocqhttp-napcat)
    - [Lagrange](en-usage-platforms-qq-aiocqhttp-lagrange)
    - [LiteLoaderQQNT](en-usage-platforms-qq-aiocqhttp-llonebot)
  - **Satori (QQ & Multi-Platform)**
    - [Lucky Lilla Desktop](en-usage-platforms-satori-llonebot)
  - **QQ Official Bot**
    - [QQ Official Bot API (Webhook)](en-usage-platforms-qq-official_webhook)
  - **WeCom (Enterprise WeChat)**
    - [WeCom](en-usage-platforms-wecom-wecom)
    - [WeCom Customer Service](en-usage-platforms-wecom-wecomcs)
    - [WeCom Intelligent Bot](en-usage-platforms-wecom-wecombot)
  - **WeChat**
    - [Personal WeChat (OpenClaw)](en-usage-platforms-wechat-weixin)
- **AI Configuration**
  - [Models](en-usage-models-readme)
  - [Pipelines](en-usage-pipelines-readme)
  - **Agent Platforms**
    - [Using Dify with LangBot](en-usage-pipelines-dify)
    - [Using n8n with LangBot](en-usage-pipelines-n8n)
    - [Using Langflow with LangBot](en-usage-pipelines-langflow)
    - [Integrating Coze API](en-usage-pipelines-coze)
    - [Using WeKnora with LangBot](en-usage-pipelines-weknora)
    - [Using DeerFlow with LangBot](en-usage-pipelines-deerflow)
  - [Knowledge Base](en-usage-knowledge-readme)
  - [MCP Server](en-usage-mcp-readme)
  - **Sandbox**
    - [Sandbox](en-usage-sandbox-readme)
    - [Runtimes and Extensions](en-usage-sandbox-runtime-relationships)
    - [Sandbox Configuration](en-usage-sandbox-config)
  - [Skills](en-usage-skills-readme)
- **Advanced Operations**
  - [Configure HTTP Reverse Proxy or Access LangBot Through Gateway](en-workshop-production-proxy-and-ssl)
  - [Network Configuration Details](en-workshop-network-details)
  - [MCP Ecosystem Details](en-workshop-mcp-details)
  - [Platform Feature Support](en-insight-platform-features)
  - **Third-Party Model Providers**
    - [Integrating LangBot with New API](en-workshop-newapi-integration)
    - [Integrating Models with PPIO Cloud API](en-workshop-ppio-integration)
    - [Integrating Models with 302 AI](en-workshop-302ai-integration)
- **Using Plugins**
  - [LangBot Plugins](en-plugin-plugin-intro)
  - [System Compatibility](en-plugin-compatibility)
- **Enterprise support**
  - [Enterprise Support](en-enterprise-overview)
  - [Service scope and response](en-enterprise-service-scope)
  - [Submit a ticket](en-enterprise-submit-ticket)
  - [Procurement and activation](en-enterprise-procurement)

</details>

<details>
<summary>Developers</summary>

- **Plugin Development**
  - [Plugin Development Tutorial](en-plugin-dev-tutor)
  - [Completing Plugin Configuration Information](en-plugin-dev-basic-info)
  - [Plugin permissions](en-plugin-dev-permissions)
  - [Plugin Directory Structure](en-plugin-dev-directory-structure)
  - **Component Development**
    - [Adding Components](en-plugin-dev-components-add)
    - [Component: Runner](en-plugin-dev-components-runner)
    - [Component: Event Listener](en-plugin-dev-components-event-listener)
    - [Component: Command](en-plugin-dev-components-command)
    - [Component: Tool](en-plugin-dev-components-tool)
    - [Component: Knowledge Engine](en-plugin-dev-components-knowledge-engine)
    - [Component: Parser](en-plugin-dev-components-parser)
    - [Component: Page](en-plugin-dev-components-page)
  - [Code Style Guide](en-plugin-dev-style)
  - [Certified plugins and shared runtime](en-plugin-certified-plugins)
  - **Publish Plugin**
    - [Publish to Plugin Marketplace](en-plugin-dev-publish-market)
    - [Distribute Plugins via GitHub](en-plugin-dev-publish-github)
  - [Migration Guide](en-plugin-dev-migration)
- **Plugin SDK API**
  - [Context APIs](en-plugin-dev-apis-agent-run)
  - [LangBot API](en-plugin-dev-apis-common)
  - [Workspace API](en-plugin-dev-apis-workspace)
  - [LLM request configuration](en-plugin-dev-apis-llm-requests)
  - [Platform APIs](en-plugin-dev-apis-platform)
  - [Pipeline Events and APIs](en-plugin-dev-apis-pipeline-events)
  - [Message Platform Entities](en-plugin-dev-apis-messages)
  - [Plugin Technical Details](en-plugin-dev-apis-tech-details)
- **Core Development**
  - [AI Assistant Context](en-develop-agent-context)
  - [Development Configuration](en-develop-dev-config)
  - [Debugging Plugin Runtime, CLI, SDK](en-develop-plugin-runtime)
  - [Component Architecture](en-develop-comp-arch)
  - [Implementing a Message Platform Adapter](en-workshop-impl-platform-adapter)

</details>

<details>
<summary>Articles</summary>

- **Browse**
  - [LangBot Articles](en-articles-index)
- **Product Updates**
  - [LangBot 4.11: Event-Driven Agents, Plugin Runners, and a Workspace Assistant](en-articles-langbot-v411-event-driven-agents)
  - [The new LangBot Cloud is here — and multi-user Workspaces are now in open source](en-articles-langbot-cloud-multi-user-workspaces)
- **Engineering**
  - [LangBot v4.10.0: Agentic Sandbox & Skills — Letting Your Agent Work Like a Developer](en-articles-langbot-v4100-sandbox-skills)
  - [LangBot v4.9.0: Full RAG Plugin Architecture — Knowledge Without Borders](en-articles-langbot-v490-rag-plugin-architecture)
  - [Deep Dive into the LangBot Plugin System: Process Isolation, Event-Driven Hooks, and Component Architecture](en-articles-langbot-plugin-system-deep-dive)
- **Tutorials & Integrations**
  - [Turn GitHub Releases into Telegram Briefings with Dify and LangBot](en-articles-dify-langbot-github-release-briefing)
  - [Route Support Questions in Discord and LINE with Dify and LangBot](en-articles-dify-langbot-support-triage)
  - [A Dify Writing Assistant for Discord and Telegram with GPT-6 Astra and LangBot](en-articles-dify-langbot-writing-assistant)
  - [LangTARS: Open-Source AI Agent for Remote PC Control — Works with Dify, n8n & 10+ Messaging Platforms](en-articles-langtars-remote-pc-control-dify-n8n)
  - [How to Connect DeepSeek R1 to WeChat, Discord & Telegram in 5 Minutes (FREE)](en-articles-connect-deepseek-to-wechat)
  - [Deploy Your Own AI Bot to Discord, Telegram & WeChat in 5 Minutes](en-articles-deploy-ai-bot-in-5-minutes)
  - [Finally Got My Dify Agent Working in Discord, Telegram and Slack](en-articles-dify-agent-discord-telegram-slack)
  - [How I Built a Multi-Platform AI Bot with Langflow's Drag-and-Drop Workflows](en-articles-langflow-drag-and-drop-ai-bot)
  - [How I Built a Multi-Platform AI Chatbot with n8n and LangBot](en-articles-n8n-multi-platform-ai-chatbot)
  - [LangBot 4.6.0 External Knowledge Base Tutorial: Integrating Dify with LangBot for RAG-powered Conversations](en-articles-dify-langbot-rag-knowledge-base)
- **Announcements**
  - [Introducing the LangBot Blog](en-articles-welcome)

</details>

<details>
<summary>API Reference</summary>

- **Service API**
  - [Service API Overview](en-tags-readme)
  - [Webhooks](en-tags-webhook)

</details>

<details>
<summary>Other pages</summary>

- [Component: Knowledge Retriever](en-plugin-dev-components-knowledge-retriever)

</details>

</details>

<details>
<summary><strong>日本語</strong></summary>

<details>
<summary>ガイド</summary>

- **クイックスタート**
  - [LangBotドキュメントへようこそ](ja-insight-guide)
  - [トラブルシューティング](ja-insight-troubleshooting)
  - [機能](ja-insight-features)
  - [コミュニティリソース](ja-insight-community)
  - [データ収集ポリシー](ja-insight-data-collection-policy)
- **インストール**
  - [パッケージマネージャーでのデプロイ](ja-deploy-langbot-package)
  - [Dockerデプロイ](ja-deploy-langbot-docker)
  - [Kubernetes デプロイ](ja-deploy-langbot-kubernetes)
  - [1Panelデプロイ](ja-deploy-langbot-one-click-1panel)
  - [aaPanelデプロイ](ja-deploy-langbot-one-click-bt)
  - [手動デプロイ](ja-deploy-langbot-manual)
  - [システム環境設定](ja-deploy-settings)
  - [LangBotの更新](ja-deploy-update)
  - [コマンド](ja-deploy-command)
- **ボットを設定**
  - [ボット（Bots）](ja-usage-platforms-readme)
  - [Discord](ja-usage-platforms-discord)
  - [Telegram](ja-usage-platforms-telegram)
  - [Slack](ja-usage-platforms-slack)
  - [Mattermost](ja-usage-platforms-mattermost)
  - [LINE](ja-usage-platforms-line)
  - [ウェブページボット](ja-usage-platforms-webpage)
  - [HTTP ボット](ja-usage-platforms-http-bot)
  - [KOOK](ja-usage-platforms-kook)
  - [Feishu](ja-usage-platforms-lark)
  - [DingTalk](ja-usage-platforms-dingtalk)
  - [WeChat Official Account](ja-usage-platforms-wxoa)
  - **QQ (OneBot v11)**
    - [NapCat](ja-usage-platforms-qq-aiocqhttp-napcat)
    - [Lagrange](ja-usage-platforms-qq-aiocqhttp-lagrange)
    - [LiteLoaderQQNT](ja-usage-platforms-qq-aiocqhttp-llonebot)
  - **Satori（QQ等マルチプラットフォーム）**
    - [Lucky Lilla Desktop](ja-usage-platforms-satori-llonebot)
  - **QQ 公式ボット**
    - [QQ 公式ボット API（Webhook）](ja-usage-platforms-qq-official_webhook)
  - **WeCom（企業微信）**
    - [WeCom](ja-usage-platforms-wecom-wecom)
    - [企業微信カスタマーサービス](ja-usage-platforms-wecom-wecomcs)
    - [WeCom インテリジェントボット](ja-usage-platforms-wecom-wecombot)
  - **WeChat**
    - [個人 WeChat（OpenClaw）](ja-usage-platforms-wechat-weixin)
- **AI 設定**
  - [モデル (Models)](ja-usage-models-readme)
  - [対話パイプライン (Pipelines)](ja-usage-pipelines-readme)
  - **Agent プラットフォーム**
    - [LangBotでのDifyの使用](ja-usage-pipelines-dify)
    - [LangBotでのn8nの使用](ja-usage-pipelines-n8n)
    - [LangBotでのLangflowの使用](ja-usage-pipelines-langflow)
    - [Coze APIの統合](ja-usage-pipelines-coze)
    - [LangBot で WeKnora を使用する](ja-usage-pipelines-weknora)
    - [LangBot で DeerFlow を使用する](ja-usage-pipelines-deerflow)
  - [ナレッジベース](ja-usage-knowledge-readme)
  - [MCP サーバー](ja-usage-mcp-readme)
  - **サンドボックス**
    - [サンドボックス (Sandbox)](ja-usage-sandbox-readme)
    - [ランタイムと拡張機能の関係](ja-usage-sandbox-runtime-relationships)
    - [サンドボックス設定](ja-usage-sandbox-config)
  - [スキル (Skills)](ja-usage-skills-readme)
- **運用ガイド**
  - [HTTPリバースプロキシの設定またはゲートウェイ経由でのLangBotへのアクセス](ja-workshop-production-proxy-and-ssl)
  - [ネットワーク設定の詳細](ja-workshop-network-details)
  - [MCPエコシステムの詳細](ja-workshop-mcp-details)
  - [各メッセージプラットフォームの機能サポート](ja-insight-platform-features)
  - **サードパーティモデル接続**
    - [LangBotとNew APIの統合](ja-workshop-newapi-integration)
    - [PPIO Cloud APIとのモデル統合](ja-workshop-ppio-integration)
    - [302 AIとのモデル統合](ja-workshop-302ai-integration)
- **プラグインの利用**
  - [LangBotプラグイン](ja-plugin-plugin-intro)
  - [システム互換性](ja-plugin-compatibility)
- **企業サポート**
  - [エンタープライズサポート](ja-enterprise-overview)
  - [サービス範囲と応答](ja-enterprise-service-scope)
  - [チケットの送信](ja-enterprise-submit-ticket)
  - [調達と利用開始](ja-enterprise-procurement)

</details>

<details>
<summary>開発者</summary>

- **プラグイン開発**
  - [プラグイン開発チュートリアル](ja-plugin-dev-tutor)
  - [プラグイン設定情報の完成](ja-plugin-dev-basic-info)
  - [プラグインの権限](ja-plugin-dev-permissions)
  - [プラグインディレクトリ構造](ja-plugin-dev-directory-structure)
  - **コンポーネント開発**
    - [コンポーネントの追加](ja-plugin-dev-components-add)
    - [コンポーネント: Runner](ja-plugin-dev-components-runner)
    - [コンポーネント: イベントリスナー](ja-plugin-dev-components-event-listener)
    - [コンポーネント: Command](ja-plugin-dev-components-command)
    - [コンポーネント: Tool](ja-plugin-dev-components-tool)
    - [コンポーネント: 知識エンジン](ja-plugin-dev-components-knowledge-engine)
    - [コンポーネント: パーサー](ja-plugin-dev-components-parser)
    - [コンポーネント：ページ](ja-plugin-dev-components-page)
  - [コードスタイルガイド](ja-plugin-dev-style)
  - [認証プラグインと共有実行](ja-plugin-certified-plugins)
  - **プラグインを配布**
    - [プラグインマーケットプレイスに公開](ja-plugin-dev-publish-market)
    - [GitHub経由でプラグインを配布](ja-plugin-dev-publish-github)
  - [移行ガイド](ja-plugin-dev-migration)
- **プラグイン SDK API**
  - [コンテキスト API](ja-plugin-dev-apis-agent-run)
  - [LangBot API](ja-plugin-dev-apis-common)
  - [ワークスペース API](ja-plugin-dev-apis-workspace)
  - [LLM リクエスト設定](ja-plugin-dev-apis-llm-requests)
  - [プラットフォーム API](ja-plugin-dev-apis-platform)
  - [パイプラインイベントとAPI](ja-plugin-dev-apis-pipeline-events)
  - [メッセージプラットフォームエンティティ](ja-plugin-dev-apis-messages)
  - [プラグイン技術詳細](ja-plugin-dev-apis-tech-details)
- **コア開発**
  - [AI アシスタント開発コンテキスト](ja-develop-agent-context)
  - [開発設定](ja-develop-dev-config)
  - [プラグインランタイム、CLI、SDKのデバッグ](ja-develop-plugin-runtime)
  - [コンポーネントアーキテクチャ](ja-develop-comp-arch)
  - [メッセージプラットフォームアダプターの実装](ja-workshop-impl-platform-adapter)

</details>

<details>
<summary>記事</summary>

- **一覧**
  - [LangBot 記事](ja-articles-index)
- **製品アップデート**
  - [LangBot 4.11：イベント駆動エージェントとプラグイン化された Runner](ja-articles-langbot-v411-event-driven-agents)
  - [新しい LangBot Cloud が公開—オープンソース版もマルチユーザー Workspace に対応](ja-articles-langbot-cloud-multi-user-workspaces)
- **エンジニアリング**
  - [LangBot v4.10.0：Agent Sandbox と Skills](ja-articles-langbot-v4100-sandbox-skills)
  - [LangBot v4.9.0：完全プラグイン化された RAG アーキテクチャ](ja-articles-langbot-v490-rag-plugin-architecture)
  - [LangBot プラグインシステム詳解：プロセス分離・イベント駆動・コンポーネント設計](ja-articles-langbot-plugin-system-deep-dive)
- **チュートリアルと連携**
  - [Turn GitHub Releases into Telegram Briefings with Dify and LangBot](ja-articles-dify-langbot-github-release-briefing)
  - [Route Support Questions in Discord and LINE with Dify and LangBot](ja-articles-dify-langbot-support-triage)
  - [A Dify Writing Assistant for Discord and Telegram with GPT-6 Astra and LangBot](ja-articles-dify-langbot-writing-assistant)
  - [LangTARS：Dify・n8n と連携するオープンソース PC 操作 Agent](ja-articles-langtars-remote-pc-control-dify-n8n)
  - [DeepSeek R1 を WeChat・Discord・Telegram に5分で接続する方法](ja-articles-connect-deepseek-to-wechat)
  - [AI Bot を Discord・Telegram・WeChat に5分でデプロイ](ja-articles-deploy-ai-bot-in-5-minutes)
  - [Dify Agent を Discord・Telegram・Slack で動かす](ja-articles-dify-agent-discord-telegram-slack)
  - [Langflow のドラッグ＆ドロップでマルチプラットフォーム AI Bot を構築](ja-articles-langflow-drag-and-drop-ai-bot)
  - [n8n と LangBot でマルチプラットフォーム AI Chatbot を構築](ja-articles-n8n-multi-platform-ai-chatbot)
  - [LangBot 4.6.0 外部ナレッジベース入門：Dify と連携した RAG 会話](ja-articles-dify-langbot-rag-knowledge-base)
- **お知らせ**
  - [LangBot Blog のご紹介](ja-articles-welcome)

</details>

<details>
<summary>API リファレンス</summary>

- **Service API**
  - [Service API 概要](ja-tags-readme)
  - [Webhook](ja-tags-webhook)

</details>

<details>
<summary>Other pages</summary>

- [コンポーネント: ナレッジリトリーバー](ja-plugin-dev-components-knowledge-retriever)

</details>

</details>
