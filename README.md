# OpenClaw 多 Agent 协同模板

一套面向 OpenClaw 的可复用协同模板，帮助你把「一个主控 Agent + 多个执行 Agent」的工作方式快速标准化。

它不提供某个特定业务的答案，而是提供一套可直接迁移的协同骨架，让你的 OpenClaw 环境在任务委派、执行回传、质量把关和最终收口上更稳定。

## 这是什么

这个项目适合已经在使用 OpenClaw，并且准备长期运行多 Agent 协同的人。

你可以把它理解为一套“团队协作操作系统模板”，重点解决这些常见问题：

- 主控 Agent 委派任务时，边界不清
- 不同 Agent 输出风格不统一
- 执行结果缺少最小验收标准
- 遇到阻塞时，回报不够结构化
- 主控 Agent 花太多时间做二次整理

这套模板把这些问题拆成一组简单、可复制的规范文件，方便你直接套到自己的 Agent 体系里。

## 你能得到什么

使用这套模板后，通常会得到下面几类提升：

- **更清晰的任务委派**，每次 handoff 都有统一结构
- **更稳定的执行回传**，减少“说了很多但交不了付”的情况
- **更轻量的质量闸门**，关键任务可验收，普通任务不过度加流程
- **更低的主控负担**，Butler / Orchestrator 主要做编排和收口，而不是亲自重做所有工作
- **更容易复制到新团队**，当你扩 Agent 或迁移环境时更省力

## 适用场景

推荐用于以下场景：

- 已经安装 OpenClaw
- 已经有一个主控 Agent，例如 Butler / Main / Orchestrator
- 已经有 1 个以上可协同 Agent
- 希望提升协同质量，而不是盲目增加 Agent 数量

特别适合这几类团队：

- 信息搜集 + 分析判断 + 成果交付 的多角色分工
- 研究 Agent、执行 Agent、审阅 Agent 的串联协作
- 希望把“个人工作流”沉淀成“团队级工作流”的 OpenClaw 用户

## 支持的协同模式

### 2 Agent 模式
- Butler / 主控 Agent
- Worker / 执行 Agent

适合轻量任务流，详细说明见 `TWO_AGENT_MODE.md`。

### 3 Agent 模式
- Butler / 主控 Agent
- 执行 Agent
- 审阅 Agent 或研究 Agent

适合大多数中等复杂度协同场景。

### 4 Agent 模式
- Butler / 主控 Agent
- Researcher / 信息研究 Agent
- Builder / 执行构建 Agent
- Reviewer / 复核验收 Agent

适合长期运行、分工明确、对交付质量有要求的协同体系。

## 项目结构

```text
openclaw-multi-agent-collab-template/
├── README.md
├── MIGRATION_GUIDE.md
├── ADOPTION_CHECKLIST.md
├── PUBLIC_REUSE_GUIDE.md
├── TWO_AGENT_MODE.md
└── templates/
    ├── butler-core/
    │   ├── AGENTS.md
    │   ├── BOOTSTRAP.md
    │   ├── SOUL.md
    │   ├── TOOLS.md
    │   └── HANDOFF_CARD_TEMPLATE.md
    ├── role-template/
    │   ├── AGENTS.md
    │   ├── BOOTSTRAP.md
    │   ├── SOUL.md
    │   └── TOOLS.md
    └── docs/
        ├── COLLAB_PROTOCOL.md
        ├── OUTPUT_TEMPLATES.md
        └── REVIEW_GATE.md
```

## 模板包含什么

### 1. 主控 Agent 协同骨架
位于 `templates/butler-core/`，用于定义主控 Agent 的协同职责，包括：

- 如何发起委派
- 如何接收子 Agent 回传
- 如何识别阻塞
- 如何做最终收口

### 2. 通用角色模板
位于 `templates/role-template/`，用于快速创建其他执行型 Agent 的基础规则。

### 3. 协同协议文档
位于 `templates/docs/`，用于统一多人协作中的关键格式，包括：

- 协同协议
- 输出模板
- 评审闸门

### 4. 迁移与采用指南
根目录下的文档帮助你把模板迁移到现有环境，而不是从零重建。

## 不包含什么

为了保证模板可公开复用，这个项目**不会**包含以下内容：

- 个人长期记忆
- 私人日程、飞书、云文档等敏感配置
- 本地绝对路径
- 私有 token / secret / app 凭据
- 特定公司内部项目细节
- 某个个人专属偏好与私有自动化流程

也就是说，这是一套“公开可迁移的标准模板”，不是某个人完整工作区的直接导出。

## 建议的落地顺序

如果你准备把它接到自己的 OpenClaw 环境，建议按下面顺序来：

1. 先替换主控 Agent 的协同规则
2. 再给其他 Agent 套上统一输出模板
3. 再补充你自己的业务说明、角色定义和工具配置
4. 最后做一次真实任务演练，验证协同链路是否顺畅

## 最小使用步骤

1. 复制 `templates/butler-core/` 到你的主控 Agent
2. 复制 `templates/role-template/` 到你的其他 Agent
3. 参考 `templates/docs/OUTPUT_TEMPLATES.md` 统一输出格式
4. 按 `MIGRATION_GUIDE.md` 替换角色名、路径、权限说明和业务上下文
5. 按 `ADOPTION_CHECKLIST.md` 做上线前检查

## 推荐原则

这套模板背后的原则很简单：

- 少量核心 Agent，优先于堆很多人格
- 轻量协同协议，优先于复杂流程框架
- 输出可交付，优先于过程热闹
- 关键任务做验收，普通任务不过度流程化
- 主控 Agent 负责判断、编排、收口，不吞掉所有执行细节

## 适合谁

如果你符合下面任意一类，这个模板大概率有用：

- 想把 OpenClaw 从单 Agent 升级成多 Agent 协同
- 已经在跑多 Agent，但协同质量不稳定
- 想把自己的 Agent 工作流整理成可复制、可分享、可迁移的标准包
- 想给团队其他人提供一套可直接接入的 OpenClaw 协同模板

## 下一步看哪里

- 想迁移到现有环境，先看 `MIGRATION_GUIDE.md`
- 想检查是否适合上线，先看 `ADOPTION_CHECKLIST.md`
- 想公开分享给别人复用，先看 `PUBLIC_REUSE_GUIDE.md`
- 只有两个 Agent，先看 `TWO_AGENT_MODE.md`

## License

如果你准备公开发布，建议补充许可证文件，例如 `MIT`。
