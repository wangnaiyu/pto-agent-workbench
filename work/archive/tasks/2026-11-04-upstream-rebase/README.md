# harness upstream rebase 与两仓配对

目标：固定最新 upstream master，在隔离工作树重放 PTO fork，完成兼容验证后安全更新 fork master，记录可恢复的两仓配对基线。

授权：2026-11-04 用户要求规划并完成 upstream rebase、升级后兼容验证、fork master 安全更新与新两仓配对。本任务据此执行必要保存点、适配提交、origin 更新及配对 tag；不写官方 upstream，不发行产品，不迁移真实用户会话，不删除旧备份。远端 master 改写仅在验证通过且精确 lease 未变时执行。

执行者：当前主 Agent，单 writer。外层入口为根 AGENTS.md，工程导航见 [work/README](../../../README.md)。恢复顺序：README → status → plan → 当前步骤证据；归档仅作历史证据。
