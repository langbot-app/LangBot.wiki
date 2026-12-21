## LangBot Documentation

[Home](Home)

<details open>
<summary><strong>简体中文</strong></summary>

<details open>
<summary>指南</summary>

- **快速开始**
  - [LangBot 文档](zh-insight-guide)
  - [故障排查](zh-insight-troubleshooting)
  - [特性规格](zh-insight-features)
  - [社区资源](zh-insight-community)
  - [数据收集政策](zh-insight-data-collection-policy)
- **安装部署**
  - [一行命令安装（推荐）](zh-deploy-langbot-one-line)
  - [Docker部署](zh-deploy-langbot-docker)
  - **面板 / NAS 一键部署**
    - [1Panel部署](zh-deploy-langbot-one-click-1panel)
    - [宝塔面板部署](zh-deploy-langbot-one-click-bt)
    - [飞牛 fnOS 部署](zh-deploy-langbot-one-click-fnos)
  - [Kubernetes 部署](zh-deploy-langbot-kubernetes)
  - [使用包管理器部署](zh-deploy-langbot-package)
  - [手动部署](zh-deploy-langbot-manual)
  - [社区部署脚本](zh-deploy-community-scripts)
  - [使用 lbctl 管理 LangBot](zh-deploy-lbctl)
  - [更新 LangBot](zh-deploy-update)
- **配置机器人**
  - [机器人 (Bots)](zh-usage-platforms-readme)
  - [主动消息](zh-usage-platforms-proactive-messages)
  - [推送链接](zh-usage-platforms-push-links)
  - [系统命令](zh-deploy-system-commands)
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
  - [WhatsApp](zh-usage-platforms-whatsapp)
  - [Zalo Bot](zh-usage-platforms-zalo)
  - [页面机器人](zh-usage-platforms-webpage)
  - [HTTP 通用接入](zh-usage-platforms-http-bot)
