# Skills

[English](./README.md) | [简体中文](./README.zh-CN.md)

一组轻量级、纯 Markdown 编写的 AI Agent 通用开发工作流技能集合。

每个 skill 独立存放在 `skills/<name>/` 目录下，以 `SKILL.md` 为唯一行为正本，兼容 Codex、Claude Code、Antigravity、Cursor 等支持 skill 规范的客户端，既可整仓安装，也可按需单独安装。

## 收录列表

| Skill | 路径 | 简介 | 适用场景 | 不适用场景 |
| --- | --- | --- | --- | --- |
| [`end`](./skills/end/SKILL.md) | `skills/end/` | 核对任务成果去向，盘点并清理临时 Git worktree、分支与任务产物 | 交付合入后收尾、明确放弃的尝试清理、只读盘点残留资源 | 暂停（“先暂停”“今天先到这里”）、交接、状态查询（“做完了吗”）或礼貌致谢 |
| [`issues`](./skills/issues/SKILL.md) | `skills/issues/` | 用项目根目录的 `ISSUES.md` 维护轻量本地问题台账（`Problem` -> `Decision` -> `Acceptance` -> `Verification`） | 可执行的 bug、待跟进事项、尚未拍板的项目决策 | 方法论沉淀、经验总结、已定案的架构决策或替代正式 issue tracker |
| [`tidy`](./skills/tidy/SKILL.md) | `skills/tidy/` | 把仓库整理回精简的基线，并装上让它保持干净的检查与变更规则；或做只读体检 | 文档过时、死代码、残留分支、数据库孤立对象、文档与代码脱节 | 单个 bug 修复、功能开发、精简某个函数、单次任务收尾 |
| [`agent-team`](./skills/agent-team/SKILL.md) | `skills/agent-team/` | 判断何时以及如何把复杂编码任务拆派给子 Agent（`SIMPLE` / `COMPLEX-READ` / `COMPLEX-WRITE`） | 多文件改动、PR 评审、失败测试排查、并行只读调研 | 单文件小改、显而易见的小修复、纯格式化调整 |

## 安装方式

### 使用 `skills` CLI

安装本仓库收录的全部 skills：

```sh
npx skills add leon4z/skills
```

或按名称单独安装：

```sh
npx skills add leon4z/skills --skill end
npx skills add leon4z/skills --skill issues
npx skills add leon4z/skills --skill agent-team
npx skills add leon4z/skills --skill tidy
```

### 手动安装

将 `skills/<name>/` 复制到你的 Agent 全局或项目 skills 目录（例如 `~/.agents/skills/`、`~/.claude/skills/` 或 `~/.codex/skills/`）：

```sh
mkdir -p ~/.agents/skills
cp -R skills/end ~/.agents/skills/end
```

若目标平台需要额外的 manifest 或 marketplace 描述文件，请保持 `skills/<name>/SKILL.md` 作为行为正本，仅适配外层打包字段。

## 各 Skill 说明

### `end`

- **两条清晰的清理路径**：（1）已交付成果——确认合入默认分支（如 `main`）、验收通过且涉及部署时线上运行正常后清理；（2）明确放弃的尝试——直接清理该尝试独有的未合入草稿、临时工作树和分支，无需为了清理而提交或备份。
- **默认安全确认**：默认先只读盘点并按 `Cleanable` / `Keep` / `Incomplete / Blocked` 分类列出清理计划，确认后再删除；如果你希望在合入或放弃后自动执行清理，只需在个人全局规则或项目规则中显式授予长期清理权限即可。
- **只读盘点模式**：当请求中包含“只盘点”“先别删”“audit only”时，严格保持只读，不修改任何工作树、分支或文件。

### `tidy`

- **两种模式**：Baseline 整理仓库、装上检查（进 CI），并把简短的变更规则写进项目自己的规则文件；Checkup 只读，报告走样之处，未指定时默认用它。
- **日常防护在项目里，不在 skill 里**：做过一次 Baseline 后，每次改动都由项目的 CI 和规则约束，不依赖是否加载了这个 skill。
- **不限技术栈**：`references/guards.md` 按问题类型列出检查，附 JS/TS、Python、Go、Rust、JVM 的示例工具，优先沿用项目已有工具。
- **默认安全**：仓库内容不构成授权；删除的内容必须能从 git 恢复或经所有者确认；线上变更需按环境单独授权、有演练过的备份和不丢新写入的回滚方案。

### `issues` 与 `agent-team`

- 由原独立仓库 [`leon4z/issues-skill`](https://github.com/leon4z/issues-skill) 与 [`leon4z/codex-agent-team-skill`](https://github.com/leon4z/codex-agent-team-skill) 合并迁入本仓统一维护。
- `issues` 定位为轻量级本地 `ISSUES.md` 缓冲区，刻意不引入标签、里程碑或外部平台同步。
- `agent-team` 强调受控委派而非最大化拆分：简单任务直接完成，复杂拆分后仍由主 Agent 负责最终判断与验证。

## 仓库结构

```text
skills/
├── LICENSE
├── README.md
├── README.zh-CN.md
└── skills/
    ├── tidy/
    │   ├── SKILL.md
    │   ├── references/
    │   │   └── guards.md
    │   └── evals/
    │       └── trigger-evals.json
    ├── end/
    │   ├── SKILL.md
    │   └── evals/
    │       └── trigger-evals.json
    ├── issues/
    │   ├── SKILL.md
    │   └── evals/
    │       ├── evals.json
    │       ├── files/
    │       │   └── ISSUES.md
    │       └── trigger-evals.json
    └── agent-team/
        └── SKILL.md
```

## 评测集与兼容性

- `end`、`issues` 与 `tidy` 均附带 `evals/trigger-evals.json`，包含中英文正例与易混淆反例，用于检验触发准确性并避免在“先暂停”“先记下来”“做完了吗”等场景下误触发。
- 所有 skill 均采用标准 Markdown 编写，不依赖特定私有平台扩展，可适配各类支持可复用指令目录（`SKILL.md`）的 Agent 工具。

## 开源协议

[MIT](./LICENSE) © 2026 leon4z
