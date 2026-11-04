# 固定输入与恢复方案

2026-11-04 host fetch 完成；两仓 origin 与本地起点相同，工作树原始干净。

| 项目 | 完整 SHA |
| --- | --- |
| outer main / origin/main | 6f2f375f9e2b0ee5742df518578efdf737be4f5e |
| harness master / origin/master | 19c1a836a76824be9a2be8773f419d392de01d4b |
| old upstream | 46a7f68b0922371ce7144b668b90e377d8e799f4 |
| fixed upstream master | 8bd073392eef6f54e921a093b95076248eb08cbb |

目标 package 0.2.2-alpha.3，Node >=24.9.0、pnpm 11.28.5；本机 Node 24.14.1 满足要求。新增 5912 commits，默认 diff 15077 文件变化（超出 rename 检测限制，文件数量不是精确重命名分类）。旧 fork 32 项非 merge 提交，清单见 fork-commits.txt，净路径见 fork-paths.txt。

恢复分支 outer codex/pre-upstream-main-20261104、harness codex/pre-upstream-master-20261104 保存上述起点；旧 tags 不动。候选 codex/upstream-rebase-20261104 位于 /private/tmp/pto-harness-upstream-20261104，主 harness checkout 继续保留旧 master。目标固定后不随 upstream 漂移。

官方当前 writer/finalized/released 仍为 V4，release record 为 dsh-v0.2.0-rc.2；PTO writer V5 不可降回 V4。重点审计 V4 新增字段/reader 兼容、PTO V5 旧正文、legacyPtoV4 显式 lineage、不可变 predecessor 与 schema acknowledgements。

兼容矩阵：PTO Host tools/record/experiment；skill catalog/identity/provider；冷草稿 preset 与首发准入；Client navigation/sidebar/Viewer/receipt；外层 cordis patch/launcher/依赖版本；持久化两种 V4 与已存在 V5；完整构建与官方静态门禁；隔离真实 Chromium。真实模型、原生 Electron、真实用户数据迁移不属于默认测试范围。

回退：采用前丢弃候选即可恢复原运行树；采用后若需回退，先重新观察 origin/master，再用精确 lease 指回保存 ref，配对外层旧 SHA。源码回退不意味着真实数据降级，本轮不打开真实历史目录。
