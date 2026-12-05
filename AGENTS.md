# RCS AI Engineering Platform

本仓记录 RCS 的工程知识、跨仓影响分析、任务和验证证据。五个现有业务仓保持独立；业务 Git 的固定提交是代码事实来源。

## 工作入口

1. 先读[授权规则](config/permissions.yaml)、[仓库基线](config/repositories.yaml)和[机器映射](config/machines.yaml)。清单中的修订是 Phase 0 观测值，不是团队已批准的集成基线。机器映射中的变量由执行者在当前会话设置，取值不入库；缺映射时报 `BLOCKED`。
2. 看[系统边界](agents/system-architect/system-context.md)和[接口证据](agents/system-architect/contracts.md)。按范围查[架构](agents/system-architect/README.md)、[调度](agents/scheduler/README.md)、[后端](agents/backend/README.md)、[前端](agents/frontend/README.md)或[集成验证](agents/integration-qa/README.md)。角色目录是工作说明，不代表已部署的 Agent。
3. 分析改动前显式读取[影响分析](agents/system-architect/skills/rcs-impact-analysis/SKILL.md)：输出生产端、消费端、涉及文件、兼容风险、未验证项和验证计划。新增证据时读[证据记录](agents/integration-qa/skills/rcs-evidence-recording/SKILL.md)。这些文件不依赖运行时自动发现。
4. 从[任务登记](tasks/backlog/README.md)进入流程；验收证据放入[测试报告](test-reports/README.md)。只有人工签收后任务才能进入 `completed`。历史设计、实施计划、验收手册和阶段报告先查[文档登记表](tasks/backlog/documentation-registry.md)，不凭标题推断状态；计划中的复选框不代表实际完成。
5. 系统主文档、工程规格、计划和正式附件位于 [agents/system-architect/docs/README.md](agents/system-architect/docs/README.md)。最新整合阅读入口是 [doc/20](agents/system-architect/docs/20_RCS最新版整合总览_2026-11-19.md)；平台证据总览是 [system-overview.md](agents/system-architect/system-overview.md)。

## 授权和保密

- 默认只读。Phase 1 不改业务仓、不启动业务服务、不操作生产 AGV。编辑平台、运行隔离业务测试、提交、推送或发布遵循明确授权；启动本阶段不等于批准后四项动作。
- YAML 是人工遵守的授权规则，不是技术访问控制。遇到冲突、来源不明、缺少许可时停止相关动作并报告。
- 使用 `仓 ID + 完整提交 + 仓内路径 + 符号` 引用证据。源码证明实现存在，不证明部署启用或联合运行通过；设计和验证计划不能标成已实现、已执行。
- 不把本机绝对路径、凭证、生产端点、现场样本或完整日志写入平台。向 Gitee 发布业务引用前，人工核对目标仓成员范围及业务引用的披露权限。
