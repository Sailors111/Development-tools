# OpenAI Codex

OpenAI Codex支持CLI与IDE扩展，共用同一套项目指令、配置文件与技能目录。仓库中只需先在根目录放一份`AGENTS.md`，其余目录按需添加即可。

## 1. Codex项目目录示例

以`my-project/`作为仓库根目录，最常用的三类文件布局如下：

```text
my-project/
├── README.md
├── .gitignore
├── src/
├── tests/
│   └── AGENTS.md                 # 可选：子目录专属约定（更靠近当前目录的优先）
├── AGENTS.md                     # 整个项目共用的开发约定与常用命令
├── .codex/
│   └── config.toml               # 可选：项目级配置（仅在已信任项目中生效）
└── .agents/
    └── skills/
        └── <skill-name>/
            └── SKILL.md          # 可选：可复用技能说明与执行步骤
```

项目级与用户级路径对照：

| 用途 | 项目级路径 | 用户级路径（全局默认） |
|---|---|---|
| 开发约定 | `AGENTS.md`（支持子目录覆盖） | `~/.codex/AGENTS.md` |
| 工具与模型配置 | `.codex/config.toml` | `~/.codex/config.toml`（可用`CODEX_HOME`更改目录） |
| 可复用技能 | `.agents/skills/<skill-name>/SKILL.md` | `~/.agents/skills/<skill-name>/SKILL.md` |

---

## 2. Codex官方文档导航

- **官方文档根URL**：[https://learn.chatgpt.com/docs](https://learn.chatgpt.com/docs)
- **Codex文档主入口**：[https://learn.chatgpt.com/docs/codex](https://learn.chatgpt.com/docs/codex)

| 分类 | 文档入口 | 适合查什么 |
|---|---|---|
| 入门与形态 | [快速开始](https://learn.chatgpt.com/docs/quickstart) | 账号登录、首次配置与基础使用流程 |
| 入门与形态 | [Codex CLI](https://learn.chatgpt.com/docs/codex/cli) | 终端安装、常用斜杠命令（`/init`、`/model`）与`codex exec` |
| 入门与形态 | [Codex IDE扩展](https://learn.chatgpt.com/docs/codex/ide) | VS Code等编辑器集成、上下文联动与Diff审查 |
| 指令与配置 | [`AGENTS.md`项目指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | 指令分层加载规则与`AGENTS.override.md` |
| 指令与配置 | [基础配置`config.toml`](https://learn.chatgpt.com/docs/config-file/config-basic) | 全局/项目级配置层级、模型与审批默认项 |
| 指令与配置 | [配置项完整参考](https://learn.chatgpt.com/docs/config-file/config-reference) | 全部`config.toml`配置键名与字段速查 |
| 扩展与安全 | [构建与管理Skills](https://learn.chatgpt.com/docs/build-skills) | `SKILL.md`规范、目录发现路径与开关配置 |
| 扩展与安全 | [MCP接入](https://learn.chatgpt.com/docs/mcp) | 接入外部MCP工具与文档服务器 |
| 扩展与安全 | [权限策略](https://learn.chatgpt.com/docs/permissions) · [沙箱机制](https://learn.chatgpt.com/docs/sandbox) | 文件/网络访问边界与本地沙箱隔离说明 |
