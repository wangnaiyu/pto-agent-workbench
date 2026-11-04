# harness 上游维护

本流程仅在用户授权更新上游时执行。接手普通开发任务不自动 fetch/rebase，治理文档更不需要改变 fork。

## 更新前

读取适用 Agent 指令、[规则](rules.md) 和 [踩坑](pitfalls.md)。分别记录外层与 harness 的 HEAD、分支、工作树状态；确认实际远端/目标版本，不沿用历史命令中的固定分支。存在他人未提交内容先协调，不能 reset/checkout 覆盖。

明确保存点、回退方案、插件差异和预计构建面。建立本次有界任务包；旧备份是否删除另行确认。

## 更新与验证

1. 在 harness 内按批准范围 fetch 并核对目标 commit、release/package 变化。
2. 按实际分支关系选择 rebase 或 merge，先检查冲突，再逐项处理。禁止以“采用上游”为由丢弃 PTO 的已确认行为。
3. 用保存分支与重放后区间做 `range-diff`，确认每个 fork 提交都有对应项；有内容变化的项另行审计，不能只比较提交数量。
4. 对照 slot、session handle、tool result、provider 与 manifest/bundle 契约检查消费者。
5. 执行受影响测试；依赖/装配发生变化时运行官方完整构建，并用隔离实例验证核心界面。记录命令、版本、失败及已知基线问题。
6. 回写当前架构/踩坑及任务验证证据；区分历史已通过、本次通过和未验证。

是否提交、推送，以及需要改写远端历史时的处理，均按用户的具体授权执行；本流程不提供默认 force push。已授权改写历史时，推送前重新 fetch，并只用带目标 ref 与已观察远端 OID 的精确 `--force-with-lease=<ref>:<oid>`；远端移动就停止。发布也不是维护任务的隐含后续动作。

## 已知版本记录

当前维护基线为 0.2.2-alpha.3，固定 upstream 与 fork 完整 SHA 见[架构](architecture.md)，32 项旧提交重放为 31 项加兼容收尾、迁移/快照/UI 验证见[2026-11-04 升级报告](../archive/tasks/2026-11-04-upstream-rebase/final-report.md)。正式配对为两仓 `post-upstream-baseline-20261104` annotated tag。旧 master `19c1a836a76824be9a2be8773f419d392de01d4b` 保存于 fork 远端 `codex/pre-upstream-master-20261104`；候选 `codex/upstream-rebase-20261104` 与此前所有基线 tags 继续保留。

0.1.7-rc.1 基线见[2026-09-24 报告](../archive/tasks/2026-09-24-upstream-rebase/final-report.md)及两仓 `post-upstream-baseline-20260924` tag。

上轮 alpha.2 基线见[2026-09-21 报告](../archive/tasks/2026-09-21-upstream-rebase/final-report.md)及两仓 `post-upstream-baseline-20260921` tag；alpha.1 见[2026-09-15 报告](../archive/tasks/2026-09-15-upstream-rebase/final-report.md)。回退源码可使用保存 ref；不得把源码回退理解成真实会话降级或覆盖旧 generation。

0.1.7 轮次已解决 PTO/官方 V4 同号异义，本轮继续保持：writer 分配 V5，根目录 lineage 必须显式选择，不凭消息形状猜测。外层现有部署采用 `legacyPtoV4: true`；接入官方 V4 根目录需使用默认 false 并分开存储。旧日志不覆盖，当前版本 successor 由所属 fixture 工具生成。正式 profile 写打开才发布 successor；本次未打开真实用户历史。

前次 0.1.5 维护见[2026-09-09 报告](../archive/tasks/2026-09-09-upstream-rebase/final-report.md)，rc.1 过程见[2026-09-04 任务](../archive/tasks/2026-09-04-upstream-rebase/final-report.md)，更早迁移见[旧记录](../archive/legacy-notes/README.md)。旧测试数量只对当次任务成立。两仓 `pre-upstream-baseline-20260909`、`post-upstream-baseline-20260910`、`repair-merged-baseline-20260915` 等恢复记录不删除。

0.2.2 升级要求 Node >=24.9、pnpm 11.28.5；Python PTC 验证使用 Python 3.12（系统 Python 3.9 不满足上游要求）。旧 fork 的过时派生快照需作为独立源码整理审阅，不能遮蔽新 upstream 的 V3/V4 输入。保留两种 baseline 及每条迁移边覆盖，当前输出由场景 owner 生成；真实用户会话仍须遵循 immutable predecessor 与显式 lineage。