- **配置 AI 能力**
  - [模型 (Models)](zh-usage-models-readme)
  - [聊天 (Chat)](zh-usage-pipelines-readme)
  - [工作流](zh-usage-workflows)
  - [工作区助手](zh-usage-workspace-assistant)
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
- **接入实例**
  - [接入实例](zh-recipes-index)
  - **Dify**
    - [把 Dify 接入Telegram](zh-recipes-dify-telegram)
    - [把 Dify 接入Discord](zh-recipes-dify-discord)
    - [把 Dify 接入Slack](zh-recipes-dify-slack)
    - [把 Dify 接入飞书](zh-recipes-dify-lark)
    - [把 Dify 接入钉钉](zh-recipes-dify-dingtalk)
    - [把 Dify 接入企业微信应用](zh-recipes-dify-wecom)
    - [把 Dify 接入企业微信智能机器人](zh-recipes-dify-wecombot)
    - [把 Dify 接入微信客服](zh-recipes-dify-wecomcs)
    - [把 Dify 接入微信公众号](zh-recipes-dify-wechat-official-account)
    - [把 Dify 接入QQ 官方机器人](zh-recipes-dify-qq-official)
    - [把 Dify 接入LINE](zh-recipes-dify-line)
    - [把 Dify 接入KOOK](zh-recipes-dify-kook)
    - [把 Dify 接入Mattermost](zh-recipes-dify-mattermost)
    - [把 Dify 接入网页聊天挂件](zh-recipes-dify-web-page)
  - **n8n**
    - [把 n8n 接入Telegram](zh-recipes-n8n-telegram)
    - [把 n8n 接入Discord](zh-recipes-n8n-discord)
    - [把 n8n 接入Slack](zh-recipes-n8n-slack)
    - [把 n8n 接入飞书](zh-recipes-n8n-lark)
    - [把 n8n 接入钉钉](zh-recipes-n8n-dingtalk)
    - [把 n8n 接入企业微信应用](zh-recipes-n8n-wecom)
    - [把 n8n 接入企业微信智能机器人](zh-recipes-n8n-wecombot)
    - [把 n8n 接入微信客服](zh-recipes-n8n-wecomcs)
    - [把 n8n 接入微信公众号](zh-recipes-n8n-wechat-official-account)
    - [把 n8n 接入QQ 官方机器人](zh-recipes-n8n-qq-official)
    - [把 n8n 接入LINE](zh-recipes-n8n-line)
    - [把 n8n 接入KOOK](zh-recipes-n8n-kook)
    - [把 n8n 接入Mattermost](zh-recipes-n8n-mattermost)
    - [把 n8n 接入网页聊天挂件](zh-recipes-n8n-web-page)
  - **Coze**
    - [把 Coze 接入Telegram](zh-recipes-coze-telegram)
    - [把 Coze 接入Discord](zh-recipes-coze-discord)
    - [把 Coze 接入Slack](zh-recipes-coze-slack)
    - [把 Coze 接入飞书](zh-recipes-coze-lark)
    - [把 Coze 接入钉钉](zh-recipes-coze-dingtalk)
    - [把 Coze 接入企业微信应用](zh-recipes-coze-wecom)
    - [把 Coze 接入企业微信智能机器人](zh-recipes-coze-wecombot)
    - [把 Coze 接入微信客服](zh-recipes-coze-wecomcs)
    - [把 Coze 接入微信公众号](zh-recipes-coze-wechat-official-account)
    - [把 Coze 接入QQ 官方机器人](zh-recipes-coze-qq-official)
    - [把 Coze 接入LINE](zh-recipes-coze-line)
    - [把 Coze 接入KOOK](zh-recipes-coze-kook)
    - [把 Coze 接入Mattermost](zh-recipes-coze-mattermost)
    - [把 Coze 接入网页聊天挂件](zh-recipes-coze-web-page)
  - **Langflow**
    - [把 Langflow 接入Telegram](zh-recipes-langflow-telegram)
    - [把 Langflow 接入Discord](zh-recipes-langflow-discord)
    - [把 Langflow 接入Slack](zh-recipes-langflow-slack)
    - [把 Langflow 接入飞书](zh-recipes-langflow-lark)
    - [把 Langflow 接入钉钉](zh-recipes-langflow-dingtalk)
    - [把 Langflow 接入企业微信应用](zh-recipes-langflow-wecom)
    - [把 Langflow 接入企业微信智能机器人](zh-recipes-langflow-wecombot)
    - [把 Langflow 接入微信客服](zh-recipes-langflow-wecomcs)
    - [把 Langflow 接入微信公众号](zh-recipes-langflow-wechat-official-account)
    - [把 Langflow 接入QQ 官方机器人](zh-recipes-langflow-qq-official)
    - [把 Langflow 接入LINE](zh-recipes-langflow-line)
    - [把 Langflow 接入KOOK](zh-recipes-langflow-kook)
    - [把 Langflow 接入Mattermost](zh-recipes-langflow-mattermost)
    - [把 Langflow 接入网页聊天挂件](zh-recipes-langflow-web-page)
  - **DeepSeek**
    - [用 DeepSeek 搭建Telegram AI 机器人](zh-recipes-deepseek-telegram)
    - [用 DeepSeek 搭建Discord AI 机器人](zh-recipes-deepseek-discord)
    - [用 DeepSeek 搭建Slack AI 机器人](zh-recipes-deepseek-slack)
    - [用 DeepSeek 搭建飞书 AI 机器人](zh-recipes-deepseek-lark)
    - [用 DeepSeek 搭建钉钉 AI 机器人](zh-recipes-deepseek-dingtalk)
    - [用 DeepSeek 搭建企业微信应用 AI 机器人](zh-recipes-deepseek-wecom)
    - [用 DeepSeek 搭建企业微信智能机器人 AI 机器人](zh-recipes-deepseek-wecombot)
    - [用 DeepSeek 搭建微信客服 AI 机器人](zh-recipes-deepseek-wecomcs)
    - [用 DeepSeek 搭建微信公众号 AI 机器人](zh-recipes-deepseek-wechat-official-account)
    - [用 DeepSeek 搭建QQ 官方机器人 AI 机器人](zh-recipes-deepseek-qq-official)
    - [用 DeepSeek 搭建LINE AI 机器人](zh-recipes-deepseek-line)
    - [用 DeepSeek 搭建KOOK AI 机器人](zh-recipes-deepseek-kook)
    - [用 DeepSeek 搭建Mattermost AI 机器人](zh-recipes-deepseek-mattermost)
    - [用 DeepSeek 搭建网页聊天挂件 AI 机器人](zh-recipes-deepseek-web-page)
  - **OpenAI (ChatGPT models)**
    - [用 OpenAI (ChatGPT models) 搭建Telegram AI 机器人](zh-recipes-openai-telegram)
    - [用 OpenAI (ChatGPT models) 搭建Discord AI 机器人](zh-recipes-openai-discord)
    - [用 OpenAI (ChatGPT models) 搭建Slack AI 机器人](zh-recipes-openai-slack)
    - [用 OpenAI (ChatGPT models) 搭建飞书 AI 机器人](zh-recipes-openai-lark)
    - [用 OpenAI (ChatGPT models) 搭建钉钉 AI 机器人](zh-recipes-openai-dingtalk)
    - [用 OpenAI (ChatGPT models) 搭建企业微信应用 AI 机器人](zh-recipes-openai-wecom)
    - [用 OpenAI (ChatGPT models) 搭建企业微信智能机器人 AI 机器人](zh-recipes-openai-wecombot)
    - [用 OpenAI (ChatGPT models) 搭建微信客服 AI 机器人](zh-recipes-openai-wecomcs)
    - [用 OpenAI (ChatGPT models) 搭建微信公众号 AI 机器人](zh-recipes-openai-wechat-official-account)
    - [用 OpenAI (ChatGPT models) 搭建QQ 官方机器人 AI 机器人](zh-recipes-openai-qq-official)
    - [用 OpenAI (ChatGPT models) 搭建LINE AI 机器人](zh-recipes-openai-line)
    - [用 OpenAI (ChatGPT models) 搭建KOOK AI 机器人](zh-recipes-openai-kook)
    - [用 OpenAI (ChatGPT models) 搭建Mattermost AI 机器人](zh-recipes-openai-mattermost)
    - [用 OpenAI (ChatGPT models) 搭建网页聊天挂件 AI 机器人](zh-recipes-openai-web-page)
  - **Claude**
    - [用 Claude 搭建Telegram AI 机器人](zh-recipes-claude-telegram)
    - [用 Claude 搭建Discord AI 机器人](zh-recipes-claude-discord)
    - [用 Claude 搭建Slack AI 机器人](zh-recipes-claude-slack)
    - [用 Claude 搭建飞书 AI 机器人](zh-recipes-claude-lark)
    - [用 Claude 搭建钉钉 AI 机器人](zh-recipes-claude-dingtalk)
    - [用 Claude 搭建企业微信应用 AI 机器人](zh-recipes-claude-wecom)
    - [用 Claude 搭建企业微信智能机器人 AI 机器人](zh-recipes-claude-wecombot)
    - [用 Claude 搭建微信客服 AI 机器人](zh-recipes-claude-wecomcs)
    - [用 Claude 搭建微信公众号 AI 机器人](zh-recipes-claude-wechat-official-account)
    - [用 Claude 搭建QQ 官方机器人 AI 机器人](zh-recipes-claude-qq-official)
    - [用 Claude 搭建LINE AI 机器人](zh-recipes-claude-line)
    - [用 Claude 搭建KOOK AI 机器人](zh-recipes-claude-kook)
    - [用 Claude 搭建Mattermost AI 机器人](zh-recipes-claude-mattermost)
    - [用 Claude 搭建网页聊天挂件 AI 机器人](zh-recipes-claude-web-page)
  - **Gemini**
    - [用 Gemini 搭建Telegram AI 机器人](zh-recipes-gemini-telegram)
    - [用 Gemini 搭建Discord AI 机器人](zh-recipes-gemini-discord)
    - [用 Gemini 搭建Slack AI 机器人](zh-recipes-gemini-slack)
    - [用 Gemini 搭建飞书 AI 机器人](zh-recipes-gemini-lark)
    - [用 Gemini 搭建钉钉 AI 机器人](zh-recipes-gemini-dingtalk)
    - [用 Gemini 搭建企业微信应用 AI 机器人](zh-recipes-gemini-wecom)
    - [用 Gemini 搭建企业微信智能机器人 AI 机器人](zh-recipes-gemini-wecombot)
    - [用 Gemini 搭建微信客服 AI 机器人](zh-recipes-gemini-wecomcs)
    - [用 Gemini 搭建微信公众号 AI 机器人](zh-recipes-gemini-wechat-official-account)
    - [用 Gemini 搭建QQ 官方机器人 AI 机器人](zh-recipes-gemini-qq-official)
    - [用 Gemini 搭建LINE AI 机器人](zh-recipes-gemini-line)
    - [用 Gemini 搭建KOOK AI 机器人](zh-recipes-gemini-kook)
    - [用 Gemini 搭建Mattermost AI 机器人](zh-recipes-gemini-mattermost)
    - [用 Gemini 搭建网页聊天挂件 AI 机器人](zh-recipes-gemini-web-page)
  - **Qwen**
    - [用 Qwen 搭建Telegram AI 机器人](zh-recipes-qwen-telegram)
    - [用 Qwen 搭建Discord AI 机器人](zh-recipes-qwen-discord)
    - [用 Qwen 搭建Slack AI 机器人](zh-recipes-qwen-slack)
    - [用 Qwen 搭建飞书 AI 机器人](zh-recipes-qwen-lark)
    - [用 Qwen 搭建钉钉 AI 机器人](zh-recipes-qwen-dingtalk)
    - [用 Qwen 搭建企业微信应用 AI 机器人](zh-recipes-qwen-wecom)
    - [用 Qwen 搭建企业微信智能机器人 AI 机器人](zh-recipes-qwen-wecombot)
    - [用 Qwen 搭建微信客服 AI 机器人](zh-recipes-qwen-wecomcs)
    - [用 Qwen 搭建微信公众号 AI 机器人](zh-recipes-qwen-wechat-official-account)
    - [用 Qwen 搭建QQ 官方机器人 AI 机器人](zh-recipes-qwen-qq-official)
    - [用 Qwen 搭建LINE AI 机器人](zh-recipes-qwen-line)
    - [用 Qwen 搭建KOOK AI 机器人](zh-recipes-qwen-kook)
    - [用 Qwen 搭建Mattermost AI 机器人](zh-recipes-qwen-mattermost)
    - [用 Qwen 搭建网页聊天挂件 AI 机器人](zh-recipes-qwen-web-page)
  - **Ollama**
    - [用 Ollama 搭建Telegram AI 机器人](zh-recipes-ollama-telegram)
    - [用 Ollama 搭建Discord AI 机器人](zh-recipes-ollama-discord)
    - [用 Ollama 搭建Slack AI 机器人](zh-recipes-ollama-slack)
    - [用 Ollama 搭建飞书 AI 机器人](zh-recipes-ollama-lark)
    - [用 Ollama 搭建钉钉 AI 机器人](zh-recipes-ollama-dingtalk)
    - [用 Ollama 搭建企业微信应用 AI 机器人](zh-recipes-ollama-wecom)
    - [用 Ollama 搭建企业微信智能机器人 AI 机器人](zh-recipes-ollama-wecombot)
    - [用 Ollama 搭建微信客服 AI 机器人](zh-recipes-ollama-wecomcs)
    - [用 Ollama 搭建微信公众号 AI 机器人](zh-recipes-ollama-wechat-official-account)
    - [用 Ollama 搭建QQ 官方机器人 AI 机器人](zh-recipes-ollama-qq-official)
    - [用 Ollama 搭建LINE AI 机器人](zh-recipes-ollama-line)
    - [用 Ollama 搭建KOOK AI 机器人](zh-recipes-ollama-kook)
    - [用 Ollama 搭建Mattermost AI 机器人](zh-recipes-ollama-mattermost)
    - [用 Ollama 搭建网页聊天挂件 AI 机器人](zh-recipes-ollama-web-page)
