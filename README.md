# 百分考 MCP

[百分考](https://www.baifenkao.com/) 官方 MCP Server，支持通过 AI 助手整理题库、组卷发考与成绩复盘。

## 连接 AI 助手

| 项目 | 配置 |
| --- | --- |
| 连接器名称 | `baifenkao` |
| 服务地址 | `https://api.baifenkao.com/mcp` |
| 传输方式 | Streamable HTTP（部分客户端显示为 HTTP） |
| 授权方式 | 浏览器 OAuth，使用百分考管理员账号确认企业和权限 |

首次连接请准备百分考管理员账号。环境变量和 API Key 无需配置，自定义请求头留空。

### 选择客户端

各客户端的填写值和 JSON 文件见[配置示例](examples/README.md)。

| 客户端 | 怎么添加 |
| --- | --- |
| **WorkBuddy** | 在「专家·技能·连接器」中打开「自定义连接器」，将 [JSON 配置](examples/workbuddy.mcp.json)中的 `baifenkao` 加入现有的 `mcpServers`，保存后启用连接器。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在-workbuddy-中添加) |
| **千问办公** | 在「扩展 → 连接器」中添加连接器，选择「手动填写配置」，类型选 **Streamable HTTP**，填入上表的连接器名称和地址。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在千问办公中添加) |
| **豆包工作** | 在「插件·技能·伙伴 → 插件」中新建自定义连接器，传输类型选 **HTTP**，填入上表的连接器名称和地址。 [图文步骤](https://docs.baifenkao.com/ai/connect.html#在豆包工作中添加) |
| **DeepSeek Harness、Codex、Claude Code** | 把帮助中心的连接提示词发给 AI，按提示添加。 [复制提示词](https://docs.baifenkao.com/ai/connect.html#让-ai-添加连接器) |

### 授权和验证

1. 在客户端点击「连接」「认证」或「去授权」。
2. 在浏览器中核对客户端名称、授权企业和管理员身份，点击「授权并返回」。
3. 回到 AI 对话，启用「百分考」连接器，发送「请用百分考查一下我当前连接的是哪个企业」，核对返回的企业名称。

### 其他客户端

- **Cursor** 可将 [配置示例](examples/cursor.mcp.json)中的 `baifenkao` 加入 `mcp.json` 的 `mcpServers`。
- **Claude Desktop** 可在 **Connectors** 中用上表的地址添加自定义远程连接器。 [Claude 远程连接器说明](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## 可以做什么

- 整理 Word、Excel 等资料中的试题，核对题目和答案后导入指定题库。附件须由支持读取附件的 AI 客户端提供。
- 用整理好的试题或已有试卷创建并发布考试，支持登录考试与免登录考试。
- 查看考试通过率、分数分布和逐题零分率，辅助考后复盘。
- 查询考试安排、试卷、刷题效果和学习进度。工具可访问的范围以授权管理员的权限为准。

## 相关链接

- [百分考官网](https://www.baifenkao.com/)
- [百分考帮助中心](https://docs.baifenkao.com/)
- [MCP 应用示例](https://www.baifenkao.com/articles/baifenkao-mcp-ai-assistant.html)
- [问题反馈与联系支持](https://docs.baifenkao.com/support/contact.html)

本仓库的文档与配置示例采用 [MIT 许可证](LICENSE)。MCP 服务由百分考托管。
