# skills

可复用的 Agent Skills，用于在不同项目中准备项目文档与规范。

## project-bootstrap

[project-bootstrap](skills/project-bootstrap/SKILL.md) 根据当前项目已有信息，准备或更新 AGENTS.md、CLAUDE.md、DESIGN.md 和 CONTRIBUTING.md（包括提交规范）。它保留已有内容，将不确定的事项标为待确认，而不是编造项目规则。

## 一次安装，跨项目使用

可使用 Vercel 的 skills CLI（需要 Node.js 和 npm；npx 会从 npm 下载并运行该 CLI）。先阅读技能内容，然后运行：

```sh
npx skills add mangosago99/skills --skill project-bootstrap
```

按提示选择 Claude Code 和 global scope，即可在本机的多个项目中使用。也可选择 project scope，只为当前项目安装。安装和更新方式参见 [Vercel Agent Skills 文档](https://vercel.com/docs/agent-resources/skills)。

不使用 CLI 时，可将本仓库的 `skills/project-bootstrap` 目录复制到 `~/.claude/skills/project-bootstrap`（个人范围）或目标项目的 `.claude/skills/project-bootstrap`（项目范围）。如果目标已存在，先检查内容，不要直接覆盖。详见 [Claude Code Skills 文档](https://code.claude.com/docs/en/skills)。

## 在项目中运行

在目标项目根目录启动 Claude Code，调用 `/project-bootstrap`。它会先检查仓库，再按项目实际情况准备文档，最后报告变更、未决问题和验证情况。安装是一次性的；每个项目用一次调用即可。生成结果应由项目维护者审阅；该技能不会自行提交或发布。

本仓库提供的是工作流程，不会自动配置 CI、分支保护或提交钩子，也不会替项目做未知的设计和规范决策。
