# harness 0.2.2-alpha.3 升级与两仓配对

2026-11-04：将 fork 从 0.1.7-rc.1 更新至固定 upstream 0.2.2-alpha.3。新增 upstream 区间含 5912 项提交；32 项旧 fork 提交重放为 31 项，旧 Darwin CI step 由上游吸收，另有一项兼容收尾提交。已验证候选以精确 lease 更新 fork **master**，原 harness checkout 已采用并完成干净构建。

| 记录 | 固定值 |
| --- | --- |
| upstream | `8bd073392eef6f54e921a093b95076248eb08cbb` |
| 新 harness master | `217a06a9fd9b336cfaeee9a42401208df0066451` |
| 旧 harness master | `19c1a836a76824be9a2be8773f419d392de01d4b` |
| outer 起点 | `6f2f375f9e2b0ee5742df518578efdf737be4f5e` |
| 两仓相同 annotated tag | `post-upstream-baseline-20261104` |

最终 outer SHA 与上述 harness/upstream SHA 共同写入两仓 tag annotation；tag 的 peeled commit 分别为对应仓库基线。外层 commit 不自引用自己的 SHA。正式维护入口已更新：[架构](../../../docs/architecture.md)、[开发](../../../docs/development.md)、[上游维护](../../../docs/upstream-rebase.md)、[踩坑](../../../docs/pitfalls.md)。

## 保留和适配

保留 PTO 品牌、Workspace/Run Records、浏览器草稿及首次发送准入、证据查看与分析启动、实验执行批准、指标对比、Skill provider 身份及显式 V4 lineage。采用新 preset 生命周期、native tool executor、client bundle、富文本 composer 和引用/quote 交接接口；PTO 插件优先，未改 agent-loop。接口、schema、catalog、locale 和双语记录同步到当前结构。外层安装器同步 Node >=24.9、pnpm 11.28.5，显式 clone master，并修复系统 Bash 中变量紧邻中文标点的解析错误。

PTO writer 保持 V5。旧 fork acknowledgement/schema 留在 legacy-pto-v5，新增记录建立在当前 upstream finalized V4 链上；两种 V4 的明确 lineage 和旧 V5 reader 兼容继续验证。源码语料整理与 owner refresh 单独审阅，保留上游 V3/V4 直接迁移输入和 V0–V4 每条迁移边覆盖，不打开真实用户历史。

## 验证与远端状态

- 完整 build 10/10；最新 build:check 2/2；lint 成功；hygiene 23/23；doc-sync 43/43。
- UI/CI 拥有者单测 2029 passed；PTO Host/preset/持久化最终契约 2159 passed、1 个有条件 skip；有重叠范围，不把这些数简单相加为独立覆盖。
- keyless 会话快照完整运行 249 passed，两个旧 oracle 冲突修复后定向 replay 2/2 passed；两项 pwsh 场景因未安装 pwsh 跳过。Python PTC 使用隔离 CPython 3.12.16。
- 真实 Host 浏览器只读重放 23/23；plain Node migration Worker 1/1；实际 PTO 页面 Workspace/Run Records/Skill 草稿交互正常，无 console error。
- 外层启动/结构/secret-check 契约 14/14，官方 provider 实际装配正负例 4/4。原 harness checkout 正式 setup 与随后 clean build 均为 10/10，最终工作树干净。
- [DSH 打包演练](https://github.com/wangnaiyu/deepseek-harness/actions/runs/41778482833)：success，含 dependency layout 与 packed install；[vendor 打包演练](https://github.com/wangnaiyu/deepseek-harness/actions/runs/41778482668)：success。Policy 按条件 skipped。此次没有发行产品。

仓库原有 `CI master`、真实 DeepSeek E2E、Node Addon System、Sandbox workflow 为 disabled_manually，未修改设置；没有宣称这些检查通过。未执行真实模型/PTO 算子、用户历史迁移、Electron 原生 UI 或本地 Windows/Linux 全平台矩阵。完整命令、失败修复和验证限制见[验证记录](evidence/validation.md)。

## 恢复和证据

远端 harness `codex/pre-upstream-master-20261104`、outer `codex/pre-upstream-main-20261104` 保留旧配对；候选 `codex/upstream-rebase-20261104` 保留新 harness 头。所有旧 tags 未改动。采用命令与 SHA 核验见[安全采用](evidence/adoption.md)，重放对应见[映射](evidence/replay-map.txt)与[审计](evidence/replay-audit.md)。

源码回退需重新观察远端并使用精确 lease，不代表会话数据降级；不得覆盖历史 generation。隔离候选工作树 `/private/tmp/pto-harness-upstream-20261104` 保留用于追溯，临时 UI 服务已停止。后续新增能力和平台扩展验证不混入本轮维护。
