# 百分考 MCP

[百分考](https://www.baifenkao.com/) 官方 MCP Server，支持通过 AI 助手整理题库、组卷发考与成绩复盘。

## 可以做什么

- 整理 Word、Excel 等资料中的试题，核对题目和答案后导入指定题库。附件须由支持读取附件的 AI 客户端提供。
- 用整理好的试题或已有试卷创建并发布考试，支持登录考试与免登录考试。
- 查看考试通过率、分数分布和逐题零分率，辅助考后复盘。
- 查询考试安排、试卷、刷题效果和学习进度。工具可访问的范围以授权管理员的权限为准。

## 快速开始

| 项目 | 配置 |
| --- | --- |
| 连接器名称 | `baifenkao` |
| 服务地址 | `https://api.baifenkao.com/mcp` |
| 传输方式 | Streamable HTTP（部分客户端显示为 HTTP） |
| 授权方式 | 浏览器 OAuth，使用百分考管理员账号确认企业和权限 |

1. 按客户端的说明添加连接器。环境变量和 API Key 无需配置，自定义请求头留空。
2. 按客户端提示打开浏览器，登录百分考并确认授权。
3. 在对话中启用连接器，发送「请用百分考查一下我当前连接的是哪个企业」。确认返回的企业是刚才授权的企业。

### WorkBuddy

打开「自定义连接器」，把 [WorkBuddy 配置示例](examples/workbuddy.mcp.json)中的 `baifenkao` 加入现有的 `mcpServers`，保存后启用连接器并授权。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在-workbuddy-中添加)

### Cursor

将 [Cursor 配置示例](examples/cursor.mcp.json)中的 `baifenkao` 加入 `mcp.json` 的 `mcpServers`，保存后在 Cursor 的 MCP 设置中启用并按提示授权。

### Claude Desktop

在 Claude 的 **Connectors** 中添加自定义远程连接器，填入服务地址 `https://api.baifenkao.com/mcp`，并按提示完成浏览器授权。添加入口随套餐和组织权限而异。 [Claude 远程连接器说明](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

千问办公、豆包工作、Codex 和 Claude Code 的接入方法见[百分考帮助中心](https://docs.baifenkao.com/ai/connect.html)。

## 相关链接

- [百分考官网](https://www.baifenkao.com/)
- [百分考帮助中心](https://docs.baifenkao.com/)
- [MCP 应用示例](https://www.baifenkao.com/articles/baifenkao-mcp-ai-assistant.html)
- [问题反馈与联系支持](https://docs.baifenkao.com/support/contact.html)

本仓库的文档与配置示例采用 [MIT 许可证](LICENSE)。MCP 服务由百分考托管。
