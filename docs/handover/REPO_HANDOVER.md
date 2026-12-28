# REPO_HANDOVER · Abyss-Tools-Release（发布仓交接档案）

> 建档：2026-12-29（主仓工程档案批次，联动 [主仓 PR #404](https://github.com/abyss-tool/Abyss-Tools/pull/404)，已合并至主仓 main `f59d2355`）｜ 快照：main `753571f`（2026-12-28）

> 生效条件：本档案随本仓归档 PR 合并进入 main；合并前仅存在于 PR 分支 `docs/project-process-archive`。

## 1. 仓库定位

深渊工具**发布仓**：开发仓 CI 在此发布版本资产；App 客户端把本仓 main 根作为**检查更新的固定读取点**。内容：version.json / patches.json（差分腿）/ changelog.json / channel-health.json + 各自 minisig detached 签名（N-SEC-001）。

## 2. 当前状态（2026-12-29 实测）

| 项 | 值 |
|---|---|
| 默认分支 | main（自动滚动，`[skip ci]` 机器人提交） |
| 最新 | channel-health → v0.12.158（DEGRADED）+ changelog 置顶 v0.12.158 + 2026Q4 差分腿归档 3 条 |
| 开放 PR | #4（docs: README / HOT_UPDATE 状态校准——vcdiff 已上线口径） |
| CI | validate-manifests（夹具镜像校验，与主仓同款纪律） |

## 3. 本仓材料与流程入口

- 渠道文件 schema 与发布流程：主仓 `docs/UPDATE_CHANNEL.md` + `tools/publish_release.py`（权威在主仓，本仓为数据面）；
- 差分腿归档：`patches/archive/`（按季度滚动）；
- 签名：minisign detached（密钥体系在主仓 ChannelSignatureVerifier.TRUSTED_KEYS；**本仓不存私钥**）。

## 4. 开放事项

1. PR #4 待负责人审核（文档口径校准）；
2. channel-health 当前 DEGRADED 状态是否需要处置（主仓渠道治理范畴）。

## 5. 与主仓档案体系的联动

- 工程过程文件权威索引：主仓 `docs/handover/ARCHIVE_INDEX.md`；
- 本仓只保存本仓相关材料（AGENT_RULES §4：不跨仓复制）；
- **任何 Agent 不得在本仓手动改动渠道文件或触发发布**（发布由主仓 CI 自动执行）。

## 6. 变更记录

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.1 | 2026-12-29 | 首版（主仓档案批次联动建档）。 |
| 0.2 | 2026-12-29 | 独立审查修正：主仓 PR 改为 Markdown 链接并标注合并状态；补生效条件。 |
