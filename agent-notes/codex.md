# OpenAI Codex

OpenAI Codex覆盖IDE、终端以及ChatGPT桌面、网页与移动端多个端口。仓库中只需先在根目录放一份`AGENTS.md`，其余配置与技能目录按需添加即可。

## 1. Codex与ChatGPT相关产品


| 产品              | 运行环境                     | 核心特点                                                                       | 适用场景                                         |
| ------------------- | ------------------------------ | -------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Codex IDE**     | 本地工作区（可委派云端）     | 嵌入VS Code等编辑器侧边栏，直接读取当前打开文件与选中代码，支持并排Diff审查    | 专注写代码、局部重构、边看源码边改和逐块审Diff   |
| **Codex CLI**     | 本地终端 / 远程主机          | 终端交互（`codex`）与非交互脚本执行（`codex exec`），适合SSH、容器与CI/CD      | 终端主力开发、SSH远程服务器、脚本批量自动化      |
| **ChatGPT网页端** | 云端（浏览器 / Codex Cloud） | 零安装打开即用，整合对话、Projects与云端隔离环境，本地关机后云端任务仍继续运行 | 方案调研、资料整理、异步派发云端编码任务与PR     |
| **ChatGPT桌面端** | 本地目录 / Worktree / 云端   | 原生桌面客户端，集成对话、Work与Codex视图，可图形化管理多任务与Git worktree    | 日常主力工作台、并行推进多个仓库任务与可视化跟进 |
| **ChatGPT移动端** | 云端 / 已配对的远程电脑      | iOS/Android客户端，支持语音与轻量交互，可随时查看进度、审批操作与派发远程任务  | 离开电脑时跟进后台任务、碎片时间语音提问与微调   |

> 本地入口（Codex IDE、Codex CLI与ChatGPT桌面端本地模式）共用同一套`AGENTS.md`、`config.toml`与技能目录；云端任务运行在独立云端环境中，可在网页端、桌面端与移动端跨设备续接。

---

## 2. Codex项目目录示例

以`my-project/`作为仓库根目录，最常用的三类文件布局如下：

```text
my-project/
├── README.md                     # 项目说明与使用文档
├── .gitignore                    # Git忽略规则
├── src/                          # 项目源码
├── tests/                        # 项目测试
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


| 用途           | 项目级路径                             | 用户级路径（全局默认）                                                      |
| ---------------- | ---------------------------------------- | ----------------------------------------------------------------------------- |
| 开发约定       | `AGENTS.md`（支持子目录覆盖）          | `~/.codex/AGENTS.md`                                                        |
| 工具与模型配置 | `.codex/config.toml`                   | `~/.codex/config.toml`（可用`CODEX_HOME`更改目录）                          |
| 可复用技能     | `.agents/skills/<skill-name>/SKILL.md` | `~/.agents/skills/<skill-name>/SKILL.md`                                    |


---

## 3. Codex官方文档导航

- **官方文档根URL**：[https://learn.chatgpt.com/docs](https://learn.chatgpt.com/docs)
- **Codex文档主入口**：[https://learn.chatgpt.com/docs/codex](https://learn.chatgpt.com/docs/codex)


| 分类       | 文档入口                                                                                                     | 适合查什么                                                |
| ------------ | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 入门与形态 | [快速开始](https://learn.chatgpt.com/docs/quickstart)                                                        | 账号登录、首次配置与基础使用流程                          |
| 入门与形态 | [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)                                                        | 终端安装、常用斜杠命令（`/init`、`/model`）与`codex exec` |
| 入门与形态 | [Codex IDE扩展](https://learn.chatgpt.com/docs/codex/ide)                                                    | VS Code等编辑器集成、上下文联动与Diff审查                 |
| 指令与配置 | [`AGENTS.md`项目指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)                          | 指令分层加载规则与`AGENTS.override.md`                    |
| 指令与配置 | [基础配置`config.toml`](https://learn.chatgpt.com/docs/config-file/config-basic)                             | 全局/项目级配置层级、模型与审批默认项                     |
| 指令与配置 | [配置项完整参考](https://learn.chatgpt.com/docs/config-file/config-reference)                                | 全部`config.toml`配置键名与字段速查                       |
| 扩展与安全 | [构建与管理Skills](https://learn.chatgpt.com/docs/build-skills)                                              | `SKILL.md`规范、目录发现路径与开关配置                    |
| 扩展与安全 | [MCP接入](https://learn.chatgpt.com/docs/mcp)                                                                | 接入外部MCP工具与文档服务器                               |
| 扩展与安全 | [权限策略](https://learn.chatgpt.com/docs/permissions) · [沙箱机制](https://learn.chatgpt.com/docs/sandbox) | 文件/网络访问边界与本地沙箱隔离说明                       |
