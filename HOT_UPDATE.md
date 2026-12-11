# 热更新体系手册（HOT_UPDATE.md）

> 发布仓侧手册。对齐 `Ultra-Guru/Android-Guru-Agent-Release` 的热更新体系设计；
> 客户端契约与规范见开发仓 `docs/UPDATE_CHANNEL.md`。
> 基线：v0.10（M1）—— 通道清单 detached 签名已落地（N-SEC-001）。

## 1. 通道文件（本仓 main 分支根，客户端检查更新的固定读取点）

| 文件 | 作用 | 签名 |
| --- | --- | --- |
| `version.json` | 最新版本 + `download{url,sizeBytes,sha256}` + `patch`（增量档，可 null）+ `commitSha` | ✅ `version.json.minisig` |
| `patches.json` | 跨版本链式增量索引（`latestTag` + `patches[]`） | ✅ `patches.json.minisig` |
| `changelog.json` | 版本叙事（latest 置顶 + history 下沉 ≤20 条） | ✅ `changelog.json.minisig` |
| `plugins.json`（插件中心仓） | 3 个引擎级插件聚合索引 | ✅ `plugins.json.minisig` |
| `abyss-plugin-*/patches/index.json`（插件仓） | 插件补丁通道 | ✅ `index.json.minisig` |

**交付声明（N-UPD-005，v0.12.23 起可选字段）**：`version.json` 可携带
`delivery: {patch, full, patchFromTag}` —— 发布流水线按 `delivery_mode`
（auto / patch / full）如实写入：`patch` 模式差分资产缺失即**红灯拒发**
（绝不「说有补丁其实没资产」）；`full` 模式显式整包；`auto` 按实际产物
诚实降级。发布仓门禁（`tools/validate_manifests.py`）校验
`delivery.patch=true` 必带 patch 资产（声明失真即红）。旧清单无该字段
放行（前向兼容）。同时 v0.12.23 起 `download.chunkSize` /
`chunkSha256s` 实验残留不再写入。

**信任链（v0.10 起，领先项）**：全部清单附带 minisign 兼容 detached 签名
（Ed25519，公钥 `meng4117222` 内置客户端 `ChannelSignatureVerifier.TRUSTED_KEYS`）；
发布流水线对**写入字节**签名、清单与 `.minisig` 同 job 原子提交、写后回读自验。
客户端**先验签再解析**，无签名一律 fail-closed 拒绝 —— 清单与签名字节级配对，
镜像劫持最多造成"下载失败"，不可能注入被篡改的清单。

## 2. 发布流水线（全自动，双仓模式）

```
开发仓 PR 合并（push main）
  └ auto-release.yml：版本推进（AppInfo 单一事实源，未发布名原样采用 /
     已发布名 patch 自增；versionCode 恒 = 通道现值 + 1）
      └ Prepare manifest signing keys（RELEASE_SIGNING_KEY secret，缺失即拒）
      └ assembleRelease（keystore meng411722 同签名 + apksigner 指纹门禁）
      └ publish_release.py：
          ├ versionCode 单调门禁（防旧版本拉回 latest）
          ├ APK 上传 Release 资产（幂等：同名先删）+ 回读 digest 比对（fail-closed）
          ├ 三件套清单内存签名 → 清单与 .minisig 相邻原子提交
          └ 写后自检：回读清单 + 回读 .minisig 验签（清单↔签名逐字节配对）
```

tag 触发的手工稳定发布（`release.yml`）并存，同一套签名门禁。

## 3. 客户端决策表（core:update UpdateChecker）

| 条件 | 结果 |
| --- | --- |
| 验签失败 / `.minisig` 缺失 | **Failed（fail-closed，人话提示"镜像可能尚未同步"）** |
| `latest <= current` | UpToDate |
| `latest > current` 且 `patch.fromTag == 当前 tag` | Available（**增量**） |
| `latest > current` 其余情形 | Available（整包 / 资产未发布） |
| 下载后 SHA-256 不符 | Failed（拒绝安装，摘要缺失即拒） |

