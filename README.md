# Abyss-Tools-Release —— 深渊工具发布仓库

[![Manifests](https://github.com/abyss-tool/Abyss-Tools-Release/actions/workflows/validate-manifests.yml/badge.svg?branch=main)](https://github.com/abyss-tool/Abyss-Tools-Release/actions/workflows/validate-manifests.yml)

双仓库模式的**发布侧**：开发仓库 [abyss-tool/Abyss-Tools](https://github.com/abyss-tool/Abyss-Tools) 的 CI 在此发布版本资产；App 客户端把本仓库 main 分支根作为**检查更新的固定读取点**。

## 通道资产

| 文件 | 角色 |
| --- | --- |
| `version.json` | 版本清单：versionName / versionCode / tag / download / patch / delivery / commitSha（客户端 `UpdateChecker` 固定读取点） |
| `patches.json` | 补丁全量索引（`latestTag` + `patches[]` + 多基座聚合腿）：跨版本链式增量底座 |
| `changelog.json` | 版本叙事：设置页 / 更新弹层消费 |
| GitHub Releases | APK 资产与 `.vcdiff` 增量补丁资产 |

三件清单均附带 minisign 兼容 detached 签名（`*.minisig`，Ed25519）。客户端**先验签再解析**，无签名一律 fail-closed 拒绝。`delivery: {patch, full, patchFromTag}` 为交付声明（N-UPD-005）：`patch=true` 必带补丁资产，发布仓门禁 `validate-manifests.yml` 校验。

## 当前状态：全自动发布 + vcdiff 增量已上线

- **主路径 `auto-release.yml`**（开发仓 push main 触发）：版本推进（AppInfo 单一事实源）→ `assembleRelease` → `publish_release.py` 双仓发布（本仓 + 开发仓 Release 留存）→ 滚动 `version.json` / `patches.json` / `changelog.json` 并逐文件签名、原子提交；
- **`release.yml`**（开发仓 tag `v*` 触发 / 手工）为稳定发布并存路径，同一套签名与指纹门禁；
- **二进制增量（vcdiff）已接入生产**：每次发布生成 `上一版 → 新版` 直达腿 + 最多 3 条历史基座聚合腿，客户端走 BFS 全链一次合成到终态、单次安装，失败/链不可达自动回退整包。截至 v0.12.84，`patches.json` 已有 **305 条**真实差分条目，`version.json.patch` 与 `delivery.patch=true` 非空；
- 客户端行为：检查更新 → 验签并读取 version.json / patches.json → 模式裁决（auto / patch / full）→ 下载（增量链或整包）→ SHA-256 校验 → PackageInstaller 安装；
- 数据补丁（插件 manifest / 技能目录 / 配置）走 `abyss-patch-v1` 通道（各插件仓），不经本仓库。

## 发布流水线（已上线）

```
开发仓 PR 合并（push main）
  └ auto-release.yml：版本推进（未发布名原样采用 / 已发布名 patch 自增；versionCode 恒 = 通道现值 + 1）
       ├─ Prepare manifest signing keys（RELEASE_SIGNING_KEY secret，缺失即拒）
       ├─ assembleRelease（keystore 恒定签名 + apksigner 指纹门禁）
       └─ publish_release.py：
            ├─ versionCode 单调门禁（防旧版本拉回 latest）
            ├─ APK / 补丁上传 Release 资产（幂等：同名先删）+ 回读 digest 比对（fail-closed）
            ├─ 生成 vcdiff（直达腿 + 历史基座聚合腿；patch 模式缺资产红灯拒发）
            ├─ 三件套清单内存签名 → 清单与 .minisig 相邻原子提交
            └─ 写后自检：回读清单 + 回读 .minisig 验签（清单↔签名逐字节配对）

开发仓 tag v*（手工稳定发布）
  └ release.yml：同一套签名 / 指纹 / 单调门禁（与本仓 Release 双仓留存）

说明：v0.2（路线图早期）起 vcdiff 资产已随发布自动产出；早期 README
「按路线图于 v0.2 接入」「流水线仅 tag 触发」为过时描述，以本文与
HOT_UPDATE.md 为准（2026-12-19 校准：patches.json 305 条 / latestTag v0.12.84）。
```

签名纪律：发布签名固定为开发仓入库 keystore `keystore/abyss-release.jks`
（Termux / F-Droid 同款做法），指纹恒定 —— 覆盖安装与后续增量补丁零签名
冲突；`ABYSS_KEYSTORE_*` 环境变量可覆盖（CI secret 注入场景）。

## 数据补丁（已可用）

插件 manifest / 技能目录 / 配置层的数据资产走 `abyss-patch-v1` 数据补丁
通道（各插件仓 `patches/index.json`），不经过本仓库 —— 详见开发仓
`docs/UPDATE_CHANNEL.md`。

## 更多文档

- [`HOT_UPDATE.md`](HOT_UPDATE.md)：热更新体系手册（通道契约 / 签名信任链 / 客户端决策表 / 镜像纪律）
- 开发仓 `docs/UPDATE_CHANNEL.md`：客户端更新通道规范