- **进阶运维**
  - [系统环境设置](zh-deploy-settings)
  - [告警](zh-deploy-alerts)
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
    - [组件：Webhook](zh-plugin-dev-components-webhook)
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
  - [消息生命周期事件和 API](zh-plugin-dev-apis-pipeline-events)
  - [消息平台实体](zh-plugin-dev-apis-messages)
  - [插件技术细节](zh-plugin-dev-apis-tech-details)
- **核心开发**
  - [AI 助手开发上下文](zh-develop-agent-context)
  - [开发配置](zh-develop-dev-config)
  - [Artifact 文件接口](zh-develop-artifacts)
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
  - [LangBot 4.12 工作流来了，说一句话 AI 全自动搭好](zh-articles-langbot-v412-workflows)
  - [LangBot 4.11：从消息回复走向事件驱动智能体](zh-articles-langbot-v411-event-driven-agents)
  - [LangBot Cloud 新版上线：多用户 Workspace 也来到开源版](zh-articles-langbot-cloud-multi-user-workspaces)
- **技术解析**
  - [LangBot v4.10.0：Agent 沙箱与技能——让 Agent 真正像开发者一样工作](zh-articles-langbot-v4100-sandbox-skills)
  - [LangBot v4.9.0：知识库全面插件化——RAG 引擎、解析器与无边界知识架构](zh-articles-langbot-v490-rag-plugin-architecture)
  - [深入 LangBot 插件系统：进程隔离、事件驱动与组件化架构](zh-articles-langbot-plugin-system-deep-dive)
- **教程与集成**
  - [LangBot Agent Team 接入 OceanBase PowerContext 的跨沙箱交接实测](zh-articles-powercontext-handoff)
  - [一句话给社群机器人加上报名和早安提醒](zh-articles-community-bot-workflow-signups)
  - [在 Dify 搭好的 Agent，放进群里就能直接用](zh-articles-dify-new-agent)
  - [把大肥鱼放进 QQ 群，真正要动的只有四个地方](zh-articles-dafeiyu-cloud)
  - [登录就有 DeepSeek：给群聊 AI 定下的三个取舍](zh-articles-dafeiyu-qq)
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
  - [LangBot 登上 GitHub Trending 第一](zh-articles-github-trending-2026-12)
  - [LangBot 博客正式上线](zh-articles-welcome)

</details>

<details>
<summary>API 参考</summary>

- **Service API**
  - [Service API 概述](zh-tags-readme)
  - [Webhooks](zh-tags-webhook)
  - [MCP 服务](zh-deploy-mcp-server)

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
  - [LangBot Documentation](en-insight-guide)
  - [Troubleshooting](en-insight-troubleshooting)
  - [Features](en-insight-features)
  - [Community Resources](en-insight-community)
  - [Data Collection Policy](en-insight-data-collection-policy)
- **Installation**
  - [One-Line Install (Recommended)](en-deploy-langbot-one-line)
  - [Docker Deployment](en-deploy-langbot-docker)
  - **Panels & NAS**
    - [1Panel Deployment](en-deploy-langbot-one-click-1panel)
    - [aaPanel Deployment](en-deploy-langbot-one-click-bt)
    - [fnOS Deployment](en-deploy-langbot-one-click-fnos)
  - [Kubernetes Deployment](en-deploy-langbot-kubernetes)
  - [Deploy with Package Manager](en-deploy-langbot-package)
  - [Manual Deployment](en-deploy-langbot-manual)
  - [Community Deployment Scripts](en-deploy-community-scripts)
  - [Manage LangBot with lbctl](en-deploy-lbctl)
  - [Update LangBot](en-deploy-update)
- **Configure Bots**
  - [Bots](en-usage-platforms-readme)
  - [Proactive messages](en-usage-platforms-proactive-messages)
  - [Push links](en-usage-platforms-push-links)
  - [System commands](en-deploy-system-commands)
  - [Discord](en-usage-platforms-discord)
  - [Telegram](en-usage-platforms-telegram)
  - [Slack](en-usage-platforms-slack)
  - [Mattermost](en-usage-platforms-mattermost)
  - [LINE](en-usage-platforms-line)
  - [WhatsApp](en-usage-platforms-whatsapp)
  - [Zalo Bot](en-usage-platforms-zalo)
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
  - [Chat](en-usage-pipelines-readme)
  - [Workflows](en-usage-workflows)
  - [Workspace Assistant](en-usage-workspace-assistant)
  - **Agent Platforms**
    - [Using Dify with LangBot](en-usage-pipelines-dify)
    - [Using n8n with LangBot](en-usage-pipelines-n8n)
    - [Using Langflow with LangBot](en-usage-pipelines-langflow)
    - [Integrating Coze API](en-usage-pipelines-coze)
    - [Using WeKnora with LangBot](en-usage-pipelines-weknora)
    - [Using DeerFlow with LangBot](en-usage-pipelines-deerflow)
    - [Using Katonic with LangBot](en-usage-pipelines-katonic)
  - [Knowledge Base](en-usage-knowledge-readme)
  - [MCP Server](en-usage-mcp-readme)
  - **Sandbox**
    - [Sandbox](en-usage-sandbox-readme)
    - [Runtimes and Extensions](en-usage-sandbox-runtime-relationships)
    - [Sandbox Configuration](en-usage-sandbox-config)
  - [Skills](en-usage-skills-readme)
