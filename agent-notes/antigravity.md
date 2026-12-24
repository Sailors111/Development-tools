# Google Antigravity

以在Antigravity IDE中打开`my-project/`为例。普通代码仓库可以直接作为工作区使用。需要让助手长期遵循项目约定时，在仓库根目录增加一份`GEMINI.md`即可。规则较多或有可复用的操作时，再按需建立`.agents/`。[项目规则](https://antigravity.google/docs/rules/)

## 项目目录

```text
my-project/
├── README.md                    # 面向使用者的项目说明
├── .gitignore                   # Git忽略规则
├── src/                         # 示例项目的源码
├── tests/                       # 示例项目的测试
├── GEMINI.md                    # 可选，整个项目的助手指令
└── .agents/                     # 可选，项目共享的规则和技能
    ├── rules/
    │   └── testing.md           # 一条独立的测试规则
    └── skills/
        └── check-readme/
            └── SKILL.md         # 核对README命令示例的步骤
```

- **项目约定**放在`GEMINI.md`，例如源码目录、构建命令和修改后要运行的测试。它使用普通Markdown。同一项目如果已经通过`AGENTS.md`共享这些约定，Antigravity也能读取。从子目录打开工作区时，它会向上查找到仓库根目录。[规则的查找范围](https://antigravity.google/docs/rules/)
- **按主题拆分的规则**放在`.agents/rules/*.md`。例如`testing.md`可以保存编写测试的约定。每份文件开头都要有YAML元数据，使用`trigger`指定何时生效。[规则文件格式](https://antigravity.google/docs/rules/)
- **可复用的技能**放在`.agents/skills/<名称>/`，每个技能目录包含一份`SKILL.md`。例如`check-readme/SKILL.md`可以说明如何提取、运行并核对文档中的示例。用到的脚本可放在同一技能目录的`scripts/`下。[技能目录结构](https://antigravity.google/docs/skills/)

旧项目里还可能看到`.agents/workflows/<名称>.md`，这是Antigravity IDE原有的工作流文件。上面的示例采用Google迁移指南给出的技能目录来组织新的可复用流程。[工作流与技能的目录对应关系](https://antigravity.google/docs/migration/workflows-to-skills/)

## 用户目录

`~`表示当前用户的主目录。写在项目根目录`GEMINI.md`中的约定跟随项目。希望在本机多个项目中复用的个人约定可以写在`~/.gemini/GEMINI.md`。同理，个人技能可以放在`~/.gemini/config/skills/<名称>/SKILL.md`。[Antigravity IDE规则位置](https://antigravity.google/docs/rules/) · [Antigravity IDE技能位置](https://antigravity.google/docs/skills/)
