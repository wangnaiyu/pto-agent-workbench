# master 安全采用

已保留远端恢复 ref：

- harness `codex/pre-upstream-master-20261104` → `19c1a836a76824be9a2be8773f419d392de01d4b`
- outer `codex/pre-upstream-main-20261104` → `6f2f375f9e2b0ee5742df518578efdf737be4f5e`
- harness 候选 `codex/upstream-rebase-20261104` → `217a06a9fd9b336cfaeee9a42401208df0066451`

保存 ref 后重新 fetch 和 ls-remote，确认 origin/master 仍为旧头。执行：

```sh
git push --force-with-lease=refs/heads/master:19c1a836a76824be9a2be8773f419d392de01d4b origin 217a06a9fd9b336cfaeee9a42401208df0066451:refs/heads/master
```

pre-push hook 正常执行 typecheck 5/5 gates；退出 0。远端读回 master 为 `217a06a9fd9b336cfaeee9a42401208df0066451`，确认 upstream `8bd073392eef6f54e921a093b95076248eb08cbb` 为其祖先。

原 harness checkout 在核对分支 master、HEAD 旧头、porcelain 为空后，使用 `git reset --keep` 采用同一已验证候选。未覆盖用户改动；旧保存 refs 和此前所有 tags 继续保留。原 checkout 执行外层 setup，冻结安装及完整构建 10/10 成功；随后使用官方 clean 清理 457 个可重建输出路径并重新构建 10/10 成功，以排除跨版本残留。

候选分支没有触发 PR-only CI。master push 触发两条无凭据打包演练；实际发布仍要求单独 workflow_dispatch，未执行。仓库原有 `CI master`、真实模型 E2E、Node Addon System 与 Sandbox workflow 处于 disabled_manually，未更改设置。CI 最终结论见[最终报告](../final-report.md)。

两仓配对采用相同 annotated tag `post-upstream-baseline-20261104`，annotation 记录完整 outer/harness/upstream 三元 SHA。外层 commit 不把自身 SHA 写入其内容，避免自引用；最终 outer SHA 从 annotation 读取。