- **Integration Recipes**
  - [Integration Recipes](en-recipes-index)
  - **Dify**
    - [Connect Dify to Telegram](en-recipes-dify-telegram)
    - [Connect Dify to Discord](en-recipes-dify-discord)
    - [Connect Dify to Slack](en-recipes-dify-slack)
    - [Connect Dify to Lark (Feishu)](en-recipes-dify-lark)
    - [Connect Dify to DingTalk](en-recipes-dify-dingtalk)
    - [Connect Dify to WeCom (internal app)](en-recipes-dify-wecom)
    - [Connect Dify to WeCom Intelligent Bot](en-recipes-dify-wecombot)
    - [Connect Dify to WeCom Customer Service](en-recipes-dify-wecomcs)
    - [Connect Dify to WeChat Official Account](en-recipes-dify-wechat-official-account)
    - [Connect Dify to QQ Official Bot](en-recipes-dify-qq-official)
    - [Connect Dify to LINE](en-recipes-dify-line)
    - [Connect Dify to KOOK](en-recipes-dify-kook)
    - [Connect Dify to Mattermost](en-recipes-dify-mattermost)
    - [Connect Dify to a website chat widget](en-recipes-dify-web-page)
  - **n8n**
    - [Connect n8n to Telegram](en-recipes-n8n-telegram)
    - [Connect n8n to Discord](en-recipes-n8n-discord)
    - [Connect n8n to Slack](en-recipes-n8n-slack)
    - [Connect n8n to Lark (Feishu)](en-recipes-n8n-lark)
    - [Connect n8n to DingTalk](en-recipes-n8n-dingtalk)
    - [Connect n8n to WeCom (internal app)](en-recipes-n8n-wecom)
    - [Connect n8n to WeCom Intelligent Bot](en-recipes-n8n-wecombot)
    - [Connect n8n to WeCom Customer Service](en-recipes-n8n-wecomcs)
    - [Connect n8n to WeChat Official Account](en-recipes-n8n-wechat-official-account)
    - [Connect n8n to QQ Official Bot](en-recipes-n8n-qq-official)
    - [Connect n8n to LINE](en-recipes-n8n-line)
    - [Connect n8n to KOOK](en-recipes-n8n-kook)
    - [Connect n8n to Mattermost](en-recipes-n8n-mattermost)
    - [Connect n8n to a website chat widget](en-recipes-n8n-web-page)
  - **Coze**
    - [Connect Coze to Telegram](en-recipes-coze-telegram)
    - [Connect Coze to Discord](en-recipes-coze-discord)
    - [Connect Coze to Slack](en-recipes-coze-slack)
    - [Connect Coze to Lark (Feishu)](en-recipes-coze-lark)
    - [Connect Coze to DingTalk](en-recipes-coze-dingtalk)
    - [Connect Coze to WeCom (internal app)](en-recipes-coze-wecom)
    - [Connect Coze to WeCom Intelligent Bot](en-recipes-coze-wecombot)
    - [Connect Coze to WeCom Customer Service](en-recipes-coze-wecomcs)
    - [Connect Coze to WeChat Official Account](en-recipes-coze-wechat-official-account)
    - [Connect Coze to QQ Official Bot](en-recipes-coze-qq-official)
    - [Connect Coze to LINE](en-recipes-coze-line)
    - [Connect Coze to KOOK](en-recipes-coze-kook)
    - [Connect Coze to Mattermost](en-recipes-coze-mattermost)
    - [Connect Coze to a website chat widget](en-recipes-coze-web-page)
  - **Langflow**
    - [Connect Langflow to Telegram](en-recipes-langflow-telegram)
    - [Connect Langflow to Discord](en-recipes-langflow-discord)
    - [Connect Langflow to Slack](en-recipes-langflow-slack)
    - [Connect Langflow to Lark (Feishu)](en-recipes-langflow-lark)
    - [Connect Langflow to DingTalk](en-recipes-langflow-dingtalk)
    - [Connect Langflow to WeCom (internal app)](en-recipes-langflow-wecom)
    - [Connect Langflow to WeCom Intelligent Bot](en-recipes-langflow-wecombot)
    - [Connect Langflow to WeCom Customer Service](en-recipes-langflow-wecomcs)
    - [Connect Langflow to WeChat Official Account](en-recipes-langflow-wechat-official-account)
    - [Connect Langflow to QQ Official Bot](en-recipes-langflow-qq-official)
    - [Connect Langflow to LINE](en-recipes-langflow-line)
    - [Connect Langflow to KOOK](en-recipes-langflow-kook)
    - [Connect Langflow to Mattermost](en-recipes-langflow-mattermost)
    - [Connect Langflow to a website chat widget](en-recipes-langflow-web-page)
  - **DeepSeek**
    - [Build a Telegram AI Bot with DeepSeek](en-recipes-deepseek-telegram)
    - [Build a Discord AI Bot with DeepSeek](en-recipes-deepseek-discord)
    - [Build a Slack AI Bot with DeepSeek](en-recipes-deepseek-slack)
    - [Build a Lark (Feishu) AI Bot with DeepSeek](en-recipes-deepseek-lark)
    - [Build a DingTalk AI Bot with DeepSeek](en-recipes-deepseek-dingtalk)
    - [Build a WeCom (internal app) AI Bot with DeepSeek](en-recipes-deepseek-wecom)
    - [Build a WeCom Intelligent Bot AI Bot with DeepSeek](en-recipes-deepseek-wecombot)
    - [Build a WeCom Customer Service AI Bot with DeepSeek](en-recipes-deepseek-wecomcs)
    - [Build a WeChat Official Account AI Bot with DeepSeek](en-recipes-deepseek-wechat-official-account)
    - [Build a QQ Official Bot AI Bot with DeepSeek](en-recipes-deepseek-qq-official)
    - [Build a LINE AI Bot with DeepSeek](en-recipes-deepseek-line)
    - [Build a KOOK AI Bot with DeepSeek](en-recipes-deepseek-kook)
    - [Build a Mattermost AI Bot with DeepSeek](en-recipes-deepseek-mattermost)
    - [Build a a website chat widget AI Bot with DeepSeek](en-recipes-deepseek-web-page)
  - **OpenAI (ChatGPT models)**
    - [Build a Telegram AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-telegram)
    - [Build a Discord AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-discord)
    - [Build a Slack AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-slack)
    - [Build a Lark (Feishu) AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-lark)
    - [Build a DingTalk AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-dingtalk)
    - [Build a WeCom (internal app) AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-wecom)
    - [Build a WeCom Intelligent Bot AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-wecombot)
    - [Build a WeCom Customer Service AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-wecomcs)
    - [Build a WeChat Official Account AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-wechat-official-account)
    - [Build a QQ Official Bot AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-qq-official)
    - [Build a LINE AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-line)
    - [Build a KOOK AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-kook)
    - [Build a Mattermost AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-mattermost)
    - [Build a a website chat widget AI Bot with OpenAI (ChatGPT models)](en-recipes-openai-web-page)
  - **Claude**
    - [Build a Telegram AI Bot with Claude](en-recipes-claude-telegram)
    - [Build a Discord AI Bot with Claude](en-recipes-claude-discord)
    - [Build a Slack AI Bot with Claude](en-recipes-claude-slack)
    - [Build a Lark (Feishu) AI Bot with Claude](en-recipes-claude-lark)
    - [Build a DingTalk AI Bot with Claude](en-recipes-claude-dingtalk)
    - [Build a WeCom (internal app) AI Bot with Claude](en-recipes-claude-wecom)
    - [Build a WeCom Intelligent Bot AI Bot with Claude](en-recipes-claude-wecombot)
    - [Build a WeCom Customer Service AI Bot with Claude](en-recipes-claude-wecomcs)
    - [Build a WeChat Official Account AI Bot with Claude](en-recipes-claude-wechat-official-account)
    - [Build a QQ Official Bot AI Bot with Claude](en-recipes-claude-qq-official)
    - [Build a LINE AI Bot with Claude](en-recipes-claude-line)
    - [Build a KOOK AI Bot with Claude](en-recipes-claude-kook)
    - [Build a Mattermost AI Bot with Claude](en-recipes-claude-mattermost)
    - [Build a a website chat widget AI Bot with Claude](en-recipes-claude-web-page)
  - **Gemini**
    - [Build a Telegram AI Bot with Gemini](en-recipes-gemini-telegram)
    - [Build a Discord AI Bot with Gemini](en-recipes-gemini-discord)
    - [Build a Slack AI Bot with Gemini](en-recipes-gemini-slack)
    - [Build a Lark (Feishu) AI Bot with Gemini](en-recipes-gemini-lark)
    - [Build a DingTalk AI Bot with Gemini](en-recipes-gemini-dingtalk)
    - [Build a WeCom (internal app) AI Bot with Gemini](en-recipes-gemini-wecom)
    - [Build a WeCom Intelligent Bot AI Bot with Gemini](en-recipes-gemini-wecombot)
    - [Build a WeCom Customer Service AI Bot with Gemini](en-recipes-gemini-wecomcs)
    - [Build a WeChat Official Account AI Bot with Gemini](en-recipes-gemini-wechat-official-account)
    - [Build a QQ Official Bot AI Bot with Gemini](en-recipes-gemini-qq-official)
    - [Build a LINE AI Bot with Gemini](en-recipes-gemini-line)
    - [Build a KOOK AI Bot with Gemini](en-recipes-gemini-kook)
    - [Build a Mattermost AI Bot with Gemini](en-recipes-gemini-mattermost)
    - [Build a a website chat widget AI Bot with Gemini](en-recipes-gemini-web-page)
  - **Qwen**
    - [Build a Telegram AI Bot with Qwen](en-recipes-qwen-telegram)
    - [Build a Discord AI Bot with Qwen](en-recipes-qwen-discord)
    - [Build a Slack AI Bot with Qwen](en-recipes-qwen-slack)
    - [Build a Lark (Feishu) AI Bot with Qwen](en-recipes-qwen-lark)
    - [Build a DingTalk AI Bot with Qwen](en-recipes-qwen-dingtalk)
    - [Build a WeCom (internal app) AI Bot with Qwen](en-recipes-qwen-wecom)
    - [Build a WeCom Intelligent Bot AI Bot with Qwen](en-recipes-qwen-wecombot)
    - [Build a WeCom Customer Service AI Bot with Qwen](en-recipes-qwen-wecomcs)
    - [Build a WeChat Official Account AI Bot with Qwen](en-recipes-qwen-wechat-official-account)
    - [Build a QQ Official Bot AI Bot with Qwen](en-recipes-qwen-qq-official)
    - [Build a LINE AI Bot with Qwen](en-recipes-qwen-line)
    - [Build a KOOK AI Bot with Qwen](en-recipes-qwen-kook)
    - [Build a Mattermost AI Bot with Qwen](en-recipes-qwen-mattermost)
    - [Build a a website chat widget AI Bot with Qwen](en-recipes-qwen-web-page)
  - **Ollama**
    - [Build a Telegram AI Bot with Ollama](en-recipes-ollama-telegram)
    - [Build a Discord AI Bot with Ollama](en-recipes-ollama-discord)
    - [Build a Slack AI Bot with Ollama](en-recipes-ollama-slack)
    - [Build a Lark (Feishu) AI Bot with Ollama](en-recipes-ollama-lark)
    - [Build a DingTalk AI Bot with Ollama](en-recipes-ollama-dingtalk)
    - [Build a WeCom (internal app) AI Bot with Ollama](en-recipes-ollama-wecom)
    - [Build a WeCom Intelligent Bot AI Bot with Ollama](en-recipes-ollama-wecombot)
    - [Build a WeCom Customer Service AI Bot with Ollama](en-recipes-ollama-wecomcs)
    - [Build a WeChat Official Account AI Bot with Ollama](en-recipes-ollama-wechat-official-account)
    - [Build a QQ Official Bot AI Bot with Ollama](en-recipes-ollama-qq-official)
    - [Build a LINE AI Bot with Ollama](en-recipes-ollama-line)
    - [Build a KOOK AI Bot with Ollama](en-recipes-ollama-kook)
    - [Build a Mattermost AI Bot with Ollama](en-recipes-ollama-mattermost)
    - [Build a a website chat widget AI Bot with Ollama](en-recipes-ollama-web-page)
