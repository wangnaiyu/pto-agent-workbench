# 重放审计

固定 upstream 8bd073392eef6f54e921a093b95076248eb08cbb；旧 fork 32 项见 fork-commits.txt。下列是冲突决定；最终验证见 [validation](validation.md)。

- 品牌：保持 PTO 插件与 Web 标识，manifest 并集保留新依赖；生成 config/slot catalog 使用新结构，最终运行生成器。初次 slot 冲突脚本过宽造成生成文件截断，已在下一步恢复完整 upstream 文件，待重新生成 PTO 占用；不把中间提交视作可发布候选。
- 导航/运行记录：保留最新 sidebar 的滚动容器、权限检查、快捷键及 panel pinning；PTO 运行记录 tabs、导入/移除及会话分组并入，旧 Workspace 重命名/删除 modal 已由新版 WorkspaceDialogs 承担，不恢复重复旧实现。预期输出将在真实行为验证后更新。
- 42b2a56e17 Darwin parity 条件：上游已删除整个旧全量 unit step；采用删除，补丁为空，不恢复过期 CI step。须在最终映射显式标注吸收。
# Replay checkpoint (validation pending)

32 input commits produced 31 candidate commits; see replay-map.txt. The brand commit maps 65133306d9 to 38162de408 even though range-diff could not pair its generated catalog conflict. A subsequent replay restored that catalog; current generators must rebuild it. 42b2a56e17 is empty because upstream removed the old Darwin step. All other commits map in their original order. Modified patches still require behavior verification.

- Preserve upstream 0.2.2-alpha.3 dependencies, lifecycle, access hooks, atomic command chips, semantic draft storage, and send acceptance protocol.
- Upstream now owns serviceForMount through fiber ownership; do not restore obsolete standingMountFor.
- Keep browser drafts and first-send materialization; connect upstream draft initialization to the browser draft.
- Conflicting same-path V4 fixtures keep official upstream bytes. Replayed PTO V5 successors are old evidence, not verified current fixtures. Preserve lineage tests and old refs; validate selected generations through their owners.
- Generated catalogs and bilingual sidecars require current generators and doc-sync.
- Move canonical /skill name rendering from the removed projectUserText monolith to ui-skill's rule and ReferenceChip.


## 最终适配审计

- 所有 32 项旧提交都有记录：31 项重放，42b2a56e17 由 upstream 删除旧 Darwin step 吸收；其余不是因冲突而丢弃。兼容收尾提交修复重放中间态，不把单个中间提交当可发布版本。
- 采用新 agentPresets、native tool executor、clientBundle、captured draft content 与 module lifetime 接口；更新全部 PTO 消费者。保留静态 PTO 插件，未改 agent-loop。
- 保留浏览器草稿、首发 Host 准入、Skill 身份和 provider 一致性、运行记录、证据 viewer、实验执行批准与对比能力。Workspace running 行不占 watermark，其他新 upstream unread/child watermarks 语义继续保留。
- 捕获引用和 quotes 随首次发送转入 Session；失败前不清空编辑器；atomic `/skill name` 由新的 ui-skill owner 渲染。
- 生成 API/config/slot/tool/capability catalogs；新增插件 locale metadata，补齐新增 PTO UI 键的八种 locale；按新按节 hash 格式更新双语配对记录。
- 语料整理和 schema history 的具体不变量、旧失败归因、最终检查结果见 validation.md。PTO V5 与显式 legacyPtoV4 保留，官方 V4 新增事件/字段由当前 migration 接收，不以版本同号猜测 lineage。
- 新上游依赖要求 Node >=24.9、pnpm 11.28.5；外层安装器同步，并显式 clone fork master。
