## 智能体技能

### 议题跟踪

议题和规格以本地 markdown 存放在 `.scratch/<feature-slug>/` 下（无 GitHub 远程），见 `docs/agents/issue-tracker.md`。

### 分诊标签

默认五个标签：`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human` / `wontfix`。见 `docs/agents/triage-labels.md`。

### 领域文档

单一上下文布局：根目录的 `GLOSSARY.md`（领域术语表）加 `docs/adr/`，见 `docs/agents/domain.md`。

## gstack（推荐）

本项目用 [gstack](https://github.com/garrytan/gstack) 做 AI 辅助工作流，技能已全局装在本机（安装步骤见 `CLAUDE.md`）；网页浏览一律用 /browse（gstack 自带浏览器；Aside 仅限 macOS）；gstack 路径写作 ~/.claude/skills/gstack/...。

## 项目概况

AI 学习伴侣（数字人形态）：一个会说话、有记忆的数字人学伴。唯一用户是开发者本人，用来系统学 AI 并准备应聘 AI 产品经理；项目同时作为求职展示 demo。

- **设计文档：** `docs/designs/digital-human-learning-companion.md`（2026-12-25 已批准，可迭代；后续演进以 Supersedes 链追溯）。原型草图在 `docs/design-sketch/sketch.html`。
- **主线：** 按用户痛点纵切迭代，每周至少消灭 1 条痛点；W1 里程碑是"能说话的数字人"，形象延后定稿、架构上可插拔。
- **约束：** Windows 10/11 本机网页运行；单用户；数据本地存储；无账号体系；v1 为文字对话 + 准实时语音（语音消息式）。
- **模型：** MiMo 全家桶（MiMo-V2.6 对话/工具调用、MiMo-V2.5-TTS、MiMo-V2.5-ASR）。
- **沟通：** 用中文交流；方案保持开放，从简到繁迭代。

## OpenSpec

规格在 `openspec/specs/`，变更提案在 `openspec/changes/`，项目配置在 `openspec/config.yaml`（产物用 zh-CN 编写）。行为变更先走 OpenSpec 提案，再实现。
