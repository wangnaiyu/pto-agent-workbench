# 升级验证记录

环境：macOS arm64，Node 24.14.1，pnpm 11.28.5；Python PTC 使用隔离安装的 CPython 3.12.16。候选基于 upstream 8bd073392eef6f54e921a093b95076248eb08cbb。所有运行日志中的临时 token 不收入仓库。

| 检查 | 最终证据 |
| --- | --- |
| `pnpm install --frozen-lockfile --offline` | 403 workspace projects；成功；锁文件无需改动 |
| `pnpm run build` | 10/10 gates passed，包含 Host/Client/CLI/Web/Desktop 产物与 aggregate checks |
| 最新测试修订后的 `pnpm run build:check` | 2/2 passed |
| `pnpm run lint` + 最后两处测试文件定向 lint | 成功；仅 upstream client-ui-cot-translation 的冗余 disable warning |
| `pnpm run hygiene` | 23/23 passed，包括 dependency、NodeNext consumer、runtime closure、rescope、无新增 unknown casts |
| `env -u all_proxy -u ALL_PROXY pnpm run doc-sync` | 43/43 passed，包括生成物、schema/history、翻译配对、网站构建与死链 |
| UI + CI 拥有者单测 | 103 files，2029 tests passed |
| PTO Host/preset/session migration/JSONL 最终契约测试 | 86 files，2159 passed，1 skip（非 zstd 分支的压缩损坏用例） |
| ToolSkill/composer/policy/受影响输入单测补充 | 304 passed，1 个引用断言修正后在上项最终契约测试中通过；没有未解决失败 |
| `pnpm run test:snapshot` | 完整运行 249 passed、2 failed、2 skip；两项失败均为旧 fork 多余 `writer.expected.jsonl`，删除经审阅的旧 oracle 后定向 replay 2/2 passed。合计 251 个场景/语料检查验证通过；2 个 pwsh 场景因本机无 pwsh 跳过 |
| Python PTC 两个场景 | CPython 3.12.16 下 refresh/replay 通过；系统 Python 3.9.6 不满足 upstream 要求 |
| `pnpm run test:e2e packages/session/session-persistence-jsonl/tests/built-migration-worker.e2e.ts` | 1/1 passed；plain Node 的真实 Worker 建立 V5 successor，并拒绝错误 event count |
| `pnpm run test:web:built apps/web/tests/workspace-management.e2e.ts apps/web/tests/reference-composer.e2e.ts` | 最终只读 replay 2 files / 23 tests passed；覆盖 Workspace CRUD、grouping、hover、引用发送、过期空缓存与草稿不落盘 |
| 外层 `node --test work/scripts/{launch-contract,check-workspace,secret-check-contract}.test.mjs` | 14/14 passed；新增系统 Bash 安装器回归；setup/start bash syntax 与 workspace 结构检查通过 |
| `node work/scripts/check-official-provider.mjs patches/cordis.patch.yml /private/tmp/pto-harness-upstream-20261104` | 实际 built CLI 装配成功；唯一 `pypto-official-af1d7a016ce5` provider，warnings 为空 |
| 真实产品 UI | 隔离 DSH_HOME + 外层真实 cordis patch + 测试用 browse picker；Workspace 创建后仍为浏览器草稿、Run Records 切换、PTO Skill 菜单与 `/skill pto-analyze` 插入正常；console error 为空 |

## 失败归因与修复

初轮测试不是通过证据：接口变更、旧 golden、旧 mock、生成 catalog、翻译记录和 CI 条件错误均经修复后执行拥有者验证。初轮文档超时与浏览器 hover 超时随后在正常调度下通过；CLI help 初次被 `all_proxy` 的 SOCKS 提示污染，去除该环境变量后通过。没有关闭 gate、降低 assertion、增大全局 timeout 或绕过 hook。

Workspace 浏览器测试按 fork 已确认行为更新：新会话不立即创建 Host Session；即使缓存误报已有日志为空，新草稿也不复用它。测试验证零 create 请求、Workspace Session 列表不增、原日志事件逐项不变。新上游富文本编辑器的空段落按 textContent 验证，未把换行当成用户文本。

## 语料审阅

旧 fork V4/V5 派生录制不再覆盖新 upstream 场景输入。本次单独执行源码语料整理，恢复固定 upstream 的输入/manifest，再由 Headless/SDK/ACP 场景 owner refresh 当前 V5 输出，审阅协议、prompt/schema sidecar 和 Workspace oracle。旧代记录仍可从旧 master 与保存 ref 恢复；没有触及真实用户会话。保留 upstream V3/V4 作为直接迁移输入，corpus policy 同时要求 V0–V4 每条迁移边覆盖，并测试拒绝未知/未来版本与缺失覆盖；没有仅为 writer bump 批量刷新 Web 场景。共享引用指向 owner 选择的最新 parent。

旧持久化 acknowledgement/schema 保存在 legacy-pto-v5；官方 finalized V4 链保持不变。旧 numeric-reference V4 schema 仅通过拥有者编码器转换为当前存储表示，并验证 key/digest 等价。新增 acknowledgement 以当前 upstream V4 tips 为父，说明既有 PTO V5 reader、optional provider 与 analysis source 的兼容性。

## 验证边界

没有调用付费真实模型、执行真实 PTO 算子、迁移用户历史、测试 Electron 原生窗口或本地 Windows/Linux 矩阵。没有将有限 scope 的通过描述为全仓 coverage 通过。远端 CI 的实际状态另见最终报告；fork 对 canonical 专属付费/self-hosted lane 的跳过不等同于平台验证通过。

安装器实跑发现 `$PINNED_PNPM（…）` 在系统 Bash/UTF-8 locale 中把中文标点并入变量名；改用 `${PINNED_PNPM}`，并添加实际执行 setup、stub pnpm、断言 frozen install/build 调用的隔离回归。测试不访问网络或执行真实构建。

最终采用检查：原 harness checkout `./setup.sh` 完成冻结安装及 build 10/10；随后 `pnpm run clean` 清理 457 个仅含已知生成物的路径，`pnpm run build` 再次 10/10。清理后官方 provider 真实 composition 正例及三种负例 4/4。远端 DSH/vendor 打包演练均 success，链接见最终报告。
