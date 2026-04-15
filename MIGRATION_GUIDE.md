# 迁移指南

## 一、建议迁移顺序

### 第 1 步：先迁移 Butler 核心
复制：
- `templates/butler-core/AGENTS.md`
- `templates/butler-core/BOOTSTRAP.md`
- `templates/butler-core/SOUL.md`
- `templates/butler-core/TOOLS.md`
- `templates/butler-core/HANDOFF_CARD_TEMPLATE.md`

### 第 2 步：为其他 Agent 套用角色模板
复制：
- `templates/role-template/AGENTS.md`
- `templates/role-template/BOOTSTRAP.md`
- `templates/role-template/SOUL.md`
- `templates/role-template/TOOLS.md`

### 第 3 步：按角色重写内容
至少替换：
- Agent 名称
- Agent 职责
- 工具权限
- 标准输出模板
- 禁区与边界
- 自检清单

## 二、必须替换的内容

### 1. 用户相关
- `USER.md`
- `MEMORY.md`
- 所有个人偏好
- 所有私人项目背景

### 2. 环境相关
- 本地路径
- GitHub 仓库路径
- 飞书 app token / table id / doc id
- cron / heartbeat 规则

### 3. 角色相关
如果对方只有 3 个 Agent，不必强行照抄 5 个角色。
推荐做角色映射，而不是角色复制。

示例：
- Butler → 中枢编排
- Researcher → 资料搜集 / 事实包
- Builder → 实现 / 修改 / 验证
- Reviewer → 验收 / 质量闸门

如果只有 3 个 Agent，可把 Researcher 与 Reviewer 合并，或把 Builder 与 Domain Specialist 合并。

## 三、最小验证清单

迁移后至少做 3 个测试：

### 测试 1：信息搜集任务
验证点：
- Butler 是否会先定义委派卡
- 研究 Agent 是否按事实包交付
- Butler 是否能直接整合结果

### 测试 2：实现任务
验证点：
- 实现 Agent 是否按结构化 handoff 交付
- 是否区分已验证和未验证
- 是否能明确 review focus

### 测试 3：关键结论任务
验证点：
- Butler 是否触发轻量质量闸门
- Reviewer 是否输出明确通过/驳回
- 返工是否带明确问题点

## 四、上线建议

- 第一阶段，不改业务逻辑，只改协同规则
- 第二阶段，再补个性化偏好和专属自动化
- 第三阶段，视运行效果决定是否新增角色

## 五、常见误区

### 误区 1：复制大量 Agent 人设
不建议。先让 3 到 5 个核心 Agent 跑稳。

### 误区 2：把所有任务都加 review
不建议。只给关键任务加质量闸门。

### 误区 3：把用户私有配置一起上传
严禁。上传 GitHub 前必须清洗。
