# Google Antigravity

Google Antigravity覆盖桌面App、独立IDE与编辑器扩展、终端CLI以及移动端多个端口。仓库中只需先在根目录放一份`GEMINI.md`（或复用已有的`AGENTS.md`），其余规则与技能目录按需添加即可。

## 1. Google Antigravity相关产品


| 产品                         | 运行环境              | 核心特点                                                                                     | 适用场景                                           |
| ---------------------------- | --------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Antigravity App（桌面端）** | 本地工作区 / 远程控制 | 独立桌面代理工作台，支持多项目切换、并行子代理、定时任务、Artifacts与内置浏览器侧边栏        | 日常主力工作台、编排多任务与子代理、可视化查看产物 |
| **Antigravity IDE / 扩展**   | 本地编辑器工作区      | 独立AI-first编辑器，另有VS Code、JetBrains、Zed、Xcode等官方扩展，提供Tab补全、行内指令与Diff | 专注写代码、代码补全、行内局部重构与编辑器内审Diff |
| **Antigravity CLI（`agy`）** | 本地终端 / 远程主机   | 轻量终端交互界面（`agy`）与命令行工具，支持斜杠命令、子代理、SSH环境与脚本集成               | 终端主力开发、SSH远程服务器与轻量自动化工作流      |
| **Antigravity移动端**        | 已配对远程电脑 / 云端 | iOS/iPadOS/Android客户端，通过加密Remote Control查看进度、引导Agent与审批Diff/终端命令       | 离开电脑时跟进后台任务、接收完成提醒并远程审批     |
| **Antigravity SDK**          | Python程序化环境      | 官方Python SDK，提供编程式代理调度、编排API与自定义工具暴露能力                              | 将Antigravity能力集成进自有脚本、测试或自动化管线  |

> 本地入口（Antigravity App、IDE/扩展与`agy` CLI）共用同一套项目级`GEMINI.md`/`AGENTS.md`与`.agents/`目录；个人级全局配置统一存放在`~/.gemini/`下（CLI自身设置在`~/.gemini/antigravity-cli/settings.json`）。

---

## 2. Antigravity项目目录示例

以`my-project/`作为仓库根目录，最常用的文件布局如下：

```text
my-project/
├── README.md                     # 项目说明与使用文档
├── .gitignore                    # Git忽略规则
├── src/                          # 项目源码
├── tests/                        # 项目测试
│   └── GEMINI.md                 # 可选：子目录专属约定（沿目录向上加载至仓库根）
├── GEMINI.md                     # 整个项目共用的开发约定与常用命令（也可读取AGENTS.md）
└── .agents/
    ├── rules/
    │   └── <rule>.md             # 可选：按主题拆分的细粒度规则（支持trigger触发条件）
    └── skills/
        └── <skill-name>/
            └── SKILL.md          # 可选：可复用技能说明与执行步骤
```

项目级与用户级路径对照：


| 用途           | 项目级路径                                                   | 用户级路径（全局默认）                                                       |
| -------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| 开发约定       | `GEMINI.md`（也读`AGENTS.md`，可拆至`.agents/rules/`）       | `~/.gemini/GEMINI.md`（也可放`~/.gemini/config/rules/`）                     |
| 工具与权限配置 | 桌面App在项目Settings中覆盖（扩展路径可用`.agents/skills.json`） | `~/.gemini/antigravity-cli/settings.json`（CLI）· `~/.gemini/config/`（全局） |
| 可复用技能     | `.agents/skills/<skill-name>/SKILL.md`                       | `~/.gemini/config/skills/<skill-name>/SKILL.md`                              |

---

## 3. Antigravity官方文档导航

- **官方文档根URL**：[https://antigravity.google/docs](https://antigravity.google/docs)
- **全部文档索引**：[https://antigravity.google/llms.txt](https://antigravity.google/llms.txt)（文档页URL末尾加`.md`可直看Markdown原文）


| 分类       | 文档入口                                                                                                           | 适合查什么                                              |
| ---------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| 入门与形态 | [快速开始](https://antigravity.google/docs/getting-started)                                                        | 各端安装、账号登录与首次使用流程                        |
| 入门与形态 | [核心功能总览](https://antigravity.google/docs/features)                                                           | 桌面App、移动端、CLI与子代理能力介绍                    |
| 入门与形态 | [CLI参考](https://antigravity.google/docs/cli/reference) · [IDE扩展](https://antigravity.google/docs/ide/extensions) | `agy`命令行选项/斜杠命令与VS Code等编辑器扩展配置       |
| 指令与配置 | [规则系统`Rules`](https://antigravity.google/docs/rules)                                                           | `GEMINI.md`/`AGENTS.md`分层查找、`.agents/rules/`与预算 |
| 指令与配置 | [模型与思考深度](https://antigravity.google/docs/models)                                                           | Gemini 4系列模型、Orchestrator与思考级别说明            |
| 扩展与安全 | [构建与管理Skills](https://antigravity.google/docs/skills)                                                         | `SKILL.md`目录结构、按需加载与外部路径注册              |
| 扩展与安全 | [Plugins插件](https://antigravity.google/docs/plugins) · [Hooks钩子](https://antigravity.google/docs/hooks)        | 打包共享规则/技能与生命周期事件拦截                     |
| 扩展与安全 | [MCP接入](https://antigravity.google/docs/mcp)                                                                     | 通过UI或`mcp_config.json`接入外部工具与MCP Apps         |
| 扩展与安全 | [权限策略](https://antigravity.google/docs/permissions) · [终端沙箱](https://antigravity.google/docs/sandbox)      | 工具执行审批、非工作区读写与终端沙箱隔离说明            |
