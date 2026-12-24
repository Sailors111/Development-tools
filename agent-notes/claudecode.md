# Anthropic Claude Code

Anthropic Claude Code覆盖IDE、终端以及Claude桌面、网页与移动端多个端口。仓库中只需先在根目录放一份`CLAUDE.md`，其余配置、规则与技能目录按需添加即可。

## 1. Claude Code与Claude相关产品


| 产品                | 运行环境                          | 核心特点                                                                     | 适用场景                                         |
| --------------------- | ----------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------- |
| **Claude Code IDE** | 本地工作区（VS Code/JetBrains）   | 嵌入VS Code侧边栏或JetBrains终端，读取当前打开文件与选区，支持行内Diff与撤销 | 专注写代码、局部重构、边看源码边改和逐块审Diff   |
| **Claude Code CLI** | 本地终端 / 远程主机               | 终端交互（`claude`）与无头执行（`claude -p`），完整功能覆盖，支持SSH与CI/CD  | 终端主力开发、SSH远程服务器、脚本与管道自动化    |
| **Claude网页端**    | 云端（浏览器 / `claude.ai/code`） | 零安装打开即用，连接GitHub仓库在云端隔离环境运行，本地关机后任务仍继续执行   | 方案讨论、轻量查阅、异步派发云端编码任务与PR     |
| **Claude桌面端**    | 本地目录 / Worktree / 云端        | 原生桌面客户端，内置Code标签页，支持可视化Diff、应用预览、Worktree与多会话   | 日常主力工作台、并行推进多个仓库任务与可视化审查 |
| **Claude移动端**    | 云端 / 已配对的远程电脑           | iOS/Android客户端，可查看云端会话或通过Remote Control远程跟进本机会话与审批  | 离开电脑时跟进后台任务、碎片时间提问与确认操作   |

> 本地入口（Claude Code IDE、Claude Code CLI与Claude桌面端本地模式）共用同一套`CLAUDE.md`、`settings.json`与技能目录；云端任务运行在独立云端环境中，可在网页端、桌面端与移动端跨设备续接。

---

## 2. Claude Code项目目录示例

以`my-project/`作为仓库根目录，最常用的文件布局如下：

```text
my-project/
├── README.md                     # 项目说明与使用文档
├── .gitignore                    # Git忽略规则
├── src/                          # 项目源码
├── tests/                        # 项目测试
│   └── CLAUDE.md                 # 可选：子目录专属约定（读取该目录文件时按需加载）
├── CLAUDE.md                     # 整个项目共用的开发约定与常用命令
├── .mcp.json                     # 可选：项目共享的MCP服务连接配置
└── .claude/
    ├── settings.json             # 可选：项目共享的工具、权限与Hook配置
    ├── settings.local.json       # 可选：仅本机生效的个人覆盖配置（建议写入.gitignore）
    ├── rules/
    │   └── <rule>.md             # 可选：按主题或路径拆分的细粒度规则
    └── skills/
        └── <skill-name>/
            └── SKILL.md          # 可选：可复用技能说明与执行步骤
```

项目级与用户级路径对照：


| 用途           | 项目级路径                                                     | 用户级路径（全局默认）                            |
| ---------------- | ---------------------------------------------------------------- | --------------------------------------------------- |
| 开发约定       | `CLAUDE.md`（支持子目录覆盖，也可拆至`.claude/rules/`）        | `~/.claude/CLAUDE.md`（可拆至`~/.claude/rules/`） |
| 工具与权限配置 | `.claude/settings.json`（个人本地覆盖用`settings.local.json`） | `~/.claude/settings.json`                         |
| 可复用技能     | `.claude/skills/<skill-name>/SKILL.md`                         | `~/.claude/skills/<skill-name>/SKILL.md`          |

---

## 3. Claude Code官方文档导航

- **官方文档根URL**：[https://code.claude.com/docs](https://code.claude.com/docs)
- **英文文档主入口**：[https://code.claude.com/docs/en/overview](https://code.claude.com/docs/en/overview)


| 分类       | 文档入口                                                                                                                                                                        | 适合查什么                                     |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| 入门与形态 | [快速开始](https://code.claude.com/docs/en/quickstart)                                                                                                                          | CLI安装、账号登录与首次运行流程                |
| 入门与形态 | [CLI参考](https://code.claude.com/docs/en/cli-reference)                                                                                                                        | 命令行参数（`-p`、`-c`）、斜杠命令与登录认证   |
| 入门与形态 | [VS Code扩展](https://code.claude.com/docs/en/vs-code) · [桌面端](https://code.claude.com/docs/en/desktop) · [网页端](https://code.claude.com/docs/en/claude-code-on-the-web) | 各图形端集成、并排Diff与云端会话用法           |
| 指令与配置 | [`CLAUDE.md`与规则](https://code.claude.com/docs/en/memory)                                                                                                                     | 项目指令分层加载、`.claude/rules/`与记忆机制   |
| 指令与配置 | [配置文件`settings.json`](https://code.claude.com/docs/en/settings)                                                                                                             | 用户/项目/本地配置作用域、模型与Hook设置       |
| 指令与配置 | [`.claude`目录参考](https://code.claude.com/docs/en/claude-directory)                                                                                                           | 项目与用户目录下各类配置和扩展文件清单         |
| 扩展与安全 | [构建与管理Skills](https://code.claude.com/docs/en/skills)                                                                                                                      | `SKILL.md`规范、内置技能与自定义技能目录       |
| 扩展与安全 | [MCP接入](https://code.claude.com/docs/en/mcp)                                                                                                                                  | 通过`claude mcp add`或`.mcp.json`接入外部工具  |
| 扩展与安全 | [权限策略](https://code.claude.com/docs/en/permissions) · [沙箱机制](https://code.claude.com/docs/en/sandboxing)                                                               | 审批模式、`allow`/`ask`/`deny`规则与系统级沙箱 |
