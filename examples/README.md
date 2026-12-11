# 百分考 MCP 配置示例

| 配置项 | 填写内容 |
| --- | --- |
| 连接器名称 | `baifenkao` |
| 服务器地址 | `https://api.baifenkao.com/mcp` |
| 自定义 Headers | 留空 |

| 客户端 | 配置方式 |
| --- | --- |
| **WorkBuddy** | 将 [JSON 示例](workbuddy.mcp.json)中的 `baifenkao` 加入现有的 `mcpServers`。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在-workbuddy-中添加) |
| **千问办公** | 添加连接器时选择「手动填写配置」，对照 [JSON 字段示例](qwenwork.manual-fields.json)逐项填写。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在千问办公中添加) |
| **豆包工作** | 在「插件」页新建自定义连接器，对照 [JSON 字段示例](doubao-work.manual-fields.json)逐项填写。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在豆包工作中添加) |
| **DeepSeek Harness、Codex、Claude Code** | 将[连接提示词](https://docs.baifenkao.com/ai/connect.html#让-ai-添加连接器)发给 AI，按提示添加。 |
| **Cursor** | 将 [JSON 示例](cursor.mcp.json)中的 `baifenkao` 加入 `mcp.json` 的 `mcpServers`。 |
| **Claude Desktop** | 在 **Connectors** 中添加自定义远程连接器，使用上表的服务器地址。 [Claude 连接器说明](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |

添加后，用百分考管理员账号完成浏览器 OAuth 授权。回到对话，发送「请用百分考查一下我当前连接的是哪个企业」，确认返回的企业名称。 [授权与验证步骤](https://docs.baifenkao.com/ai/connect.html#确认百分考授权)