**v0.12.x 增补（N-UPD-004 0.4）**：`patches.json` 存在 `当前 tag →
latestTag` 可达链时走 **BFS 全链**（一次合成到终态后单次安装，跨 N 版
不再 N 次安装）；发布侧每版写入直达腿 + 最多 3 条聚合腿（多基座）。

**v0.12.23 增补（N-UPD-005）**：客户端在决策表之上新增**模式裁决层**
（`UpdateModeResolver`）—— 用户偏好三档 auto / patch / full：
`AUTO` 等价基线（失败自动回退整包）；`PATCH` 链不可用即诚实提示
「通道暂无增量补丁资产」且失败不静默改走整包；`FULL` 只走整包。
通道侧配合 `delivery` 声明（见 §2）。

安装闭环：PackageInstaller 同签名门禁 + 发布者指纹硬校验
（`PublisherSignatures.PINNED_SHA256`）+ 未知来源确认页转发。

## 4. 数据补丁（abyss-patch-v1，已可用）

插件 manifest / 技能目录 / 配置等数据资产的增量：下载 → SHA-256 →
**备份 → 应用 → 失败自动回滚**（ZipPatchApplier：路径穿越 + zip 炸弹 +
根白名单三重门，载荷缺失整包拒绝）。

## 5. 下载镜像（v0.7.0 起）

ghfast.top / gh-proxy.com / ghproxy.cn 等 + GitHub 直连兜底。
**镜像只做通路不做信任源**：域白名单（FetchHostPolicy，PREFIX 递归校验
内层）+ 一切资产强制 SHA-256 + 清单验签不依赖镜像诚实。失败冷却 +
自动换链，单镜像死亡不阻塞。

**候选准入纪律（N-UPD-005）**：新镜像域必须经 PR 修改主仓
`MirrorCatalog`（内置条目）+ 双形态实测准入（工具：主仓
`.github/workflows/mirror-probe.yml` —— HEAD+Range 探测 RELEASE 与 RAW
两种资产形态，判据 TTFB ≤ 1.5s；大陆侧时延证据由客户端「测速」补齐）
才可入目录；远端动态下发域禁止（ADR-016 方案 A）。连续 24h 不可达的
条目按目录纪律下架（PR 删除；用户偏好里的未知 id 客户端自动回退
auto 模式，不炸）。设置页更新分区（v0.12.23）与插件中心共用同一
镜像偏好与探测缓存。

## 6. 对齐状态与路线图

| 能力 | Android-Guru-Agent-Release | 本仓 |
| --- | --- | --- |
| 双仓发布 + 清单滚动 + 单调门禁 | ✅ | ✅ 同构 |
| 清单 detached 签名（客户端先验签） | —（未披露） | ✅ **v0.10 落地（领先项）** |
| vcdiff 二进制增量 | ✅ 已落地 | 🔶 内核已有、端到端通道未接通（主仓 `VcdiffDecoder`/`VcdiffPatchApplier` + 单测在仓；`N-UPD-001` 收口 Spec v0.2 —— 生成差分 → 基 APK 摘要校验 → 合成 → 复校 → 失败回退整包；首条真实补丁链待发布） |
| 数据级热更通道（hot 档 / 应急热修工作流） | ✅ apex-hot-v1 | ⏳ 规划（`N-UPD-002` 灰度通道一并评估） |
| variants 下载档（arm64/universal） | ✅ | ⏳ 单 universal（按需评估） |
| commitSha 追溯 | ✅ | ✅（version.json.commitSha） |

> 诚实边界（v0.12.22 实测更新）：vcdiff 端到端通道**已接通** —— patches.json 现有 91 条真实差分（含 v0.12.21 → v0.12.22 直达腿与多基座聚合腿），
> version.json.patch 非空；最新 tag 是否有可用链以 `delivery.patch` 声明与补丁链可达性为准（N-UPD-005 起通道恒携带 delivery）。
> v0.12.10→v0.12.11 历史段曾出现字节相同的重复条目（通道提交带 [skip ci] 逃过 CI，门禁级检出）—— 发布流水线已加去重，下次签名发布自动清账。
> 热更通道（hot 档）**未实现**，本手册不虚标；清单验签为本仓已落地的信任链加固，`SECURITY.md` 有完整兼容/灰度策略。