- **Advanced Operations**
  - [System Environment Settings](en-deploy-settings)
  - [Alerts](en-deploy-alerts)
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
    - [Component: Webhook](en-plugin-dev-components-webhook)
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
  - [Message Lifecycle Events and APIs](en-plugin-dev-apis-pipeline-events)
  - [Message Platform Entities](en-plugin-dev-apis-messages)
  - [Plugin Technical Details](en-plugin-dev-apis-tech-details)
- **Core Development**
  - [AI Assistant Context](en-develop-agent-context)
  - [Development Configuration](en-develop-dev-config)
  - [Artifact file API](en-develop-artifacts)
  - [Debugging Plugin Runtime, CLI, SDK](en-develop-plugin-runtime)
  - [Component Architecture](en-develop-comp-arch)
  - [Implementing a Message Platform Adapter](en-workshop-impl-platform-adapter)

</details>

<details>
<summary>Articles</summary>

- **Browse**
  - [LangBot Articles](en-articles-index)
- **Product Updates**
  - [LangBot 4.12 workflows build themselves from one sentence](en-articles-langbot-v412-workflows)
  - [LangBot 4.11: Event-Driven Agents, Plugin Runners, and a Workspace Assistant](en-articles-langbot-v411-event-driven-agents)
  - [The new LangBot Cloud is here — and multi-user Workspaces are now in open source](en-articles-langbot-cloud-multi-user-workspaces)
