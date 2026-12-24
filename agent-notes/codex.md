# OpenAI Codex

用VS Code打开已有仓库，就可以在原有源码旁使用Codex。下面以`my-project/`为仓库根目录，展示一个项目逐步加入指令、配置和技能后的样子。刚开始只想说明项目的构建方式和开发约定时，在根目录放一份`AGENTS.md`就够了。

## 项目目录示例

```text
my-project/
├── README.md
├── .gitignore
├── AGENTS.md                 # 整个项目共用的开发约定
├── src/                      # 项目源码
├── tests/                    # 项目测试
│   └── AGENTS.md             # 可选：测试目录自己的约定
├── .codex/
│   └── config.toml           # 可选：这个项目的Codex配置
└── .agents/
    └── skills/
        └── check-readme/     # 示例技能名，可以自定
            └── SKILL.md      # 技能说明和执行步骤
```

`README.md`向读者说明项目用途和运行方法，`.gitignore`由Git读取。`src/`和`tests/`沿用项目自己的布局；上面的示例也适用于把测试放在`src/test/`的项目。

## 三种内容分别放哪里


| 想记录什么                 | 项目内的位置                       | 例子                                                                                                                                                                                                                                                      |
| ---------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 每次开发都适用的约定       | `AGENTS.md`                        | 写明改动后运行哪条测试命令、哪些文件由构建过程生成。Codex启动时，从仓库根目录沿路径读到当前工作目录。如果在`tests/`启动，示例中的两份指令都会参与，更靠近当前目录的约定优先。[项目指令文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| 团队在项目里共用的工具配置 | `.codex/config.toml`               | 例如为这个仓库配置文档检索用的MCP服务器。Codex只加载已信任项目的项目级配置，CLI与IDE扩展共用这些配置层。[配置文档](https://learn.chatgpt.com/docs/config-file/config-basic)                                                                               |
| 可以反复调用的工作流程     | `.agents/skills/<技能名>/SKILL.md` | 例如`check-readme`先找出README里的命令，再在临时目录验证示例。每个技能有独立目录，`SKILL.md`开头用`name`和`description`描述名称与适用场景，正文写具体步骤。[Skills文档](https://learn.chatgpt.com/docs/build-skills)                                      |

## 个人文件放哪里

跨项目使用的个人开发约定默认放在`~/.codex/AGENTS.md`，个人配置放在`~/.codex/config.toml`。这两个路径中的`~/.codex/`是默认的Codex用户目录，可以通过`CODEX_HOME`更改。[项目指令文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [配置文档](https://learn.chatgpt.com/docs/config-file/config-basic)

个人技能使用另一条路径。例如，想在自己的多个仓库里使用同一个README检查流程，可以放在`~/.agents/skills/check-readme/SKILL.md`；想让团队成员随仓库获取它，就放在示例树里的`.agents/skills/`。[Skills目录说明](https://learn.chatgpt.com/docs/build-skills)
