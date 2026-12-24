# Anthropic Claude Code

在VS Code中打开已有仓库后，可以沿用项目原有的源码和测试目录。想让Claude Code记住这个项目的构建命令和开发约定时，最简单的做法是在根目录加一份`CLAUDE.md`。项目也可以把同一份指令放在`.claude/CLAUDE.md`。[官方项目指令说明](https://code.claude.com/docs/en/memory)

## 项目目录示例

下面以`my-project/`为仓库根目录。`src/`和`tests/`只是示例命名，扩展配置按需添加。

```text
my-project/
├── README.md                    # 给开发者的项目介绍与运行说明
├── .gitignore                   # Git忽略规则
├── src/                         # 源码
├── tests/                       # 测试
├── CLAUDE.md                    # Claude Code的项目指令
├── .mcp.json                    # 项目共享的MCP服务连接配置
└── .claude/
    ├── settings.json            # 项目共享的工具设置
    ├── settings.local.json      # 仅自己在此项目使用的设置
    ├── rules/
    │   └── testing.md           # 单独维护的测试约定
    ├── skills/
    │   └── check-readme/
    │       └── SKILL.md         # 检查README示例的可复用流程
    └── agents/
        └── reviewer.md          # 自定义代码审查子代理
```

## 文件怎么选

- 团队约定写在`CLAUDE.md`，例如构建命令和目录用途。测试约定多起来后，可以拆到`.claude/rules/testing.md`，还可以指定它适用的文件路径。[官方项目规则说明](https://code.claude.com/docs/en/memory#organize-rules-with-clauderules)
- 团队共用的权限或Hooks写在`.claude/settings.json`。只对本人当前项目生效的设置写在`.claude/settings.local.json`，手动创建时可将它加入`.gitignore`。团队共用的MCP服务定义放在仓库根目录的`.mcp.json`。[官方配置作用域](https://code.claude.com/docs/en/settings) · [官方目录参考](https://code.claude.com/docs/en/claude-directory)
- `.claude/skills/check-readme/SKILL.md`可以描述怎样逐条验证README中的命令。`.claude/agents/reviewer.md`可以定义审查子代理的职责、提示词及可用工具。[官方目录参考](https://code.claude.com/docs/en/claude-directory)

## 用户级目录

默认情况下，`~/.claude/`位于用户主目录。`~/.claude/CLAUDE.md`保存个人跨项目指令，`~/.claude/settings.json`保存个人默认设置。比如“我习惯用中文看审查结果”可以记在前者，“这个项目的测试怎么跑”则适合放在仓库里的`CLAUDE.md`。[官方项目指令说明](https://code.claude.com/docs/en/memory) · [官方配置作用域](https://code.claude.com/docs/en/settings)