- **Engineering**
  - [LangBot v4.10.0: Agentic Sandbox & Skills — Letting Your Agent Work Like a Developer](en-articles-langbot-v4100-sandbox-skills)
  - [LangBot v4.9.0: Full RAG Plugin Architecture — Knowledge Without Borders](en-articles-langbot-v490-rag-plugin-architecture)
  - [Deep Dive into the LangBot Plugin System: Process Isolation, Event-Driven Hooks, and Component Architecture](en-articles-langbot-plugin-system-deep-dive)
- **Tutorials & Integrations**
  - [Add sign-ups and a morning note to your community bot in one sentence](en-articles-community-bot-workflow-signups)
  - [Build your agent in Dify, put it in your team chat with LangBot](en-articles-dify-new-agent)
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
  - [LangBot Reaches #1 on GitHub Trending](en-articles-github-trending-2026-12)
  - [Introducing the LangBot Blog](en-articles-welcome)

</details>

<details>
<summary>API Reference</summary>

- **Service API**
  - [Service API Overview](en-tags-readme)
  - [Webhooks](en-tags-webhook)
  - [MCP server](en-deploy-mcp-server)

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
  - [LangBot ドキュメント](ja-insight-guide)
  - [トラブルシューティング](ja-insight-troubleshooting)
  - [機能](ja-insight-features)
  - [コミュニティリソース](ja-insight-community)
  - [データ収集ポリシー](ja-insight-data-collection-policy)
- **インストール**
  - [ワンラインインストール（推奨）](ja-deploy-langbot-one-line)
  - [Dockerデプロイ](ja-deploy-langbot-docker)
  - **パネル / NAS**
    - [1Panelデプロイ](ja-deploy-langbot-one-click-1panel)
    - [aaPanelデプロイ](ja-deploy-langbot-one-click-bt)
    - [fnOS デプロイ](ja-deploy-langbot-one-click-fnos)
  - [Kubernetes デプロイ](ja-deploy-langbot-kubernetes)
  - [パッケージマネージャーでのデプロイ](ja-deploy-langbot-package)
  - [手動デプロイ](ja-deploy-langbot-manual)
  - [コミュニティのデプロイスクリプト](ja-deploy-community-scripts)
  - [lbctl で LangBot を管理する](ja-deploy-lbctl)
  - [LangBotの更新](ja-deploy-update)
- **ボットを設定**
  - [ボット（Bots）](ja-usage-platforms-readme)
  - [能動メッセージ](ja-usage-platforms-proactive-messages)
  - [プッシュリンク](ja-usage-platforms-push-links)
  - [システムコマンド](ja-deploy-system-commands)
  - [Discord](ja-usage-platforms-discord)
  - [Telegram](ja-usage-platforms-telegram)
  - [Slack](ja-usage-platforms-slack)
  - [Mattermost](ja-usage-platforms-mattermost)
  - [LINE](ja-usage-platforms-line)
  - [WhatsApp](ja-usage-platforms-whatsapp)
  - [Zalo Bot](ja-usage-platforms-zalo)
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
  - [チャット (Chat)](ja-usage-pipelines-readme)
  - [ワークフロー](ja-usage-workflows)
  - [ワークスペースアシスタント](ja-usage-workspace-assistant)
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
- **連携レシピ**
  - [連携レシピ](ja-recipes-index)
  - **Dify**
    - [Dify を Telegram に接続する](ja-recipes-dify-telegram)
    - [Dify を Discord に接続する](ja-recipes-dify-discord)
    - [Dify を Slack に接続する](ja-recipes-dify-slack)
    - [Dify を Lark（Feishu） に接続する](ja-recipes-dify-lark)
    - [Dify を DingTalk に接続する](ja-recipes-dify-dingtalk)
    - [Dify を WeCom（社内アプリ） に接続する](ja-recipes-dify-wecom)
    - [Dify を WeCom インテリジェントボット に接続する](ja-recipes-dify-wecombot)
    - [Dify を WeCom カスタマーサービス に接続する](ja-recipes-dify-wecomcs)
    - [Dify を WeChat 公式アカウント に接続する](ja-recipes-dify-wechat-official-account)
    - [Dify を QQ 公式ボット に接続する](ja-recipes-dify-qq-official)
    - [Dify を LINE に接続する](ja-recipes-dify-line)
    - [Dify を KOOK に接続する](ja-recipes-dify-kook)
    - [Dify を Mattermost に接続する](ja-recipes-dify-mattermost)
    - [Dify を Web サイトのチャットウィジェット に接続する](ja-recipes-dify-web-page)
  - **n8n**
    - [n8n を Telegram に接続する](ja-recipes-n8n-telegram)
    - [n8n を Discord に接続する](ja-recipes-n8n-discord)
    - [n8n を Slack に接続する](ja-recipes-n8n-slack)
    - [n8n を Lark（Feishu） に接続する](ja-recipes-n8n-lark)
    - [n8n を DingTalk に接続する](ja-recipes-n8n-dingtalk)
    - [n8n を WeCom（社内アプリ） に接続する](ja-recipes-n8n-wecom)
    - [n8n を WeCom インテリジェントボット に接続する](ja-recipes-n8n-wecombot)
    - [n8n を WeCom カスタマーサービス に接続する](ja-recipes-n8n-wecomcs)
    - [n8n を WeChat 公式アカウント に接続する](ja-recipes-n8n-wechat-official-account)
    - [n8n を QQ 公式ボット に接続する](ja-recipes-n8n-qq-official)
    - [n8n を LINE に接続する](ja-recipes-n8n-line)
    - [n8n を KOOK に接続する](ja-recipes-n8n-kook)
    - [n8n を Mattermost に接続する](ja-recipes-n8n-mattermost)
    - [n8n を Web サイトのチャットウィジェット に接続する](ja-recipes-n8n-web-page)
  - **Coze**
    - [Coze を Telegram に接続する](ja-recipes-coze-telegram)
    - [Coze を Discord に接続する](ja-recipes-coze-discord)
    - [Coze を Slack に接続する](ja-recipes-coze-slack)
    - [Coze を Lark（Feishu） に接続する](ja-recipes-coze-lark)
    - [Coze を DingTalk に接続する](ja-recipes-coze-dingtalk)
    - [Coze を WeCom（社内アプリ） に接続する](ja-recipes-coze-wecom)
    - [Coze を WeCom インテリジェントボット に接続する](ja-recipes-coze-wecombot)
    - [Coze を WeCom カスタマーサービス に接続する](ja-recipes-coze-wecomcs)
    - [Coze を WeChat 公式アカウント に接続する](ja-recipes-coze-wechat-official-account)
    - [Coze を QQ 公式ボット に接続する](ja-recipes-coze-qq-official)
    - [Coze を LINE に接続する](ja-recipes-coze-line)
    - [Coze を KOOK に接続する](ja-recipes-coze-kook)
    - [Coze を Mattermost に接続する](ja-recipes-coze-mattermost)
    - [Coze を Web サイトのチャットウィジェット に接続する](ja-recipes-coze-web-page)
  - **Langflow**
    - [Langflow を Telegram に接続する](ja-recipes-langflow-telegram)
    - [Langflow を Discord に接続する](ja-recipes-langflow-discord)
    - [Langflow を Slack に接続する](ja-recipes-langflow-slack)
    - [Langflow を Lark（Feishu） に接続する](ja-recipes-langflow-lark)
    - [Langflow を DingTalk に接続する](ja-recipes-langflow-dingtalk)
    - [Langflow を WeCom（社内アプリ） に接続する](ja-recipes-langflow-wecom)
    - [Langflow を WeCom インテリジェントボット に接続する](ja-recipes-langflow-wecombot)
    - [Langflow を WeCom カスタマーサービス に接続する](ja-recipes-langflow-wecomcs)
    - [Langflow を WeChat 公式アカウント に接続する](ja-recipes-langflow-wechat-official-account)
    - [Langflow を QQ 公式ボット に接続する](ja-recipes-langflow-qq-official)
    - [Langflow を LINE に接続する](ja-recipes-langflow-line)
    - [Langflow を KOOK に接続する](ja-recipes-langflow-kook)
    - [Langflow を Mattermost に接続する](ja-recipes-langflow-mattermost)
    - [Langflow を Web サイトのチャットウィジェット に接続する](ja-recipes-langflow-web-page)
  - **DeepSeek**
    - [DeepSeek で Telegram の AI ボットを作る](ja-recipes-deepseek-telegram)
    - [DeepSeek で Discord の AI ボットを作る](ja-recipes-deepseek-discord)
    - [DeepSeek で Slack の AI ボットを作る](ja-recipes-deepseek-slack)
    - [DeepSeek で Lark（Feishu） の AI ボットを作る](ja-recipes-deepseek-lark)
    - [DeepSeek で DingTalk の AI ボットを作る](ja-recipes-deepseek-dingtalk)
    - [DeepSeek で WeCom（社内アプリ） の AI ボットを作る](ja-recipes-deepseek-wecom)
    - [DeepSeek で WeCom インテリジェントボット の AI ボットを作る](ja-recipes-deepseek-wecombot)
    - [DeepSeek で WeCom カスタマーサービス の AI ボットを作る](ja-recipes-deepseek-wecomcs)
    - [DeepSeek で WeChat 公式アカウント の AI ボットを作る](ja-recipes-deepseek-wechat-official-account)
    - [DeepSeek で QQ 公式ボット の AI ボットを作る](ja-recipes-deepseek-qq-official)
    - [DeepSeek で LINE の AI ボットを作る](ja-recipes-deepseek-line)
    - [DeepSeek で KOOK の AI ボットを作る](ja-recipes-deepseek-kook)
    - [DeepSeek で Mattermost の AI ボットを作る](ja-recipes-deepseek-mattermost)
    - [DeepSeek で Web サイトのチャットウィジェット の AI ボットを作る](ja-recipes-deepseek-web-page)
  - **OpenAI (ChatGPT models)**
    - [OpenAI (ChatGPT models) で Telegram の AI ボットを作る](ja-recipes-openai-telegram)
    - [OpenAI (ChatGPT models) で Discord の AI ボットを作る](ja-recipes-openai-discord)
    - [OpenAI (ChatGPT models) で Slack の AI ボットを作る](ja-recipes-openai-slack)
    - [OpenAI (ChatGPT models) で Lark（Feishu） の AI ボットを作る](ja-recipes-openai-lark)
    - [OpenAI (ChatGPT models) で DingTalk の AI ボットを作る](ja-recipes-openai-dingtalk)
    - [OpenAI (ChatGPT models) で WeCom（社内アプリ） の AI ボットを作る](ja-recipes-openai-wecom)
    - [OpenAI (ChatGPT models) で WeCom インテリジェントボット の AI ボットを作る](ja-recipes-openai-wecombot)
    - [OpenAI (ChatGPT models) で WeCom カスタマーサービス の AI ボットを作る](ja-recipes-openai-wecomcs)
    - [OpenAI (ChatGPT models) で WeChat 公式アカウント の AI ボットを作る](ja-recipes-openai-wechat-official-account)
    - [OpenAI (ChatGPT models) で QQ 公式ボット の AI ボットを作る](ja-recipes-openai-qq-official)
    - [OpenAI (ChatGPT models) で LINE の AI ボットを作る](ja-recipes-openai-line)
    - [OpenAI (ChatGPT models) で KOOK の AI ボットを作る](ja-recipes-openai-kook)
    - [OpenAI (ChatGPT models) で Mattermost の AI ボットを作る](ja-recipes-openai-mattermost)
    - [OpenAI (ChatGPT models) で Web サイトのチャットウィジェット の AI ボットを作る](ja-recipes-openai-web-page)
  - **Claude**
    - [Claude で Telegram の AI ボットを作る](ja-recipes-claude-telegram)
    - [Claude で Discord の AI ボットを作る](ja-recipes-claude-discord)
    - [Claude で Slack の AI ボットを作る](ja-recipes-claude-slack)
    - [Claude で Lark（Feishu） の AI ボットを作る](ja-recipes-claude-lark)
    - [Claude で DingTalk の AI ボットを作る](ja-recipes-claude-dingtalk)
    - [Claude で WeCom（社内アプリ） の AI ボットを作る](ja-recipes-claude-wecom)
    - [Claude で WeCom インテリジェントボット の AI ボットを作る](ja-recipes-claude-wecombot)
    - [Claude で WeCom カスタマーサービス の AI ボットを作る](ja-recipes-claude-wecomcs)
    - [Claude で WeChat 公式アカウント の AI ボットを作る](ja-recipes-claude-wechat-official-account)
    - [Claude で QQ 公式ボット の AI ボットを作る](ja-recipes-claude-qq-official)
    - [Claude で LINE の AI ボットを作る](ja-recipes-claude-line)
    - [Claude で KOOK の AI ボットを作る](ja-recipes-claude-kook)
    - [Claude で Mattermost の AI ボットを作る](ja-recipes-claude-mattermost)
    - [Claude で Web サイトのチャットウィジェット の AI ボットを作る](ja-recipes-claude-web-page)
  - **Gemini**
    - [Gemini で Telegram の AI ボットを作る](ja-recipes-gemini-telegram)
    - [Gemini で Discord の AI ボットを作る](ja-recipes-gemini-discord)
    - [Gemini で Slack の AI ボットを作る](ja-recipes-gemini-slack)
    - [Gemini で Lark（Feishu） の AI ボットを作る](ja-recipes-gemini-lark)
    - [Gemini で DingTalk の AI ボットを作る](ja-recipes-gemini-dingtalk)
    - [Gemini で WeCom（社内アプリ） の AI ボットを作る](ja-recipes-gemini-wecom)
    - [Gemini で WeCom インテリジェントボット の AI ボットを作る](ja-recipes-gemini-wecombot)
    - [Gemini で WeCom カスタマーサービス の AI ボットを作る](ja-recipes-gemini-wecomcs)
    - [Gemini で WeChat 公式アカウント の AI ボットを作る](ja-recipes-gemini-wechat-official-account)
    - [Gemini で QQ 公式ボット の AI ボットを作る](ja-recipes-gemini-qq-official)
    - [Gemini で LINE の AI ボットを作る](ja-recipes-gemini-line)
    - [Gemini で KOOK の AI ボットを作る](ja-recipes-gemini-kook)
    - [Gemini で Mattermost の AI ボットを作る](ja-recipes-gemini-mattermost)
    - [Gemini で Web サイトのチャットウィジェット の AI ボットを作る](ja-recipes-gemini-web-page)
  - **Qwen**
    - [Qwen で Telegram の AI ボットを作る](ja-recipes-qwen-telegram)
    - [Qwen で Discord の AI ボットを作る](ja-recipes-qwen-discord)
    - [Qwen で Slack の AI ボットを作る](ja-recipes-qwen-slack)
    - [Qwen で Lark（Feishu） の AI ボットを作る](ja-recipes-qwen-lark)
    - [Qwen で DingTalk の AI ボットを作る](ja-recipes-qwen-dingtalk)
    - [Qwen で WeCom（社内アプリ） の AI ボットを作る](ja-recipes-qwen-wecom)
    - [Qwen で WeCom インテリジェントボット の AI ボットを作る](ja-recipes-qwen-wecombot)
    - [Qwen で WeCom カスタマーサービス の AI ボットを作る](ja-recipes-qwen-wecomcs)
    - [Qwen で WeChat 公式アカウント の AI ボットを作る](ja-recipes-qwen-wechat-official-account)
    - [Qwen で QQ 公式ボット の AI ボットを作る](ja-recipes-qwen-qq-official)
    - [Qwen で LINE の AI ボットを作る](ja-recipes-qwen-line)
    - [Qwen で KOOK の AI ボットを作る](ja-recipes-qwen-kook)
    - [Qwen で Mattermost の AI ボットを作る](ja-recipes-qwen-mattermost)
    - [Qwen で Web サイトのチャットウィジェット の AI ボットを作る](ja-recipes-qwen-web-page)
  - **Ollama**
    - [Ollama で Telegram の AI ボットを作る](ja-recipes-ollama-telegram)
    - [Ollama で Discord の AI ボットを作る](ja-recipes-ollama-discord)
    - [Ollama で Slack の AI ボットを作る](ja-recipes-ollama-slack)
    - [Ollama で Lark（Feishu） の AI ボットを作る](ja-recipes-ollama-lark)
    - [Ollama で DingTalk の AI ボットを作る](ja-recipes-ollama-dingtalk)
    - [Ollama で WeCom（社内アプリ） の AI ボットを作る](ja-recipes-ollama-wecom)
    - [Ollama で WeCom インテリジェントボット の AI ボットを作る](ja-recipes-ollama-wecombot)
    - [Ollama で WeCom カスタマーサービス の AI ボットを作る](ja-recipes-ollama-wecomcs)
    - [Ollama で WeChat 公式アカウント の AI ボットを作る](ja-recipes-ollama-wechat-official-account)
    - [Ollama で QQ 公式ボット の AI ボットを作る](ja-recipes-ollama-qq-official)
    - [Ollama で LINE の AI ボットを作る](ja-recipes-ollama-line)
    - [Ollama で KOOK の AI ボットを作る](ja-recipes-ollama-kook)
    - [Ollama で Mattermost の AI ボットを作る](ja-recipes-ollama-mattermost)
    - [Ollama で Web サイトのチャットウィジェット の AI ボットを作る](ja-recipes-ollama-web-page)
- **運用ガイド**
  - [システム環境設定](ja-deploy-settings)
  - [アラート](ja-deploy-alerts)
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
    - [コンポーネント：Webhook](ja-plugin-dev-components-webhook)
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
  - [メッセージライフサイクルイベントとAPI](ja-plugin-dev-apis-pipeline-events)
  - [メッセージプラットフォームエンティティ](ja-plugin-dev-apis-messages)
  - [プラグイン技術詳細](ja-plugin-dev-apis-tech-details)
- **コア開発**
  - [AI アシスタント開発コンテキスト](ja-develop-agent-context)
  - [開発設定](ja-develop-dev-config)
  - [Artifact ファイル API](ja-develop-artifacts)
  - [プラグインランタイム、CLI、SDKのデバッグ](ja-develop-plugin-runtime)
  - [コンポーネントアーキテクチャ](ja-develop-comp-arch)
  - [メッセージプラットフォームアダプターの実装](ja-workshop-impl-platform-adapter)

</details>

<details>
<summary>記事</summary>

- **一覧**
  - [LangBot 記事](ja-articles-index)
- **製品アップデート**
  - [LangBot 4.12 のワークフロー、一文で AI が全部組み立てる](ja-articles-langbot-v412-workflows)
  - [LangBot 4.11：イベント駆動エージェントとプラグイン化された Runner](ja-articles-langbot-v411-event-driven-agents)
  - [新しい LangBot Cloud が公開—オープンソース版もマルチユーザー Workspace に対応](ja-articles-langbot-cloud-multi-user-workspaces)
- **エンジニアリング**
  - [LangBot v4.10.0：Agent Sandbox と Skills](ja-articles-langbot-v4100-sandbox-skills)
  - [LangBot v4.9.0：完全プラグイン化された RAG アーキテクチャ](ja-articles-langbot-v490-rag-plugin-architecture)
  - [LangBot プラグインシステム詳解：プロセス分離・イベント駆動・コンポーネント設計](ja-articles-langbot-plugin-system-deep-dive)
- **チュートリアルと連携**
  - [一文でコミュニティボットに参加受付と朝のお知らせを](ja-articles-community-bot-workflow-signups)
  - [Build your agent in Dify, put it in your team chat with LangBot](ja-articles-dify-new-agent)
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
  - [LangBot が GitHub Trending 1 位を獲得](ja-articles-github-trending-2026-12)
  - [LangBot Blog のご紹介](ja-articles-welcome)

</details>

<details>
<summary>API リファレンス</summary>

- **Service API**
  - [Service API 概要](ja-tags-readme)
  - [Webhook](ja-tags-webhook)
  - [MCP サーバー](ja-deploy-mcp-server)

</details>

<details>
<summary>Other pages</summary>

- [コンポーネント: ナレッジリトリーバー](ja-plugin-dev-components-knowledge-retriever)

</details>

</details>
