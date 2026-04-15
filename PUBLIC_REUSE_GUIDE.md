# 公开复用指南

这套模板的目标就是公开复用。

## 适合公开发布的原因

这套模板当前已经抽离了：
- 私人记忆
- 私人路径
- 私人业务流程
- 私有飞书配置

保留下来的，是可迁移的协同骨架：
- Butler 中枢模式
- 委派卡
- 标准输出模板
- blocker 格式
- 轻量质量闸门
- 迁移指南

## 公开发布前再检查一次

- [ ] 不包含 token / 密钥 / cookie / 本地绝对路径
- [ ] 不包含私人项目链接
- [ ] 不包含私人飞书 doc / bitable 标识
- [ ] 不包含个人偏好与长期记忆
- [ ] 不包含仅你自己环境适用的 cron / 自动化配置

## 建议公开仓库结构

```text
openclaw-multi-agent-collab-template/
├── README.md
├── MIGRATION_GUIDE.md
├── ADOPTION_CHECKLIST.md
├── TWO_AGENT_MODE.md
├── PUBLIC_REUSE_GUIDE.md
└── templates/
```

## 建议仓库定位

推荐定位成：

**OpenClaw 多 Agent 协同模板**

而不是：
- 某个人的私有 Butler 配置
- 某个业务场景的专用工作流

## 推荐 README 增补说明

应明确支持：
- 2-agent 模式
- 3-agent 模式
- 4-agent 模式
- Butler 作为统一中枢

## 推荐开源表述

可以强调：
- 这不是“更多 Agent”模板，而是“更稳协同”模板
- 核心价值是标准化委派、交付、复核和收口
- 适合已有 OpenClaw 多 Agent 基础环境的团队快速升级协同质量
