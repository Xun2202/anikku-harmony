# Anikku Harmony Preview —— 维护手册

> 给未来接手的人（或 AI 助手）看的。读完本文件和 [README](../README.md) 就能独立维护这个项目。
> 姊妹项目 [Xun2202/mihon-harmony](https://github.com/Xun2202/mihon-harmony) 用的是同一套机制，两边的手册互相参考。

## 1. 背景与目标

- 用户在 HarmonyOS NEXT 的卓易通（Android 兼容容器）里用 Anikku 看视频。官方 Anikku Preview（`app.anikku.beta`）在这台机器上
  **任何一集都下载失败**，日志见 README「修了什么」一节：ffmpeg-kit 通过 `saf:` 协议打开刚建好的 `Video.tmp` 时，
  卓易通的 `ExternalStorageProvider` 报 `Missing file`。上游 Aniyomi 在 Motorola 设备上也有同样报告（aniyomiorg/aniyomi#2126），未修。
- 卓易通的文件提供方也不支持 SAF `renameDocument`（mihon-harmony 项目已验证）。
- 用户不希望下载的视频出现在鸿蒙图库里。
- 目标：用一组补丁解决以上问题，流水线自动跟随官方稳定版，用自己的密钥签名发布，应用内更新指向本仓库。

## 2. 现状总览

| 项 | 值 |
| --- | --- |
| 上游 | `komikku-app/anikku`，稳定版 tag `vX.Y.Z`（2026-10-05 时最新 `v0.2.0`，versionCode 8，versionName `0.2.0`） |
| 构建类型 | `preview`（`applicationIdSuffix = ".beta"`，versionNameSuffix `-<提交数>`，Gradle 用 debug 密钥签名） |
| 包名 | `app.anikku.beta`——与官方 Preview 相同，签名不同，首次安装需卸载官方 Preview |
| Release tag | `v<ver>-harmony-preview.<N>` |
| versionCode / versionName | `<官方 versionCode>×100+N` / `<ver>-harmony.<N>` |
| JDK | 17（官方 `build_preview.yml` 写死，仓库无 `.java-version`） |
| 产物 | `Anikku-<tag>-arm64-v8a.apk`、`Anikku-<tag>.apk`（universal） |
| 签名证书 SHA-256 | `cf7a2adca95a7208cada9fba3b95d6aabffc57f2b7d1cc2ac80881af022bd829` |
| 密钥备份 | 私有仓库 `Xun2202/keystores` 的 `anikku-harmony/` 目录（见 §6） |

## 3. 仓库结构

```
patches/
  series                                   套用顺序, 一行一个文件名
  0001-downloads-rename-fallback-...patch  UniFile.renameToOrCopy() + 目录改名/.nomedia
  0002-downloads-mux-video-in-private-cache.patch   核心: ffmpeg 写私有缓存再复制
  0003-updater-use-harmony-fork-releases.patch      更新器指向本仓库
  0004-storage-app-private-location-option.patch    「使用应用私有目录」选项
  0005-build-flexible-adapter-from-maven-central.patch  临时回迁: FlexibleAdapter 改从 Maven Central 取
  0006-downloads-hide-videos-from-gallery-...patch       视频存成 <集>.mkv.anikku, 鸿蒙图库不收录 + 设置开关/批量改名
  0007-downloads-share-downloads-across-entries-by-url.patch  同一来源内按 url 共用已下载的视频
  0008-updater-in-screen-download-progress-and-install.patch  更新页面留在原地显示进度 + 「安装」按钮 (Mihon 流程)
  0009-downloads-background-keep-alive-silent-audio.patch     后台保活: 静音 AudioTrack + 唤醒锁, 下载服务 mediaPlayback
  0010-downloads-notification-speed-and-progress.patch        下载通知统一为 Animeko 样式: 数量标题 + 速度/进度 + 进度条
  0011-updater-no-background-auto-download-and-apk-cleanup.patch  去掉后台自动下载 (卡住更新页的元凶) + 启动时删已安装的 update.apk
  0012-about-match-mihon-update-ui.patch                        去掉装完后的「已更新至」对话框, 「更新日志」改开 Release 网页 (与 Mihon 一致)
  0013-updater-regular-work-request.patch                       更新下载改普通 WorkManager 任务 (卓易通不派发 expedited 任务) + 更新页看门狗
  0014-updater-release-mirror.patch                             检查更新先读 repo 分支的 releases.json 镜像, 再退回 api.github.com; 修 lastChecked
  0015-library-panorama-grid-fit-wide-covers.patch              书架「全景松散网格」按 3:2 横版排格子 (fitToPanoramaCover = true, 与浏览页一致)
  0016-downloads-finalize-with-fewer-saf-copies-and-error-reasons.patch  下载收尾少抄两遍视频 (直接写最终名 + 标记, 目录用 moveDocument/合并), 队列显示失败原因
  0017-updater-stable-release-notes-while-downloading.patch   更新页 remember { GFMFlavourDescriptor() } (说明文字下载时不再闪烁); ffmpeg 原因去掉 [tcp @ 0x…] 前缀
  0018-downloads-never-skip-silently-reuse-or-replace-leftover-folders.patch  点「下载」不再被静默跳过: 按缓存判断已下载, 残留目录完整则登记/不完整则删, Snackbar 说明原因
  0019-crash-log-filter-harmony-noise-and-keep-app-log.patch  崩溃日志过滤卓易通图形层噪音 + 附应用自己的最近 600 行日志 (HarmonyLogBuffer)
  0020-library-panorama-grid-staggered-and-wider-auto-columns.patch  全景松散网格改瀑布流 (LazyVerticalStaggeredGrid, 横竖混排不留空) + 自动列宽 168 dp + 封面比例缓存
  0021-browse-panorama-grids-staggered-and-wider-auto-columns.patch   浏览页 / 相关作品页的全景网格同 0020 (瀑布流 + 168 dp), 列数偏好用 CountedGridCells 传递
  0022-library-panorama-compact-grid-display-mode.patch           显示模式「全景紧凑网格」(与 Mihon 0015 同源)
  0023-presentation-staggered-fast-scroller-steady-thumb.patch    瀑布流快速滚动条拇指不抽搐 (与 Mihon 0016 估算段逐字相同)
  0024-updater-pick-highest-harmony-version.patch                 getLatest() 按版本号取最大而不是列表第一项 (与 Mihon 0017 同源)
  0025-library-panorama-stable-cell-shapes.patch                   全景格子形状持久化 + 滑动中不改排版 (PanoramaCoverShapes.kt 与 Mihon 0018 逐字节相同)
  0026-presentation-cover-asyncimage-smooth-grids.patch            封面改 AsyncImage，转圈延迟 400 ms；来源角标按 source.id 记住 (Mihon 不适用)
  0027-library-panorama-settle-debounce-browse-prefetch.patch      全景网格连续 300 ms 不滚动才算停下 + 浏览页提前学封面形状 (PanoramaCoverShapes.kt 与 Mihon 0019 逐字节相同)
  0028-presentation-staggered-scroller-stable-thumb.patch           瀑布流快速滚动条拇指不再每行回跳 (StaggeredGridEstimate 段与 Mihon 0020 逐字节相同)
  0029-download-quality-separate-from-playback.patch                设置 → 下载 →「下载画质」与播放分开 (harmony_download_quality, 默认最高可用)
  0030-presentation-panorama-masonry-reading-order.patch            自建全景瀑布流: 阅读顺序容差 + 列数变化当帧重排 (PanoramaMasonry*.kt 与 Mihon 0021 逐字节相同)
  0031-presentation-panorama-auto-columns-span.patch                 全景自动列适合竖封面; 横封面 ≥3 列时跨两列 (与 Mihon 0023 同源)
  0032-presentation-panorama-scroll-anchor-by-key.patch              全景滚动锚点按 key 存, 列表加载完整后再恢复 (书架/浏览/相关作品; 与 Mihon 0024 同源)
  0033-presentation-panorama-layout-epoch.patch                      全景布局世代: 内容不变时跳过逐项计算 (与 Mihon 0025 逐字节相同)
  0034-library-panorama-cover-shapes-versioned.patch                 封面形状表按版本通知, 不再整表订阅 (阈值名 RatioSwitchToPanorama; 与 Mihon 0026 同源)
  0035-presentation-fast-scroller-hold-grab.patch                    滚动条按下即抓, 按住不淡出 (另含剧集网格 IrregularVerticalGridFastScroller; 与 Mihon 0027 同源)
  0036-presentation-panorama-tiered-auto-columns.patch                自动列宽按网格宽分档 Tiered (常量在 PanoramaGrid.kt; 与 Mihon 0028 同源)
  0037-presentation-fast-scroller-snapshotflow.patch                  瀑布流与剧集网格滚动条改为单个 LaunchedEffect + snapshotFlow (与 Mihon 0029 同源)
  0038-presentation-panorama-shaped-columns.patch                    全景自动列 Shaped: 面积大致恒定 (三个共享文件与 Mihon 0030 逐字节相同)
  0039-library-panorama-shape-mode.patch                              形状模式 Tall/Wide/Unknown (PanoramaShapeMode.kt 在 app 层; 阈值名 RatioSwitchToPanorama; 相关作品两套; 与 Mihon 0031 同源)
  0040-presentation-fast-scroller-thumb-hitbox.patch                   滚动条热区收回为绘制宽度 (另含剧集网格 IrregularVerticalGridFastScroller; 与 Mihon 0032 同源)
  0041-presentation-panorama-scroll-trace.patch                      全景滑动诊断: 崩溃日志附最近 400 条轨迹, 不改滚动行为 (PanoramaScrollTrace.kt / PanoramaMasonry.kt 与 Mihon 0033 逐字节相同; 只记全景网格, 剧集网格不记)
  0042-presentation-panorama-exact-scroll-delta.patch               全景滚动没碰到两端时返回精确 delta (PanoramaMasonry.kt 与 Mihon 0034 逐字节相同; 0041 诊断日志保留)
  0043-presentation-fast-scroller-hold-to-grab.patch               滚动条: 按在拇指上立即抓, 拇指旁 20 dp 按住 120 ms 才抓 (四根滚动条; 与 Mihon 0035 同源)
  0044-app-scroll-performance-recorder.patch                        滚动性能记录器 + 「记录」按钮导出脱敏文件 (HarmonyFramePerf.kt 等与 Mihon 0036 逐字节相同)
scripts/prepare-source.sh                  套补丁 + 改版本号 (CI 与本地通用)
scripts/write-release-index.sh             把 Releases 接口返回写到 repo 分支 (releases.json / latest.json)
.github/workflows/harmony_preview.yml      编译、重签、发布, 然后写 Release 索引
.github/workflows/release_index.yml        Release 被手动增删改时重写索引 (也可手动触发)
.github/workflows/check_patches.yml        只验证补丁能否套到最新稳定版 / master
docs/MAINTENANCE.md                        本文件
```

仓库里**没有** Anikku 源码；需要对照源码时在本地 clone 官方仓库。

孤儿分支 **`repo`** 只放 `write-release-index.sh` 生成的 `releases.json` / `latest.json` / `README.md`（`GET /repos/<repo>/releases` 全部分页的条目，按 `created_at` 倒序取前 30 条），
应用内更新器（0014 起）优先从 `https://raw.githubusercontent.com/Xun2202/anikku-harmony/repo/releases.json` 读它，不要手改、不要往里放别的东西。

## 4. 构建流程（`harmony_preview.yml` 做了什么）

1. 解析版本：`upstream_tag` 留空则 `gh api repos/komikku-app/anikku/releases/latest`；拼出 `harmony_version`、`release_tag`。
2. 若同名 Release 已存在且不是 `dry_run`，直接结束（定时任务每天跑，靠这一步幂等）。同一段「Resolve release version」里，非 `dry_run` 且目标 tag 还不存在时，取本仓所有 `vX.Y.Z-harmony-preview.N`，按「上游版本.N」做 `sort -V`，比已发布最高的旧就 `exit 1`，日志「installs would be a downgrade」。已存在的 tag 仍走原来的 skip，每天定时 run 不会因此变红。与 mihon-harmony 同一处（Mihon 提交 `fd1835633`，本仓 `af6652f`）。
3. 校验四个 Secrets 非空。
4. `git clone --branch <tag> --single-branch` 官方源码到 `$RUNNER_TEMP/anikku`（完整历史，`getCommitCount()` 要用）。
5. `scripts/prepare-source.sh`：按 `series` 顺序 `git apply --3way`，每个补丁一个 commit（能 `--reverse` 干净套回去的补丁
   视为上游已合入，自动跳过——回迁类补丁靠这个在新版上自然失效）；把 `AppUpdateChecker.kt` 里的
   `Xun2202/anikku-harmony` 换成 `${{ github.repository }}`（fork 本仓库时自动指向 fork）；改写 `versionCode` / `versionName`。
6. JDK 17 + `gradle/actions/setup-gradle`，`./gradlew assemblePreview -Penable-updater --stacktrace`。
   不带 `-Pinclude-telemetry`，所以不需要官方的 `google-services.json` / Firebase；`client_secrets.json`（Google Drive 同步）也不需要。
7. 重签：`base64 -d` 出 jks → `zipalign -p -f 4` → `apksigner sign`（`--ks-pass env:` / `--key-pass env:`）→ `apksigner verify --print-certs`
   打印证书 SHA-256（对照 §2 的值）。只处理 `app-arm64-v8a-preview.apk` 和 `app-universal-preview.apk`。
8. 上传 artifact；生成中文 Release 说明（补丁列表取自每个 patch 的 Subject，附安装/迁移说明和 SHA-256）；
   `gh release create --target $GITHUB_SHA`，**不是 prerelease**（Anikku 更新器会过滤 prerelease）。
9. `scripts/write-release-index.sh`：`gh api --paginate repos/<repo>/releases` 的条目按 `created_at` 倒序取前 30 条存成 `releases.json`（字段原样；接口顺序不按创建时间），`jq` 取出最新正式版存成 `latest.json`，
   连同说明 `README.md` 提交到孤儿分支 `repo`（已存在则在远端分支之上提交；被并发推送拒绝就重取重写，最多 3 次）。
   `GITHUB_TOKEN` 创建的 Release 不触发 `release` 事件，所以必须在这里写；手动改 Release 时由 `release_index.yml` 兜底。

约 15–25 分钟（Anikku 比 Mihon 大，带 mpv/ffmpeg 原生库）。

## 5. 补丁维护（最常见的工作）

### 5.1 官方出新版，`check_patches` 或 `harmony_preview` 报补丁套不上

```bash
# 1. 拿官方新版源码
git clone --branch v0.3.0 --single-branch https://github.com/komikku-app/anikku.git /tmp/anikku && cd /tmp/anikku

# 2. 逐个套补丁, 停在失败的那一个
git am --3way /path/to/anikku-harmony/patches/0001-*.patch
git am --3way /path/to/anikku-harmony/patches/0002-*.patch   # 假设这里冲突

# 3. 解决冲突 (编辑带 <<<< 的文件, 保持补丁意图), 然后
git add -A && git am --continue
git am --3way /path/to/anikku-harmony/patches/0003-*.patch
git am --3way /path/to/anikku-harmony/patches/0004-*.patch

# 4. 重新导出整组补丁, 覆盖 patches/ 下的旧文件 (文件名要和 series 一致)
git format-patch -o /tmp/new-patches --no-signature --zero-commit v0.3.0..HEAD
# format-patch 生成的文件名是从 Subject 截断的, 重命名回 series 里的名字, 或者同步更新 series.

# 5. 提交推送到本仓库, check_patches 会自动验证; 然后手动触发 harmony_preview (可先 dry_run)
```

每个补丁的意图写在它的 commit message 里，解决冲突前先读一遍。

- 0001 与 0002 都改 `Downloader.kt`（`downloadEpisode` 收尾、`downloadVideo` / `torrentDownload` / `ffmpegDownload`）。
  上游重构下载器时两者通常要一起重做。重做 0002 时的要点：ffmpeg 输出必须是**普通文件路径**而不是 `toFFmpegString()` 的 SAF 参数；
  复制进 SAF 目录时先写 `<集>.tmp` 再 `renameToOrCopy("<集>.mkv")`，保持上游「`.tmp` 不算完成」的语义（`isDownloadSuccessful` 靠它）。
- 0003 改 `AppUpdateChecker.kt` 和 `GetApplicationRelease.kt`。上游若改成别的更新逻辑，保留三点：仓库是本仓库、
  能解析 `-harmony-preview.N`、不接受非 harmony tag。`ReleaseServiceImpl` 目前不用改（Anikku 已经列 `/releases` 并取第一个非 prerelease）。
- 0004 改 `StorageManager.kt`、`SettingsDataScreen.kt`、`StorageStep.kt` 和 `i18n-ank` 的 base / zh-rCN 字符串。
  字符串 key：`pref_storage_use_app_private`、`pref_storage_use_app_private_summary`（带一个 `%s`）、`pref_storage_use_app_private_active`。
- 0005 只改 `gradle/libs.versions.toml` 一行，是上游 komikku-app/anikku@c44eb6f2d5 的原样回迁：JitPack 对
  `com.github.arkon.FlexibleAdapter:flexible-adapter:c8013533` 的构建状态自 2026-02 起就是 Error，没有 Gradle 缓存的机器
  （比如本仓库第一次跑 CI）会在 `:app:mergePreviewNativeLibs` 报 `Could not find`。官方 CI 没炸只是因为 Actions 里有旧缓存。
  下一个包含 c44eb6f2d5 的官方稳定版（v0.2.0 之后）上它会被 `prepare-source.sh` 自动跳过，届时直接从 `series` 和 `patches/` 删掉即可。
- 0006 改 `Downloader.kt`（`copyIntoDownloadDir` 的最终文件名、常量 `HIDDEN_VIDEO_SUFFIX = ".anikku"`）、`DownloadManager.kt`
  （`buildVideo` 的文件过滤、新增 `applyGalleryVisibilityToDownloads()`）、`DownloadPreferences.kt`（`hideDownloadedVideosFromGallery()`，默认 true）、
  `SettingsDownloadScreen.kt` 和 `i18n-ank` 字符串。重做要点：**只改文件名，不改目录名**——`DownloadCache` 按 `<集>` 目录名判断“已下载”，
  目录名一变缓存就全失效；续传检测 `startsWith("$filename.mkv")` 与 `isDownloadSuccessful`（只排除 `.tmp`）天然兼容后缀，
  上游若改成精确匹配 `.mkv` 要同步放宽。为什么是改扩展名而不是 `.nomedia`：鸿蒙媒体扫描不认 `.nomedia`，只按扩展名归类。
- 0007 改 `episodes.sq`（`getEpisodesByUrls`，`IN :episodeUrls`）、`ChapterRepository(.Impl)`（`getChaptersByUrls`，每 500 个 url 一批）、
  `DownloadPreferences.kt`（`shareDownloadsAcrossEntries()`）、`DownloadManager.kt`（`SharedDownload` / `findSharedDownloads` / `buildVideoOrShared`，
  构造函数新增 `ChapterRepository`、`GetManga` 两个带默认值的注入参数）、`MangaScreenModel.toChapterListItems`（改成 `suspend`，
  两个调用点本来就在协程里）、`EpisodeLoader`（`isDownloadOrShared`、`getHostersOnDownloaded` 改 `suspend`）和 `PlayerViewModel.downloadNextEpisodes`。
  语义：只在**同一来源**内共用，本地源与合并条目不参与；“共用来的”集显示为已下载但文件不归它，删除是空操作。
  上游若把 `Chapter.url` 改名或把 `toChapterListItems` 改成非挂起上下文，这里要跟着改。
- 0008 改 `ui/more/NewUpdateScreen.kt`（改用 `rememberScreenModel`）、新文件 `ui/more/NewUpdateScreenModel.kt`（Voyager `StateScreenModel`，
  订阅 `workManager.getWorkInfosByTagFlow(TAG)`；任务刚入队、还没有进度数据时按「下载中」显示，避免按钮闪回「下载」；
  `onDispose` 时若仍在下载则 `stop`）、`presentation/more/NewUpdateScreen.kt`
  （新增 `stage` / `downloadProgress` 参数，按钮文案随阶段变化，`canAccept`）、`AppUpdateDownloadJob.kt`（`TAG`/`PROGRESS` 公开、
  `updateApk()`、`doWork` 开头先 `setProgress(PROGRESS=0, url)`、下载中 `setProgressAsync`、`Result.success/failure` 带输出数据、
  `interactive` 输入跳过 `startInstalling`）和 `i18n-ank`
  的 `update_downloading_with_progress`。`ComingUpdatesScreen`（KMK 的“即将到来的更新”页）没动，仍是旧流程。
  上游若把更新页改成别的导航框架，照 Mihon 的 `NewUpdateScreenModel` 重做即可。
- 0009 与 mihon-harmony 0005 同源：新文件 `util/system/BackgroundKeepAlive.kt` 无依赖；`DownloadJob.kt` / `LibraryUpdateJob.kt` 在
  `setForegroundSafely()` 之后一行 `acquireForCurrentJob`，`DownloadJob.getForegroundInfo()` 开关开时返回 `FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK`；
  manifest 加 `FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限、`SystemForegroundService` 类型 `dataSync|mediaPlayback`；`DownloadPreferences.keepAliveInBackground()`
  （默认 true）、`SettingsDownloadScreen` 开关、`i18n-ank` 两条字符串。rebase 时通常只需重新定位插入点。
- 0010 与 mihon-harmony 0006 同源：新文件 `data/download/DownloadSpeedMeter.kt` 与 Mihon 的逐字节相同（改一份要同步另一份）；
  `DownloadNotifier.onProgressChange()` 整段重写（签名多了 `remaining: Int`，`onPaused()` / `onComplete()` 各加一行复位）；
  `Downloader.kt` 四处：`launchDownloaderJob()` 开头的 `DownloadSpeedMeter.reset()` + 1 Hz 定时器、`getOrDownloadVideoFile()` 里
  删掉上游 50 ms 的 `progressJob` 轮询并给首次调用传 `remainingDownloads()`、`ffmpegDownload()` 的 `statCallback` 里按 `s.size`
  增量喂速度、新增 `remainingDownloads()`；`i18n-ank` 两条字符串 + 新建的 `plurals.xml`（base / zh-rCN，该模块此前没有复数资源）。
  上游若改成不经 ffmpeg 的直连下载，速度要改从响应流计数（Mihon 的 `countingInto` 已在同一文件里备好）。
- 0011 改四处：`AppUpdateChecker.checkForUpdate()` 删掉 KMK 的 `autoUpdate` 参数和 `AppUpdateDownloadJob.start(scheduled = true)` 块
  （这是更新页卡在 0% 的根因：定时任务与页面发起的下载共用 unique work name `AppUpdateDownload`，`REPLACE` 还会取消正在进行的下载）；
  `SettingsAdvancedScreen` 删掉「自动更新 App」的 `MultiSelectListPreference`（`AppUpdateJob.setupTask` 仍在 `MainActivity` 用）；
  `AppUpdateDownloadJob`：`TAG_INTERACTIVE` 常量 + `start(interactive = true)` 时 `addTag`、`downloadApk()` 里下载前 `apkFile.delete()`、
  companion 里的 `deleteInstalledApk()`（`getPackageArchiveInfo` 读版本号，≤ 当前或读不出就删）；`NewUpdateScreenModel` 的 pending 判断
  多一个 `TAG_INTERACTIVE in workInfo.tags`；`App.onCreate` 在 WorkManager 初始化后 `scope.launch(Dispatchers.IO) { deleteInstalledApk }`。
  `deleteInstalledApk` 与 mihon-harmony 0007 逐字相同。上游若换掉 `downloadFileWithResume`，删文件那一行可以跟着去掉。
- 0012 改两处：`MainActivity.onCreate` 删掉 `setComposeContent` 末尾的 KMK 块（`previewLastVersion` 偏好、`showChangelog`、`WhatsNewDialog`），
  `didMigration` 不再需要，`Migrator.awaitAndRelease()` 像 Mihon 一样直接调用；`AboutScreen` 的「更新日志」条目改为 `uriHandler.openUri(RELEASE_URL)`，
  删掉 companion 里的 `getReleaseNotes()`（唯一的两个调用方都没了）。`WhatsNewDialog.kt` / `WhatsNewScreen.kt`、`AppUpdateChecker.getReleaseNotes()`、
  `GetApplicationRelease.awaitReleaseNotes()` 留在树里不删（减少 rebase 冲突面）。上游若把「已更新至」对话框改成别的形式，照 Mihon 的 `MainActivity` 对齐即可。
- 0013 改两处：`AppUpdateDownloadJob.start()` 非 scheduled 分支删掉 `setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)`（与 Mihon 的 `start()` 一致；
  `OutOfQuotaPolicy` import 一并删）；`NewUpdateScreenModel` 加 `downloadRequested` / `workerStarted` / `startTimedOut` 三个标志和 20 秒看门狗：
  打开页面时看到 pending（无 url、未结束、带 `TAG_INTERACTIVE`）但本页没点过「下载」→ `stop()` 并显示 Available；点过「下载」20 秒内 worker 没汇报 url →
  `stop()` 并显示 Failed（按钮「重试」）。上游若改 `start()` 的构造方式，保留「不 expedited」这一点即可。
- 0014 改两处：`ReleaseServiceImpl` 新增 `listReleases(repository)`（镜像 URL `https://raw.githubusercontent.com/$repository/repo/releases.json`，
  `networkService.client.newBuilder()` 三个超时都 10 秒；`CancellationException` 直接抛，其他异常 `logcat(WARN)` 后退回原 API URL），`releaseNotes()` 改调它
  （`with(json)` 外壳去掉，lambda 体整体少缩进 4 格，所以 diff 看着大）；`GetApplicationRelease.await()` 的 `lastChecked.set(now)` 移到 `service.releaseNotes()` 之后、
  `getLatest() ?: return NoNewUpdate` 之前。`latest()` 没有调用方（只有单元测试 `coVerify(exactly = 0)`），保持原样。镜像文件格式必须保持是接口原样返回，
  `GithubRelease` 的字段（`tag_name` / `body` / `html_url` / `assets[].name` / `assets[].browser_download_url` / `prerelease` / `draft`）一个都不能少。
- 0015 只改一处：`LibraryComfortableGrid` 调 `MangaComfortableGridItem` 时加 `fitToPanoramaCover = true`（原来没传，默认 `false`）。
  `BrowseSourceComfortableGrid` 一直是 `true`，所以浏览页的全景网格本来就是横格子；`LibraryCompactGrid` / `LibraryList` 没有全景分支，不用动。
  上游若把参数名改掉或在 `MangaComfortableGridItem` 里统一处理，直接按浏览页的调用方式对齐即可。
- 0016 改五处。`UniFileExtensions.renameToOrCopy(targetName, resolver = null)`：目录回退 = 先 `moveDocument` 每个子项、再 createFile+copy，目标已存在的目录合并、
  同名同大小的子文件跳过，复制后校验 `length()`（只信任正数：有的 provider 要刷新元数据才有大小），删源失败只记日志不回滚（数据已在目标里）。
  `Downloader.copyIntoDownloadDir`：先删同名 `<集>.mkv*`，建空 `<集>.tmp` 标记，直接 `createFile(finalName)` 写入，校验大小，删标记；
  `getOrDownloadVideoFile` 开头若发现 `<集>.tmp` 就连同旁边的 `<集>.mkv*` 一起删（兼容旧版的半成品 `.tmp` 数据文件）。
  `downloadVideo`：缓存文件旁多一个 `.muxed` 标记，复制失败（非取消）时两者都保留，下次直接复制；成功或取消时删除。`retryStorageOperation` 只重试 `IOException`。
  `Download.error` + `fail(message)`（`status` 设回非 ERROR 时自动清空），`DownloadHolder.notifyDownloadedPages` 在 ERROR 时把 `chapterTitle` 改成两行
  （集名 + 「出错：…」，`maxLines = 3`），`DownloadQueueScreenModel.onStatusChange` 的 ERROR 分支补调 `onUpdateDownloadedPages`。`getDuration` 失败返回 null。
  字符串 `harmony_download_unexpected_files` / `harmony_download_error_prefix` / `harmony_download_interrupted`（i18n-ank base + zh-rCN）。
  上游若重写 `Downloader.downloadVideo`，保留「ffmpeg 写私有缓存 → 一次复制到最终名 → 目录改名」这条链和 `.tmp` 标记语义即可。
- 0017 改两处。`NewUpdateScreen`：`MarkdownRender(flavour = remember { GFMFlavourDescriptor() })`——multiplatform-markdown-renderer（0.39.x）的
  `rememberMarkdownState` 把 `flavour` / `parser` 作为 `Input` 的一部分，flavour 实例变了就 `updateInput()` → 状态回到 Loading → 异步重新解析，
  而更新页按钮文字读 `downloadProgress()`，下载期间每个 tick 都重组，于是说明文字闪。Mihon v0.20.4 上游（`NewUpdateScreen.kt`）本来就是 `remember`，
  KMK 的那份漏了；上游若合入同样的 `remember`，脚本会自动跳过。`Downloader` 的 ffmpeg `LogCallback`：`FFMPEG_CONTEXT_PREFIX` 正则去掉
  `[tcp @ 0x…] ` 之类前缀后再进 `recentLogs`，与上一条相同则丢弃。
- 0018 改 `Downloader.kt`（`queueEpisodes()` 返回新增的 `data class QueueResult(queued, alreadyDownloaded, alreadyQueued, sourceUnavailable, fillermarked)`，
  「已下载」改用 `cache.isChapterDownloaded(name, scanlator, anime.ogTitle, anime.source, skipCache = false)`；`downloadEpisode()` 把 `createDirectory(_tmp)` 挪进 `try`，
  之前先调新函数 `reuseOrRemoveExistingEpisode(download, animeDir, episodeDirname)`：`getValidChapterDirNames` 逐个 `animeDir.findFile`，目录里除 `.nomedia` / `*.tmp` 外恰一个文件且 `length() > 0`、
  并且 `_tmp` 里没有视频或有同大小的视频 → `createNoMediaFile` + `cache.addChapter(name, …)` + 删 `_tmp` + 返回 true；否则 `existing.delete()`（删不掉抛 `harmony_download_leftover_delete_failed`）），
  `DownloadManager.downloadChapters()/downloadEpisodes()`（返回 `QueueResult`，`fillermarked = episodes.size - filteredEpisodes.size`），
  `MangaScreenModel.downloadChapters()`（改 `suspend`，MergedSource 分支用私有 `plus` 累加，`result.skipped > 0` 时拼 Snackbar），
  六条字符串 `harmony_download_skipped*` / `harmony_download_leftover_delete_failed`（i18n-ank base + zh-rCN）。`PlayerViewModel` / `LibraryUpdateJob` 等调用方忽略返回值。
  队列里处于 ERROR 状态的剧集记为 `retried`（不计入 `skipped`；点「!」重试走的就是这条路，调用方随后 `startDownloads()`）。
  与 mihon-harmony 0011 + 0013 的差异只在完整性规则（一个视频 vs 页数）和 `fillermarked` 一项。
- 0019 改 `CrashLogUtil.kt`（`Runtime.exec(arrayOf("logcat", "*:E", "-d", "-v", "year", "-v", "zone"))` 读 stdout，`filterNoise()` 按 `HARMONY_NOISE_MARKERS` 六个子串过滤并计数，
  `logcatHeader()` 写「--- Logcat (N 卓易通 graphics-layer lines filtered: …) ---」，末尾追加「--- App log (last N lines …) ---」+ `HarmonyLogBuffer.snapshot()`）、
  新文件 `util/system/HarmonyLogBuffer.kt`（与 mihon-harmony 0012 的同名文件**逐字节相同**，改一处同步另一处）、`App.kt`（`LogcatLogger.loggers += HarmonyLogBuffer`，排在 XLog / Android logger 之后）。
- 0020 改 `LibraryComfortableGrid.kt`（`usePanoramaCover` 为真时走新的 `LazyLibraryStaggeredGrid`，自动列宽 `PanoramaGridMinColumnWidth = 168.dp`，固定列数仍 `Fixed(columns)`；格子内容抽成私有 `LibraryComfortableGridItem`，两种网格共用；`rememberCoverRatio(mangaId, usePanoramaCover)` 从进程级 `ConcurrentHashMap<Long, Float>` 取初值、`snapshotFlow` 写回，全景模式未知封面默认 `9f / 16f`）、`LazyLibraryGrid.kt`（新增 `LazyLibraryStaggeredGrid` + `LazyStaggeredGridScope.globalSearchItem`，span `FullLine`）、`presentation-core` 的 `LazyGrid.kt`（`FastScrollLazyVerticalStaggeredGrid`）与 `VerticalFastScroller.kt`（`VerticalStaggeredGridFastScroller`：lane 数取可见项 `lane` 最大值 + 1，行高 = 可见项平均高度 + `mainAxisItemSpacing`，滚动范围 = ⌈总数 / lane 数⌉ × 行高 + 前后 padding，拖拽时 `scrollToItem(lane 数 × 行号, 行内偏移)`；拇指常量复用文件内的 private 值，所以放在同一个文件里）。上游 `MangaComfortableGridItem` 不动（0015 起已传 `fitToPanoramaCover = true`）。浏览页 / 相关作品页的全景网格由 0021 照搬。
- 0021 把 0020 的 `rememberCoverRatio` / 封面比例缓存从 `LibraryComfortableGrid.kt` 挪到新文件 `library/components/PanoramaGrid.kt`，并在那里加 `CountedGridCells(columnCount)`（实现 `GridCells`，0 时按 `Adaptive(128.dp)`、否则按 `Fixed(n)` 布局，但把列数偏好带出来——上游 `GridCells.Fixed.count` 读不到）、`libraryGridCells(columns)`、`panoramaStaggeredColumns(columnCount)`（0 → `StaggeredGridCells.Adaptive(168.dp)`，否则 `Fixed`）和 `GridCells.panoramaStaggeredColumns()`（非 `CountedGridCells` 时回退到 `LibraryPreferences` 的横/竖屏列数）。`BrowseSourceScreenModel.getColumnsPreference()` / `RelatedMangasScreen` 改为返回 `libraryGridCells(columns)`（紧凑网格也会收到 `CountedGridCells`，布局与原来一致）。`BrowseSourceComfortableGrid.kt` 在 `usePanoramaCover` 为真时走 `FastScrollLazyVerticalStaggeredGrid(columns = columns.panoramaStaggeredColumns())`，分页占位行 `item(span = StaggeredGridItemSpan.FullLine)`，格子传 `coverRatio = rememberCoverRatio(manga.id, usePanoramaCover)`；`RelatedMangasComfortableGrid.kt` 重构成 `addRelatedSections` 由瀑布流 / 普通网格两条路径共用（分区标题整行）。行为差异：浏览页全景模式现在有快速滚动条（非全景的松散网格上游本来没有）；`MangaScreen.kt` 的季度网格 / `MigrateSeasonSelectScreenModel.getColumnsPreference()` 没动（季度网格从不走全景；后者仍返回普通 `GridCells`，靠回退分支拿列数）。此补丁由子代理（grok-4.7-high）按 `/workspace/.cursor/rules/orchestration.mdc` 流程完成，主代理复核 diff 并独立重跑 `:app:compilePreviewKotlin`。
- 0022「全景紧凑网格」：`LibraryDisplayMode.CompactGridPanorama`（序列化 `COMPACT_GRID_PANORAMA`，`values` 变 6 个，`LibraryFlagsTest` 断言同步改），`MangaCompactGridItem` 多 `usePanoramaCover` / `coverRatio`（≤ 0.75 画 3:2，未知封面默认横版），`LibraryCompactGrid` 全景时走 `LazyLibraryStaggeredGrid`（私有 `LibraryCompactGridItem` 合并两条路径的格子画法），`BrowseSourceCompactGrid` / `RelatedMangasCompactGrid` 全景时用瀑布流 + `CountedGridCells`，`BrowseSourceToolbar` / `BrowseSourceSimpleToolbar` / `LibrarySettingsDialog` / `LibraryPager` / `BrowseSourceScreen` / `RelatedMangasScreen` 各多一项。字符串 `action_display_grid_panorama` 放 `i18n-kmk`（与 `action_display_comfortable_grid_panorama` 同处）：base「Panorama compact grid」/ zh-rCN「全景紧凑网格」/ zh-rTW「全景密集格狀」（跟上游 zh-rTW 的「密集格狀」，子代理原写「緊湊格狀」，复核时改）。与 mihon-harmony 0015 同源（Mihon 没有相关作品页和 SimpleToolbar）。
- 0023 只改 `presentation-core/.../VerticalFastScroller.kt` 的 `VerticalStaggeredGridFastScroller`：估算段换成 `StaggeredGridMeasurements` + `rememberStaggeredGridEstimate(state)`（`derivedStateOf`）。要点：① 满行条目按**宽度**识别（比屏上最窄格子宽 1.5 倍以上不计高度）——`LazyStaggeredGridItemInfo` 不暴露 span，子代理最初 `@Suppress("INVISIBLE_REFERENCE")` 强转内部 `LazyStaggeredGridMeasuredItem.span`，复核时改掉；② `offset.y` 相对内容起点（Compose `LazyStaggeredGridMeasure.kt` 里 `beforeContentPadding` 只在 `place()` 时加进 `contentOffset`），`scrollOffset` 不加顶部 padding、只在 `scrollRange` 里算两头——0020 原来的估算加了，静止时拇指不在最顶；③ 一次循环算 `beforeFirst` / `beforeAll`。`private class StaggeredGridEstimate(` 到 `// Harmony <--` 与 mihon-harmony 0016 **逐字相同**（`diff` 校验过），改一处要同步另一处；两边仍只差拇指淡出（Anikku 用 `FadeOutAnimationSpec`）。
- 0024 只改 `GetApplicationRelease.kt`（+ 测试）：`getLatest()` 先按 `(主, 次, 补丁, harmony 号)` 降序排（解析不了的排最后）再取第一项，合并的更新日志跟着这个顺序；`HARMONY_VERSION_REGEX` / `parseHarmonyVersion` / `compareVersions` 从类的私有成员挪到文件级 private，好让扩展函数共用；顺手去掉 0014 留下的双空行（`:domain:spotlessCheck` 原本在这里红）。`GetApplicationReleaseTest` 新增「最新版排在第二个」用例。Mihon 的同一修复在 data 层 `ReleaseServiceImpl.latest()`（0017），因为 Mihon 的频道过滤在那里。
- 0025 与 mihon-harmony 0018 同源，修全景网格滑动时资源块排版抽搐、掉帧，以及滚动条残余抽搐。根因三条：① 格子第一次按默认横版 3:2 排，图片解码完才改 2:3，瀑布流一个格子变高会把该列下面全部推下去，快速滑动时每秒几十张图各触发一次整个瀑布流重测；比例只在进程内，重启重来。② 横/竖切换时 `MangaCover.Panorama(...)` / `MangaCover.Book(...)` 是两个 Compose 调用点，`AsyncImage` 被销毁重建。③ 滚动条残余抽搐是可见格子高度在滑动中变导致估算跳，**0023 的滚动条代码没动**。
  新文件 `app/src/main/java/eu/kanade/presentation/library/components/PanoramaCoverShapes.kt` 与 Mihon 0018 **逐字节相同**（`cmp` 校验过），改一处要同步另一处。`SnapshotStateMap` 存已学到的高/宽，持久化到 `filesDir/harmony_panorama_cover_shapes.txt`（每行 `id ratio`，3 位小数，写临时文件再 rename，2 秒防抖，上限 20000 条丢最旧）。`App.onCreate` 里 `init` 异步加载。书架两种全景模式后台 `prefetch`（未知 id 用 `BitmapFactory` `inJustDecodeBounds` 读封面缓存尺寸，并行 4，不阻塞列表），挂在 `LibraryScreenModel`（Mihon 挂在 `LibraryViewModel`）。`LocalPanoramaGridSettled` 由瀑布流包装层提供 `{ !state.isScrollInProgress }`，`rememberCoverRatio` 只在网格静止时才把新形状写进布局（横竖同侧则立即）。`onCoverLoaded` 改为 `PanoramaCoverShapes.put`。封面单一调用点：`val cover = if (wide) MangaCover.Panorama else MangaCover.Book; cover(...)`。浏览页 `BrowseSource*Grid`、相关作品 `RelatedMangas*Grid`、`GlobalSearchCardRow` 同样注入静止判断，但没有文件预取。不改数据库、不加设置项。
  行为差异（相对 Mihon）：预取挂在 `LibraryScreenModel`；相关作品页和全局搜索横条也注入静止判断。已知局限与 Mihon 相同：从没见过的封面仍会在停下时跳一次；浏览页第一次进全景没有预取。拖滚动条中途改形状、浏览页没有预取，由 0027 补上（见下）。Animeko 不适用。
  **待办（与 0025 无关）**：`:app:spotlessCheck` 对 `DownloadNotifier.kt` / `MangaScreenModel.kt` 有早就存在的 import 顺序告警（`AYMR` 应排在 `AMR` 前，来自更早的 Harmony 补丁）。子代理移植时顺手改过这两处，主代理已撤回。CI 不跑 spotless。下次 rebase 时顺手修。0026 / 0027 / 0028 / 0029 / 0030 / 0031–0037 都没动这两个文件，告警还在。
- 0026 修「Anikku 全景紧凑比 Mihon 卡」（用户：「mihon 的全景紧凑很丝滑，滑块不卡顿，anikku 的还是会卡顿」）。C 层，Komikku 的封面组件，Mihon / Animeko 不适用。`MangaCover` 用 Coil `SubcomposeAsyncImage`：懒加载网格每个格子都再套一层（Coil 文档说它不适合 `LazyList`），每个加载中的格子都有不定型 `CircularProgressIndicator`，每帧都在画。改成同一块着色 `Box` 里的 `AsyncImage`；`onError` 时错误图标画在色块上；`DelayedLoadingIndicator` 等 400 ms（`LoadingIndicatorDelay`）才显示转圈，内存 / 磁盘缓存命中在这之前就成功，不会闪一下。`onCoverLoaded` 仍在 `onSuccess` 里调。`LibraryBadges.kt` 的 `SourceIconBadge`：`Source.icon` 改为 `remember(source.id) { source.icon }`（getter 每次组合都扫已装扩展，还可能把 drawable 重画成新 bitmap）。文件：`app/src/main/java/eu/kanade/presentation/manga/components/MangaCover.kt`、`app/src/main/java/eu/kanade/presentation/library/components/LibraryBadges.kt`。
- 0027 与 mihon-harmony 0019 同源，补 0025 留下的两处（用户接着说 Mihon 也会抖）。① `rememberPanoramaGridSettled { state.isScrollInProgress }`：一旦在滚就立刻不算静止，连续 300 ms 没有滚动才算静止。拖快速滚动条是一串短 `scrollToItem`，两次之间 `isScrollInProgress` 为假，0025 会在拖的过程中把新形状写进布局；两下甩动之间的停顿同样。书架瀑布流、浏览页两种全景网格、`RelatedMangasComfortableGrid` / `RelatedMangasCompactGrid` 都改用它。② 浏览页 `BrowseSourceComfortableGrid` / `BrowseSourceCompactGrid` 加 `PrefetchPanoramaCoverShapes`：对分页已加载、还没上屏的条目按 128 px、`Precision.INEXACT`、内存缓存关掉去要封面，记下高/宽；下载进磁盘缓存，格子后来读同一份；离开网格就取消。相关作品页列表短，只有静止判断，没有这份预取。
  `PanoramaCoverShapes.kt` 与 Mihon 0019 **逐字节相同**（`cmp` 校验过），改一处要同步另一处。不改数据库、不加设置项。已知局限与 Mihon 相同：刚打开的浏览页第一屏在静止时仍可能翻一次；下载失败的封面保持默认横版。额外网络是把已加载未看见的那一页封面提前一点下。Animeko 不适用。
- 0028 与 mihon-harmony 0020 同源，修全景网格往下滑时右侧快速滚动条拇指大约每行回跳一下（用户：「好像还是会抖……大概频率是每一行抽动一下，是不是没找到根因呢？mihon，anikku都是」）。0027 修的是格子形状，不是这段。根因：瀑布流各列格子高度不同；旧估算以「屏幕上编号最小的可见格子」为锚、按行公式推位置，这个格子一移出屏幕就换成下一个，公式对每个格子的偏差不一样（Python 模拟 100 行内 141 次往回跳，中位数 3.2 px，最大 9.3 px）；滚动中总长度的均值也在变。做法与 Mihon 0020 相同，只改 `presentation-core/.../VerticalFastScroller.kt`：位置跨帧累加（可见项中间那个锚的位移），第 0 项可见时用精确值，跳转（拖拇指 / `scrollToItem`）后锚不在了才回退行公式；`isScrollInProgress` 期间冻结总长度，条目数变化时才刷新；停下后 150 ms 平滑（`RANGE_SETTLE_MILLIS = 150`）；到底（`!canScrollForward`）时比例为 1。`private class StaggeredGridEstimate(` 到 `// Harmony <--` 与 Mihon 0020 **逐字节相同**，改一处要同步另一处。开发树 `~/work/anikku-v0.2.0` `dev-0025` 提交 `896faf0`。`:presentation-core:spotlessCheck :app:compilePreviewKotlin` 通过。拇指顺不顺模拟器测不了。Animeko 不适用。0030 起 `StaggeredGridEstimate` 整段删除，滚动条改读真实内容高度，见 0030。
- 0029 只 Anikku 有（用户：「我在哪可以设置缓存的默认清晰度呢？看起来现在下载的像是按我浏览的清晰度设置的」→「要配置下分开的设置，通常希望下载清晰一些」）。C 层。队列里没有指定视频的剧集，下载器走 `HosterLoader.getBestVideo`，和播放一样取扩展标成 preferred 的视频（扩展的 `sortVideos` / 「首选画质」决定），所以下载画质永远等于播放画质。扩展本身分不出播放和下载，只能在 App 里分。此前唯一的办法是作品页长按剧集 →「选择视频画质」逐集选。
  新设置：设置 → 下载 →「下载画质」（在「并发下载」滑块下方），key `harmony_download_quality`，默认 `highest`。选项：最高可用（默认）/ 不超过 2160p / 1440p / 1080p / 720p / 480p / 360p / 与播放相同（插件首选）。字符串在 `i18n-ank` base + zh-rCN。副标题：「下载时未单独选择画质的剧集按此下载；在线播放仍用插件里的首选画质。」
  新文件 `app/src/main/java/eu/kanade/tachiyomi/data/download/DownloadQualitySelector.kt`。加载所有非懒加载的 hoster，按高度排序（来自 `Video.resolution`，或标题里的「1080p」「1920x1080」「4K」）：先取不超上限的最高，再取高于上限的最低，最后是没有高度的（按标签 High > auto > 普通 > Low；上限 ≤ 480p 时 High/Low 反过来）；同高度按码率、再 preferred、再原顺序。按顺序解析，第一个拿到地址的就用。选「与播放相同」或一个都解析不出时回到原来的 `getBestVideo`。长按剧集逐集选的画质仍优先。以 XvXun 为例：HLS 1080p > HLS 720p > HLS 480p > MP4 High > HLS (auto) > MP4 Low。
  已知局限：懒加载的 hoster 不展开（与原逻辑一致）；扩展只给一种画质时没有区别（例如 RouXun 只给一条 HLS）；「HLS (auto)」是主播放列表，实际变体由 ffmpeg 自己挑；回退时会把 hoster 再加载一遍。
  开发树提交 `e4583d6`。`:domain:spotlessCheck :app:compilePreviewKotlin` 通过；`:app:spotlessCheck` 只剩早就存在的 `DownloadNotifier.kt` / `MangaScreenModel.kt` import 顺序告警（待办未变，见上 0025）。新增单元测试 `app/src/test/java/eu/kanade/tachiyomi/data/download/DownloadQualitySelectorTest.kt` 5/5 通过。模拟器（AVD harmony34，TCG，本地 x86_64 preview 包）：设置 → 下载里「下载画质」在并发滑块下方，默认显示「最高可用」，弹窗 8 个选项（模拟器是英文界面）。真实下载未在模拟器上跑。本张是主代理自己写的。Mihon 不适用（漫画，没有视频画质）。Animeko 不适用（v6.2.0 只有一套「资源选择」分辨率偏好 `MediaPreference.fallbackResolutions`，默认 2160P > 1440P > 1080P > 720P 从高到低，播放和缓存共用；手动缓存时用户自己挑资源）。
- 0030 与 mihon-harmony 0021 同源，修两件（用户：「最后一个似乎倾向于高度不是最高的位置开始……左边看起来空出来一块」「折叠到打开时 anikku 从两列变成四列……希望在排布变化的那一刻就优化好」）。B 层，Compose `LazyVerticalStaggeredGrid`，不是卓易通平台限制。0028 修的是滚动条估算，不是分列规则，也不是列数变化。上游若重写全景网格，不要再换回 `LazyVerticalStaggeredGrid`。

  根因两条：① `indexOfMinValue` 零容差，每一项放进底边最短的列，右边只矮一丝也放右边，左边空一块。② lane 数一变 `laneInfo.reset()`，把当前可见项当新网格起点；只有滑动触发的 `misalignedStart` 才从第 0 项重排。停在顶部看不出，要先滚到中部。没有公开 API 能指定进哪一列，目标已可见时 `scrollToItem` 也不会从头重排。

  做法与 Mihon 0021 相同：自建 `LazyLayout`（`presentation-core/.../components/PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`）。下一项放进底边 ≤ 最短列 + 本项高×0.5 的最左列。`FullLine` 不参与容差。列数 / 宽度变化在同一次测量里重算，用视口顶部项 key 钉住（没有 key 用 index）。列数 0 = `Adaptive(168.dp)`，同宽度下列数和原来一致。

  格子高度不测量：槽宽先减左右各 4dp；高/宽 ≤ 0.75（含未知）宽封面，封面高 = 列内宽 × 2/3，否则 × 3/2；格子高 = 封面高 + 上下各 4dp；松散再加标题 4dp×2 + 2×18sp；垂直间距 4dp；浏览加载行 72dp、相关作品加载行 56dp。上游若改了封面阈值或标题行数，同步 `panoramaCoverCellHeightPx`。

  与 0028 的关系：0028 的 `StaggeredGridEstimate` 是 `LazyVerticalStaggeredGrid` 不给出真实内容高度时的估算。0030 换成自建布局后，快速滚动条读真实内容高度和偏移，估算段删除。

  调用点 7 处：书架、浏览、相关作品各紧凑 / 松散，加上 `LazyLibraryGrid`。Mihon 是 5 处（没有相关作品页，浏览页仍无快速滚动条）。

  共享文件：
  - `PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`、`presentation-core/src/test/.../PanoramaMasonryLayoutTest.kt` 与 Mihon 0021 **逐字节相同**，改一处要同步另一处。
  - `VerticalFastScroller.kt` 的 `// Harmony -->` 到 `// Harmony <--` 段相同。整文件不同：本仓保留原有不规则滚动条淡出。**行为差异**：Mihon 书架拇指停留从原来的 2 秒变为系统默认约 300 ms；本仓没有改淡出。
  - `app/.../library/components/PanoramaCoverShapes.kt` 此前（0025 / 0027 对 Mihon 0018 / 0019）逐字节相同。0030 起只差阈值常量名：本仓 `RatioSwitchToPanorama` 加一行 import，Mihon `RATIO_SWITCH_TO_PANORAMA`，各 App 原有命名，逻辑相同。重做时不要为了 `cmp` 把常量名改成对方的。
  - `presentation-core/build.gradle.kts` 只加了 JUnit。

  开发树 `~/work/anikku-v0.2.0` `dev-0025` 提交 `a455329`，流水线提交 `a9ecebd`。`:presentation-core:spotlessCheck` 通过、`:presentation-core:testDebugUnitTest` 16/16、`:app:compilePreviewKotlin` 通过。`:app:spotlessCheck` 只剩已知的 `DownloadNotifier.kt` / `MangaScreenModel.kt` import 顺序告警（待办未变，见上 0025）。干净 v0.2.0 树套 30 张成功（versionCode 817），15 个改动文件 `cmp` 一致。

  模拟器（AVD harmony34，TCG，本地 x86_64 preview）：XvXun 最新两列长列表无左侧空洞（短列只凹约 20px 时留左列）；`wm size 2200x2480` 后当帧四列，`wm size reset` 回两列不跳回顶部（左上格可能挪约一行）；快速滚动条拖动正常；书架下拉刷新触发 `LibraryUpdateJob`（manual，SUCCESS）；浏览翻页正常。真折叠屏只用 `wm size` 模拟。

  已知局限：没有 key 的书架过滤结果按 index 钉；标题行高写死 18sp，字体更大时被裁；`scrollToItem(0, 0)` 不计开头 content padding。Animeko 没有这套网格，不适用。

- 0031–0037 与 mihon-harmony 0023–0029 一一对应、同源（用户 2026-10-14 四件，Anikku 同样：返回丢位置、2000 项惯性卡顿、按住滚动条变透明后变成上翻、自动列过宽 / 横封面过小）。根因与 Mihon §5.1 相同，这里只写本仓差异。不是卓易通平台限制。

  做法与 Mihon 相同，补丁号加 8：0031 横封面 ≥3 列跨两列（`PanoramaSpan.TwoLanesWhenRoomy`）；0032 `PanoramaMasonryState.Saver` 按 key 存锚点，列表加载完整后再恢复（书架全景、浏览全景、相关作品全景）；0033 `PanoramaMasonryContentEpoch`，内容不变时跳过逐项计算（基准与 Mihon 同一份：2000 项、120 帧，每帧 0.323 ms → 0.0082 ms，每帧分配 266,776 B → 56 B）；0034 形状表按版本通知，跨 0.75 比例档等所有网格静止 300 ms 后一次提交，写快照放回主线程；0035 `startDragImmediately`，按住期间不淡出、不摘手势，触摸区 32 dp；0036 `PanoramaColumns.Tiered`（< 600 dp 最小 112 dp，≥ 600 dp 用 140 dp；360 / 420 / 459 dp → 3 列，664 / 672 dp → 4 列，800 dp → 5 列，933 / 939 dp → 6 列；比较网格自身宽度）；0037 瀑布流滚动条改为单个 `LaunchedEffect` + `snapshotFlow`。

  **重做要点**（相对 Mihon，rebase 时不要抹平）：
  - `PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`、`PanoramaMasonryLayoutTest.kt` 与 Mihon 0023–0029 里对应的三份 **逐字节相同**，改一处要同步另一处。
  - 列宽常量在 `PanoramaGrid.kt`（Mihon 在 `LibraryComfortableGrid.kt`）。
  - 形状阈值名是 `RatioSwitchToPanorama`（Mihon `RATIO_SWITCH_TO_PANORAMA`）。0034 改的是通知方式，不要为了 `cmp` 改这个名字。
  - 相关作品全景和书架、浏览一起走这套锚点 / 布局 / 列宽。Mihon 没有相关作品页。
  - 第四个滚动条 `IrregularVerticalGridFastScroller`（番剧详情页的剧集网格）在 0035 / 0037 里一起改了。Mihon 只有列表、网格、瀑布流三根。滚动条 Harmony 段仍用 `// Harmony -->` 包住。
  - 上游列表 / 网格滚动条的 `LaunchedEffect(firstVisibleItemScrollOffset)` **不要**改成 `snapshotFlow`：它们在书架以外，改了会落后一帧。
  - 共享测试不再依赖 `java.awt` / `com.sun.management`（预览用手写 PNG 编码，分配计数用反射），所以 AGP 8 不用改 Gradle 也能编译。

  子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 33 通过 / 2 跳过；app 14 个）。`:app:spotlessCheck` 的 `DownloadNotifier.kt` / `MangaScreenModel.kt` import 顺序问题仍是旧待办，本轮没跑这条、也没改那两个文件。干净树 `/tmp/anikku-verify37`（`prepare-source.sh`，v0.2.0，N=18）套用成功，14 个改动文件与开发树 `cmp` 一致。没有真机 / 模拟器手势测试。流水线提交 `610c580`。series 37 张（0001–0037）。

  同病：Mihon 0023–0029 同轮已修。Animeko：滚动条按住不适用（Android 端是不可拖动的 `LazyListVerticalScrollIndicator`）；惯性卡顿 / 自动列宽不适用（没有全景瀑布流，也不学习封面比例）；返回丢位置待确认（另一套导航）。

- 0038–0040 与 mihon-harmony 0030–0032 一一对应、同源（用户 2026-10-14：折叠屏全景紧凑右列空；惯性有时消失，稳定复现是滑到书架最底再往回甩；「我没动滑块」）。根因与 Mihon §5.1 相同，这里只写本仓差异。不是卓易通平台限制。

  做法与 Mihon 相同，补丁号加 8：0038 `PanoramaColumns.Shaped`（`A0 = 23064 dp²`，`refArea = 459 × 552`，`area = A0 × max(1, √(网格面积 / refArea))`，`ideal = clamp(√(area / 高宽比) + 8, 104, 240)`）；0039 形状模式（已知数够了才判定，宽比例 ≥ 0.60 切 Wide、≤ 0.40 才切回 Tall；只在 settle 时采样；`committedShapeVersion` 与条目签名变化时重采样；列数变化不 bump epoch；Tall → `Shaped(1.5)` 且横封面 ≥3 列跨两列，Wide → `Shaped(2/3)` 不跨列，Unknown → 原 `Tiered(112, 140, 600)`；手动固定列数时列数不变，跨列仍按模式）；0040 热区改为 `ThumbThickness + endInset`，按在拇指上仍按下即拖。

  **重做要点**（相对 Mihon，rebase 时不要抹平）：
  - `PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`、`PanoramaMasonryLayoutTest.kt` 与 Mihon 0030–0032 里对应的三份 **逐字节相同**，改一处要同步另一处。
  - `PanoramaShapeMode.kt` 在 app 层。不要为了 `cmp` 把它挪进上面三个共享文件。
  - `committedShapeVersion` 只在主线程写，measure 不读。
  - 形状阈值名是 `RatioSwitchToPanorama`（Mihon `RATIO_SWITCH_TO_PANORAMA`）。列宽常量在 `PanoramaGrid.kt`（Mihon 在 `LibraryComfortableGrid.kt`）。
  - 相关作品两套全景和书架、浏览一起按自己的条目统计形状。Mihon 没有相关作品页。
  - 第四个滚动条 `IrregularVerticalGridFastScroller`（番剧详情页的剧集网格）在 0040 里一起改了。Mihon 只有列表、网格、瀑布流三根。
  - 测试依赖：Robolectric 4.16.1、Compose ui-test、junit-vintage **6.0.3**（Mihon 是 6.1.3）、`isIncludeAndroidResources`、`debugImplementation(ui-test-manifest)`。UI 测试用 `runComposeUiTest`。发版的 preview 构建对库模块回退到 release 变体，所以不进包。manifest 已核对，无 ui-test 的 ComponentActivity。

  子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 51 个用例，0 失败，2 跳过；app 21 个）。干净树 `/tmp/anikku-verify40`（`prepare-source.sh`，v0.2.0，N=19）套用成功，21 个改动文件与开发树 `cmp` 一致。没有真机手势测试。流水线提交 `570066f`。series 40 张（0001–0040）。

  同病：Mihon 0030–0032 同轮已修。Animeko：列数按形状不适用（没有全景瀑布流）；滚动条热区不适用（Android 端是不可拖动的 `LazyListVerticalScrollIndicator`）；惯性不适用，同一原因。

- 0041 与 mihon-harmony 0033 同源（用户 2026-10-14 10:53 UTC：「我感觉不是加宽的原因，mihon书架有时候不在底部的时候还是会滑动完没有惯性，之前应该没有的，要有办法定位吗？」）。preview.19 收回热区（0040），只解释「到底往回滑」那一下。书架中间偶发的问题另有原因。没有真机数据，不能定论，因此先发诊断版，不改滑动行为。根因与 Mihon §5.1 相同，这里只写本仓差异。

  做法与 Mihon 相同：新文件 `presentation-core/.../PanoramaScrollTrace.kt`，并改 `PanoramaMasonry.kt`。这两个文件与 Mihon **逐字节相同**。`CrashLogUtil.kt`：「转储崩溃日志」末尾附「--- Panorama scroll trace (last N events) ---」，最多 400 条，与 `HarmonyLogBuffer`（0019）分开存。每次触摸记 `down` / `up`（`up` 带 `moves`、`dy`、`gapLastMove`、`trackerV`、`recentV`、`consumed`）；每次惯性记 `fling start v= offset= max=`，结束为 `fling done|stopped|cancelled left= dist= frames= ms= maxGap=`，吃不满的帧记 `short frame asked= got=`；`scrollToItem` / `requestScrollToItem` / `scrollToOffset` 各写一行；offset 被改时记 `measure reason=request|restore|anchor|clamp`，epoch 变化、滚动中 max 变化也记；网格 `enter` / `leave`，以及 `userScrollEnabled=false`。只覆盖全景（瀑布流）网格，普通紧凑 / 舒适网格不记录。第四根 `IrregularVerticalGridFastScroller`（番剧详情页剧集网格）**不**在这条轨迹里。

  不改滚动行为：惯性包装逐帧原样转发；触摸只在 Initial 阶段旁听、不消费；测量里读 `isScrollInProgress` 用 `Snapshot.withoutReadObservation`，不额外触发重测。

  **重做要点**（相对 Mihon，rebase 时不要抹平）：
  - `PanoramaScrollTrace.kt`、`PanoramaMasonry.kt` 与 Mihon 0033 **逐字节相同**，改一处要同步另一处。`PanoramaMasonryLayout.kt` / `PanoramaMasonryLayoutTest.kt` 本张没动。
  - 轨迹不要塞进 `HarmonyLogBuffer` 的 600 行应用日志，分开存。本仓缓冲是 0019，不是 Mihon 的 0012。
  - 每个滚动入口自己写标签。正式版混淆后没有调用栈。
  - 判读与 Mihon 0033 相同：`trackerV=0` 而 `recentV` 很大、`gapLastMove≥40ms` → 触摸投递卡顿；`fling cancelled` 前一行是 `scrollTo…` / `down` / `leave` → 被它打断；`short frame` 或 `fling stopped` → 滚动范围问题；`up` 的 `trackerV` 很大但 `fling start v` 小 → 外层吃了速度。
  - 新测试 3 个与 Mihon 同一份：`the scroll trace records the release and how the fling ended`（顺序 up → fling start → fling done，dist 4462、frames 132）；`the scroll trace names a jump that cancels the fling`（`scrollToOffset 1000` 之后紧跟 `fling cancelled`）；`a pause before lifting reads as zero release velocity`（4 次 move 后停 60 ms 再松手：`gapLastMove=60ms trackerV=0 recentV=-2215`，`fling start v=0`，惯性 0）。这说明「停顿后速度归零」的假设在机制上成立。

  `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 54 个用例，0 失败，2 跳过；app 21 个）。本轮没有 `:app:spotlessCheck`。干净树 `/tmp/anikku-verify41`（`prepare-source.sh`，v0.2.0，N=20）套用成功，23 个改动文件与开发树 `cmp` 一致。开发树 `dev-0031` 提交 `b831ddf`。流水线提交 `101835a`。series 41 张（0001–0041）。

  同病：Mihon 0033 同轮已加诊断。Animeko 没有全景瀑布流，这条日志不适用；若「停顿 >40 ms 速度归零」是卓易通触摸投递问题，属于平台层，Animeko 的 LazyColumn 也可能受影响，等这份诊断日志定性后再看。日志已于 0042 定性，见下。

- 0042 与 mihon-harmony 0034 同源。用户日志见 Mihon §5.1 补丁 0034（11:37 UTC `mihon_crash_logs_318b.txt`、11:39 UTC `mihon_crash_logs_ab65.txt`）。preview.20 的日志否定了「触摸送慢了、速度被算成 0」。根因与 Mihon 相同，这里只写本仓差异。

  做法与 Mihon 相同：没碰到两端时返回精确的 delta，碰到两端才返回 `next - current`。`PanoramaMasonry.kt` 与 Mihon **逐字节相同**。0041 的诊断日志保留。只有全景网格是自写的 ScrollableState。第四根 `IrregularVerticalGridFastScroller` 不在 0041 的轨迹里，这张也不改它。

  **重做要点**（相对 Mihon，rebase 时不要抹平）：
  - `PanoramaMasonry.kt` 与 Mihon 0034 **逐字节相同**，改一处要同步另一处。`PanoramaScrollTrace.kt` 仍与 0041 / 0033 那一份逐字节相同，诊断日志不要删。
  - 没被两端截断时必须返回这一帧传入的 delta。只有碰到两端才返回 `next - current`。
  - 回归测试要包一层 `pullToRefresh`，offset 设到远超过 65536。本仓旧代码上同一条测试同样失败。
  - `HarmonyLogBuffer` 是 0019，不是 Mihon 的 0012。轨迹仍与它分开存。
  - 编的是 Preview。

  新测试 `return flicks under pull to refresh keep their velocity far down the list` 与 Mihon 同一份：网格包在 `pullToRefresh` 里，offset 70000，先往下翻 3 次再往回甩 4 次。修前起速 `[5120, 5120, 5120, 0, 0, 0, 0]`，修后往回甩为 -5120。

  `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 55 个用例，0 失败，2 跳过；app 21 个）。干净树 `/tmp/anikku-verify42`（`prepare-source.sh`，v0.2.0，N=21）套用成功，23 个改动文件与开发树 `cmp` 一致。开发树 `dev-0031` 提交 `334702d`。流水线提交 `535be14`。series 42 张（0001–0042）。

  同病：Mihon 0034 同轮已修。Animeko 不适用：没有自写的 ScrollableState，列表用 Compose 的 Lazy 系列，会精确返回 delta。根因不是平台触摸投递。

补丁 0043 与 mihon-harmony 0035 同源。用户 2026-10-14：「好像mihon的惯性消失问题解决了，但是为啥滑动块又很难按到了」。0040 把热区收回到画出来的拇指（12 dp + 边距），误抓往回甩的问题没了，但很难按中。

做法：热区恢复 32 dp + 边距，分两段。
- 画出来的拇指（加边距）：按下即抓，和以前一样，内容收不到这个指针。
- 朝内容一侧的另外 20 dp：`HoldToGrabNode`（`PointerInputModifierNode`，`sharePointerInputWithSiblings() = true`），与内容共享触摸、不消费。手指按住且不超过 touch slop 达 120 ms（`HoldToGrabMillis = 120L`），且内容不在滚动（`contentScrolling` lambda）时才抓。抓住后在 Initial 阶段消费所有变化，y 方向拖拇指，`tryEmit` `DragInteraction` start / stop。
- 快甩先越过 slop，照常滚内容并带惯性；惯性中按下只停住内容，不算抓。
- 重叠的兄弟节点，命中测试到第一个被命中的就停，除非它共享指针输入；所以旁边那段必须 `sharePointerInputWithSiblings() = true`，否则内容收不到事件。原 KDoc 写反了，已更正。
- 列表、网格、瀑布流和番剧详情页剧集网格的 `IrregularVerticalGridFastScroller` 四根都用同一个 `HarmonyScrollerThumb`；第四根是本仓独有，rebase 时不要漏。

**重做要点**：
- 两段热区不要合并回一个按下即抓的 32 dp（那就是 0027 / 0035 时代误抓往回甩的原因），也不要只留 12 dp（0040 时代很难按）。
- 120 ms 远小于 500 ms 长按超时。抓住后一移动就取消条目长按；一动不动按满 500 ms 仍会弹长按菜单，这是已知副作用。
- `VerticalFastScroller.kt` 的 Harmony 段与 Mihon 0035 保持一致。

新测试 3 个：`a press and hold beside the thumb grabs it`、`a hold beside the thumb during a coast does not grab it`、`a tap beside the thumb does not move the list`。0040 的 `a downward flick beside the bottom thumb still coasts` 照常通过。

同病：Mihon 0035 同轮已修。Animeko 不适用：Android 上的 `LazyListVerticalScrollbar` / `ScrollStateVerticalScrollbar` 只是 `…ScrollIndicator` 指示器，不能拖。

补丁 0044 与 mihon-harmony 0036 同源。用户 2026-10-14 想记录书架上下滑和惯性时的帧率 / 耗时（「有时候又很丝滑」），要一个临时调试按钮导出脱敏日志，不依赖 IP 或 token。

做法：设置 → 高级 →「滚动性能记录（调试）」，pref `harmony_scroll_perf_recorder`（本仓是函数 `scrollPerfRecorder()`，Mihon 是属性），默认关。`MainActivity` 里 `HarmonyFramePerf.bind(this, pref.changes())`。打开且 Activity 在前台时，往首次 attach 时分配、关掉就释放的原始类型环形缓冲里写（约 1 MB）：
- FrameMetrics 每帧各阶段，在独立 HandlerThread 上回调；GPU 和 DEADLINE 只在 API 31+ 有，否则写 -1。6000 帧。
- 主线程 Choreographer 帧间隔 6000 个，FrameMetrics 不工作时也有。每个间隔带全景滚动阶段（idle / drag / fling，`PanoramaScrollTrace` 里的 volatile，在 down / up / fling start / fling end 设置），以及 `PanoramaFrameCounters` 的测量次数、测量总耗时和新组合格子数。热路径只有一对 `nanoTime` 和加法，不分配。
- 每 500 ms：GC 次数增量、进程 CPU 增量、刷新率与模式、温控（API 29+）、省电模式。
- attach 后 3 秒没有帧回调（会 invalidate decor 逼一帧）时，导出写「FrameMetrics 未提供」，摘要只用 Choreographer 间隔。

记录时左下角（safeDrawing 内、底栏之上）有 40 dp 半透明「记录」按钮，别处的触摸穿透。点按会在滑动轨迹写 `mark user`，在后台线程生成缓存目录下的 `<app>_scroll_perf_<yyyyMMdd-HHmmss>.txt`，和「转储崩溃日志」一样打开分享面板。

导出由纯函数 `PerfReport` 只用数字生成，末行 `privacy: no titles, urls, extension list or logcat text`。不含 logcat 原文、标题、URL、扩展列表、文件路径、账号和 `HarmonyLogBuffer`。卓易通图形层噪音只按 `HARMONY_NOISE_MARKERS`（`CrashLogUtil` 的 companion 改为 `internal` 以共用）每秒计数。卡顿判据：已知 DEADLINE 时 TOTAL > DEADLINE，否则 > 1.5 个 vsync。

开着时的开销：每帧一次后台 FrameMetrics 回调、每个 vsync 一次 Choreographer 回调（主线程按刷新率唤醒），以及 500 ms 采样。关着时什么都不跑。

**重做要点**：
- `HarmonyFramePerf.kt`、`HarmonyFramePerfTest.kt`、`PanoramaFrameCounters.kt`、`PanoramaScrollTrace.kt`、`PanoramaMasonry.kt` 与 Mihon 0036 **逐字节相同**，改一处要同步另一处。
- 字符串在 `i18n-ank` base + zh-rCN 的 Harmony 段。
- 导出内容只能是数字和固定标签。往里加字段前先想清楚会不会带出书名 / 网址。
- 分析脚本在归档仓 `tools/scroll-perf-analyze/analyze.py`，导出格式变了要一起改。

开发树 HEAD 复跑 `:presentation-core:testDebugUnitTest :app:testDebugUnitTest` 通过（presentation-core 59 个用例，0 失败，2 跳过；app 27 个）；发版前另跑了 spotless 和 `:app:compilePreviewKotlin`。

同病：Mihon 0036 同轮已加。Animeko 不适用：用户没报 Animeko 卡顿，它也没有全景网格；需要时可移植 `HarmonyFramePerf`，去掉全景计数器即可。


### 0045：全景浏览分页快照刷新

用户在 `v0.2.0-harmony-preview.23` 报告插件浏览页开全景后只显示部分内容，继续下滑无新条目，其他模式正常。`PanoramaMasonryState.intervalsFor` 按 content lambda 身份缓存间隔；原来在 DSL 内读取 `mangaList.itemCount` / `loadState`，新页抵达时 lambda 可被 Compose 复用，布局仍保留旧数量与 footer。

两种 `BrowseSource*Grid` 的全景分支改为在组合阶段捕获 `itemSnapshotList` 和 `loadState`，DSL 使用该快照的 size / key / 封面 id。页数增长、同数量刷新和加载状态变化都会更新内容捕获；格子内保留 `mangaList[index]` 访问提示，不改插件的 PagingSource。此项与 Mihon 0044 的快照捕获同源；Mihon preview.12 已包含，Animeko 没有这套自定义全景布局、不适用。其余性能优化与末端可见项提示未随本修复扩大移植。

目标 `v0.2.0-harmony-preview.24`。验证以改动文件的 Spotless 检查、目标稳定版补丁套用和一次正式签名构建为准；本轮没有 Android 真机 / 模拟器复现，连续分页及搜索 / 筛选切换由用户安装后反馈。

### 0046–0047：通用自动列数与统一全景入口

用户在 Pura X Max 展开模式下希望横屏保持三列、竖屏减为两列，并报告作品详情的相关推荐出现三列中横封面跨两列、右侧空白。旧 Shaped 用网格面积与最大 240dp 理想列宽选最近列，展开竖屏仍挤入三列；Unknown 回退书形 Tiered 列，横封面却跨两列，且推荐页没有浏览页的形状预读。已知形状需半个列表才可确定，也会在分页增多或缩略图失败时长时间停留 Unknown。

0046 按可用宽度、密度和封面高宽比，选择满足可读封面尺寸的最少列数：目标封面高 234dp，列宽范围 104–324dp，横封面能容纳两列时至少两列。高度不参与选列，避免键盘 / 搜索栏改变列数；无机型、屏幕比例或方向判断，手动 Fixed 列数不改。测试样本 459 / 664 / 939dp 的横封面为 2 / 2 / 3；窄屏、大屏和密度边界见新增 PanoramaAutoColumnsTest。

0047 将书架、浏览、相关推荐的舒适 / 紧凑两套入口接到 HarmonyPanoramaGrid（季迁移页复用浏览入口）。Unknown 用与宽封面一致的 Shaped 列且每项一列；已知 Tall 的混排仍保留横封面跨列。格子和布局共享每个网格的占位比例；已缓存形状在首次组合即采样，短列表半数或最多八个已知封面即可决定方向。相关推荐和浏览均只预读可见附近最多 64 个条目、最多四个请求并行，数据更换 / 滚动 / 离开会取消旧预读；图片失败保留占位。首次形状测量也等滚动结束后批量应用。各网格统一四边 8dp 内容留白，滚动条按原 scaffold 内边距计算。preview.24 的分页 snapshot / loadState 捕获继续保留。

已做改动文件 Spotless Apply / Check，真实生产数学与纯策略 JVM 测试 8 项通过；正式构建在 assemblePreview 前跑相关 core 布局、app 形状 / 占位测试。真实折叠窗口、推荐页加载体验与滚动手感由用户安装后反馈。Mihon 共享旧列数数学有同类适用性，待它的维护任务同步；其浏览占位 / 预读已有后续实现，不盲拷 Anikku 分组推荐代码。Animeko 没有此自定义全景组件。历史 / 更新页的单项封面不属于多列网格，未强行改成网格。

### 5.2 加新补丁

在套完现有补丁的源码树上直接改代码并 commit（message 写清楚为什么），`git format-patch -1 --no-signature --zero-commit` 导出，
放进 `patches/`，追加到 `series` 末尾，更新 README 的补丁表。

### 5.3 验证改动但不发版

Actions → Harmony Preview → Run workflow，勾选 `dry_run`。构建完成后在该次运行的 Artifacts 里下载 APK，
用 `apksigner verify --print-certs` 确认证书 SHA-256 与 §2 一致。重签那一步的日志里也会打印。

### 5.4 正式出新版

Run workflow，`upstream_tag` 填官方 tag（留空取最新稳定版），`patch_number` 从 1 开始；同一官方版本改了补丁要重发就填 2、3……
同名 Release 已存在会直接跳过。发版前确认最新上游 tag（定时 run 会自动跟进新上游）。目标 tag 还不存在、且按「上游版本.N」比已发布最高的旧时，workflow 会 `exit 1`（「installs would be a downgrade」），不会发出降级包。

### 5.5 命令行操作（给 AI 助手；token 只放环境变量，不要写进任何文件或 commit）

```bash
export GH_TOKEN='<用户提供的 token>'
gh workflow run harmony_preview.yml --repo Xun2202/anikku-harmony -f upstream_tag=v0.2.0 -f patch_number=1 -f dry_run=true
gh run list --repo Xun2202/anikku-harmony --workflow harmony_preview.yml --limit 3
gh run watch <run_id> --repo Xun2202/anikku-harmony --exit-status
gh run view <run_id> --repo Xun2202/anikku-harmony --log-failed
gh release list --repo Xun2202/anikku-harmony
```

没有 `gh` 时用 REST API：`POST /repos/Xun2202/anikku-harmony/actions/workflows/harmony_preview.yml/dispatches`
（body `{"ref":"main","inputs":{...}}`），`GET /repos/Xun2202/anikku-harmony/actions/runs`。

## 6. 签名密钥

- Secrets：`SIGNING_KEY`（jks 的 Base64）、`KEY_STORE_PASSWORD`、`ALIAS`（`xun2202-anikku-harmony`）、`KEY_PASSWORD`。
  RSA 4096，JKS，store 与 key 密码不同，2026-10-05 生成，有效期到 2056-09-27。
- 签名证书 SHA-256：`cf7a2adca95a7208cada9fba3b95d6aabffc57f2b7d1cc2ac80881af022bd829`。验证产物时对这个值。
- **权威备份**：私有仓库 `Xun2202/keystores` 的 `anikku-harmony/` 目录，含 `signingkey.jks`、`signingkey.jks.b64`
  （即 `SIGNING_KEY` 的值）、`signing.json`（别名、两个密码、证书指纹）和说明 README。GitHub Secrets 只能写不能读；
  任何拿到可读该私有仓库 token 的会话都能用 `scripts/set_secrets.py anikku-harmony` 一键恢复四个 Secrets，用 `scripts/verify.py` 校验钥匙。
- **丢失密钥 = 已安装用户无法覆盖升级**。若真的丢了：重新生成密钥、更新四个 Secrets、提醒用户先在 App 内备份数据再卸载重装。

## 7. 已知问题与排错

| 现象 | 原因 / 处理 |
| --- | --- |
| `prepare-source.sh` 报 `Patch 000X ... does not apply` | 官方新版改动了补丁触及的代码。按 §5.1 rebase |
| 编译报错在 `Downloader.kt` | 补丁 0001 / 0002 的改动点被上游重构，按 §5.1 的要点重做 |
| 编译报错在 `AppUpdateChecker.kt` / `GetApplicationRelease.kt` | 上游改了更新器，重做 0003 |
| 编译报错 `Unresolved reference: pref_storage_use_app_private` | `i18n-ank` 字符串没套上（0004 的 xml hunk 冲突），检查 `i18n-ank/src/commonMain/moko-resources/base/strings.xml` |
| Gradle 报 `Could not find com.github.xxx:yyy`（搜索位置里有 `jitpack.io`） | JitPack 对该版本的构建已失效，本地 `curl https://jitpack.io/api/builds/<group>/<artifact>` 可确认。先查上游 master 是否已换坐标（0005 就是这么来的），有就回迁；没有就自己 fork 该库到 JitPack 能构建的分支 |
| 重签步骤找不到 `app-arm64-v8a-preview.apk` | 上游改了 ABI split 或输出命名，看 `ls -la $apk_dir` 的输出调整文件名 |
| 下载仍然失败，日志里仍有 `Failed to open SAF id` | 说明跑的不是本构建（看 关于 页版本号应含 `harmony`）；或上游新增了别的 SAF 写入点 |
| 下载在「复制」阶段失败（日志 `Failed to create <集>.tmp` 或 `openOutputStream` 异常） | 该设备连普通 SAF 写入都不行；让用户切到「使用应用私有目录」 |
| 鸿蒙图库里能看到视频 | 鸿蒙不认 `.nomedia`，只按扩展名归类。确认 设置 → 下载 → 「下载的视频对系统图库隐藏」开着（preview.2 起默认开），并对升级前的存量文件点一次「按上述设置重命名已下载的视频」；图库可能还缓存着旧索引，重启或等它重扫。仍不行再切「使用应用私有目录」 |
| 下载的视频名字以 `.anikku` 结尾、别的播放器打不开 | 预期行为（见 0006）。去掉后缀即可；或关掉上面的开关并点「按上述设置重命名已下载的视频」把后缀全部去掉 |
| 同一视频在另一个收藏夹里不显示已下载 | 确认 设置 → 下载 → 「不同条目间共用已下载的视频」开着；两条记录的 `url` 必须完全相同（同一来源）；条目页要重新进一次才会重算 |
| Release 步骤失败 `refusing to allow a GitHub App to create or update workflow` | 有人把推 tag 的逻辑加回来了。保持 `gh release create --target $GITHUB_SHA`，不要 `git push` tag |
| 定时任务不跑 | 仓库 60 天无提交被 GitHub 暂停，到 Actions 页面手动 Enable |
| App 内检查不到更新 | 确认 Release 不是 draft / prerelease、tag 含 `-harmony-preview.`、资产文件名含 `-arm64-v8a`，且 `repo` 分支的 `releases.json` 里已有它（0014 起 App 先读镜像）；App 最多每 2 天自动查一次（0014 起已是最新时也会记录检查时间），可在「关于」页手动检查 |
| 安装提示签名冲突 | 设备上还装着官方 Preview（同包名 `app.anikku.beta`）。先备份，卸载官方，再装 |
| 点「检查更新」→「下载」后页面直接退回、之后没任何反应 | preview.2 及之前的旧流程（通知 + 静默安装会话，卓易通都不显示）。升级到 preview.3 起的版本 |
| 更新页一进来（还没点下载）就停在「正在下载… (0%)」，一直不动 | preview.3 / preview.4：「检查更新」排了一个 10 分钟后才跑的后台自动下载，页面把它当成自己的下载（见 0011）。升级到 preview.5；preview.5 之后若再出现，看 `adb shell dumpsys jobscheduler` 里 `AppUpdateDownload` 任务是不是别处排进来的（通知栏「下载」动作、`ComingUpdatesScreen`） |
| 刚装完新版就弹「已更新至 v…」对话框，「更新日志」页面写着「最新: v…-preview.N – 当前: …-harmony.N」，像在推送同一个版本 | preview.5 及之前的 KMK 行为（Mihon 没有这个对话框）。0012 起对话框去掉，「更新日志」直接开当前版本的 Release 网页。「检查更新」在已是最新时一直都是 toast「没有新版本」，若真的弹出更新页，先对比 `GetApplicationRelease.HARMONY_VERSION_REGEX` 与 `BuildConfig.VERSION_NAME` / tag 的格式 |
| 点「下载」后停在「正在下载… (0%)」、按钮灰掉，一直不动（preview.5 / preview.6 也会） | 更新下载是 WorkManager expedited 任务，卓易通从不派发，worker 没跑过（见 0013；这才是 0011 之后还卡住的原因）。升级到 preview.7 起的版本。升级后若 20 秒变「重试」，说明普通任务也没被派发：设置 → 高级 → 转储崩溃日志，看 logcat 里有没有 `WM-WorkerWrapper` 启动 `AppUpdateDownloadJob` 的记录 |
| 「检查更新」toast「HTTP error 403」 | 匿名 `api.github.com` 的配额（每个出口 IP 每小时 60 次）被用完，NAT / 代理后面所有人共用；仓库本身公开可访问。等一小时或换网络；preview.7 起先读 `repo` 分支的镜像（`raw.githubusercontent.com`），一般不会再撞上。仍 403 说明镜像也读不到（被墙 / 超时 10 秒），看 logcat 里的 `Release mirror unavailable` |
| 下载进度到 100% 后变成「!」，重试还是一样；日志里成对出现 `DocumentsContractApi21: Failed to renameTo …/<集>_tmp/<集>.mkv.anikku` 与 `…/<集>` | preview.7 及之前：卓易通 SAF 不支持 `renameDocument`，0001 的回退把整段视频在 SAF 里再复制两遍，失败又没有提示（见 0016）。升级到 preview.8 起的版本；之后再出错，下载队列的那一行会直接写出原因（「出错：…」），把这句话连同崩溃日志一起发来。残留的 `<集>_tmp` 目录不用手动删，重新下载会合并 / 覆盖 |
| 点「下载」按钮没反应、队列为空也没提示 | preview.9 及之前：磁盘上已有同名剧集目录（收尾被打断的残留）但下载缓存不知道，`queueEpisodes` 静默丢弃（见 0018）。preview.10 起会弹「未加入下载队列：…」，残留目录完整则直接登记为已下载，不完整则删掉重下；「不要下载标记剧集」排除的也会说明。若仍无提示，看 crash log 末尾「App log」小节有没有 `Removing incomplete leftover` / `already on disk` |
| 导出的崩溃日志几乎全是 `BLASTBufferQueue` / `SurfaceDelegator` | 卓易通图形层噪音。preview.10 起会被过滤并在「--- Logcat (N … filtered) ---」里计数；应用自己的日志看末尾「App log」小节。出现新的刷屏 tag 就往 `CrashLogUtil.HARMONY_NOISE_MARKERS` 加子串（与 Mihon 同步） |
| 更新页点「下载」后，上面的版本说明文字随进度一直闪烁 / 短暂变空 | preview.8 及之前：每个进度 tick 都新建 `GFMFlavourDescriptor()`，Markdown 渲染库当成内容变了重新解析（见 0017）。升级到 preview.9 起的版本；按钮上的百分比照常跳动即可，说明文字不应再变 |
| 刚发版几分钟内「检查更新」说「没有新版本」 | `raw.githubusercontent.com` 对 `releases.json` 有最多约 5 分钟缓存，加上 OkHttp 本地缓存；等几分钟再点。确认 `repo` 分支的 `releases.json` 已包含新 tag（发版 workflow 最后一步「Update the release index」） |
| `repo` 分支的 `releases.json` 没更新 / 不存在 | 发版 workflow 的最后一步失败，或 Release 是手动改的而 `release_index.yml` 没跑。到 Actions 手动运行「Release index」；本地也可 `GH_TOKEN=... scripts/write-release-index.sh Xun2202/anikku-harmony` |
| 「安装」后系统提示「解析软件包时出现问题」 | 旧版本的 `update.apk` 没删干净，`downloadFileWithResume` 把新包接在了后面（0011 起每次下载前先删）。清除 Anikku 缓存后重试 |
| 后台下载停住 / 切回 App 才继续 | 卓易通冻结后台进程。确认 设置 → 下载 →「后台保持运行（鸿蒙）」开着（preview.3 起默认开）；logcat 里应有 `Background keep-alive started`。若鸿蒙后续版本连静音音频也拦，只能等上游 / 系统变化 |
| 闪退 `ForegroundServiceDidNotStopInTimeException ... type dataSync` | Android 15 对 dataSync 前台服务的 6 小时限制，通常是后台被冻结、服务空转耗光额度。开着「后台保持运行（鸿蒙）」时下载服务是 `mediaPlayback` 类型不受限；关着就隔几小时切回前台重置额度 |
| 下载时其他 App 的音乐被暂停 / 变小声 | 不应发生：keep-alive 不请求音频焦点。若出现，检查 `BackgroundKeepAlive.kt` 是否被改成了 `requestAudioFocus` |
| 下载通知一直只有速度、没有百分比 / 进度条在滚动 | ffmpeg 的 `StatisticsCallback` 还没报出时间，或 `getDuration()` 拿不到时长（部分 HLS 源），这是预期显示；速度一直 0 B/s 则看 ffmpeg 是否真的在写文件（`s.size` 不增长） |
| 「检查更新」拿到的不是最新 tag | 0024 之前 `getLatest()` 取列表第一项。0024 起按版本四元组取最大；若再现，`curl` 镜像 `releases.json` 看 tag 是否符合 `v<x>.<y>.<z>-harmony(-preview).<n>` |
| 全景网格上下滑动时右侧快速滚动条抽搐 | 0020–0022 用屏上平均高度估算。0023 起按索引记高度；若再现，看 `VerticalFastScroller.kt` 的估算段是否还与 Mihon 0016 一致。格子高度在滑动中变化造成的残余抽搐由 0025 消除（滚动条代码没动） |
| 全景网格滑动时各个资源块排版抽搐、感觉掉帧 | preview.13 及之前：比例只在进程内，格子先按 3:2 排、解码完改 2:3，瀑布流整列重测；横竖切换还重建 `AsyncImage`。0025（preview.14）起形状写在 `filesDir/harmony_panorama_cover_shapes.txt`，滑动中不把新形状写进布局。从没见过的封面仍会在停下时跳一次。拖滚动条的间隙和浏览页未上屏封面由 0027 补（下两行里的第二行）。掉帧要真机确认。若只有 Anikku 卡、Mihon 丝滑，先看再下一行（0026 的转圈） |
| 全景紧凑网格比 Mihon 卡、每个封面都在转圈 | preview.14 及之前：`MangaCover` 用 `SubcomposeAsyncImage`，懒加载网格每个格子再套一层，加载中的不定型转圈每帧都画；`SourceIconBadge` 每次组合读 `Source.icon`。0026（preview.15）起改 `AsyncImage` + 色块，转圈延迟 400 ms，角标 `remember(source.id)`。Mihon 没有这层 |
| 全景网格拖右侧滚动条、或连续甩两下时格子还会跳；浏览页新滑出来的格子第一次形状不对 | preview.14（0025）把「停下」定义成 `isScrollInProgress` 为假。0027（preview.15）起连续 300 ms 不滚动才算停下；浏览页对已加载未上屏封面按 128 px 提前学形状（`PanoramaCoverShapes.kt` 与 Mihon 0019 逐字节相同）。相关作品页只有防抖、没有预取。刚打开的第一屏在静止时仍可能翻一次；下载失败保持默认横版。往下滑时拇指大约每行回跳由 0028 补（下一行） |
| 全景网格往下滑时右侧滑动块大约每一行往回抽一下，再移回来 | preview.15（0027）修的是格子形状，滚动条估算没动。0028（preview.16）与 Mihon 0020 同源：位置跨帧累加，滚动中冻结总长度，停下 150 ms 平滑，到底比例为 1。`StaggeredGridEstimate` 段逐字节相同。0030 起这套估算已删除，滚动条改用真实内容高度（下一行） |
| 全景网格末尾左边空一块；折叠屏展开后最后几项和前面空一格，滑一下才重排 | preview.16 及之前用 Compose `LazyVerticalStaggeredGrid`：零容差放进最短列；列数一变把可见项当新起点。0030（preview.17）与 Mihon 0021 同源：自建 `PanoramaMasonryLayout`，放进底边 ≤ 最短列 + 本项高×0.5 的最左列；列数 / 宽度变化同一次测量里重算并用视口顶部项 key 钉住。模拟器（AVD harmony34）：短列只凹约 20px 时留左列；`wm size 2200x2480` 当帧四列，`wm size reset` 不跳回顶部。真折叠屏只用 `wm size` 模拟。验收要先滚到中部再改宽度 |
| 全景网格格子里的标题被裁掉 | 松散模式标题行高按 2×18sp 写死，另加上下各 4dp。系统字体调大时格子仍按这个高度排，多出来的字被裁。改行高就改 `panoramaCoverCellHeightPx` 里的 18sp，与 Mihon 一起改 |
| 上游改了封面横竖阈值或标题行数，全景格子高矮不对 | 高度不测量、按公式算（`panoramaCoverCellHeightPx`）：槽宽先减左右各 4dp；宽封面 3/2、高封面 2/3；格子高 = 封面高 + 上下各 4dp；松散再加标题 4dp×2 + 2×18sp；浏览加载行 72dp、相关作品加载行 56dp。阈值常量名本仓是 `RatioSwitchToPanorama`，Mihon 是 `RATIO_SWITCH_TO_PANORAMA`，逻辑相同，不要改成对方的名字 |
| 下载画质一直等于播放画质，找不到单独的设置 | preview.15 及之前：没指定视频的剧集走 `getBestVideo`，取扩展标成 preferred 的视频，和播放相同。只能作品页长按剧集「选择视频画质」逐集选。0029（preview.16）起 设置 → 下载 →「下载画质」（`harmony_download_quality`，默认最高可用，在「并发下载」滑块下方）。选项共 8 个。长按逐集选的仍优先。扩展只给一种画质时没有区别（RouXun 一条 HLS）。真实下载未在模拟器上跑 |
| 手机提示版本过老 / 降级不给装 | 更新器按版本号取最大。官方出了更高的上游之后，定时 run 会自动发新底座的 preview.1；若再在更旧的上游上发一版，versionCode 更小，手机拒装。2026-10-13 Mihon 先撞上（`v0.21.1-harmony-preview.5` 低于已装的 `v0.21.2-harmony-preview.1`）。本仓同一段「Resolve release version」（提交 `af6652f`，与 mihon-harmony `fd1835633` 同源）：非 dry_run 且目标 tag 还不存在时，按「上游版本.N」`sort -V`，比已发布最高的旧就 `exit 1` 报「installs would be a downgrade」。已存在的 tag 仍 skip，定时 run 不会因此变红。发版前先看 Releases 上最新的上游底座。本地用真实 tag 列表测过：0.2.0 的 preview.15 拒绝，preview.17 放行。CI 上没实际触发过拒绝路径 |
| `:app:spotlessCheck` 报 `DownloadNotifier.kt` / `MangaScreenModel.kt` 的 import 顺序（`AYMR` 应在 `AMR` 前） | 更早 Harmony 补丁带进来的，与 0025 无关。CI 不跑 spotless。**待办：下次 rebase 顺手修**（见 §5.1 0025） |
| 书架「全景松散网格」每行「自动」时横版封面偏窄、挤；竖版和横版同一行时横版下面一大块空白 | preview.10 及之前：自动列宽沿用 128 dp、`LazyVerticalGrid` 整行按最高格子算。preview.11 起全景模式改瀑布流 `LazyVerticalStaggeredGrid` + 自动列宽 168 dp（补丁 0020）。手动设了每行数量的只有排布变化、宽度不变；浏览页 / 相关作品页的全景网格 preview.12 起由 0021 同样处理。168 dp 在 360 dp 宽上只有 2 列，由 0036 分档取代（下一行） |
| 全景点进条目再返回，回到最顶 | preview.17 及之前：`rememberPanoramaMasonryState` 用父组合 `SideEffect` 把锚点拷进 `rememberSaveable`，滑动不重组父组合，存下的永远是 0。0032（`v0.2.0-harmony-preview.18`）起按 key 存，列表加载完整后再恢复。书架、浏览、相关作品全景都改了。没有真机手势测试 |
| 2000 项书架高速松开后惯性滑动一卡一卡 | 与 Mihon 0025 / 0026 / 0029 同一处。0033 加 `PanoramaMasonryContentEpoch`（2000 项、120 帧：每帧 0.323 ms → 0.0082 ms，分配 266,776 B → 56 B）。0034 形状表按版本通知，阈值名仍是 `RatioSwitchToPanorama`。0037 瀑布流滚动条改为单个 `LaunchedEffect` + `snapshotFlow`；剧集网格滚动条同样改了。可装的是 preview.18。上游列表 / 网格的 `LaunchedEffect(firstVisibleItemScrollOffset)` 故意没改 |
| 按住滚动条快速下翻时拇指变透明，松手方向变成上翻 | 0035（preview.18）与 Mihon 0027 同源：`startDragImmediately`，按住期间不淡出、不摘手势，触摸区 32 dp。本仓多一根番剧详情页剧集网格的 `IrregularVerticalGridFastScroller`，一起修了 |
| 全景「自动」在折叠屏只有两列，竖封面过大、横封面过小 | preview.17 及之前自动最小列宽 168 dp。0031 起横封面在 ≥3 列时跨两列。0036 起 `PanoramaColumns.Tiered`，常量在 `PanoramaGrid.kt`：网格宽 < 600 dp 最小 112 dp，≥ 600 dp 用 140 dp。360 / 420 / 459 dp → 3 列，939 dp → 6 列。比较的是网格自身宽度。横封面多时右列空、以及按主导形状定列，见下两行 |
| 横封面多时右列空 | 折叠 459 dp 按 `Tiered` 分 3 列，横封面 `TwoLanesWhenRoomy` 跨两列，等高时取最左，横封面占多数时第 3 列永远空。折叠竖全景紧凑看起来只有一列、右边空着。0038 / 0039（`v0.2.0-harmony-preview.19`）改为 `Shaped` + 形状模式：折叠竖 + 横书架为 2 列宽封面。相关作品两套也按自己的条目统计。形状未学够时先按 Tiered，判定后最多跳一次。40–60% 横的混合书架仍按 Tall（跨列），偶尔会有空位。阈值名 `RatioSwitchToPanorama`，常量在 `PanoramaGrid.kt` |
| 到底往回滑没惯性 | 0035 的热区 32 dp，比画出的拇指（12 dp）向内容侧多约 20 dp 透明区，且按下即抓。到底时拇指停在右下角，往回滑被当成拖滚动条，松手没有惯性。用户说没动滑块，碰到的是透明的那一截。0040 起热区改为 `ThumbThickness + endInset`。第四根 `IrregularVerticalGridFastScroller`（番剧详情页剧集网格）一起改了。测试与 Mihon 0032 同一份数字：修前距右缘 20 dp 起滑 0 px，修后 4462 px / 134 帧；滚到底再向下甩，修前 0 px，修后 247.72 px（中央基线的 100%）。UI 测试用 `runComposeUiTest`。热区变窄后能否稳稳按住拖，要真机确认。preview.19 对应的「到底往回滑没惯性」可能也有下一行的浮点剩余（热区确实也会抓），把握不足。若收回热区之后、不在底部时仍没惯性，见下两行 |
| 书架中间滑完没有惯性 | preview.20 的日志否定了「触摸送慢了、速度被算成 0」，结论与 Mihon 0033 / 0034 相同：往下翻正常，一次往回甩之后连续 5 次 `fling start v=0`，`trackerV` 仍有几千，`gapLastMove` 只有几毫秒。0041 的轨迹还在，只记全景网格。根因与修法见下一行。0042（`v0.2.0-harmony-preview.21`）起没碰到两端时返回精确 delta，与 Mihon 0034 同源。若仍复现，立刻转储，最近 400 条会覆盖 |
| 自写 ScrollableState 必须精确返回 delta，否则 pullToRefresh 会吃回甩速度 | 与 Mihon 0034 同一条。`PanoramaMasonry.kt` 两边逐字节相同。旧代码上同一条测试同样失败：offset 70000、包在 `pullToRefresh` 里，先往下翻 3 次再往回甩 4 次，起速 `[5120, 5120, 5120, 0, 0, 0, 0]`；0042 之后往回甩为 -5120。只有全景网格是自写的 ScrollableState。以后新写的滚动容器同样要遵守 |
| 发版等待脚本把一次 API 报错当成 dry_run 已完成 | preview.20 的正式 run 38553915121 在 dry_run 38553804454 结束前就触发了。正式 run 在同一并发组里排队，等 dry_run 成功后才执行，结果无影响。等待循环要把取不到 `conclusion` 当作「未完成」。preview.21 的正式 run 38559880393 是在 dry_run 38558928679 成功之后才触发的，等待脚本已修好 |
| 滚动条又很难按到（preview.21 及之前） | 0040 把热区收回为画出来的拇指宽（12 dp + 边距），不再误抓往回甩，但手指很难按中。0043（`preview.22`）起热区恢复 32 dp + 边距，分两段：按在画出来的拇指上立即抓；拇指旁边那 20 dp 与内容共享触摸（`sharePointerInputWithSiblings() = true`，否则重叠的兄弟节点命中测试到第一个就停，内容收不到事件），只有手指按住、不超过 touch slop 达 120 ms，且内容没在滚动时才抓。快甩会更早越过 slop，照常滚内容带惯性；惯性中按下只是停住内容，不会抓。已知副作用：在拇指旁边一动不动按 500 ms 仍可能触发条目长按菜单。与 Mihon 0035 同源 |
| 觉得上下滑 / 惯性时卡，有时又很顺 | 0044（`preview.23`）起：设置 → 高级 →「滚动性能记录（调试）」，默认关。打开后左下角出现半透明「记录」按钮，感觉卡的时候立刻点，分享出来的 `<app>_scroll_perf_<时间>.txt` 发来。文件只有数字：FrameMetrics 各阶段耗时、Choreographer 帧间隔、每帧全景测量次数 / 耗时 / 新组合格子数、每 500 ms 的 GC / CPU / 刷新率 / 温控 / 省电、每秒卓易通图形层噪音行数（只计数）和全景滑动轨迹；不含标题、URL、扩展列表、logcat 原文。分析：归档仓 `tools/scroll-perf-analyze/analyze.py <文件>`。卡顿判据：有 DEADLINE 时 TOTAL > DEADLINE，否则 > 1.5 个 vsync。FrameMetrics 3 秒内没有回调时文件里写「FrameMetrics 未提供」，只看 Choreographer 间隔。开着时每帧一次回调、每个 vsync 唤醒主线程，用完关掉。与 Mihon 0036 同源 |
| `repo` 分支 `releases.json` 第一条不是最新版 | GitHub「列出 Releases」接口不按创建时间排序（2026-10-14 mihon-harmony 的 preview.10 排在 preview.9 等 6 个旧版之后）。三个 App 的更新器都按版本号取最大，不受影响；但只取第一页 30 条时，新版可能被挤出去。`write-release-index.sh` 起翻完所有页、按 `created_at` 倒序取 30 条（三个流水线同一改动）。raw CDN 约 5 分钟缓存，要看即时内容用 `gh api "repos/<repo>/contents/releases.json?ref=repo"` |

## 8. 不要做的事

- 不要把 token、密钥或密码提交进仓库（这是公开仓库）。
- 不要改 Release tag 格式和资产命名规则（更新器依赖）；不要把 Release 标成 prerelease。
- 不要往仓库里放 Anikku 源码快照。
- 不要上传名字里含 `-arm64-v8a` 的非 APK 资产。
- 不要改 `applicationIdSuffix`：改了会和用户已装的版本变成两个 App，SAF 授权也要重做。

## 9. 时间线

- 2026-10-05 根据用户上传的崩溃日志定位根因（ffmpeg-kit SAF open 失败 + renameDocument 不支持），写出补丁 0001–0004，
  建立本仓库和流水线；生成签名密钥并存入 `Xun2202/keystores/anikku-harmony/`，写入四个 Secrets。
  首次 dry_run 在依赖解析阶段失败（JitPack 不再提供 FlexibleAdapter c8013533），加入回迁补丁 0005，并让 `prepare-source.sh`
  自动跳过上游已合入的补丁。发布 `v0.2.0-harmony-preview.1`（versionCode 801），用户确认下载可用。
- 2026-10-05 用户反馈鸿蒙图库仍收录下载的 `.mkv`（`.nomedia` 无效），以及 XvXun 多个收藏夹里同一视频下载状态不互通。
  加入补丁 0006（`<集>.mkv.anikku` + 设置开关 + 存量改名）和 0007（同一来源按 url 共用下载），发布 `v0.2.0-harmony-preview.2`（versionCode 802）。
- 2026-10-06 用户反馈应用内更新点「下载」后页面直接退回、没法安装，以及（与 Mihon 相同的）切后台下载停住。加入补丁 0008
  （更新页面留在原地：进度 + 「安装」按钮，跳过卓易通不支持的静默安装会话）和 0009（后台保活：静音 `AudioTrack` + 唤醒锁，
  下载服务改 `mediaPlayback`，设置开关），发布 `v0.2.0-harmony-preview.3`（versionCode 803）。
- 同日 用户要求三个鸿蒙版应用的下载通知统一成 Animeko 的样式（速度 + 进度）。加入补丁 0010（与 mihon-harmony 0006 同源的
  `DownloadSpeedMeter`、通知重写、1 Hz 刷新替代 50 ms 轮询），`dry_run` 验证后发布 `v0.2.0-harmony-preview.4`（versionCode 804）。
- 2026-10-06（晚） 用户反馈 preview.4 应用内更新「一直卡在正在下载，进度不动」。根因是 KMK 的定时后台自动下载与更新页下载同名（见 0011）；
  顺带回答「更新完的 APK 会不会一直占空间」：此前不会删，0011 起启动时自动删。加入补丁 0011，`dry_run` 验证后发布 `v0.2.0-harmony-preview.5`（versionCode 805）。
- 同日（夜） 用户装上 preview.5 后反馈「点检查更新也弹出来个 5，Mihon 会显示没有新版本」。版本比较本身正确（dex 里确认），用户看到的是 KMK 装完新版后的
  「已更新至 vX」对话框和「更新日志」页面的「最新 / 当前」标题。加入补丁 0012 与 Mihon 对齐，`dry_run` 验证后发布 `v0.2.0-harmony-preview.6`（versionCode 806）。
- 同日（深夜） 用户反馈「检查更新」报「HTTP error 403」（匿名 GitHub 接口配额，三个 App 同病），随后又反馈 preview.5 点「下载」仍停在「正在下载 0%」、按钮灰掉。
  后者的真正原因是 KMK 把更新下载排成 expedited WorkManager 任务、卓易通不派发（0011 去掉的后台自动下载是同时存在的另一个阻塞点，但不是全部）。
  加入补丁 0013（普通任务 + 更新页看门狗）和 0014（先读 `repo` 分支的 Release 索引镜像 + 修 `lastChecked`），流水线新增 `write-release-index.sh` / `release_index.yml`，
  三个鸿蒙版仓库同步建立 `repo` 分支。`dry_run` 验证后发布 `v0.2.0-harmony-preview.7`（versionCode 807）。
- 2026-10-11 用户反馈 XvXun 这类 16:9 封面在书架里都是竖版显示，切到「全景松散网格」后封面反而更小、上下有两条看不见的空边。
  根因是 `LibraryComfortableGrid` 没传 `fitToPanoramaCover`，格子仍按 2:3 竖版算高度。加入补丁 0015（与浏览页对齐），`dry_run`（run 38118421200，versionCode 815）
  编译通过；在 Android 14 x86_64 模拟器（TCG，无 KVM）里装本地构建 + XvXun 两个条目，普通网格 vs 全景松散网格对比截图确认格子变成 3:2 横版、无空边。
- 同日 用户反馈下载「进度满了变成惊叹号」并提供日志：`DocumentsContractApi21: Failed to renameTo …/Video_tmp/Video.mkv.anikku` 和两秒后的
  `…/Varesa/Video`，说明 0001 的改名回退在收尾处连续触发（卓易通 SAF 不支持 `renameDocument`），每次都是整段视频再复制一遍，之后的失败没有任何可见原因
  （出错路径之一不通知不记日志，ffmpeg 失败只有 "Error in ffmpeg!"）。加入补丁 0016（直接写最终名 + 标记、目录 `moveDocument`/合并、收尾重试、缓存保留、
  队列显示原因）。这一张没有单独跑 `dry_run`：本地 `./gradlew :app:assemblePreview -Penable-updater` 编译同一棵树（与 `prepare-source.sh` 干净套用后的
  `Downloader.kt` / `UniFileExtensions.kt` `cmp` 一致），装进模拟器用 SAF 文件夹验证：新流程产物正确（`Video_tmp/Video.tmp` 标记 → `Video/Video.mkv.anikku` +
  `.nomedia`，`_tmp` 目录消失）；iptables 只封 CDN 一个 IP 时首次 ffmpeg I/O error、2 秒后重试换到另一 IP 成功；封整个 CDN 网段时 4 次尝试全失败，
  队列行显示「Error: ffmpeg: [tcp @ …] Connection to tcp://hls-cdn77… failed: Network is unreachable」，解除封锁后点「继续」重试成功。
  正式发版 run 38128844399 → `v0.2.0-harmony-preview.8`（versionCode 808，versionName `0.2.0-harmony.8-8907`，签名 `cf7a2adc…d829`，
  `repo` 分支 `8b43542` 已含 preview.8）。卓易通特有的「`renameDocument` 不支持 → `moveDocument` / 复制合并」分支模拟器复现不了，等用户真机。
- 同日 用户装上 preview.8 后反馈：更新页点「下载」时，新版本的说明文字一直闪烁。读 multiplatform-markdown-renderer 0.39.2 源码确认
  `rememberMarkdownState` 以 flavour 为输入键，而 KMK 的 `NewUpdateScreen` 每次重组都新建 `GFMFlavourDescriptor()`（Mihon 上游是 `remember`）。
  加入补丁 0017（`remember` + ffmpeg 原因去 `[tcp @ 0x…]` 前缀）；本地 `assemblePreview -Penable-updater` 编译通过，干净 v0.2.0 上 `prepare-source.sh … 9`
  套用 17 张补丁后与本地树 `cmp` 一致。同时把 Mihon 的同病（矩阵 #25）移植为 mihon-harmony 0010 并发布 `v0.20.4-harmony-preview.9`。
  正式发版 → `v0.2.0-harmony-preview.9`（versionCode 809）。闪烁本身在无 GPU 的 TCG 模拟器上截不到稳定画面，按代码分析 + 与 Mihon 相同写法确认。
- 2026-10-12 Mihon 用户上报「点了下载按钮卡一下但没开始」+ crash log 全是卓易通图形层噪音。根因在 Tachiyomi 共享的 `queueChapters/queueEpisodes` 静默过滤（B 层），
  Anikku 同病：移植为 0018 / 0019（Mihon 为 0011 / 0012），本地 `:app:compilePreviewKotlin` 通过，干净 v0.2.0 上 19 张补丁套用后与开发树一致，`check_patches` run 38206407935 绿。
  `dry_run` run 38206483876 绿后发起的第一次正式发版 run 38207083959 在发现「点『!』重试会被算成已在队列中」后主动取消（未产生 Release），
  把 `retried` 的拆分并进 0018 重新导出 → `dry_run` run 38207400700 绿 → 正式 run 38208443188 → `v0.2.0-harmony-preview.10`（05:39 UTC，versionCode 810，
  versionName `0.2.0-harmony.10-8910`，签名 `cf7a2adc…d829`，arm64 90,132,597 B，SHA-256 `f5b76768…58ca`，DEX 含 `HarmonyLogBuffer` / `already on disk as`，
  `resources.arsc` 含 `harmony_download_skipped*`，`repo` 分支 `8abd41a`）。Mihon 同轮为 preview.10（0011 / 0012）+ preview.11（0013）。
- 2026-10-12（下午） 用户：「全景松散网格每行自动时横着的封面默认宽度有点窄…像之前竖屏的宽度，很拥挤，但也别太宽；竖屏和横屏一排会把横屏下面挤出空隙，能不能排布下」。
  根因两条：自动列宽是书形网格的 `GridCells.Adaptive(128.dp)`（3:2 格子只有 2:3 格子那么宽、三分之二高）；`LazyVerticalGrid` 每行按最高格子算高度，2:3 和 3:2 混排时横版下面空出约 0.8 个格宽。
  补丁 0020：全景模式改 `LazyVerticalStaggeredGrid`（每列各自往下排，不留空），自动列宽 168 dp（手机两列，≈530 dp 起三列；固定列数不变），`presentation-core` 新增 `VerticalStaggeredGridFastScroller` / `FastScrollLazyVerticalStaggeredGrid`，
  封面横竖比按作品缓存到进程生命周期（滚回视野不再先书形再跳横版，全景模式未知封面默认 16:9）。本机 `:app:compilePreviewKotlin` + `:presentation-core:spotlessCheck` 通过（`:app:spotlessCheck` 报的两处 import 顺序是 0010 / 0018 带进来的旧问题，CI 不跑 spotless，留待下次动那两张时顺手修）；
  20 张补丁在干净 v0.2.0 上套用后与开发树只差版本号行。推 `main` `9cfb9c8` → `check_patches` run 38259301396 绿 → `dry_run` run 38259313780 绿（DEX 含 `VerticalStaggeredGridFastScroller` / `LazyLibraryStaggeredGrid` / `rememberCoverRatio`）→
  正式 run 38261157970 → `v0.2.0-harmony-preview.11`（14:18 UTC，target `9cfb9c8`，versionCode 811，versionName `0.2.0-harmony.11-8911`，签名 `cf7a2adc…d829`，arm64 90,148,981 B，SHA-256 `283c05e4…c4d8`，universal 282,149,687 B，`repo` 分支 `2944494`）。
  没有模拟器截图（用户 10-11 起要求真机验证排版）；待用户看：自动列数下横版封面是否两列、横竖混排是否不留空、拖快速滚动条是否大致准确。
- 2026-10-12（晚） 用户：「插件浏览里面的全景好像还没同步一样的效果，能不能也加上，其他你也检查下」+ 要求改用「主代理解析意图、Grok 子代理执行、主代理复核」的流程（见 `/workspace/.cursor/rules/orchestration.mdc`）。
  浏览页 / 相关作品页由子代理（grok-4.7-high）改为补丁 0021（瀑布流 + 168 dp，`CountedGridCells` 传列数）；主代理复核作者 / diff / 独立重跑 `:app:compilePreviewKotlin`。子代理顺带排查未改的网格：作品详情页季度网格从不走全景；`MigrateSeasonSelectScreenModel.getColumnsPreference()` 仍返回普通 `GridCells`（靠回退分支拿列数）；
  `GlobalSearchCardRow` / `HistoryItem` / `UpdatesUiItem` / `MangaInfoHeader` / `DuplicateMangaDialog` / `EditMangaDialog` 不是网格，不动。21 张补丁在干净 v0.2.0 上套用后与开发树只差版本号行。
  推 `main` `fcea12f` → `check_patches` run 38269247489 绿 → `dry_run` run 38269257912 绿 → 正式 run 38270583982 → `v0.2.0-harmony-preview.12`（15:37 UTC，target `fcea12f`，versionCode 812，versionName `0.2.0-harmony.12-8912`，签名 `cf7a2adc…d829`，
  arm64 90,165,365 B，SHA-256 `e745c353…cdb9`，universal 282,166,071 B，DEX 含 `CountedGridCells` / `panoramaStaggeredColumns` / `VerticalStaggeredGridFastScroller` / `rememberCoverRatio`，`repo` 分支 `7a69d99`，`releases.json` 第一项即 preview.12，共 12 条）。
  同轮 Mihon 新增显示模式「全景松散网格」（mihon-harmony 0014，`v0.21.0-harmony-preview.2`）。
- 2026-10-12（深夜） 用户：「能不能加个全景紧凑网络」「上下滑动全景网格的时候右侧竖列进度条好像会抽搐」；另 Mihon 用户侧「没正常拉到更新」查出更新器取列表第一项的 B 层同病。
  0022 / 0023 由子代理（grok-4.7-high-fast）在 `~/work/anikku-v0.2.0` `dev-0015` 写成（`3588902` / `add2616`）；主代理复核：0023 的满行判断从 `@Suppress("INVISIBLE_REFERENCE")` 强转内部 `LazyStaggeredGridMeasuredItem.span` 改为宽度启发式，估算段整段与 Mihon 0016 对齐（`diff` 为空）；0022 的 zh-rTW「全景緊湊格狀」改「全景密集格狀」；0024 主代理自己写（+ 单元测试，顺手修 0014 留下的 `:domain:spotlessCheck` 双空行）。`flock /tmp/gradle.lock ./gradlew :app:compilePreviewKotlin :domain:test :presentation-core:spotlessCheck :domain:spotlessCheck` 通过。
  24 张补丁在干净 v0.2.0 上套用后与开发树只差版本号行。推 `main` `7d01298` → `dry_run` run 38283740364 绿 → 正式 run 38285378680 → **`v0.2.0-harmony-preview.13`**（17:43 UTC，target `7d01298`，非 draft / prerelease；
  `app.anikku.beta`，versionCode 813，versionName `0.2.0-harmony.13-8915`，签名 `cf7a2adc…d829`，arm64 90,165,365 B，SHA-256 `47287904…`，universal 282,166,071 B；DEX 含 `CompactGridPanorama` / `COMPACT_GRID_PANORAMA` / `StaggeredGridMeasurements`，`resources.arsc` 含「Panorama compact grid」「全景紧凑网格」「全景密集格狀」；`repo` 分支 `85b5103`，`releases.json` 第一项即 preview.13，共 13 条）。同轮 Mihon 0015 / 0016 / 0017 → `v0.21.1-harmony-preview.2`。
- 2026-10-13 用户：「滚动条还是会有些抽搐，我有时候也发现上下滑动的时候，各个资源块的排版也会出现轻微抽搐」「全景下，滑动时也有比较明显的掉帧的感觉」。根因与 Mihon 0018 相同（见该仓 MAINTENANCE §5.1）：格子先按默认横版排、解码完改竖版，瀑布流整列重测；横竖两个 Compose 调用点；滚动条残余抽搐是同一件事，0023 没动。
  子代理按 Mihon diff 移植到 `~/work/anikku-v0.2.0` `dev-0025`，提交 `e422fe3`；主代理去掉它顺手改的两处无关 import 顺序（`DownloadNotifier.kt` / `MangaScreenModel.kt`）。`:app:compilePreviewKotlin` 通过。`:app:spotlessCheck` 对这两个文件仍有早就存在的 import 顺序告警（`AYMR` 应排在 `AMR` 前），与 0025 无关，下次 rebase 顺手修（§5.1 待办）。导出 `patches/0025-library-panorama-stable-cell-shapes.patch`。干净 v0.2.0 树 `/tmp/anikku-verify25` 套 25 张成功（versionCode 814），关键文件 `cmp` 一致（`PanoramaCoverShapes.kt` 与 Mihon 逐字节相同）。
  推 `main` `56248d2` → `dry_run` run 38369352313 绿 → 正式 run 38370950359 → **`v0.2.0-harmony-preview.14`**（08:50 UTC，target `56248d2`，非 draft / prerelease；
  `app.anikku.beta`，versionCode 814，versionName `0.2.0-harmony.14-8916`，签名 `cf7a2adc…d829`（与 preview.13 相同），arm64 90,165,365 B，SHA-256 `f4a32d6e…`，universal 282,166,071 B。**体积与 preview.12 / 13 逐字节相同**：APK 有对齐填充，连续几版大小都一样，分辨版本看 SHA-256 / versionCode，不看体积。DEX 含 `PanoramaCoverShapes`（25 处）；`repo` 分支 `releases.json` 第一项即 preview.14，共 14 条）。同轮 Mihon 0018 → `v0.21.1-harmony-preview.3`。Animeko 不适用。掉帧要用户真机确认。
- 2026-10-13 用户：「mihon 的全景紧凑很丝滑，滑块不卡顿，anikku 的还是会卡顿」，接着「现在看 mihon 也会抖，是不是无解了？」。两张补丁：0026 是 Anikku 独有的封面组件（`SubcomposeAsyncImage` + 每帧转圈；`Source.icon` 每次组合都读），0027 与 Mihon 0019 同源（300 ms 才算停下 + 浏览页提前学形状）。根因见 §5.1。
  开发树 `~/work/anikku-v0.2.0` `dev-0025`：0026 提交 `532288b`，0027 提交 `8a889b7`。`:app:compilePreviewKotlin` 通过。`:app:spotlessCheck` 仍只有早就存在的两处 import 顺序告警（`DownloadNotifier.kt` / `MangaScreenModel.kt`），与这两张无关，待办未动（§5.1）。导出 `patches/0026-presentation-cover-asyncimage-smooth-grids.patch`、`patches/0027-library-panorama-settle-debounce-browse-prefetch.patch`（`PanoramaCoverShapes.kt` 与 Mihon 0019 逐字节相同）。干净 v0.2.0 树 `/tmp/anikku-verify27` 套 27 张成功（versionCode 815），关键文件 `cmp` 与开发树一致。
  模拟器（AVD harmony34，TCG 软件加速，本地 x86_64 preview 包，含 0026 + 0027）：书架全景紧凑封面和角标能画出来；本地源 100 条（每 3 条 1 个竖封面），不滑动时 `files/harmony_panorama_cover_shapes.txt` 长到 102 行（浏览 100 + 书架 2；34 条竖约 `1.50`，68 条横约 `0.56`），预取生效；向下甩之后新出现的格子第一次就是对的形状；作品页封面能显示，按封面取的主题色仍套上（`onCoverLoaded` 还在）。帧率测不了，要用户真机确认。
  推 `main` `26c4881` → `check_patches` run 38381660084 绿 → `dry_run` run 38381670886。计划发 **`v0.2.0-harmony-preview.15`**（versionCode 815）。已发布并核对：正式 run 38382880512（10:31 UTC，target `26c4881`），`app.anikku.beta` versionCode 815、versionName `0.2.0-harmony.15-8918`，签名 `cf7a2adc…d829` 不变，arm64 90,165,365 B（体积又与上一版相同，是对齐填充）、SHA-256 `69960800…`，DEX 含 `PrefetchPanoramaCoverShapes` / `rememberPanoramaGridSettled` / `DelayedLoadingIndicator`；`repo` 分支 `releases.json` 第一项即 preview.15（共 15 条）。同轮 Mihon 0019 → `v0.21.1-harmony-preview.4`。Animeko 不适用。
- 2026-10-13（再稍后）用户两件：①「好像还是会抖……大概频率是每一行抽动一下，是不是没找到根因呢？mihon，anikku都是」；②「我在哪可以设置缓存的默认清晰度呢？看起来现在下载的像是按我浏览的清晰度设置的」→「要配置下分开的设置，通常希望下载清晰一些」。两张补丁：0028 与 Mihon 0020 同源（滚动条拇指跨帧累加），0029 是 Anikku 独有的「下载画质」（`harmony_download_quality`，默认最高可用）。根因见 §5.1。
  开发树 `~/work/anikku-v0.2.0` `dev-0025`：0028 提交 `896faf0`，0029 提交 `e4583d6`（0029 是主代理自己写的）。0028：`:presentation-core:spotlessCheck :app:compilePreviewKotlin` 通过。0029：`:domain:spotlessCheck :app:compilePreviewKotlin` 通过；`:app:spotlessCheck` 仍只有早就存在的两处 import 顺序告警（`DownloadNotifier.kt` / `MangaScreenModel.kt`），待办未动（§5.1）。`DownloadQualitySelectorTest` 5/5 通过。导出 `patches/0028-presentation-staggered-scroller-stable-thumb.patch`（`StaggeredGridEstimate` 段与 Mihon 0020 逐字节相同）、`patches/0029-download-quality-separate-from-playback.patch`。干净 v0.2.0 树 `/tmp/anikku-verify29` 套 29 张（`… v0.2.0 16`）成功，关键文件 `cmp` 与开发树一致。
  模拟器（AVD harmony34，TCG 软件加速，本地 x86_64 preview 包）：设置 → 下载里「下载画质」在并发滑块下方，默认显示「最高可用」，弹窗 8 个选项（英文界面）。真实下载未跑。拇指顺不顺测不了，要用户真机确认。
  推 `main` `c49843c` → `check_patches` run 38421742706 绿 → `dry_run` run 38421965352 绿 → 正式 run 38424095190 → **`v0.2.0-harmony-preview.16`**（15:48 UTC，target `c49843c`），`app.anikku.beta` versionCode 816、versionName `0.2.0-harmony.16-8920`，签名 `cf7a2adc…d829` 不变，arm64 90,169,461 B、SHA-256 `f8f32e98…`，DEX 含 `DownloadQualitySelector` / `harmony_download_quality` / 新滚动条字段；`repo` 分支 `releases.json` 第一项即 preview.16（共 16 条）。同轮 Mihon 0020 先发了 `v0.21.1-harmony-preview.5`，同日被 `v0.21.2-harmony-preview.2` 取代（preview.5 不要装，见 mihon-harmony）。下载画质：Mihon 不适用（漫画），Animeko 不适用（播放和缓存共用一套分辨率偏好）。滚动条：Animeko 不适用。
- 2026-10-13（16:09 UTC 前后）与 mihon-harmony 同一处防降级检查。用户在 Mihon 上装了定时任务跟上的 `v0.21.2-harmony-preview.1` 之后，0.21.1 的 preview.5 被手机当成降级拒装。`harmony_preview.yml`「Resolve release version」：非 dry_run 且目标 tag 还不存在时，取本仓所有 `vX.Y.Z-harmony-preview.N`，按「上游版本.N」`sort -V`，比已发布最高的旧就 `exit 1`（「installs would be a downgrade」）。已存在的 tag 仍 skip，定时 run 不会因此变红。本地用真实 tag 列表测过：本仓 0.2.0 preview.15 拒绝、preview.17 放行（Mihon 侧 0.21.1 preview.6 拒绝，0.21.2 preview.3 / 0.21.3 preview.1 / 0.21.10 preview.1 放行）。CI 上没实际触发过拒绝路径。提交 `af6652f`（已推 main；Mihon 同源 `fd1835633`）。发版前要先确认最新上游 tag。本仓没有因此重发 App。
- 2026-10-13（发版）用户两件：① 全景网格末尾一项总进最短列，右边只短一丝也放右边，左边空一块；② 折叠屏展开从两列变四列，最后几项和前面空一格，滑一下才重排。根因见 §5.1 补丁 0030，与 mihon-harmony 0021 同源：Compose `LazyVerticalStaggeredGrid` 零容差最短列 + 列数变化把可见项当新起点。自建 LazyLayout，放进底边 ≤ 最短列 + 本项高×0.5 的最左列；列数 / 宽度变化同一次测量里重算并用视口顶部项 key 钉住；快速滚动条用真实内容高度，0028 的 `StaggeredGridEstimate` 删除。
  开发树 `~/work/anikku-v0.2.0` `dev-0025` 提交 `a455329`。`:presentation-core:spotlessCheck` 通过、`:presentation-core:testDebugUnitTest` 16/16、`:app:compilePreviewKotlin` 通过。`:app:spotlessCheck` 只剩已知的 `DownloadNotifier.kt` / `MangaScreenModel.kt` import 顺序告警，待办未动（§5.1）。导出 `patches/0030-presentation-panorama-masonry-reading-order.patch`（`PanoramaMasonry.kt` / `PanoramaMasonryLayout.kt` / `PanoramaMasonryLayoutTest.kt` 与 Mihon 0021 逐字节相同；`PanoramaCoverShapes.kt` 起只差阈值常量名 `RatioSwitchToPanorama` / `RATIO_SWITCH_TO_PANORAMA`）。干净 v0.2.0 树套 30 张成功（versionCode 817），15 个改动文件 `cmp` 一致。
  模拟器（AVD harmony34，TCG，本地 x86_64 preview）：XvXun 最新两列长列表无左侧空洞（短列只凹约 20px 时留左列）；`wm size 2200x2480` 后当帧四列，`wm size reset` 回两列不跳回顶部（左上格可能挪约一行）；快速滚动条拖动正常；书架下拉刷新触发 `LibraryUpdateJob`（manual，SUCCESS）；浏览翻页正常。真折叠屏只用 `wm size` 模拟。
  推 `main` `a9ecebd` → `check_patches` run 38453486938 绿 → `dry_run` run 38453489044 绿 → 正式 run 38454544696 → **`v0.2.0-harmony-preview.17`**（target `a9ecebd`），`app.anikku.beta` versionCode 817、versionName `0.2.0-harmony.17-8921`，签名 `cf7a2adc…d829` 不变，arm64 90,169,461 B（SHA-256 前缀 `e87c66110faf`；体积与 preview.16 相同，是对齐填充，分辨看 SHA-256 / versionCode），universal 282,166,071 B，DEX 含 `PanoramaMasonryLayout`；`repo` 分支 `releases.json` 第一条即此版（共 17 条）。同轮 Mihon 0021 → `v0.21.2-harmony-preview.3`。Animeko 没有这套网格，不适用。行为差异：本仓保留不规则滚动条淡出；Mihon 书架拇指停留改为约 300 ms，浏览页仍无快速滚动条。
- 2026-10-14（07:42 UTC）与 mihon-harmony 0023–0029 同一轮四件事：返回丢位置、2000 项惯性卡顿、按住滚动条变透明后上翻、自动列过宽 / 横封面过小。根因见 §5.1 补丁 0031–0037。本仓差异：列宽常量在 `PanoramaGrid.kt`，形状阈值名 `RatioSwitchToPanorama`，相关作品全景一并改，第四个滚动条 `IrregularVerticalGridFastScroller`（番剧详情页剧集网格）在 0035 / 0037 里一起修。三个共享文件与 Mihon 逐字节相同。共享测试不再依赖 `java.awt` / `com.sun.management`，AGP 8 不用改 Gradle。`:app:spotlessCheck` 的 import 顺序告警仍是旧待办。
  子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 33 通过 / 2 跳过；app 14 个）。干净树 `/tmp/anikku-verify37`（v0.2.0，N=18）套用成功，14 个改动文件与开发树 `cmp` 一致。没有真机 / 模拟器手势测试。
  推 `main` `610c580` → `check_patches` run 38527764370 绿 → `dry_run` run 38527790664 绿 → 正式 run 38529023403 → **`v0.2.0-harmony-preview.18`**（07:42 UTC），`app.anikku.beta` versionCode 818、versionName `0.2.0-harmony.18-8928`，签名 `cf7a2adc…d829` 不变，arm64 90,185,845 B（SHA-256 前缀 `8a97b8189469`），universal 282,182,455 B，DEX 含 `PanoramaColumns$Tiered`、`holdOpaqueWhileThumbGrabbed`、`PanoramaMasonryContentEpoch`，另含 `harmonyThumbTouch`；`repo` 分支 `releases.json` 18 条，第一条即此版。series 37 张（0001–0037）。同轮 Mihon 0023–0029 → `v0.21.2-harmony-preview.5`。Animeko：滚动条按住、惯性卡顿、自动列宽不适用；返回丢位置待确认。
- 2026-10-14（10:34 UTC）与 mihon-harmony 0030–0032 同一轮两件事：横封面多时全景右列空，滑到底再往回甩惯性消失。根因见 §5.1 补丁 0038–0040。本仓差异：阈值名 `RatioSwitchToPanorama`，列宽常量在 `PanoramaGrid.kt`，相关作品两套一并按自己的条目统计，第四个滚动条 `IrregularVerticalGridFastScroller` 在 0040 里一起修，junit-vintage 6.0.3，UI 测试用 `runComposeUiTest`。`PanoramaShapeMode.kt` 在 app 层。`committedShapeVersion` 只在主线程写，measure 不读。三个共享文件与 Mihon 逐字节相同。测试依赖不进包（preview 对库模块回退 release 变体）。
  子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 51 个用例，0 失败，2 跳过；app 21 个）。干净树 `/tmp/anikku-verify40`（v0.2.0，N=19）套用成功，21 个改动文件与开发树 `cmp` 一致。没有真机手势测试。
  推 `main` `570066f` → `check_patches` run 38548386536 绿 → `dry_run` run 38548398379 绿 → 正式 run 38549488071 → **`v0.2.0-harmony-preview.19`**（10:34 UTC），`app.anikku.beta` versionCode 819、versionName `0.2.0-harmony.19-8931`，签名 `cf7a2adc…d829` 不变，arm64 90,185,845 B（SHA-256 前缀 `772e6e5232a9`；体积与 preview.18 相同，是对齐填充，分辨看 SHA-256 / versionCode），universal 282,182,455 B，DEX 含 `PanoramaColumns$Shaped`、`PanoramaShapeMode`、`committedShapeVersion`；manifest 无 ui-test 的 ComponentActivity；DEX 里 `robolectric` 字符串 3 处，与上一版相同。`repo` 分支 `releases.json` 19 条，第一条即此版。series 40 张（0001–0040）。同轮 Mihon 0030–0032 → `v0.21.2-harmony-preview.6`。Animeko：列数按形状、滚动条热区、惯性都不适用。
- 2026-10-14（11:19 UTC）与 mihon-harmony 0033 同一轮：书架中间偶发滑完没有惯性。preview.19 收回热区只解释「到底往回滑」。没有真机数据，先发诊断版，不改滑动行为。根因见 §5.1 补丁 0041。本仓差异：`HarmonyLogBuffer` 是 0019；只记全景网格，第四根 `IrregularVerticalGridFastScroller` 不在轨迹里；编的是 Preview，没有 `:app:spotlessCheck`。`PanoramaScrollTrace.kt` / `PanoramaMasonry.kt` 与 Mihon 逐字节相同。
  `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 54 个用例，0 失败，2 跳过；app 21 个）。干净树 `/tmp/anikku-verify41`（v0.2.0，N=20）套用成功，23 个改动文件与开发树 `cmp` 一致。开发树 `dev-0031` 提交 `b831ddf`。新测试 3 个与 Mihon 同一份（dist 4462、frames 132；`scrollToOffset 1000` 之后 `fling cancelled`；停 60 ms 得 `gapLastMove=60ms trackerV=0 recentV=-2215`，`fling start v=0`，惯性 0）。
  推 `main` `101835a` → `check_patches` run 38553793027 绿 → `dry_run` run 38553804454 绿 → 正式 run 38553915121 → **`v0.2.0-harmony-preview.20`**（11:19 UTC），`app.anikku.beta` versionCode 820、versionName `0.2.0-harmony.20-8932`，签名 `cf7a2adc…d829` 不变，arm64 90,185,845 B（SHA-256 前缀 `402f5ec45a18`；体积与 preview.19 相同，是对齐填充，分辨看 SHA-256 / versionCode），universal 282,182,455 B，DEX 含 `Panorama scroll trace`、`gapLastMove=`、`fling start v=`；manifest 无 ui-test。`repo` 分支 `releases.json` 20 条，第一条即此版。series 41 张（0001–0041）。正式 run 在 dry_run 结束前就触发了（等待脚本把一次 API 报错当成完成）；同一并发组里排队，等 dry_run 成功后才执行，结果无影响。同轮 Mihon 0033 → `v0.21.2-harmony-preview.7`。Animeko 没有全景瀑布流，这条日志不适用；若是触摸投递卡顿，LazyColumn 也可能受影响，等日志定性后再看。
- 2026-10-14（12:03 UTC）与 mihon-harmony 0034 同一轮：深处往回甩惯性为 0。日志否定了触摸投递猜测。根因见 §5.1 补丁 0042。本仓差异：`PanoramaMasonry.kt` 与 Mihon 逐字节相同；0041 诊断日志保留；`HarmonyLogBuffer` 是 0019；编的是 Preview；旧代码上同一条测试同样失败。
  `:presentation-core:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compilePreviewKotlin` 通过（presentation-core 55 个用例，0 失败，2 跳过；app 21 个）。干净树 `/tmp/anikku-verify42`（v0.2.0，N=21）套用成功，23 个改动文件与开发树 `cmp` 一致。开发树 `dev-0031` 提交 `334702d`。新测试与 Mihon 同一份：offset 70000，修前起速 `[5120, 5120, 5120, 0, 0, 0, 0]`，修后往回甩 -5120。
  推 `main` `535be14` → `check_patches` run 38558903734 绿 → `dry_run` run 38558928679 绿 → 正式 run 38559880393 → **`v0.2.0-harmony-preview.21`**（12:03 UTC），`app.anikku.beta` versionCode 821、versionName `0.2.0-harmony.21-8933`，签名 `cf7a2adc…d829` 不变，arm64 90,185,845 B（SHA-256 前缀 `b9643f2890ba`；体积与 preview.20 相同，是对齐填充，分辨看 SHA-256 / versionCode），universal 282,182,455 B；manifest 无 ui-test。`repo` 分支 `releases.json` 21 条，第一条即此版。series 42 张（0001–0042）。这次 dry_run 成功后才触发正式 run，等待脚本已修好。同轮 Mihon 0034 → `v0.21.2-harmony-preview.8`。Animeko 不适用（没有自写的 ScrollableState）。
- 2026-10-14（12:53 UTC）用户：「好像mihon的惯性消失问题解决了，但是为啥滑动块又很难按到了」。精确 delta 已确认修好惯性；收回热区后只剩画出来的 12 dp 拇指可按。补丁 0043（与 mihon-harmony 0035 同源）：热区恢复 32 dp + 边距，拇指本体按下即抓，旁边 20 dp 按住 120 ms 不动才抓，快甩照常滚内容。推 `main` `a7767e4ee` → `check_patches` run 38564908070 绿 → `dry_run` run 38564987874 绿 → 正式 run 38566080812 → **`v0.2.0-harmony-preview.22`**（12:53 UTC），`app.anikku.beta` versionCode 822、versionName `0.2.0-harmony.22-8934`，签名 `cf7a2adc…d829` 不变，arm64 90,185,845 B（SHA-256 前缀 `67aabb3d2aa9`）。dry_run 成功后才触发正式 run。
- 2026-10-14 用户：解锁后第一下滑不动，随后说「要不不加这个解锁后第一下不动了，好像又没有问题了」，诊断提交已撤掉，没有发版。
- 2026-10-14（13:37 UTC）用户：想记录上下滑 / 惯性时的帧率或耗时，「有时候又很丝滑」，要一个调试按钮导出脱敏日志，不依赖 IP 或 token。补丁 0044（与 mihon-harmony 0036 同源）：设置 → 高级 →「滚动性能记录（调试）」，左下角「记录」按钮经分享面板导出只含数字的文件；归档仓新增 `tools/scroll-perf-analyze/analyze.py`。推 `main` `4137fa1b9` → `check_patches` run 38570497489 绿 → `dry_run` run 38570550124 绿 → 正式 run 38572074220 → **`v0.2.0-harmony-preview.23`**（13:37 UTC），`app.anikku.beta` versionCode 823、versionName `0.2.0-harmony.23-8935`，签名 `cf7a2adc…d829` 不变，arm64 90,202,229 B（SHA-256 前缀 `5d2ea23ce55a`），DEX 含 `harmony_scroll_perf_recorder`、`privacy: no titles`。开发树 HEAD 复跑 `:presentation-core:testDebugUnitTest :app:testDebugUnitTest` 通过（presentation-core 59 个用例，0 失败，2 跳过；app 27 个）。
- 2026-10-14（13:43 UTC）`repo` 分支索引按 `created_at` 倒序（`7170c6e`，`release_index` run 38574203527）：GitHub 列表接口把 mihon-harmony preview.10 排在 6 个旧版之后，App 按版本号取最大所以不受影响，但只取第一页时新版可能被挤出。三个流水线同一改动。同时更正补丁 0043 正文里的同源编号（原写成 mihon-harmony 0036），只改提交信息，代码不变。

## 2026-10-25：紧凑导航与浏览时收起

- 顶栏普通字号采用 56dp，大字号保留 64dp；底部改用官方 64dp 最小高度的短导航组件，文字需要时可增长，保留系统安全区与至少 48dp 触控尺寸。
- 书架、更新、历史、来源/扩展页和源内容列表的标题用 Material3 `enterAlwaysScrollBehavior`，分类/筛选行仍可操作；搜索、多选、屏幕朗读时不自动收起标题。
- 底栏复用既有显示动画，只观察真实用户纵向滚动：向后累计 24dp 收起，反向 8dp 显示；横向切页、惯性与无法滚动的空/短列表不会触发隐藏，不消费位移或惯性。切换标签、选择模式复位，更多页和侧边导航保持可用。
- Mihon 0046 复用 Anikku 0046 的宽度分列算法，避免收起导航改变视口高度时换列；保留 Mihon 的 minLane 限制、局部重排与缓存。Mihon 0047 / Anikku 0048 的 `NavigationChrome.kt`、`NavigationChromeScrollTracker.kt` 及对应测试逐字节相同。
- 组件差异：Mihon 保留 NavigationSuiteScaffold，手机改用 ShortNavigationBarCompact；Anikku 用 ShortNavigationBar/ShortNavigationBarItem，隐藏未选中标签的旧偏好仍保留，投屏连接期间底栏不自动收起；Anikku 相关推荐页也接入标题收起。
- 机器检查覆盖方向阈值、边界/短列表、复位、不吞滚动/惯性以及列数不随高度变化。双应用签名构建与更新索引见归档仓现状；实际手感、字体与系统安全区由用户安装反馈。Animeko 使用独立 AniTopAppBar/多平台导航，不直接移植本次 Tachiyomi 组件。
- 依据：[华为 Pura X Max 官方比例](https://consumer.huawei.com/cn/phones/pura-x-max/specs/)、[Material3 顶栏行为](https://developer.android.com/reference/kotlin/androidx/compose/material3/TopAppBarDefaults)。不根据手机型号或物理像素写死 dp。

## 2026-10-25：整块导航收起、透明系统区域与快速恢复

- Mihon 0048 / Anikku 0049 跟进用户对 preview.13 / preview.26 的反馈：标题、分类、底栏统一使用 surface，标题滚动后也不变色；移除 MainActivity 手工底部遮罩，Android 10+ 关闭系统导航栏对比遮罩。保留时钟、状态图标和系统手势条。
- 浏览 Scaffold 用共同高度与折叠比例收起标题、顶部系统 inset、分类及源筛选行；完全收起后正文可画到透明状态栏下。底部安全 inset 仍作为列表末项滚动空间，避免最后一项被手势条遮住。普通详情/设置页不启用整块收起；搜索、多选和触摸探索仍复位并禁用自动隐藏。
- 底栏在 onPreScroll 首次反向用户拖动就恢复，不再等顶栏消费后的 8dp；仍不消费滚动或惯性。Mihon 用官方 NavigationSuiteScaffoldState.snapTo(Visible)，Anikku 显示 120ms / 隐藏 180ms，保留投屏和标签偏好。
- NavigationChrome.kt 及新增回滑/布局回归在两仓同源；布局测试只按 Compose 版本选择旧包或 v2 包的 runComposeUiTest，断言相同；布局回归检查完整收起无顶部空条以及展开恢复。版本、构建和真机状态以档案仓现状为准。
- 一手依据：[Android edge-to-edge](https://developer.android.com/develop/ui/views/layout/edge-to-edge)、[Compose Insets](https://developer.android.com/develop/ui/compose/system/insets-ui)、[Material3 顶栏滚动](https://developer.android.com/develop/ui/compose/components/app-bars)。

## 2026-10-25：同步悬浮导航与阔屏紧凑尺寸

- Mihon 0049 / Anikku 0050 跟进 preview.14 / preview.27 真机反馈：标题和分类不再各自压缩，二者在同一 topBar 容器整体平移；上下导航共用显隐状态和 140ms 动画。
- 首个真实用户向上滚动即收起，首个反向拖动即恢复；去掉隐藏24dp等待，监听不消费滚动/惯性，横向切页、惯性和短列表未消费的拖动不触发隐藏。搜索、多选、触摸探索、更多页及 Anikku 投屏的保护仍保留。
- 导航是悬浮层：Home 手机正文不再因底栏加减 padding，顶部整体平移保持测量高度；书架/分页顶部余量放进列表 contentPadding，可随正常滚动离开。收放动画不改视口或列表 padding，不替用户拖动漫画；末项保留实际导航/投屏和系统区域的滚动余量。
- 通用紧凑规则：字号比例≤1.3，窗口宽高比≥0.65或高度≤480dp时，标题48dp、底部48dp触控行；普通窗口保持56/64dp，大字号顶栏64dp并用官方底栏。分类保持48dp触控，不按设备型号写死。Mihon tablet NavigationSuite rail 保留，Anikku 投屏/标签/徽标保留。
- NavigationChrome.kt、NavigationChromeScrollTracker.kt、CompactNavigationBar.kt 及纯逻辑测试两仓一致；布局回归仅按 Compose 版本选择旧包或 v2 runComposeUiTest，按0/0.5/1确定进度验证正文边界/封面坐标不变、标题与分类距离不变、上下移动进度一致，并独立验证真实动画完成隐藏与恢复；不依赖固定80ms取样。版本和构建结果以归档现状为准。

## 2026-10-25：手势内锁定导航、滑块避让与统一留白

- Mihon 0050 / Anikku 0051 跟进 preview.15 / preview.28：轻微来回拖动不再反复收放。父 Scaffold 在 Initial 阶段只观察触摸，不消费事件；一次按住最多改变一次显隐，所有手指松开或取消后允许下一次手势切换；6dp同向位移确认意图，惯性和横向手势不触发。
- 恢复共用225ms缓出动画；隐藏随触摸速度从175ms缩至100ms，上下仍共用同一进度。保留系统动画缩放、无障碍/搜索/选择保护，正文视口和滚动padding不随动画变。
- List/Grid/Masonry快速滑块轨道与宿主内容padding取最大值，避开固定展开头部/底部安全区，去掉底部重复预留。轨道在导航收放时保持不变，短窗口不足放滑块时隐藏；Anikku独有不规则网格同步处理。
- 新的共享 browsingContentVerticalPadding 沿用窗口/字号规则：紧凑4dp、其他8dp，统一书架、浏览、Anikku相关推荐。48dp标题/分类触控与系统安全区保持；未发现重复顶部inset。Mihon相关推荐宿主不同，保留原有结构。
- 参考：Android [每次手势生命周期](https://developer.android.com/develop/ui/compose/touch-input/pointer-input/understand-gestures)、Material [175/225ms隐藏/恢复](https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/behavior/HideViewOnScrollBehavior.java)、[Headroom方向容差](https://github.com/WickyNilliams/headroom.js/blob/master/src/Headroom.js)。一次手势锁定是依据用户小红书实测反馈设计，没有声称取得小红书源码。
- 共享NavigationChrome与tracker/spacing两仓一致；回归覆盖同手势反向锁定、松手后再切换、小幅容差、真实触摸事件和正文坐标稳定。版本、构建、产物和真机状态见归档现状。

## 2026-10-26：紧凑单行导航、磨砂背景与滑块联动

- Mihon 0051 / Anikku 0052 跟进 preview.16/29：阔/矮窗口把书架分类或浏览分页放进标题行下拉选择，保留左右Pager和搜索/多选入口；普通窗口保持两行。标题触控48dp，底栏在48dp行上方增加16dp徽标空间。
- 首屏顶部留白未滑走时，导航收起进度受实际第0项位移约束，不先飞走露空条；List/Grid使用含padding区域的第0项offset，避免矮行提前失去首项。中部仍悬浮，不改正文视口/滚动padding；保留一次触摸一次显隐与225ms恢复/速度感知收起。
- 快速滑块随可见导航调整轨道，系统区/FAB额外间距分开保留；按下/拖动冻结直到松手。视觉16dp、直接命中28dp，额外侧区仍短按住抓取，不扩大整条边缘热区。首末钉0/1并实际到达；修规则网格过期范围缓存及Anikku不规则网格先返回导致高度无法初始化。
- 两款列表导航复用Haze 1.7.2（Anikku原已使用）：18dp背景模糊、深浅色半透明tint和轻噪点，正文作为source，图标文字保持清晰。非硬件加速/API<31自动用可读半透明底色；磨砂观感和性能待真机。详情MangaToolbar显式Color.Transparent，不加入磨砂、不随滚动或选择状态变色。
- NavigationChrome/BrowsingGlass/BrowsingScrollInsets/BrowsingScrollGeometry/BrowsingTabSelector/CompactNavigationBar两仓同源。回归覆盖首屏短行对齐、正文不被推拉、气泡原始坐标、分类菜单可达及系统/FAB轨道边界。Anikku独有IrregularGrid与源码Scaffold保留差异。版本/构建/签名/索引以归档现状为准。

## 2026-10-26：标题内横滑分类、底栏与刷新层级

- Mihon 0052 / Anikku 0053 跟进preview.17/30真机反馈：用户认可导航动画；阔屏保留书架/浏览标题，中间恢复14sp横滑分类与2dp选中条。分类视口独立裁剪，两端10dp渐隐，标题和右侧按钮不随分类移动；Pager、计数、搜索/选择及普通窗口两行布局保留。
- 紧凑浏览标题行48→40dp，系统WindowInsets保留，详情顶栏尺寸与始终透明规则不改；大字号沿用宽松高度。
- 底栏总内容高度64→56dp：8dp徽标余量+48dp视觉行均可点击；选中背景覆盖图标和文字，左右各4dp。徽标独立布局，10sp/12sp行高、最大99+，完整数量仍用于无障碍，五项窄窗口与1.3字号检查原始四边坐标及图标/标签居中。
- 书架/扩展/Feed默认刷新指示器原来从y=0绘制，被顶栏盖住。共享Scaffold提供窗口坐标下的可见顶栏下缘，PullRefresh据自身位置避让，并裁剪入场动画；保留更大显式padding，详情/更新等调用一起覆盖。首次测量前不画，防止首帧闪到顶栏后；不抬高整个列表或改变正文padding。
- 用户追加滑块消失太快：统一列表/网格/全景/Anikku不规则网格的停留为2.5秒，随后沿用系统淡出时长；按住保持及再次滚动重置计时不变。FastScrollerVisibility.kt两仓逐字节相同。
- 用户继续追加贴边与窄缝：屏幕左右仅1dp，网格实际封面横纵间距从约12dp收至3dp，列表上下各1.5dp；移除格内重复padding并同步全景高度合同，保留系统横向安全区、标题padding/行高与选中描边。书架/浏览/相关推荐及横向搜索封面行保持一致。
- 滑块使用独立列表兄弟节点作为Haze背景，12dp模糊/浅色高光/细轮廓；避免从包含滑块自身的祖先source采样，老系统或软件绘制回退半透明底。
- 共享组件两仓同源；Anikku自定义Scaffold/侧栏/consumed insets、独有徽标偏好/投屏和其他导航样式保留。回归覆盖横滑选择不移标题按钮、五项气泡边界、内移容器刷新避让与详情显式inset，复用原导航手势/正文稳定测试。Animeko为独立AniTopAppBar，不直接移植；版本与签名证据见归档现状。

## 2026-10-26：阅读提示、首次横屏窗口与列表末尾导航

- Mihon 0053：原“单页式”等模式提示在阅读器入场前通过系统Toast独立窗口显示；用户报告进入章节与旋转时全屏闪烁。本版改为现有Compose阅读器窗口内限宽280dp/限高96dp提示，2秒消失，暂停/销毁清除，保留模式提示偏好与手动切换提示，不拦截触摸。代码已避开系统提示窗口，平台闪屏未真机复现；Anikku无此ReaderActivity。
- 两仓0054：用户明确黑边发生在书架/浏览，路径为杀后台→外屏竖屏启动→首次横屏。主窗口在内容挂载前应用edge-to-edge/cutout策略，实际窗口bounds变化后合并请求新Insets，onResume协调、onDestroy移除监听；不再只依赖主题/状态条改变时的一次Compose effect，不移除必要的内容安全区。共享HarmonyWindowInsets.kt字节一致，真机仍需按原路径验证。Anikku旧Compose测试API使用legacy入口，修正候选40220389336编译测试时发现的v2入口不兼容；生产Kotlin当轮已编译。
- 两仓0055：当前活动List/Grid/Masonry绑定末尾真实剩余滚动距离，最后一段bottom spacer把上下悬浮导航共同带回。触底时将背后动画落定为可见并锁定该手势；即使到端点再开新手势继续推、同指回拉也不藏。短列表/未知布局/离屏Pager/reverseLayout分别处理，正文视口和padding不随动画改变。
- 本地13项方向/几何测试通过；UI回归进一步检查真实列表到底与离开、上下对齐及正文不动。完整构建和真机结果以归档现状为准；已有动画获用户认可，未修改中部正常收放时序。

- 0056修正初始化reset与首次布局注册的竞争：reset不再清空活动列表绑定，由observer离屏/销毁负责释放；布局结束同步尾端状态，直接拖滑块跳底也能联显。Mihon40222400100暴露该路径，Anikku同源预防。气泡边界回归保留四边/居中检查，允许在图标上半角正常重叠，替换无设计依据的固定6dp字体估值。
- 后续运行诊断确认计数Text可能换行成高气泡：0056把Home计数限制单行、不换行；回归使用同样的99+单行文字，保留不遮图标中心断言。
- 补充更正：LEGACY软件测试中徽标坐标位于图标右侧，两者X区间不相交，原先仅比较Y误判遮挡；现改为二维相交合同（横向相交才约束不能越过图标中心），四边/居中/高度检查保留。单行计数策略保留。

## 2026-10-26：历史瀑布卡片与更多页固定磨砂

- 0057：用户要求先发布preview.18/31，再改此批。历史用单个FastScrollPanoramaMasonry承载按时间排序的数据，日期FullLine、卡片SingleLane/Measure；正文/封面点详情，继续阅读或播放独立按钮，保留时间、章集、收藏、删除。外边1dp、行列3dp，至少160dp卡宽；Anikku全景复用Tiered规则：网格宽≥600dp时最小卡宽240dp，否则160dp，保留长按多选、筛选、进度、未读点和灰显。
- Anikku按进入页面时的id形状快照排版，优先既有形状缓存，启用全景的未知封面用宽占位；后续加载只学习比例，下次进入采用，避免逐图重排已有卡片。数据层、日期生成和继续下章逻辑保留。
- 两仓共享PinnedBrowsingGlass：更多页内容作为独立Haze source，给Home底栏提供背景，系统状态栏单独磨砂层；导航由页面生命周期pin为可见，离开释放。仅更多页应用，不改变详情顶栏透明规则；保留API/软件半透明回退。
- 验证使用必要格式检查、补丁完整tree复现与现有正式构建/回归；卡片视觉、触控与磨砂帧率由用户安装反馈。Animeko结构独立且用户指定两款，不直接移植。

## 2026-10-26：手动检查更新强制刷新

- 用户明确Mihon手动检查仍找不到新版，当前r8227(0b7915655)经旧APK确认是preview.18，而服务端已发布preview.19（r8228/ef65a8f3c）。版本元组比较正常；定位到forceCheck虽到达domain，ReleaseServiceImpl却未向HTTP传递，仍用默认max-age=10min和磁盘缓存。真实手机缓存响应不可见，不能把症状归因当作真机复现。
- 0058新增两仓字节一致ReleaseCheckRequest：自动检查原GET不变；手动请求FORCE_NETWORK/no-cache，并追加_harmony_check时间戳改变缓存key，保留已有查询参数。mirror、API回退及Anikku单条latest入口均传forceCheck；保持原超时/取消/失败提示，不通过清除全应用缓存来解决。
- 真实OkHttp磁盘缓存回归：fresh旧响应下自动命中缓存，手动走网络获得新JSON；验证请求no-cache/时间戳及per_page保留。用真实helper加最小GET适配在临时JVM工程跑2项通过（20秒），正式CI再编译。旧已安装包仍可能需等旧缓存过期或覆盖升级一次；安装本修复后才改变后续手动检查。
- Animeko使用独立Ktor HarmonyForkUpdates，也读取raw镜像，但无该forceCheck丢失路径；其CDN/客户端时效需单独证据后适配，本轮不直接移植。版本/签名/更新索引以归档现状为准。

## 2026-10-26：历史长列表回归修复、更新同构与窗口恢复

- 用户安装19/32后反馈历史多记录卡死、详情返回闪退、卡片过宽且无显示选择；定位0057对每条卡片使用PanoramaCellHeight.Measure导致整份列表在主线程compose/measure。0059改原生LazyVerticalStaggeredGrid，只组合视口，日期FullLine，history-id/chapter-id稳定键，原生Saver恢复位置；不截断历史、不禁用封面。真实返回闪退无手机stack，删除旧自定义测量/可变hashCode恢复路径并做保存恢复回归，仍待装包确认。
- 历史与更新共用TimelineGrid/Card/Display：标题叠封面；历史下方时间+继续/收藏/删除一行，已收藏保留禁用图标；更新保留时间/继续/下载、已读/书签/番外标志、多选、Anikku分组展开和滑动动作。三模式（紧凑、全景、列表）及自动/2–6列分别持久化，自动密度参考书架最小宽度规则（Anikku固定128dp提高至动作所需140dp），窄窗口将手动列数限制到卡片至少140dp，展开后使用原偏好。详情与继续入口分开。
- 封面比例只对可见卡片读取、随item保存；书架紧凑模式右侧3动作占位48→40dp，24dp图标不变。历史/更新新增原生瀑布滑块复用既有玻璃/手势，进度按条目估算，不测量全部封面。
- Window策略在AndroidX edge-to-edge后重施cutout与透明栏，在resize/Resume/focus恢复刷新；导航visible持久化、初始effect不再无条件reset，实际tab/category变化仍reset，尺寸/字号变化结束旧手势并刷新冻结轨道。未声称卓易通强制letterbox已真机消失。Animeko独立Compose Multiplatform与更新/历史结构，不直接移植。
- 必要检查：轻量SpotlessApply/Check、导航纯逻辑测试；CI新增TimelineGridTest验证10,000条只compose视口、远跳、详情移除/恢复、折叠宽度变化、记录大幅删减。正式CI同时编译签名。此前cache-only20/33两次构建已取消，未发布，0058手动更新缓存修复随本轮一起交付。发布/签名/run/索引以归档现状为准。

- 后续0060/0061：旧筛选的全景开关写入同一Timeline mode；全景文案使用KMR。首次正式编译40228486744的2项Timeline UI回归通过，但app编译暴露An无Mihon的autoColumnMinWidth，改用本仓固定最小卡宽规则后重编译。

## 2026-10-26：时间线全景与书架跨列对齐

- 用户反馈21前/34前历史全景三列等宽、横封面无法正常放大，外屏时间和动作显示不全。前版原生Staggered仅SingleLane/FullLine，没有书架的双列卡片，是确切差异。全景改用书架的panoramaAutoColumns/panoramaCoverSpan和主导形状判定；紧凑/列表继续原生懒布局。主导横封面时使用宽列；竖图主导的混排允许横图跨两列（沿既有书架规则，非按设备型号写死）。
- 不恢复旧的逐条Measure：新增PanoramaCellHeight.TimelineCover，直接按宽度/封面比+36dp footer计算高度；日期行按字号+padding计算。只组合视口卡片/日期，稳定history-id/chapter-id及锚点Saver保留；封面band本页固定、主导模式变化刷新，避免图片逐张到达挤动。最小单列140dp并计入字体缩放，手动列数同样受可读宽度约束。
- 同源TimelineTime强制Locale.ROOT/DecimalStyle.STANDARD的HH:mm纯ASCII数字；History/Updates共用36dp footer，28×36dp动作、18dp图标，时间最少44dp。已收藏实心心形且保留防重复收藏状态。Anikku下载文件大小移到副标题，保留原显示偏好/异步获取/下载操作，避免独立大小文字挤满操作行。
- 检查：时间locale回归覆盖美式12小时环境、阿拉伯locale、午夜/下午/null；Compose新增全景双列宽度、10,000条含日期只组合视口、远跳、详情保存恢复/宽度变化/记录缩短。不扩大到全应用视觉验收；外屏观感仍由用户安装反馈。Animeko独立历史/布局，不直接移植此Tachiyomi规则。版本/运行/签名/索引以归档现状为准。

## 2026-10-26：正文横屏侧边安全区与分类选中动画

- 用户截图中上下导航背景已经铺满，只有书架正文左侧留出约系统状态栏宽的黑边。根因是内层浏览Scaffold默认使用系统安全区的Horizontal部分，再经LibraryContent的start/end padding整体缩进；此前只重设窗口cutout策略不足以消除此正文边距。
- 浏览Scaffold默认正文insets统一为vertical safe区域 + horizontal navigationBars；图片可延伸至侧边摄像头区域，侧面真实系统导航按钮仍留空间。标题/工具栏使用自身安全区，普通详情及显式传入insets不改。Mihon/Anikku分别保留material3包装与自定义Scaffold的实现。新增回归覆盖竖→左横→右横→竖、底部安全区、侧边导航按钮和普通详情显式边距。此为代码几何验证，Pura真机效果待安装反馈。
- 分类选中条从每个tab条件创建，改为单一绘制的2dp选中条；250ms FastOutSlowIn动画穿过各tab真实位置/宽度，滚动偏移直接读取，保留RTL、边缘渐隐和系统动画缩放。新增中途位置/宽度、滚动偏移和未测量lazy tab回归。
- Anikku首次候选编译发现Shaped缺少Mihon已有的minLane参数，补齐可选可读宽度下限，默认104dp保持旧书架行为。先前候选未发布，已将上述修复一并纳入本版；版本/构建结果见归档现状。

## 2026-11-07：快速上滑与悬浮光感胶囊导航

- 用户确认前版总体不错，新增要求快速上滑也可收起、连续快甩不意外弹出，保留此前同一次按住最多切换一次。原tracker只看手指拖动，短促上滑消费不足6dp后进入fling会漏收起；endGesture还会丢掉该手势的选择结果。现在松手仍保留选择结果，onPreFling仅在实际向上消费过且纵向速度≥600dp/s时补齐收起，禁止惯性推翻本手势已做的显示选择；所有位移和速度仍返回0消费。
- 新手势在Initial阶段接住尚未结束的上行fling时，仅这次手势的反向恢复容差6→12dp，抵抗接触抖动；正常静止状态仍6dp，刻意下拉仍能恢复，完成切换后同手势反向仍锁定。搜索/选择/触摸探索/更多/投屏保护及首末尾随内容带出规则保留。
- 用户给小红书深浅色截图并要求胶囊、边距、光效和动态拖拽。新增共享NavigationCapsule：左右16dp，内容内侧6dp、顶部4dp、系统手势区上方8dp，宽屏上限640dp居中；56dp紧凑/64dp常规/大字72dp行。只在胶囊采样一次原有Haze玻璃，透明区域不再铺整片底色，图标/标签/徽标原样保留；更新计数仍有独立8dp空间，底部实际测量高度进入列表尾padding。
- 选中透镜弹簧位移、途经时轻微延展、切换时局部高光；横拖跟手预览、松手仅提交最终tab，取消回弹；点击/重复点当前页仍走原导航操作。支持RTL、深浅色与系统动画倍率，无常驻循环动画。Anikku保留启用tab筛选/标签偏好/投屏mini controller；Mihon保留侧栏，横屏黑条及分类动画既有修复继续生效。
- 参考华为官方沉浸光感组件适配与功耗建议，采用局部悬浮材质和短暂交互反馈：本项目是Android Compose APK实现，并非直接调用ArkUI系统材质。官方：https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-immersive-light-sense-component-adaptation/ ；https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-immersive-light-sense-constraints/ 。Animeko使用独立AniTopAppBar，未运行本tracker/胶囊，不直接移植。
- 检查：真实tracker的13项JVM回归通过；正式CI继续跑NavigationChrome系列，新增短上滑/密度/连续快甩/取消/触底与锁定、真实快速触摸、深浅色及320/432/939dp边距与徽标、点击/拖拽提交/取消。最终构建、签名和版本索引以归档现状为准，Pura真机观感由用户安装反馈。

## 2026-11-07：纯文字玻璃胶囊、三边等距与双向快甩

- 用户反馈22/35不够玻璃，强调要参考真实沉浸光感组件表现而非单调透明度；要求胶囊只有居中文字、无选中背景框，离屏幕底部更近且左/右/下等距，底部弧线协调。继续追问后确认：往前、往后两个方向的快速甩动都要收起。前版只补负向释放是确切遗漏。
- 参考华为官方沉浸材质视效和FAQ的薄材质折射/光感/反色说明；另读Haze1.7.2材质说明与Robolectric Native RuntimeShader实现。新胶囊背景单独使用API33+AGSL：对实际Haze采样背景按圆角距离场偏移采样形成边缘折射，带方向性Fresnel明暗；上层文字单独绘制、无折射。单次内容采样/模糊，不修改阅读器或播放器。31/32保留模糊与光边，低版本/无硬件加速只保留薄色罩，API/驱动不支持shader时安全回退并记录日志；这是Android视觉实现，不声称调用ArkUI系统材质。
- 胶囊薄材质：8dp模糊、dark0.18/light0.14色罩、fallback0.24，按应用surface亮度判断主题；旧非胶囊顶栏参数保留。外轮廓渐变高光、触摸点宽域光斑与轻微按压形变，停止操作后回落。完全去掉内部选中框/透镜/默认选中底色；不再用每项背景承载状态。
- 胶囊内纯16sp文字：各项严格水平/垂直居中，选中靠字重、轻微缩放和明暗变化，角标不挤偏标题；API29+Difference字色响应实际玻璃底色，保留a11y文字/选中语义及徽标计数。Floating模式始终显示标签；Anikku原标签偏好仍作用于其他导航形态。48dp紧凑/52dp常规/64dp大字触区，点击/重选/横拖预览/松手提交/取消保留。
- 外边距统一gap=max(8dp,真实底部系统inset)，左/右/下只应用这一个gap，移除640dp宽度上限和inset外再叠8dp的旧做法。API31+若报告屏幕底角半径，使用扣除gap后的内轮廓半径并限制到胶囊半高；未报告则对称半高圆角，不硬编码Pura参数。安全区只计一次，实测总高度仍进入列表尾部留白，横屏cutout和更多固定规则保留。
- 快甩两个方向都优先收起：Initial读取瞬时位移速度并结合VelocityTracker，避免首个样本0速度误展开；Post仅在真实纵向消费后快移收起，Pre抑制快速回翻的错误展开，释放时双向快甩同样收起。普通慢拖仍可恢复，同一按住内一旦切换仍锁定；明确快释放时手指已松开可收起。首尾跟随、顶部刷新、短列表、横滑、搜索/选择/触摸探索/更多/投屏保护及0消费保留。
- 检查：15项真实tracker JVM和格式通过；更新真实LazyColumn触摸用例覆盖双向快甩/慢拖，新增实际PanoramaMasonry快甩；胶囊两主题/三宽度三边等距、纯文字/居中/无图标、角标/点击拖拽取消回归；Native Skia编译并执行实际AGSL，验证边缘背景采样偏移而中心内容保留。最终结果/版本/签名/索引见归档现状；设备光学观感仍需安装反馈。
- 官方参考：https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-immersive-light-sense-common-capability/ ；https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-immersive-light-sense-faq/ 。Animeko为独立导航/渲染架构，本轮不直接移植。

- 首次CI实际抓到3处：Native Skia只认旧sample(shader, point)写法；中心测试误把整数权重分配当成理想小数网格（1.4px差异）；惯性完成后速度残留使直接UserInput恢复被当成快滑。后续兼容补丁优先标准.eval并尝试等价旧语法，Native像素验证不跳过；文字以真实可点击cell中心核验；完成fling只在没有新按住手势时清速度，避免旧惯性取消覆盖新手势速度。未发布失败候选。

- 第二轮手势/居中/三边等距全部通过，Native着色器已编译，但Android BaseCanvas默认拒绝在位图画布使用RuntimeShader；仅测试Canvas显式启用其硬件特性光栅许可以执行真实Skia内核像素检查，生产的SDK/硬件判断不改。文字反差绘制后再去饱和，保持中性黑白灰而非封面补色。

- 第三轮原生像素已执行但中心颜色不符；查Robolectric4.16.1的ShadowNativeRuntimeShader确认primitive float uniform重载是no-op，而数组重载真实实现，故尺寸/半径为0。改用平台等价的float[]重载（Java API是数组而非vararg），中心纹理改为平坦红区排除透镜微缩对条纹边界插值的干扰；继续严格要求中心红色与边缘跨到蓝条，未放宽为仅编译检查。

## 2026-11-07：降低收起敏感度，实心小字与手势条留白

- 用户反馈23/36还未很快就收起、胶囊靠边、字体透明带描边且偏大。普通上滑收起的消费距离6→18dp，快甩阈值600→1400dp/s；只有达到快甩区间才加速动画，仍保留双向真正快甩收起、普通慢拖恢复、同次按住锁定与首尾保护，不消费内容位移/惯性。
- 文字替换为标准Material Text，14sp/18sp行高；删除Difference/Saturation混合、描边与文字缩放。选中用实心onSurface/SemiBold，其他用实心onSurfaceVariant/Medium，角标不挤偏居中标签。背景玻璃折射、按压光效和路由不改。
- 新留白目标为胶囊底边→系统手势短横条上缘≈该上缘→屏幕底边，左右同后一距离；不再要求到物理屏幕的三边总距离相同。Android仅报告导航避让区，没有短横条真实像素矩形，采用max(12dp,底部inset/2)作为光学距离估算，左右各一份、底部两份，不再额外叠加inset；总底距仍不小于系统避让区。不能把布局合同通过当成真实短横条等距，Pura实际对齐待用户截图反馈。
- 两款共享文件保持逐字节一致；16项tracker本地通过，已调整原有真实胶囊几何与连接动画测试，正式CI继续覆盖真实列表/全景快甩及玻璃内核。Animeko独立导航无本tracker/胶囊，不直接移植。发布结果以档案现状为准。

## 2026-11-07：按截图纠正胶囊留白与圆角，选中对比和防点穿

- 用户给Pura X Max外屏截图并指出左右与底部到屏幕的间距应一致、底角应对应、底距稍远；另报选中不明显、偶发点穿和玻璃不足。截图可见位置近似左右33px/底部66px（人工估算，未取得原始图片文件做像素提取），与旧12dp/24dp、假设2.75density相符。新目标三边统一约55px，仅作为截图校准样例，不在运行时代码硬编码机型/分辨率。
- 公共几何函数：统一margin=max(20dp,系统底部保留区－最多4dp光学调整)，仅手势模式松弛；tappableElement非零的按键导航保留完整可交互区。相比截图样例底距66→55px，侧距33→55px。实际手势条上缘不可由Android API精确读取，不再用“底部两份”冒充三边等距；图示/几何合同不等于真机手势安全和光学通过。
- 底角优先RoundedCorner逐侧半径，再读系统rounded_corner_radius_bottom/rounded_corner_radius；缺失用通用40dp屏幕圆角假设。内轮廓半径Rscreen－margin，分别适配左右；允许下角大于半高，上角自动避让，避免强制pill半高破坏同心。极端半径仍受高度限制。截图不含物理角遮罩，不能声称测出了Pura真实屏幕R。Shader改为四角几何并保留旧Skia语法/数组uniform回退。
- 整块可见玻璃由Initial阶段统一拥有DOWN到UP，消费触摸，文字间隙/两端内padding也路由到最近tab；水平拖动仅松手提交，取消/多指/竖拖不选中，胶囊外边距仍可操作正文。子tab保留键盘/读屏selectable语义，防止父子重复点击。新增真实覆盖层点击计数回归及既有拖动取消回归。
- 选中使用实心主题primary/Bold，未选中为预先合成的实心弱字色/Medium，保持14sp且无文字描边/混合/选中框。背景改为4dp薄模糊、0.10色罩；加宽弯曲采样/方向性Fresnel区与内反射，降低外白线强度，用透射亮暗和短暂按压光斑表现厚度；停驻无循环动画。
- 本地格式与19项纯tracker/实际几何通过；正式CI验证真实点击穿透/外边距、两主题选中文字、三边等距/角标、真实列表与全景及Native Skia折射像素。预览是按截图/规格比例的组件示意，不是APK真机实拍；签名/版本/更新索引与设备待验见归档现状。Animeko没有该tracker/胶囊，不直接移植。

- 首次候选两款均只有旧拖动计数断言失败：初始performClick现经统一surface onSelect计数为1，旧断言假定0；几何、真实防点穿、选中对比及Native着色器像素都通过。测试改为记录拖动前基准，继续严格要求按住时不新增、松手只新增1次、取消不新增，未跳过/减弱交互检查。失败候选未发布；正式run见档案。

## 2026-11-07：隐藏玻璃采样优化、光感尾迹、对称圆角与清晰文字

- 胶囊上一批先按用户要求发布Mihon25/Anikku38。用户随后提供Mihon24的11秒性能日志：459×672dp、density2.75、1264×1848@90Hz；惯性大段约87–88fps，仍有24.34ms绘制帧、新单元12.96ms/首批17.04ms的布局尖峰及约22.5ms回调间隔。记录不足以证明所有“特别卡”的原因，不把它当成新版实测。
- 查Haze1.7.2 HazeSourceNode.draw，源无论效果是否已被裁出屏幕都会record完整图层。新增派生可见性边界，完全隐藏后同时摘掉source/effect，滑出动画期间、触底带回、恢复首帧和更多固定场景仍启用；布尔派生避免每个滚动/动画数值引发重组。新日志对比仍需用户真机闭环，未声称定量帧率提升。
- 用户要求上下圆弧一致，取消25版上下不同R；每侧top=bottom=min(max(Rscreen−gap,0),height/2)。正常可容纳的R仍同心，极端R以对称和高度约束为先，不擅自增高导航。55px截图示例三边留白不改。
- 手指中心改为真实x/y，宽晕保留2.8倍行高、亮心0.42，外圈快速衰减为0.065/0.012并渐隐；不松手时亮心保持，松手不跳回标签中心。快速短点按补足峰值，80ms按入、70ms补峰/40ms停驻/320ms淡出，同一FastOutSlowIn曲线族同时控制形变；新按住取消旧淡出任务，无常驻动画。
- 用户明确胶囊所有项目都不要重复选择快捷：当前项tap/语义激活/横拖回当前项仅反馈，不触发LibraryTab设置或其他onReselect。Home胶囊回调与子标签均保护，非胶囊导航原处理不扩改。
- 为文字压住明暗封面，薄玻璃10dp模糊、dark0.18/light0.22色罩；暗色未选字预合成亮度提高，字形仍不透明Fill并加柔和衬影，不恢复旧描边/反差混合或选中框。文字与玻璃各层独立；已保留前版主题强调色/字重区分、完整防点穿与点击/拖动/取消。
- 本地Spotless与19项tracker/几何通过；正式CI新增隐藏采样启停边界、短点按峰值/慢淡出/新按住取消旧尾迹、重复选择无快捷与对称圆角回归。两款共享六份生产文件逐字节一致；Animeko无此自动隐藏Haze链，不直接移植。正式构建/版本/签名/索引见归档现状。

## 2026-11-07：去掉线圈边缘，轻玻璃与更亮按压中心

- 用户反馈字略大、玻璃又偏糊、边缘像一圈线，要求再对照此前小红书截图及加强中心亮度。根因明确有两道闭合Stroke和shader整圈最低亮度，叠成明显描边。删除两道闭合路径，取消全方向rim提亮，改为有方向的折射反光与局部柔反射；不是声称复现了小红书私有材质。
- 仅胶囊字号14→13.5sp，字影2→1.5dp；薄玻璃模糊10→7dp，保留对比色罩/实心字及选择色。接触亮心0.42→0.62、近圈0.26→0.34，远圈0.065/0.012与2.8h半径和时序不改。此前上下对称/三边留白/防点穿/无重选快捷/隐藏停止采样均保留。
- 本地Spotless通过；未改变tracker/几何/时序测试输入，复用上一批19项纯JVM证据，不新增参数镜像测试。正式构建继续覆盖Native shader像素和现有交互、文字、布局回归。两款共享四份文件逐字节一致；Animeko无此材质/胶囊，不直接移植。真实玻璃观感仍由用户安装反馈，版本及核验见档案现状。

## 2026-11-07：滑块采样启停与全景空闲预加载

- 用户preview.27新日志仍感轻卡：恢复书架40.68ms帧中全景measure19.77ms/15新卡，惯性另有21.52ms绘制尖峰。新增可见性派生门控：右侧滑块完全透明或不允许时停止独立Haze source/effect；正常显示、按住及原淡出时长保留。Anikku额外的不规则网格入口同修。
- 全景当前measure/place只处理与视口相交的卡片，屏幕外前后半屏不再同步组合/测量/放置。只向前进方向提交最多一行邻近卡片到Compose自带预加载调度；布局/键/方向窗口变化取消旧请求，销毁释放。可视卡片始终同步保证完整，不跳过必须的布局；复杂度与真实长帧收益待新包真机数据。
- 新增纯数量与inclusive CPU阶段记录源：导航/滑块活跃源数、源绘制、布局规划/卡片测量、可见卡片及预加载请求数。额外计时只在记录器enabled时启用，不记录书名/URL。六份共享helper逐字节一致，主网格和滑块保留两应用已有差异。Animeko不直接移植此Tachiyomi组件。
- Anikku同步公共性能优化与回归，保留现有格式1记录器；本次用户Mihon复现所需的格式4和封面/玻璃A/B菜单先留在Mihon，不扩大移植既有复杂诊断。共享源码计时默认关闭。签名构建/回归与真机状态见私有归档现状。

- 0077只适配测试入口：Anikku的Compose BOM 2026.02没有Mihon新版v2测试包，改用其现有runComposeUiTest导入，保持断言与生产代码不变。首次候选止于该测试编译，未发布。

- 0078只更新旧惯性回归的坐标合同：28dp抓取带内20dp应抓住，30dp属于外侧hold-only带，快速甩动应保留惯性；中心/40dp及6dp断言保留。未缩小用户要求的触控区。UI测试先通过再开始APK组装，失败报告扩大到全部实际执行的单测。

## 2026-11-08：窗口捕获资源生命周期、轻量记录与更亮光心

- 用户确认重开恢复丝滑，但从不打开记录也会在折叠/展开后变卡；不能仅归因于日志。Haze 1.7.2尺寸更新保留捕获层，新封装仅在窗口尺寸/密度/宿主变化时通过其公开SourceNode生命周期释放旧层并重建，保留内容组合和滚动位置。导航与滑块同修；这属于针对可疑资源状态的防御修复，未宣称已证实折叠卡顿唯一根因。
- 焦点与绘制监听跟踪原始/迁移后的ViewTreeObserver，重新挂接去重，销毁/停止清理；停止发生在draw分发中则立即阻止交付、延后删除，使用主线程Handler而不依赖旧View重挂接。记录绑定和采样按代次隔离，旧Activity finally不能关闭新窗口记录。低频日志仅记窗口安装/尺寸/销毁及捕获重建，无作品内容。
- 默认轻量记录只观察真实View绘制，2秒普通优先级基础采样，不注册FrameMetrics、不持续请求Choreographer、不遍历线程CPU；关闭移除回调和队列。导出注明draw callback不等于实际呈现FPS，GPU/TOTAL不可用。新增停止/重启/分发中停止/窗口挂接迁移测试及三次尺寸变化释放旧层且保留列表状态测试，沿用已有NavigationChrome CI选择器。
- 胶囊亮心0.62→0.88，增加0.06半径处0.82及0.18处0.50的亮区，再向外衰减；2.8h总半径、淡入淡出/跟手形变、字号、对称圆角/留白和防点穿均保留。不新增参数镜像测试，实际光感由安装反馈。
- Anikku格式2仅轻量view_draw；保留本应用简洁报告模型，不扩移Mihon详细采样/A-B菜单。CI在已有app:testPreviewUnitTest目标加入HarmonyFramePerfTest筛选，不增加另一套App构建变体。公共生产helper/窗口工具和两份生命周期测试逐字节一致。
- Animeko使用独立导航/玻璃实现，无此Tachiyomi记录器或窗口工具，不直接移植；不能据此排除其独立窗口性能问题。签名、版本/hash/更新索引与真机待验以私有归档现状为准。

- 0080只补真实绘制测试步骤：Robolectric的layout idle不保证draw，首次contentLayer仍null。每次先capture实际root再断言分配/释放，保留全部旧layer清理、新area唯一、内容身份与滚动位置检查；生产代码不变。首次候选止于此测试，未发布。

- 0081仅修Anikku旧Compose在Robolectric等待屏幕重绘的截图超时：从当前composition的真实GraphicsContext创建GraphicsLayer交给Haze节点，验证更新时旧area清空且旧layer.isReleased，继续检查新源唯一、内容和滚动锚点不变。无需PixelCopy；公共生产代码与DrawObserver测试仍和Mihon相同，窗口测试因框架差异采用等价资源合同，不再声称两测试文件全相同。第二候选未发布。

- 0082仅改夹具API：Haze 1.7.2 area.contentLayer是public getter/internal setter，改用其公开的单area兼容state.contentLayer setter；不用反射，保留真实GraphicsLayer释放断言。第三候选39秒止于测试编译，未发布。

## 2026-11-08：折叠窗口连续性、提交诊断与按压光感

- 用户29反馈开录冷重启仍丝滑，但展开/折回后持续变卡。011952轻量日志确认两次Activity销毁/重建，前后惯性draw回调约89Hz；013940详细日志22秒1277帧，切换首段116.28ms（delay95.65/GPU2.69ms），拖动/惯性deadline jank0。内部帧/回调稳定不能证明卓易通宿主呈现丝滑，未断言唯一根因。
- 仅MainActivity处理orientation/screenSize/smallestScreenSize/screenLayout，避免尺寸切换整页重建。窗口监听发布live Configuration，Main Compose Provider每次重算原平板模式并跟随偏好，不硬编码Pura型号；prepareTabletUiContext仅覆盖smallest断点，不再复制整份尺寸/方向配置而冻结资源。语言/密度/夜间等未声明变更仍可系统重建；阅读/播放Activity策略不变。主界面重建/配置/attach/bounds低频事件可由日志区分。
- 轻量模式在真实draw上最多每500ms注册一个frame commit callback，未回报只保留一个pending，既不自续vsync也不注册FrameMetrics；2秒汇总请求/提交数、draw到提交回调耗时/最大值、pending时长/错误数。停止解绑且迟到回调无效，持有View/VTO为弱引用，无新采样线程。提交不等于GPU完成或屏幕呈现；若仍卡，可进一步定位宿主链而非用回调率反驳体感。
- 胶囊删除短按强行补峰和固定峰值停驻。进度260ms满程、升降按剩余距离同比计时，亮度smoothstep，松手从当前值退下、再按从当前续；无常驻帧。取消旧高亮平台/骤降，缓存65点Gaussian双尺度渐变，3.6h半径向外连续减弱。实际xy、选中反射、字/布局/边距/对称圆角/防点穿/无重选快捷保留，不增加模糊通道，动画只改draw alpha。
- 更新真实组件时钟测试：按住长短对应不同峰值、松手不再上升、反复打断/最终归零及空间连续衰减；新增提交采样的单pending/节流、停止及迟到回调、无硬件三个状态测试。沿用两款原有NavigationChrome选择器，不加另一App构建变体。公共4份core生产文件、窗口工具及两份新测逐字节一致；应用入口/平板策略因DI和Anikku TV保留差异。
- Anikku格式3轻量，保留Injekt/TV平板策略，不扩移Mihon详细模式/A-B；继续在已有app:testPreviewUnitTest检查报告模型。
- 参考官方Android配置连续性与ViewTreeObserver提交回调文档、华为interactive/lightEffect原则；本地260ms/smoothstep/Gaussian是依用户需求选择，非声称原生SDK私有曲线。APK Manifest四个配置标记、版本/完整签名/hash/公开更新索引及真机反馈见归档。Animeko没有本Tachiyomi入口/胶囊/采集器，不直接移植。

## 2026-11-10：自适应导航共用内容，保留折叠前后的列表实例

- 用户提供Mihon30的11-09 11:12:39轻量24秒日志，未附本次体感说明。一个Activity owner贯穿两次配置变化，43次采样提交全部返回、错误0，说明上版窗口连续性生效；这不代表屏幕实际呈现已经通过。新证据是列表g1离开offset36038后g2从0进入，折回g2离开21254后g3也从0进入。
- HomeScreen的侧栏和底部导航分别调用TabContent，切换分支仍会重建整个标签内容。新增共享rememberNavigationContent：按TabNavigator owner缓存一份movableContent，回调用rememberUpdatedState接收最新值；两个宿主移动同一份内容，不改变原导航样式、平板策略、手势或材质。不同导航owner仍创建新内容，避免跨导航实例保留旧状态。与Mihon 0079同源。
- 新增真实Compose回归：普通Box与SubcomposeLayout导航宿主往返6次，内部remember的LazyListState/内容identity不变，滚动37项+9px、挂载1/销毁0；最新内容与LocalBrowsingBottomPadding同时更新。另验导航owner变化会重置并销毁旧内容。两份共享文件逐字节一致，沿用NavigationChrome CI选择器，无截图或额外App构建变体。
- 正常滑动大段回调仍约89Hz；138.76ms是切换附近采样的draw到提交回调延迟，非GPU完成/屏幕呈现。冷启有46.22ms布局与171.62ms采样提交峰值；idle的1200ms空档不能直接当卡死。本轮修已证实的内容生命周期缺陷，持续体感卡仍等用户反馈，不追加无依据的低层渲染修改。日志格式/采样成本保持Mi6、An3。
- Animeko使用独立导航、无本Voyager HomeScreen双分支，不直接移植此helper；没有据此排除其独立折叠性能问题。构建/签名/版本/hash/公开更新索引见私有归档现状。

## 2026-11-10：惯性减速末段诊断

- 用户明确卡感集中在松手后惯性快停下的阶段：冷启动两种屏幕均顺滑，折叠/展开后曾持续变卡；随后玻璃仍开着、不曾切开关就自行恢复，不能据此归因玻璃。31日志同一window/grid跨两次切换，最后提交119/119；整段惯性p90从外屏11.32–11.64ms变成展开11.76–12.01ms、折回11.79–11.96ms，但不能将回调率当实际呈现或18.75ms单点当所有慢尾原因。
- 0085与Mihon 0080同源：轻量/详细记录均追加独立版本1尾段。保留前4次作为基线及最近12次，每次各64步与grid draw，记录原始请求/消费、小数offset、实际布局整数位置、视口与inclusive CPU draw wall time；速度只从delta/dt推算，非物理模型瞬时速度。grid draw可来自捕获层，不是屏幕呈现/GPU完成。
- 固定容量原始数组，无逐帧字符串或新增帧驱动，不改变原fling的速度、消费和返回剩余速度。导出线程格式化；停止清空，旧session token不会写进新记录。原主报告Mi6/An3与默认轻量保留，新尾段独立version1。
- 六个定向回归覆盖关闭/重开与旧回调、环形保留顺序、保留基线、结束后最后draw而不混静止空档、小数/整数/CPU耗时、快照隔离与实际FlingBehavior委托。仍需真机正常→展开→折回各两次快甩到自然停下，约20–30秒导出；此版用于定位尾段，未声称持续卡已修复。Animeko没有本自建PanoramaMasonry/TracedFlingBehavior，不直接移植。

## 2026-11-10：惯性帧时间停滞保护

- 用户确认32新日志展开前顺滑、切换后减速尾段变卡。保留样本内，原始请求delta为0从前段3/256升至展开91/512、折回56/256；消费与请求相同，不是父滚动吃掉；0步后又有非零/较大步。不能只看约90Hz回调就判流畅，位置在动画输出阶段已停顿。
- 实读AndroidX Compose BOM2026.10.00对应foundation/animation 1.13.0-beta01源码：DefaultFlingBehavior用AnimationState.animateDecay，delta=value-lastValue，SplineBasedFloatDecayAnimationSpec按毫秒playTime取位置。因此重复/被clamp为1ns推进的帧时间会产生位移平台。0086与Mihon 0081共用FlingFrameClock：健康帧原样；时间倒退/重复，或实际间隔≥4ms但帧时间推进<1ms时，本次惯性以故障前一帧锚定单调到达时间，直到结束。无新增帧源、不改曲线/原速度/边界消费/取消/剩余速度，下一次惯性重新判断，虚拟测试时钟不按真实时速运行。
- 四项真实runtime JVM时钟测试已本地24秒通过：健康60/90/120与加速虚拟时钟原值、重复/1ns钳制、实际回调停顿、作用域恢复与取消。新增真实默认spline故障复现/修复回归，并验证实际Masonry滚动放置探针；既有触摸中断/滚动条与原始委托回归仍按CI执行。
- 纠正32采集缺口：外层drawWithContent会被Compose缓存，不能当逐帧绘制或掉帧统计。移除该探针/临时state字段，尾段独立格式2增加raw/delivered帧时间、corrected标记、每次实际布局放置/整数offset/视口及measure wall；旧主格式Mi6/An3及默认轻量保持。布局次数也不等于屏幕呈现。
- 新版需真机确认尾段零位移比例和手感是否恢复，以及时钟保护是否触发；32未保存原始帧时间，尚不能将平台帧时间异常当已直接观测的唯一原因。用户安装后保留玻璃，轻量录正常→展开→折回各两次快甩自然停下，约20–30秒。Animeko无本Masonry/TracedFlingBehavior，不直接套用此局部保护。

## 2026-11-10：分类横滑与共用分页优化

- 用户对33反馈“好像很顺滑了”，新问题主要是书架分类左右滑动明显卡；尚未比较冷启动与折叠状态，不假定与前次完全同因。0087与Mihon 0082共用AnimationFrameProtection，沿用原FlingFrameClock，不改其已获正向反馈的算法。
- 当前分类页面的原生PagerDefaults目标惯性、animateScrollToPage点击路径与自定义指示条原先未接保护。新增TargetedFlingBehavior代理，完整转发原始velocity/ScrollScope消费/剩余偏移回调与返回速度；显式分页也接同一按操作作用域的时间保护。覆盖Mihon3个HorizontalPager入口，Anikku5个（额外封面/播放器面板）；不碰播放器解码/阅读器窗口策略。
- LibraryContent改观察settledPage，滑动/跨过中点时不再反复持久化当前分类；指示UI仍随currentPage变化。分类IDs到LibraryItem的列表解析移到原后台分组/排序流水线（Mi Default、An IO）一次生成；State getter直接返回稳定列表，减少页切换/选中状态引发的新列表/下游重组。搜索/过滤/排序/内容变化仍重建数据。
- 自定义分类指示条保留250ms渐变与边缘遮罩，分类条自动/手动滚动、导航位移/按压和滑块渐隐共享保护；FloatAsState沿用conflated channel+Animatable互斥中断语义，保留中间值与快速重定向，不改布局/玻璃样式/手势阈值。
- 新增真实Compose回归：正常分页、快速重定向及仅保存settled分类，左右手势原生吸附，指示条中间值/连续目标合并。原惯性/导航/光效回归继续；实际横滑流畅度需用户更新后确认，未编造FPS收益。
- Animeko实查CollectionPage与详情/日程等也有KMP commonMain Pager，不能标不适用；它采用独立LazyPagingItems/状态和跨平台Coroutine，不能直接引入本JVM System.nanoTime helper。其同类时钟适用性待Android专项证据/平台实现评估，Tachiyomi分类数据改动不直接移植；本轮记录待确认，未额外构建第三款。

- 0088补测试夹具：首轮UI回归的左右横滑/连续切换通过，指示条中间值失败，未进入APK组装/发布。改用真实渲染的State与原生动画并排对照，先推进重组帧再验中间值/最终目标；保留严格中间值断言，生产逻辑不改。

## 2026-11-10：补齐普通滚动模式与设置监听生命周期

- 用户确认分类左右横滑“没啥问题”；新反馈是加筛选、改紧凑显示后折叠／展开仍卡。本轮源码确认两类缺口，不宣称已量出本次真机唯一根因或FPS提升。
- 0089与Mihon 0084复用既有AnimationFrameProtection，遍查app及presentation-core内原生LazyColumn/LazyRow/LazyVerticalGrid/LazyVerticalStaggeredGrid和verticalScroll/horizontalScroll：默认惯性统一接保护，涵盖书架普通紧凑/舒适/仅封面/列表、历史更新普通网格、浏览搜索、详情章节及空筛选分支；原生WheelPicker吸附也包装但不改策略。Scrollbar两个Preview除外，原有分类条/分页和全景保护保留。
- Mihon新增47处默认滚动、Anikku88处（含额外播放器设置/剧集不规则网格等），各加1处原生wheel吸附；只代理现有FlingBehavior，不改曲线、初速度、父级消费、取消或剩余速度，未新增帧源/采样器。解码、传统View阅读器和独立拖动sheet不重写。Anikku原有irregular grid与fork行为保留，共用新测试逐字节相同。
- LibraryViewModel/LibraryScreenModel原getDisplayMode每次组合读取都构造PreferenceMutableState并启动model scope监听；列数getter在方向重建时同样累积。改3个惰性稳定实例，仍响应外部设置变更并随模型结束取消，不更改设置key/持久化。普通列表滚动条padding缓存补direction/density键，避免视口配置变化后用旧像素值。
- 新真实Compose回归覆盖普通列表/快速列表/紧凑网格/时间网格/ScrollState在筛选缩量、双向甩动、宽窄视口、空与单项、恢复后继续滑动；另测通用代理重复时间戳保护、作用域/速度/消费和剩余速度透传。沿用必要CI选择器，原惯性时钟内核未变，不重复旧独立模型验证。
- Animeko commonMain也有原生滚动与分页，但依赖独立Paging/KMP状态，既有JVM保护不可直拷；其Android时钟适用性仍待专项证据，Tachiyomi PreferenceMutableState监听缺口不直接套用。本轮不扩构建第三款。

- 0090修正新增回归对原生时间网格空态的假设：空数据时可保留内部恢复锚点，检查实际layoutInfo空/单项输出，恢复后必须继续推进滚动。不改生产位置、不去掉恢复断言；第一轮其余5项新测试通过，仅此断言失败，未组装或发布。

## 2026-11-10：统一导航状态、面板安全区与折叠分页

- 用户对35反馈“舒服很多”，本轮改UI。补充偏好：多选沿普通书架，左取消/数量、中分类、右紧凑操作；搜索可加分类第二行，但相同组件高度固定、额外行用动画过渡。0091与Mihon 0086共用核心组件与6项Compose回归。
- NavigationTopAppBar统一紧凑窗口40dp、普通56dp、大字号64dp；操作容器随主栏40/48dp统一。搜索单行去掉正文式内边距；多选复用中间分类条并提升LazyRow state，保留选中指示和条内位置。搜索的分类行沿用同一40dp分类组件，以220ms尺寸/位移/透明度展开收回，不挤窄输入框；使用既有帧时间保护。普通长屏原两层栏不强制压成一行。搜索空查询也保留分类布局，非当前标签的残留查询不影响当前管理页高度。
- 图源/插件/迁移管理页通过原共享chrome owner固定导航，具体来源作品列表继续收起；Anikku feed仍可收起，feed批量选择保留中部分类与fork动作。未改已获正向反馈的惯性时钟内核/物理曲线或玻璃着色。
- AdaptiveSheet Dialog按自身窗口edge-to-edge处理，NavigationOverlayScope清主页面胶囊占位、滚动owner与旧窗口刷新坐标。手机面板背景贴底、下角归零，只在内容内加一次系统导航栏/IME联合安全区；保留顶部安全区、平板居中及两款原有BackHandler差异。消除decorFits+面板安全区重复留白及嵌套Scaffold继承主导航空间。
- 新用户复现：横拖分类不松手时折叠，外屏停半页。PagerViewportAlignment覆盖Mi3/An5个原生Pager，宽度变化用PreventUserInput取消旧拖动并更新最近有效整页，初次还原的半页也归整；只改高度（如搜索分类行/键盘）不取消横拖，空页数保护。不会重写惯性/触摸速度或依赖机型比例。
- 新回归实际渲染普通/多选/搜索主栏、分类行中间值/展开收回、面板贴底且底部24px仅一次、72dp主胶囊不继承、管理pin释放、手指仍按住时宽窄变化、原手势不续拖、新手势可用、高度变化不打断以及初始半页还原。机器几何不等于Pura X Max实拍，效果仍由安装反馈。
- 参考官方Compose搜索/布局动画/Insets资料：https://developer.android.com/develop/ui/compose/components/search-bar ，https://developer.android.com/develop/ui/compose/animation/quick-guide ，https://developer.android.com/develop/ui/compose/system/material-insets 。采用分层布局和尺寸+透明度过渡，保留本项目已验证的动画时间保护，并非直接替换成全屏SearchBar。
- Animeko没有本自定义胶囊占位/Toolbar分支；实查有独立Dialog系统栏处理和KMP collection/details Pager。其视口归整可用纯Compose方式独立评估（该helper不依赖JVM），NestedScrollable/窗口切换还需专项确认；不要将本项归整误写成因System.nanoTime不能移植。本轮不扩第三款构建。

- 0092首轮编译差异修复：移除已不使用的菜单图标导入（Mihon core不带该依赖）；共用面板测试改位置参数，兼容Anikku原enableSwipeDismiss命名，横拖测试位移按视口缩放。首轮两款未进入APK组装/发布，保留全部几何与拖动断言；生产布局/归整策略不变。

## 2026-11-10：共用面板进退、高低分页与批量操作栏

- 用户反馈36/49筛选面板遮罩与弹出时机错位、高到低分页突然缩小、下拉关闭距离过大；追加书架长按后的底部操作栏过高且响应慢。0093与Mihon 0088共用核心与7项Compose回归，安装前不声称真机通过。
- 根因：旧隐藏锚点用全窗口高度，短面板先在屏外走一段而原生dim已出现；嵌套列表release走不含距离/速度策略的旧settle路径；原Pager取可见页最大高度、外加animateContentSize只能在高页离场后缩小。新AdaptiveSheetState/Layout按实际面板高度移动，以可见比例同步遮罩，关闭完成才移除窗口；App Dialog关闭系统dim和窗口动画，返回/遮罩/内容按钮使用同一dismiss。平板保留居中淡入淡出，Anikku保留横屏600dp宽度和原API参数名，隐式关闭遵循App enableImplicitDismiss合同。
- 直接拖面板与嵌套内容同用原生FlingBehavior距离/速度判断：位移门槛min(56dp,面板25%)，短快甩也可关闭，小幅慢拖复位；内容未触顶时不抢列表滚动。入口可被用户拖动中断；退场屏蔽旧操作。顶部安全区在宿主、底部系统/IME联合安全区只消费一次，沿用36/49面板贴底与NavigationOverlayScope隔离。
- AdaptiveHeightPager在完整可用窗口约束下测自然高度，当前与目标页随手指位置插值并裁剪，不让测量依赖正在变化的可视高度；保留原保护惯性与宽度变化归整。TabbedDialog统一接入，覆盖筛选/排序/显示等所有调用。
- SelectionActionBar替代书架和章节共用底部操作栏的分散动画：去掉书架显式300ms延迟，180ms过渡，紧凑窗口40dp按钮+上下各4dp，其它48dp+各8dp，大字号独立扩容。保留长按识别、确认标签、1秒触觉/确认含义和系统手势区；退场操作与关联菜单不接受点击。确认权重动画接原帧时间保护。
- 复查全部AdaptiveSheet/TabbedDialog调用及别名；内容关闭回调转为动画请求，不把外部导航替换强行延后。补齐省略括号的原生LazyColumn/LazyRow保护（之前仅查带括号会漏），独立TrackerSearch/SettingsSearch主栏接共用尺寸。Anikku播放器MultiCardPanel的大标题与ExpandedControllerScreen双行标题有明确用途，保持专用设计；不是全部TopAppBar压成同一高度。
- 新回归：手机/居中遮罩-进退-回调时序、80px慢拖关闭、40px快甩关闭、24px慢拖复位、高低双向持指分页中间高度、选择栏64ms内开始且最终48px（不再300ms等待）。已有导航/折叠/惯性用例继续作为必要检查，不改原FlingFrameClock内核或玻璃着色。
- Animeko实查SubjectCommentsSheet/ViewAllSheet为Material3 ModalBottomSheet和独立KMP Dialog，不走本旧全窗口锚点/自绘dim/TabbedDialog最大页高路径，无相同自定义批量操作栏。纯Compose高度插值可按自身需求独立评估，不以JVM为由拒绝移植；其原生Sheet手势和窗口行为待专项复现，本轮不扩大第三款构建。
- 共用UI规则固化在档案docs/rules/apk-shared-ui.md，并从档案与本仓AGENTS触发加载，后续对话可定位共用owner及有意差异。真机验证：面板开关遮罩同步、高低双向持指变化与小距离/快甩关闭、长按批量栏及时且紧凑；确认内容列表仍能正常滚动。

### 同版补充：插件作品列表主栏与顶部恢复（0094）

- 用户追加插件浏览栏高度/玻璃不一、从下方回到顶部不恢复。确认为源码列表顶层Column实色盖住共用玻璃，普通原生LazyColumn/LazyVerticalGrid缺少书架FastScroll的边缘owner，且原只提交底部边界状态、顶部仅瞬时几何封顶。
- 紧凑窗口原热门/最新/筛选/An保存搜索横条并入主栏中间，来源名最大80dp，控件横滑可达，An批量模式以数量替代来源名。使用BrowsingToolbarTitle/FilterRow共用主栏高度和触摸空间；搜索保留完整输入，额外筛选行走AnimatedNavigationRow，长屏保留第二行。滚动位置提升、不删操作。去掉source/global-search在浏览chrome下的实色覆盖；非该上下文保持原实色fallback，不改玻璃shader。
- 普通source列表/网格切已有FastScrollLazyColumn/VerticalGrid，和全景/书架同边缘观察、滚动条与惯性保护；An entries高度/metadata/selection及分页访问保留。顶部与底部实测边界共同提交visible和动画终值，列表回首/程序跳回之后离开padding也不会还原旧hidden目标，继续不消费滚动。
- 首轮两款编译通过，新面板生命周期/高低持指/选择栏用例通过，3个内容拖动测试因Surface合并semantics而找不到body，尚未注入手势；仅定位加useUnmergedTree，保留全部断言。该失败包未发布。新增紧凑header40dp且末项可横滑点击、列表/网格回首离开spacer不回弹3项真实Compose回归；新交互总10项。

### 回归揭示的零速度收起与测试几何修正（0095）

- 第二轮内容慢拖失败是实际策略缺口：官方AnchoredDraggable computeTarget在velocity==0时直接closestAnchor，完全不读取positionalThreshold，因此静止松手仍需半屏。共用SheetFlingBehavior仅该分支按min(56dp,25%height)选目标并在原ScrollScope动画；直接/嵌套共用，非零速度仍原生判断，帧时间保护不变。
- 手势测试先越过实际平台LocalViewConfiguration.touchSlop，再验证80px慢拖/40px快甩/24px慢拖，距离断言保留。列表回首用例原Box仅height导致列表宽0、owner不激活，改实际卡片fillMaxWidth，并加入真实来源的零高prepend-loading slot；list/grid exact-start通过canScrollBackward确认0，避免首槽零高时漏边界。
- Anikku编译补原enableSwipeDismiss flag引用和溢出菜单Alignment导入；不删fork功能或改宽度。首两轮失败产物均未发布，保留全部10项交互回归和旧测试。

## 2026-11-11：筛选面板打开回归与章节操作栏上缘（0096）

- 用户37/50反馈“点筛选按钮都没面板弹出来”，另长按某一集后操作栏上缘希望稍高。共用修复与Mihon 0092同步，实际手机效果待新版本反馈。
- 原LaunchedEffect(drag, height>0, closing)创建于尚未测量的组合，但协程实际启动可能已在布局给出高度之后；旧false-key协程开始入场，readiness重组又取消它，finally令entering=false，隐藏位置observer会把尚未入场当作收起并dismiss。改在单个LaunchedEffect(drag, closing)内snapshotFlow.first等有效高度/offset，测量不重启入场；显式关闭和真正拖动中断、遮罩/距离速度规则保留。
- 新NavigationChromeSheetWindowTest走实际Compose Dialog窗口、与app相同edge-to-edge/dim/animation设置及NavigationOverlayScope；点击筛选按钮后检查可见与最终fraction、未自发关闭，内容关闭后连续再开3次，手机与居中两项。之前仅直接在Activity内容里测核心组件，不能代表真实弹窗首次布局时序；该盲区补齐，原有10项交互及其它必要回归保留。
- 仅MangaBottomActionMenu（章节/剧集选择）上padding+4dp：紧凑8dp、其它12dp；下padding仍4/8dp、按钮40/48dp和无300ms延迟保留。书架LibraryBottomActionMenu继续现有紧凑高度，避免一起抬高。
- Animeko没有此自定义AdaptiveSheet readiness key/observer链，独立Material3/KMP路径的上轮判断复用；本轮不改第三款。规则docs/rules/apk-shared-ui.md现有AGENTS入口继续加载，并补真实Dialog开关/重开验收范围。

## 2026-11-15：插件标题、第二行筛选及自然回首（0097）

- 用户希望插件名字体变大，热门/最近更新放回第二行并与书架第二行同高；自然滑回顶部时导航应随内容带出，避免空带。0097与Mihon 0093同步；本项替代先前插件标题/筛选单行压缩方案。
- BrowseSourceToolbar恢复正常AppBarTitle字号及可用宽度，移除80dp/titleMedium压缩标题。热门/最新/筛选/An保存搜索始终在第二行横滑，搜索和多选仍保持同样结构/高度，滚动状态与动作保留。BrowsingFilterRow与书架独立分类行、LibraryTabs和全局搜索共用browsingSecondaryRowHeight：紧凑40dp、普通48dp；主栏仍原40/56/大字64dp。An原外置分隔线改行内叠放，不额外增加1dp。书架单行分类与选中动画保留。
- 回首根因：插件全景直接调用PanoramaMasonry，旧边缘监听只装在FastScrollPanoramaMasonry；前轮补原生list/grid时误以为所有全景已有监听。现在观察下移到PanoramaMasonry的实际视口，带滚动条wrapper移除重复观察；所有全景随真实leading offset带回标题，顶部提交visible/动画终值，不再露出旧padding空带。普通列表/网格沿用已有保护，不改FlingFrameClock内核或导航手势阈值。
- 更新NavigationChromeBrowseHeaderTest验证正常22sp标题、两行80/104dp及分类/筛选40/48dp一致，末筛选仍能横滑点击。新增NavigationChromePanoramaHeaderTest两项：裸全景与书架fast wrapper在真实指针松开时记录正offset/回甩velocity，之后靠惯性到0，检查导航显示、首封面与header相接、离开顶部不回弹隐藏；不中途暂停指针以免丢失释放速度。旧面板/重开/分页/长按/性能必要回归保留。
- Animeko独立KMP collection/details导航，无本Bare/Fast PanoramaMasonry包装层差异；前轮实际源码判断复用，不照搬本补丁。现有AGENTS触发的档案共享UI规则更新二行策略与底层边缘owner，真机Pura X Max视觉/手感仍由安装反馈。

## 2026-11-15：内容让位、分类过渡与共用滚动条（0098）

- 0098与Mihon 0094同步。用户本轮明确希望导航展开时内容让位，但不要整页重排、消耗拖动或让惯性先慢后快；这项取代此前“内容完全不移动”的要求，仅适用于可收放的浏览视口。`BrowsingContentViewport`保持lazy constraints与scroll offset不变，以graphicsLayer跟随同一导航动画；扣除已有首占位，尾部限于真实剩余量，末项仍可达。固定导航/详情不套用内容位移，快速双向甩动、按次手势意图锁和帧时间保护内核保留。尚不能据机器回归宣称Pura X Max手感通过。
- 参考Chromium Browser Controls文档（https://chromium.googlesource.com/chromium/src/+/main/docs/ui/android/browser_controls.md）：控制栏和内容offset同步、活动滚动期间避免昂贵重排；只借鉴原则，不移植其浏览器多进程架构或消耗scroll delta的规则。结合AndroidX RecyclerView FastScroller及Compose Material3 Scrollbar源码，保留书架48dp可抓取thumb，短详情隐藏，未盲目改成所有页面的被动细线。
- `BrowsingPagerPage`按每页可见宽度合成首尾边缘对共享导航的约束，旧页只在最终settled后提交边缘显示状态；持指跨过半页不会先切内容、落位后才弹导航，取消则恢复。LibraryTab与TabbedScreen不再在settle时另做强制reset；空分类也注册边缘。所有书架显示模式和通用标签页接入。
- 共用list/grid/An irregular/masonry/timeline滚动条保留玻璃、触摸判定与淡出；逻辑位置归一化、同帧投影到实时导航轨道，不为导航动画每帧重启collector或独立追赶。抓住时只冻结输入换算、不冻结视觉轨道；新增分页用200ms残差衰减，普通滚动立即反映，按住时暂停残差动画。时间线使用像素scroll indicator，避免按首项index整格跳。Mihon来源全景补FastScroll wrapper；An来源已复用HarmonyPanoramaGrid，沿用其共用wrapper；普通来源/扩展/迁移/全局搜索共用FastScroll，reverse特殊列表保留原行为。
- 详情滚动条按章节/集数、真实视口与列数估计：章节行本身超过两个视口才启用，长简介不误触发；短详情隐藏、长列表仍可拖。手机/平板和An adaptive/fixed grid均接入，无Pura型号判断。
- 紧凑主栏与第二行统一36dp（原40dp），内嵌分类同步；普通56/48dp、大字主栏64dp保持。顶部安全区最多减2dp且不越displayCutout；正常22sp插件标题、横滑筛选、搜索/多选结构、选中条动画及详情透明色保留。
- 现有`*NavigationChrome*` CI筛选自动包含新增ContentViewport/FastScrollerProgress/PagerTransition测试；验证导航进度与内容位移、滚动状态/视口不变、首尾保护、追加分页连续而实际滚动不滞后、抓取换算、短详情阈值、持指翻页与取消；保留真实松手惯性回首、触摸/面板/性能必要回归。Animeko独立KMP状态/布局不适用本实现，复用前轮实际源码判断，本轮未扩展APK补丁。

### 0099：首轮CI回归补正

首轮未发布即被必要回归拦截：位置恢复时isScrollInProgress为false，新的滚动条没有被唤醒，原有本体grab测试落到了内容；改为仅对真实offset变化发显示信号，包含程序恢复，不因alpha/导航重组反复唤醒。保留原触摸/惯性测试原断言。新增分页测试用同钟对照分离衰减与实际滚动，分页拖动测试以真实viewport origin替代绝对0（Robolectric requiredSize超屏产生-65px起点）。原CI 43708675512失败但没有Release；修正后仍用本轮未发布的preview.53正式验证。

### 0100：限制阅读让位，避免反向快甩被整栏位移抵消

按用户“内容呈现最关键、不要大幅弹动、快甩不能先慢后快”的要求，最终方案采用小幅让位：上限为视口高度4%，最多24dp且不超过实际header；与导航同一曲线，扣首占位、保护尾部，不改变lazy约束/滚动delta/惯性。不是把完整栏高强加给页面，也不承诺完全清空玻璃叠层遮挡。导航完全隐藏/固定时不读取列表几何，避免惯性阶段多余layer更新。几何回归改验半程12dp/全程24dp及矮视口自动12dp。Mi首个修正版preview.40已通过并由正式流程发布（43709272051）；最终Mihon用preview.41/code3841，An第二轮43709243923主动取消且无53 Release，最终仍用53/code853。

## 2026-11-17：导航柔和让位、浏览横滑与详情续读（0101）

- 与Mihon 0097同源。用户反馈41/53导航展开时内容跟随不足、收放偏敏感且僵硬；插件第二行靠下；新增来源内容左右切热门/最新/筛选、首次筛选自动开面板、分页等待不自动开导航、详情左滑续读。本轮一个worker实现两款横滑/快照/历史入口，主代理复核共用逻辑并修导航/边界、接CI、签名核验发布。
- BrowsingContentViewport让位由视口4%/最多24dp调为6%/最多36dp；首占位按同一位移预算的比例扣除，修复近顶部把一段位移直接算成0的空区。仍保持lazy视口/scroll offset/惯性内核不变，首尾保护、隐藏与固定时不读几何；并不宣称完整清除玻璃叠层遮挡。
- 导航改为阻尼0.9的接近临界弹簧，保留已有速度映射并将渲染进度夹在0..1，柔和起步/到位和中途换向；原帧时钟保护不改。普通向下明确展开阈值18dp、接住快甩时24dp（原6/12）；收起18dp、双向快甩、一次手指只改变一次与首尾显露策略保持。
- BrowsingFilterRow只将整行内容上移2dp，36/48dp行高、主栏/下分隔线和横滑筛选触摸保留；来源与全局搜索共用。BrowsingPaginationBoundary以实际Paging append.endOfPaginationReached提供终点；等待、仍有下一页或append错误时tail为Infinity，不误判最终到底，手动展开与确认最终到底仍可用。
- 来源内容区横向松手切Popular/Latest/Filtered，双向且首尾不循环，跳过不支持的入口；搜索/多选/弹窗关闭，纵/斜滑/长按优先，折叠中断不误切。首次到筛选只开原sheet，取消不替换列表；应用才记录独立可变Filter快照，返回复用已应用条件与已访问Paging流，不预先加载别页。key实际LazyPagingItems切换时重置旧查询Lazy位置，避免长列表旧index顶到新短列表尾；An保存搜索/元数据保留。
- 详情左滑只在松手达距时异步查一次当前作品有效最近历史，章节缺失/无历史/读取失败回退原首未读，保留已存页码/播放进度；取消协程不吞，防重复启动。用户选章偏好问题未答时已明确先按“上次位置优先”执行；FAB原策略不变。两侧32dp或真实系统手势区不抢返回；章节行滑动、横向内容条、长按/多选/面板优先。An作为继续观看，沿用内/外部播放器选择，仅Episodes启用，Seasons保留单季入口，不装成漫画阅读器。
- 更新原导航/几何回归，新增SourceBrowseSwipe/DetailContinueSwipe/DetailContinueTarget与FilterSnapshot测试；两款CI增加app的NavigationChrome筛选并打印app失败报告。9份关键共用组件逐字节一致，保留fork适配；Animeko独立KMP架构不适用这些Tachiyomi组件，本轮不扩功能。真机手感与布局仍由用户安装反馈。

### 0102：首轮CI测试适配

首轮正式CI 43909670810未发布：Mihon上游未提供nightly单测任务，app快照测试改用已有testDebugUnitTest，Nightly仍只组装签名包；An保留原Preview测试。旧重建恢复测试仍断言6dp展开，更新为3+3未开、再12到18dp打开；收放端点保留真实Compose自动时钟，柔和起步改用TargetBasedAnimation确定采样，避免target尚未送入前手动推进时钟而误判。补渲染范围约束，不删端点/阈值/新手势测试；原新来源横滑6/详情横滑6/历史目标4/分页边界与其它An回归已通过，app单测在最终轮核对。

## 2026-11-17：真实横向分页与返回位置修复（0103）

- 用户实测上一版来源浏览进入详情再返回丢位置、横滑没有拖动动画。移除依赖临时LazyPagingItems对象的key；来源、模式、query revision作为SaveableStateHolder稳定键，只有新查询重置位置；每个模式复用已访问Paging流，迁移/推荐的单列表接口保留同缓存。
- 来源内容改真实HorizontalPager，和书架共用帧时钟保护的fling、宽度归位和BrowsingPagerPage导航owner；拖动时两页同时移动，松手落位才提交模式，首尾不循环，不可见邻页不发请求。未配置筛选到位后打开原面板并回弹，取消保留原列表，应用后动画进入筛选。
- 详情改真实双页滑动：详情/既有LoadingScreen一起跟手，短拖、取消回弹，落位后才异步选取有效最近历史/首未读并进入原Reader或播放器。保留两侧系统返回边缘、章节行/横向条/长按/多选优先；Activity接管后在stop/return复位，失败不滞留加载页；宽度变化取消半拖。FAB策略不变。
- 与Mihon 0099的共用组件和真实Compose位移/生命周期回归保持逐字节一致。Anikku仅Episodes续播，保留saved searches/metadata/内外播放器；Mihon沿原ReaderActivity转场。Animeko独立KMP架构沿前轮实查，不套用本实现。
- 检查聚焦真实持指位移、松手/取消/筛选以及list/grid/panorama完全离开重建且Paging身份变化后的精确位置恢复。格式检查本地完成，Android编译与回归由现有CI执行，真机手感待安装反馈；版本、run、签名和SHA以档案现状/本轮核验记录为准。

### 0104：可见加载页与完整恢复回归

详情保留原页供返回，但只有邻页确实可见时才绘制既有加载动画，避免屏外无限spinner；可见性用derivedStateOf，不因每个拖动像素重组内容。首轮CI已编译核心，真实来源持指/松手/筛选与详情主要手势通过；为这处修正主动取消且未发版。新增恢复测试三项曾超时，使用与生产cachedIn相同的回放语义重建Paging presenter并加阶段诊断，保留完全销毁/重建和精确index/offset、每模式/新查询断言；生命周期测试显式模拟真实Activity pause接管，另测外部启动没有离开时回到详情，不放宽位移断言。最终以通过CI/签名APK和公开更新索引为准。

### 0105：快速返回再续读与恢复宿主

第二轮CI精确日志定位：详情第一次返回后快速再左滑时，兜底delay阻塞settled observer，可能合并掉中间page0而漏第二次完成事件；兜底改独立可取消job，返回/销毁一并取消，原连续两次启动断言保留。恢复三布局并非Paging为空：诊断为source恢复后整个lazy页未组合（presented为空），fixture先把Android根内容清空使宿主可变0尺寸；现在固定宿主视口模拟真实详情承接，来源子树仍完整销毁/保存/新registry重建，显式等layout后精确验anchor。第二轮失败均无Release，原数据回放推测不替代此阶段诊断。

## 2026-11-17：下载存储恢复与本地HLS兼容（0106）

- 用户在Anikku54的MissAV下载失败/反复重试，日志有loopback /m3u8的ffmpeg INVALIDDATA、分片超时/503，以及.mkv.anikku与.mkv (1).anikku双文件后永久重试。原始含链接的日志不入仓。两款共用UniFile在目标删除失败时停止，不继续create同名制造(1)；以真实复制字节数/目标长度验证，元数据0时保留原文件并报错重试。
- Anikku结构化下载children，保留已取消owner链并等待阻塞copy/原生ffmpeg结束后再启新任务；移除再入队也等待旧写入，防旧owner停止新队列。内部复制完成/ERROR/marker/非零长度绑定，远端Video URL不改成本地路径；完全字节相同的旧副本可自动恢复，不同或未知文件保留并明确失败，不整删既有final目录。外部下载器保留原handoff协议，不套内部mux完成条件。
- 依native -h输出只为localhost/127.0.0.1/::1的m3u8代理开启支持的extension_picky/segment扩展兼容与分片重试，远端普通playlist及file allowlist保持。HTTP对408/429/部分5xx及网络故障做有界重连，不重试401/403/404；不设置EOF重连。duration读取stdout，移除不兼容-o/共享临时文件/-v quiet，10s可选探测超时不阻下载。下载显式warning级别，回调不足时取session原生日志，URL query/userinfo及认证头脱敏。
- 本机FFmpeg7.1.5对合成TS的真实/m3u8→/segment?part=0复现InvalidData（未请求分片），兼容后得到完整3s Matroska；连续2次503在第3次成功，未请求真实站点视频。APK内实际native版本以运行时能力检测，仍待用户MissAV真机下载反馈；不声称云端夹具=手机通过。新增app policy4项、存储/取消12项自动接现有NavigationChrome CI。
- 来源完整恢复测试改两款均支持的旧Compose测试入口，保留固定宿主/来源完全销毁、精确anchor和新Paging身份断言；An第三轮编译发现v2 API不存在，未发布55，本次不再假设两款Compose版本相同。Mihon43浏览修复已通过并发布；最终Mihon44包含共用安全护栏，Anikku55合入浏览与下载修复，APK/回归/签名/索引证据见档案。

### 0107：外部下载器兼容分支导入补正

下载首轮44088706886已通过来源恢复3/详情10等核心回归，但app编译拦下父整合外部下载器分支时漏补UniFile.extension导入；补齐该导入，原分支与严格内部下载校验均不改。该轮未发布55；Mihon44输入不变，不重复构建。

## 2026-11-17：MissAV进度与启动等待（0108）

- 用户确认进度不动/偏慢在55前已有。新55日志仍约119s后INVALIDDATA，native n7.1能力显示proxyExtensionOption=false；前轮云端后缀限制夹具不能当手机根因已确定。持续下载限速仍需真实首数据/写入/媒体时间诊断，不能直接归罪新版重试。
- 旧百分比依赖duration/native统计，队列还while等待非零才刷新。新增可观察字节量，0%也刷新MB；原生回调+每秒机器-progress/输出大小采样用同一单调tracker，不重复计速、不倒退，完成前最多99%。Native退出后关闭采样输入，迟到回调不覆盖复制完成的100%；私有临时机器文件随会话清理，保持异步cancel真正结束后再重用输出路径。
- HLS时长只GET一次最多1MiB清单，精确累加EXTINF且仅ENDLIST VOD给百分比，不再为统计时长额外拉媒体分片；无时长显示字节，不编造总量。HTTP/非HLS错误明确报出；网络失败允许无时长继续。非HLS保留原可选probe。稀疏日志记录元数据耗时、首数据、字节/媒体ms/统计回调数；失败取info级会话尾部+警告且继续脱敏URL query和认证头，不复制原始日志入仓。
- Download.dataClass的Video主构造值会在解析时改变，活动job/progress观察器改以episodeId作键，避免队列变化后旧键查找失效而重复取同一视频。Mihon pages位于构造体外，键无此变化，也不走视频FFmpeg进度；Animeko独立mediamp/KMP链，不套本补丁。本次不重建这两款。
- 一个worker负责纯进度/清单helper及13项测试，主代理复核集成和2项进度事件回归；仍用原CI NavigationChrome筛选。主机FFmpeg实时合成流在低日志/nostats下运行中输出多条continue及end，证明机器进度不依赖Java回调；真机速度与首分片仍待用户新日志闭环。最终版本/签名/索引及CI证据见档案现状。

## 2026-11-17：仅MissAV的两路分片续传（0109）

- 用户确认播放尚可、下载慢且常失败，并要求尽快收敛、避免影响其他插件。新路径放在Anikku应用下载层，精确来源名MissAV+HTTP loopback /m3u8双重限制；调用者与helper均检查来源。其他插件不进入新路径，不修改扩展/播放器；新方案随App更新生效。外部字幕/音轨、自定义FFmpeg参数、master/live/未代理的加密或fMP4/byterange等清单保持原流程。
- 支持的ENDLIST TS清单经原插件/segment代理请求，保留其解密与干扰字节清理。两路并发、每片最多3次、失败保留完成片且不整部自动重拉；45s整次/30s读超时，取消时关闭IO并等退出。按清单指纹存私有缓存，代理端口变化可续用；只将完整长度/TS头校验通过的part原子改名。无缺片才生成纯本地相对文件名ffconcat，FFmpeg仅本地无损合并，成功后删片再沿既有SAF核验复制；暂停保留片，活动任务被移除后清理。未知清单在下载前回退，已开始的分片失败明确报错。
- 分片完成媒体时长占0–95%，本地mux占95–99%，最终复制校验成功才100%；缓存字节不计网速，本地mux不重复计网速，继续显示已保存字节。支持站点非标准EXT-X-TOKEN注释，不保存其原值；清单与媒体链接只留内存，缓存计划不含URL/认证头。
- 云端旧日志同Referer/UA的3×512KiB短样本全206，串行0.330s/两路0.163s；仅说明该云端路由值得尝试并发，不能当手机持续速度结论。手机55日志只有约119s INVALIDDATA且proxyExtensionOption=false，确切根因尚未确认。原生FFmpeg7.1.5本地4片合成H264/AAC无损mux保留120个视频包/189个音频包、4.010s；8项CI覆盖来源隔离、两路并发、端口变化续传、单片重试、缺片失败、取消收尾、坏TS与不支持清单。机器/发布证据与真机待验见档案。

## 2026-11-17：通用的同图源多视频并发（0110）

- 设置 → 下载保留“同时下载的图源数量”（不同来源槽），新增“每个图源同时下载数”（默认2、范围1–3）。所有来源都适用，不设置MissAV专属按钮；既有MissAV分片引擎仍只处理其支持的本地代理视频。新字符串只加Anikku base资源，不修改Weblate拥有的非base文件。
- 队列同时观察来源数与每源任务数，状态失败会自动补后继，完成任务不占槽。活动写入以稳定episodeId管理；设置调小、移除或暂停先cancel并等待阻塞IO/原生写入结束，再补新任务；调小后的多余任务回QUEUE，既有完成/错误状态保留。重新更新列表、解析Video和修改进度不重复创建同一任务。
- 并发前按规范化作品名/剧集名避开相同缓存或下载目标文件名，冲突任务顺延，避免不同数据库episodeId同时写同一路径。新限制是视频任务数，MissAV每个任务内部仍最多两个分片，不将分片数误写成可同时下载两部。
- 针对本轮新增调度/队列测试，包括真实loopback HTTP下两部视频同时取片且各自缓存完整；失败补位、缩限额等待写入退出、再放开、重复更新、输出冲突和来源/任务两个限额分开验证。沿用现有NavigationChrome CI筛选，在发布上传前执行；主机本地mux证据未变复用，手机持续速度、系统后台行为待用户安装反馈。

### 0111：Android可编译的真实HTTP夹具与首次目录创建互斥

- 首轮58的44106186804在app测试编译时发现JDK专属HttpServer不在Android类路径，未创建Release；测试夹具改为标准ServerSocket，不加依赖，保留真实HTTP双任务传输与完整缓存断言。
- 复核实际UniFile依赖084a54140a的TreeDocumentFile.createDirectory是先find再create且未同步。同源视频并发首次运行会在创建来源/作品父目录时竞态；DownloadProvider.getMangaDir仅将这段短目录操作串行，网络/媒体写入继续并发。新增两线程actual Provider回归验证同一目录不重复创建，共9项新测试；既有DownloadCache.addChapter已经由Mutex保护，不重复改它。

## 2026-11-17：下载保活与单项恢复（0112）

- 下载工作独占流式静音音轨与唤醒锁，在取消/异常时释放并等待写入结束；负写入/连续零写入重建，稀疏心跳记录亮屏、idle、播放头和唤醒锁状态。原始静态音轨出现超时报错，但日志尚不能确认卓易通熄屏冻结的全部原因，真机熄屏持续下载待验；原共用BackgroundKeepAlive的书架更新路径未改。
- WorkManager请求用APPEND_OR_REPLACE保持当前前台所有者，并接住恰逢退出的继续请求；已运行任务也附着保活。空队列成功退出，避免后继依赖失败；恢复队列完成后再启动。不能将此前REPLACE概括为“每次追加必取消”，旧自动启动还受wasEmpty条件约束。
- 每项独立网络速度、暂停/继续按钮、重新下载菜单；暂停状态持久化。单项控制先cancel/join旧写入，不暂停其他任务；继续更新地址并保留完整缓存，重下仅清理本项可识别临时数据，保留正式下载和未知文件。排序不顺带恢复暂停项，全局开始才恢复全部。新增字符串仅各自base资源。
- 三份音频/速度helper与AudioPump回归在两款逐字节一致。Android编译、必要单测与签名发版走现有CI；实体屏幕关闭、SAF容量、速度和窄屏操作由安装反馈闭环，不用主机测试冒充真机验证。

- 用户日志(2)/(3)同时有HTTP403/超时/503和aac_adtstoasc ADTS错误。原ffconcat逐文件重建TS解析状态可切断跨片PES/AAC，改本地HLS清单连续解析，仍无损copy、仍只限定MissAV本地代理下载；播放器/其他插件保留旧流程。6秒H264/AAC跨边界夹具原concat只保留241/283音频包，新HLS保留180视频包和283音频包；原手机媒体本体未取回，不能声称逐条真实视频已验证。
- 401/403只解析刷新一次地址后续传，永久错误不反复打同一分片；清单和分片对暂时性错误有界重试。缓存总量一次恢复，不回放上千次进度；本地合并不计网速。失败摘要优先保留ADTS等真实错误而非仅info收尾。重新下载先校验临时SAF目录可安全清理再删除私有缓存，未知文件保留报错。
- 新增前台生命周期、音频恢复、单项取消等待/候选暂停竞态、缓存续传/认证错误及持久暂停/速度回归，复用既有原生普通TS合并证据；全部最终版本与结果以档案现状为准。

## 2026-11-18：熄屏反馈后的原生播放保活（0113）

- 用户反馈Anikku59熄屏仍停下载。日志4确认流式音轨与任务仍在、wakeHeld=true，54.424s间播放头仅推进35840帧/4.480s，期间下载日志同步断档，无前台结束/网络阻断记录。可定位到现有保活没防住宿主/音频调度暂停，不能把stream/wakelock显示活动当真机通过；Android侧interactive一直true也不能当未熄屏证据。其他卓易通有声播放用户尚未对比。
- 下载专属保活改由系统MediaPlayer循环本地30秒全零PCM WAVE，准备异步且15秒有界、独立Looper承接媒体回调；native循环不需App每80ms续写。保留唤醒锁，新增MediaSession播放状态、通知token及暂停/停止沿原下载暂停API；不申请音频焦点。可出现系统播控入口，保活停止即释放会话/播放器/接收器/线程。原书架更新BackgroundKeepAlive不改。
- 屏幕开关/解锁广播、batteryExempt、原生playing/position、elapsed/uptime调度间隔进入稀疏日志；长断档醒来立即记录。此为有依据的新候选，尚不能承诺卓易通熄屏限制已绕过。参考Android官方MediaPlayer后台播放/setWakeMode及MediaSession文档，未新增依赖或接入原生鸿蒙API。
- 音频helper与生成器、恢复/WAVE回归在Mi/An逐字节一致；波形检查标准头、完整时长与全零样本，原4项取消/资源释放/重建回归适配native检查。最终必要CI/签名/版本和更新索引见档案；后台效果由真机安装反馈闭环。

- 59的完整缓存仍本地mux失败，摘要只剩Conversion failed和统计，原ADTS修复的合成输入通过不等于真实缓存已修。日志收集改保首2/末2数字ERROR/FATAL和独立warning尾部；关键词覆盖Malformed AAC/ADTS/bitstream/DTS/PTS/PES，持续脱敏。准确FFmpegKit1.18 Level源码声明次序正确，原enum次序比较非根因，不再沿错误假说改行为。
- 仅当FFmpeg同一行明确Malformed AAC bitstream并推荐aac_adtstoasc时，一次串行本地加-bsf:a aac_adtstoasc重试，无网络重拉；第二次失败或其他诊断明确保留。不得凭“无效数据”跳片/丢音轨/转码或删除未知缓存。FFmpeg7.1.5的Matroska实现也为ADTS提供该滤镜，但当前手机真实原因尚缺具体ERROR，不声称已完全解决。六项日志/脱敏/上限/严格条件回归；一次中段损坏合成mux仍成功，不能据此认定用户缓存损坏。此前跨PES原生证据未改、继续复用。

## 2026-11-18 下载合并的 AAC 恢复（0114）

- preview.60 真机在已下载完整分片后仍确定性失败。系统日志确认 `aac_adtstoasc` 解析 ADTS 帧头错误。FFmpegKit 1.18 用线程局部变量标记会话，原生 mux 线程的错误可进入系统日志而缺席当前会话，Java 摘要因此只剩转换失败和统计。错误摘要现在同时保留返回码。
- 正常封装继续无损复制。本地完整 HLS 缓存封装写过数据后若遇返回码 1/无效数据，只尝试一次 AAC 音频重新编码，视频流复制，沿用已下载分片。明确的磁盘、权限、输入路径错误或取消直接保留原失败。恢复单任务运行，限制 AAC 解码错误比例，验证容器和所有音视频流的时长后才登记完成。少量损坏的音频帧可能成为短暂静音。
- 合成 H.264/AAC 的同类 ADTS 错误可复现。原命令只生成 3.121 秒的 93 帧视频，显式滤镜返回成功但音轨严格解码失败。恢复命令生成 6.058 秒，180 帧视频的解码内容相同，音频严格解码成功。暂停继续保留已核验输出，删除任务仍移除本项临时内容。四项真机失败的具体媒体仍需用户确认。
- 403 是另一个仍出现的问题，刷新地址后同一分片仍被拒绝。熄屏后的日志有多次调度断档，最长 6 小时 12 分。解锁时媒体会话及电池豁免仍有效，下载随后续传。该证据未给出可靠的应用侧熄屏修复，当前保活版本继续沿用。Mihon 同保活而下载图片，Animeko 走独立媒体链，音频修复仅用于 Anikku。

## 2026-11-18：完整分片留存与来源设置弹窗恢复（0115–0116）

- preview.61 的两条失败任务均复用了完整缓存且网络字节为 0。正常封装因 AAC/ADTS 失败，仅重编码音频也在 1226.388 与 923.646 秒退出（-22）。完整的本地 HLS 遇到同类封装故障时，改按顺序保存原始 TS，检查准确字节数及容器、视频、音频时长，再走现有存储校验。保留正常 MKV 路径和暂停续传，识别 TS 及旧 MKV 缓存标记和同名未完成目标。
- 自造反复损坏 AAC 的分片确认可保留完整画面及尾段定位，源音轨已有的损坏可能听见。真实任务与播放器中的进度跳转仍需安装确认。preview.61 日志约 124 秒无调度，Android MediaSession 和唤醒锁报告活动；卓易通熄屏下载仍待真机解决。
- 另一份 preview.61 日志确认来源设置输入弹窗恢复时 preference 已失效，AndroidX 绑定视图导致崩溃。与 Mihon 0107 共用恢复保护，在 Activity STARTED 前撤掉缺失或类型已变的内置来源设置弹窗；可用弹窗与已保存配置保留。来源设置在插件加载完成后再填充，正常入口仍直接打开。Animeko 使用独立设置实现。

## 2026-11-19 MissAV 同一分片反复 403（0117）

- preview.62 真机日志确认一条 4,430,444,680 字节缓存的 TS 通过音视频时长校验。另一条在第 169/2253 片出现两次失败，重取播放信息后仍选 1080p。该结果表明下载阻塞发生于取片，62 日志没有记录该 TS 的最终入库。
- MissAV 内置续传路径重取地址后请求代理重新验证缓存。同一片仍返回 403 时，从插件已提供的播放列表选最高的可用低一档清晰度，仅尝试一次。具体地址、请求头仍来自插件。分片以原清单指纹隔离，原档缓存保留到成功完成；来源若继续拒绝，保留错误和可续传分片。文件安装到正式目录后记录已保存的字节数。
- 170 片夹具在第 169 片固定返回 403，测试再次请求的 no-cache、另一路清晰度选择、原档缓存保留及备用输出全部 170 片按序字节一致。Mihon 图片下载与 Animeko 独立 HLS 引擎没有此插件选择链。

## 2026-11-19 下载保存与单项恢复（0118）

- 63 导出日志先记录 5.66 GB 分片齐备和 TS 兜底开始，后续重复报正式与临时副本不同。另有一条 2.19 GB 的 720p 任务完成校验和正式保存。更新在同名目标确实是完整临时文件的逐字节前缀时续做保存。内容不同、类型不同或不可验证的副本保留。
- 可核验的临时视频和私有封装缓存直接接续保存。文件进入正式目录，按文件名及字节长度校验并登记之后才显示 100%。队列和通知分清等待、传输和保存，按任务 ID 记录实际阶段。
- 单项暂停取消当前 worker 并及时发布状态。继续只等该项旧 worker，其他项可操作。重新选中已经停止的 worker 时重新启动，源与单源限额、同目标不重叠写的保护都保留。日志新增实际选择、解析、暂停、继续和保存阶段。
- MissAV 的 403 换档及原始 TS 留存仍是单独路径，普通 MP4/HLS 走原取流逻辑。内置下载共用此次保存收尾，外部下载器继续使用应用间交接。Mihon 的页数和章节保存分开，独立章节队列的慢退出风险待验证。Animeko 使用独立缓存引擎。

0119 修正首次构建发现的章节登记挂起声明和 ConcurrentHashMap 键检查。保存验收与队列回归沿用。

## 2026-11-19 异内容副本的保存恢复（0120）

已有正式文件时，内置下载先准备可用临时视频，再处理正式目录。同名且内容相同的副本或已确认前缀沿原合并路径。其他已识别的单个旧视频在下载根目录的 `.anikku-recovery/<剧集 ID>` 中备份，逐字节核对通过后才腾出原文件位置。备份失败保留原文件，重试可复用已经校验的备份。未知文件和多份不同的正式文件继续保留。不同副本的备份需要额外空间。

后台 guard 结束前记录 WorkManager 的停止标志和原因，逐条记录取消时的状态和字节数，便于和保存错开对照。此补丁的后台行为变化限于诊断。

## 2026-11-19 保存名额与后台探测（0121）

磁盘写入单独占一个工作名额，其他下载按图源和同图源限制接替。等待写盘的任务继续占传输容量，避免积压过多成品。同一路径在保存期间仍独占。选择的 SAF 目录采用带进度的文件流复制，保留完整临时文件直到正式副本的字节数核验与登记成功。复制标记使未写完的正式目录从下载索引和播放入口隐藏。

常规崩溃日志增加下载摘要。系统后台停止后，仍在进行的任务回队列并保留 WorkManager 的重新调度机会。网络回调和独立的工作循环时钟与原媒体心跳对照，日志记录 VPN、网络校验、任务阶段和保存字节。

## 2026-11-19 内置浏览器核对私有证书（0122）

来源打开的独立 Activity 和应用内网页共用 WebViewScreenContent。初始 HTTPS 站点遇到未知签发机构时，检查服务器证书的有效期和主机名，再提供可核对的叶证书 SHA-256 指纹。确认限于当前窗口、原始主机和端口及这张证书。取消、离开站点或关闭窗口会结束本次确认，未决的握手会取消。不可恢复的主页面 TLS 错误会显示连接提示。

WebViewCertificateSessionTest 使用临时生成的证书，覆盖手动确认、并发请求、取消、窗口关闭、跨站点或端口、证书过期、主机名错误和证书变化。卓易通真机需从来源设置打开自建服务后台，分别验证取消和确认后的页面加载。

### 卓易通熄屏与系统视频下载

补丁 0123 在「后台保持运行」开启时，把普通远端 HTTPS MP4 交给 Android DownloadManager。分配任务时沿用队列与 Wi-Fi 限制。应用专属目录保留文件，系统完成通知可重新唤起保存工作，重新进入进程也能按剧集接回原任务。成功状态、字节数、本地 MP4 和视频轨道通过后才进入原有保存与登记流程。带专用请求头、独立音轨／字幕、应用内代理的 HLS 和应用可见的 VPN 走原路径。系统拒绝接单或返回无效文件时，可退回原下载器。

真机区分宿主暂停应用与暂停系统下载服务时，使用同一条较大的直链视频。记下队列已下载 MB，锁屏 2–3 分钟，解锁后立即对照。普通崩溃日志中的 `Download system sample` 含同一系统任务在断档前后的字节数，`Download system fallback` 给出回退原因。系统请求完成和 Anikku 正式保存分别记录。

### 本地 TS 保存前的时长校验（0124）

Anikku 的播放器和 FFprobeKit 共用进程内的 libav 日志。播放器使用该回调时，探测结果可能进入播放器日志，导致完整分片在保存时被误拒。每次探测通过 FFprobeKit 1.18 的 `-o` 写入独立私有文件，并使用新线程隔离该版本保留的原生输出路径。校验继续比对分片总字节、播放清单及容器、视频和音频的时长。失败时记录任务编号和具体原因，「继续」可复用同一清单的分片。

## 2026-11-23 内置浏览器的系统手势条（0125）

来源打开的 WebViewActivity 启用透明导航栏，窗口随输入法调整大小。它和应用内 WebViewScreen 共用网页布局。网页铺到系统手势条下方，可点的系统导航键、输入法和屏幕缺口继续占用各自的空间。系统负责绘制手势条。

NavigationChromeWebViewInsetsTest 向 Compose 布局分发 Android 窗口边距，通过原生 WebView 的布局检查手势、键盘开合、底部和侧边导航键以及缺口。卓易通的外观和输入体验需在设备上确认。

## 2026-11-23 来源设置返回栏和卓易通手势区（0126）

来源设置由 Compose 承载 AndroidX PreferenceFragment。宿主使用书架的固定磨砂栏，把首尾安全间距交给 RecyclerView，行可以滚过透明栏，首项和末项仍能完整操作。来源自己提供的偏好项继续使用 AndroidX 原生控件。

来源设置和内置网页共用窗口边距处理。对于把底部细手势区同时报告为导航、可点击区域或隐藏输入法的兼容窗口，页面可延伸到手势条后方。输入法、完整系统导航键和屏幕缺口保留空间。窗口显式请求在手势条下方布局并清除导航栏底色。

NavigationChromeSourcePreferencesInsetsTest 用原生 RecyclerView 检查首末项、滚动、顶栏容器和导航模式切换。NavigationChromeWebViewInsetsTest 覆盖重复报告的细手势区与键盘开合。卓易通的最终绘制效果需要真机确认。如仍出现色带，复现后可从日志中的 `native page source-settings` 或 `native page web` 读取窗口高度、页面边界和系统边距。

### 续传时保持来源提供的清晰度（0127）

MissAV 本地 HLS 自动选中备用清晰度后，队列保存该任务的高度。单项继续、全队列恢复和进程重开都会向插件读取最新地址，并优先匹配已选高度。不同清单按原指纹隔离缓存，显式重新下载会重置选择。插件刷新仍然拒绝两个并发请求中相邻的分片时，可使用原有的一次备用档；备用档也被拒绝则将任务留在可继续状态。读取插件视频列表遇到响应体提前结束时，仅重新读取一次。队列中没有新字段的旧任务仍可沿用原缓存。

### 首页底部留白与手动换下载画质（0128–0129）

0128 与 Mihon 0108 共享胶囊首帧尺寸。Anikku 的 Scaffold 单独跟踪父节点消耗的安全区，同时处理投屏控制条的实测高度。「更多」从设置返回、浏览插件末行及其他首页列表共用此底部留白。

0129 将内置下载队列的「继续下载」与「换画质重新下载」分开。MissAV 分片遇到 HTTP 401/403 可刷新同一分辨率的地址一次；再次拒绝会保留分片并显示错误。0127 的自动降档由队列内的手动选择取代。菜单重新读取来源提供的画质，无法取得已选分辨率时提示重新选择。不同画质使用独立的分片缓存；旧队列仍能读取原有高度记录。外部下载器与在线播放沿用各自的选择逻辑。

0130 将打开的菜单和画质对话框绑定到相应剧集；其他任务完成后队列重排时，菜单操作仍会检查原任务，对话框显示剧集名并在任务移除时关闭。

### MissAV 分片间歇返回 403（0131）

preview.72 上出现两种可区分的现象。日志记录到一条 1080p 在从缓存恢复约 1.18 GB 后，第 564/2009 片返回 HTTP 403；另一条 720p 在第 99/1730 片返回 403，同期其他剧集仍有传输。旧版在刷新同画质地址后再次收到拒绝时会取消同一剧集的两个分片任务。手动从头重下会清除该剧集的分片缓存，从第一片开始增长的字节数无法证明原缺片已经恢复。

0131 允许其余可取分片先写入原缓存。相邻请求连续四次被拒后，先取一个距离较远的待下载分片；两处都被拒才提前结束该轮。已校验绝大部分、只余至多八片时，可逐片补齐。自动重取沿用插件提供的同画质地址，分片拒绝后的两次退让分别为 8 秒和 24 秒。没有进展的整段拒绝最多刷新一次，孤立缺片最多两次；一轮实际新增至少 16 片后可处理新的拒绝，全任务最多六次自动刷新。「继续下载」重验对应清单下的缓存，「从头重新下载」清除该剧集的旧分片。持续失败会显示片号，所有片齐备后才进入原有封装与保存流程。

回归用可控响应验证分散缺片、相邻七片被拒、整条拒绝、恢复后再次遇到拒绝、等候期间暂停，以及恢复后的完整 TS 字节顺序。只改 Anikku 内置的 MissAV 本地分片路径；Mihon 图片下载及 Animeko 独立下载引擎没有这个分片任务组。

0132 在同一把分片调度锁下终止派发，避免两个并行请求在确认连续拒绝与协程取消之间多领一片。整条被拒的长清单每轮至多发出六个分片请求。

### MissAV 长清单和完整分片的本地封装（0133）

preview.73 的四个下载在读取清单时触及 1 MiB 上限。0133 对 MissAV 本地分片清单逐行解析，限制总量 16 MiB、单行 1 MiB，保留原有 20,000 片上限。缓存指纹按原编码逐片更新，旧版已校验的分片可继续使用。普通远端播放列表的时长探测沿用原路径。

另一个任务的分片已经齐全，Matroska 已写约 182 MB 后 FFmpeg 返回 -22。完整本地输入在出现此错误并已有部分输出、或有明确 AAC 格式错误时，可进入原有 TS 恢复流程。存储与权限错误继续按失败处理。按原顺序合并并核对总字节数，FFprobe 对容器、视频和音频时长分别校验，全部通过才交付下载文件。

已扫完整张清单但仍有 403 缺片时，队列错误显示已保留片数与总片数，日志列出最多十二个缺片序号。遇到大范围拒绝而提前停下时只显示实际观察到的片号。保持已选画质，以全部分片齐备作为进入封装的前提。

### MissAV 续传时重新取源与复用分片（0134）

preview.74 的任务 1837 保留了 1,833/1,837 片，连续三轮都缺同样 4 片。任务 1736 的缓存还缺 388 秒，每轮大范围拒绝都抽到前后相同的位置。两次失败发生在锁屏前。

已选定画质的 MissAV 内置下载在续传和自动刷新时，对插件同步读取的作品页、主播放清单重新请求，在恢复分片时也要求重新验证清单。提前停止一轮后，将本轮来源明确拒绝的位置以位图保存在该清单的私有目录。下次优先处理尚未尝试的缺片，保留原有的并发上限、退避与停止条件。队列显示实际保留片数，日志分别记录还没请求的片数、清单摘要和从旧清单复用的片数。

旧缓存继续用原指纹。对已识别的 VOD，同一集、同一画质的新清单部分变动时，应用核对分片序号、时长、完整资源地址、请求头和代理参数（含密钥地址与 IV）。条件吻合且文件系统支持时，使用硬链接复用已验证的片；有变化的片重新请求。只有全部分片通过检查才封装。手动换画质仍有独立缓存。

回归覆盖可缓存的作品页与主清单、广泛拒绝后的有限请求、进程重启后的补缺，以及 1,837 片清单中同一组四个缺口和已缓存相邻片换地址时的完整输出。

### MissAV 跳转后的点播清单和缺片时间（0135）

插件代理会跟随 HTTP 跳转读取播放清单，随后仍用跳转前的地址解析相对路径。已在云端用相同的 16 秒 1080p 视频对照 Chromium 和发布版下载代码。清单换了目录，八片中两片使用相对路径。锁定 1080p 的网页完整播放，旧下载请求旧目录并保留六片。修复后从来源实际返回的清单地址解析这两片，复用了六片缓存，整段视频和原音轨逐字节一致并完整解码。

适配仅在 MissAV 内置下载通过本地代理读取对应清单期间启用。来源客户端实际跟随跳转且成功返回有限点播清单后，按最终 URL 解析相对的分片和标准 URI 属性。保留原画质、既有访问条件和来源返回的拒绝。未跟踪的请求、直播、含未支持资源标签的清单与 HTTPS 降级维持来源原处理。

缺片错误另显示视频中的起始时间。插件错误正文能确认时，诊断区分上游媒体分片与密钥请求，只记目标类别。云端作品页的访问挑战与真机已获取清单后的分片拒绝属于不同阶段。手机上的具体原因仍由原选画质的实际续传结果核对。

### 手动按时间补齐低画质片段（0136–0137）

下载队列的 MissAV 失败或暂停任务可选「用低画质补缺」。整集原画质和补缺画质分别持久化。只向同集同组点播清单索取缺少时段，保留已核验的原片，允许两档以不同数量的分片覆盖同一段时间。暂停、重开或补缺失败后可以继续。补缺菜单也可恢复为只用原画质。

补缺缓存按原清单、所选档位、来源资源及请求头隔离。合成前核对缺口边界、视频关键帧、音视频编码、轨道和时间戳。合成 MPEG-TS 时重新衔接各 PID 的连续计数，保持编码内容及音画时间戳，成片还要通过音视频时长检查。两档不同步、缺片仍被拒或媒体不完整时，任务保留并显示原因。

对照测试发现，上游代理的图像特征检测偶尔会误删正常 TS 内的数据。只在补缺或重取已知损坏片时观察同一请求的成功明文响应。确认数据包完整、代理结果为同一内容的删节并且响应唯一时，使用原有响应的数据。来源的拒绝继续作为失败处理。真实传输回归用自制 16 秒双画质视频，在 .76 缓存上只取两个低画质片，逐包核对视频和音频并完整解码。

0137 覆盖本地代理请求已取消、旧的远端响应晚于续传返回的情况。旧响应不能覆盖续传的暂存文件。

### MissAV 续传与同一分片的播放对照（0138）

续传和手动补缺会重新验证相应的播放清单。请求视频分片时沿用插件为该画质提供的请求头。旧版把清单的 `Cache-Control: no-cache` 也交给了分片，插件本地代理会继续转发给上游。在自制视频、真实插件代理和 OkHttp 缓存上的对照中，源站临时返回 503 时，旧版重复请求了仍在有效期的分片。修正后可正常读出。来源一直拒绝的分片，两条路径仍报告 403。

原画质下载收到明确来自媒体文件的 403 时，应用在内存中短时保留该地址的摘要。同进程 30 分钟内，用应用播放器锁定同一集和画质，播放到报错时间。等其他 MissAV 分片下载停下后，若播放器请求同一地址，普通日志会写入 `HLS playback comparison`，包括片号、时点、播放状态码、缓存与跳转标记。对照不会额外联网，也不输出媒体地址或请求头。没有匹配记录时，尚无法判断同一资源的播放结果。

### 补缺优先保留原画质与已完成队列项（0139）

普通续传用轻量检查识别旧分片，跨画质拼接需要校验完整的 TS 数据包。旧版会直接把新增的校验缺口分配给低档。补缺现在先复用已通过校验的原片和已经下载完整、覆盖相同时段的低档补片。余下时段优先读取原档，明确被拒、缺失或成功响应仍然无法得到完整媒体时才使用所选低档。网络读取中断会保留进度。两档连续被拒时，下一次手动继续会重新核对相关原片。原始缓存文件与低档缓存隔离，沿用 0136 的拼接边界验证。日志的 `Download HLS original check` 给出实际重试、恢复和已有低档覆盖的片数，播放对照也支持失败的低档媒体请求。

续传在缓存盘点完成前保留内存中的进度。队列重排取消工作协程时，已经通过最终存储校验并登记为已下载的项目会从队列与队列存储移除。未完成项和用户暂停项仍可继续。日志中如有 `Download saved` 紧跟 `worker cancelled ... state=DOWNLOADED`，可按这个交错时序做回归。

## 2026-11-26 · SyncYomi v2 视频书架（0140）

首次连接以带 API 密钥的 capabilities 探测版本，再读取服务器快照确认书架类型。新的视频密钥使用规范作品、剧集和分类字段并带 Anikku 标记。漫画、混合数据或无法识别的快照会中止写入。已有原生 v1 视频密钥继续走原协议。v1 上传失败或发生 ETag 冲突时，客户端保留待同步状态。

v2 检查点按服务器及密钥隔离，保存于 Android 私有非备份目录。先恢复服务器已裁定的条目，再提交游标。作品及剧集的源内路径保作身份，额外保留可解析的作品网页、海报和预览图地址、分季关系及播放进度。公网连接使用 HTTPS，重定向不会携带密钥。开启「资料库变更后同步」会用 WorkManager 合并收藏、分类和资料修改。

本地和 CI 运行 `:app:testPreviewUnitTest --tests '*SyncYomi*'`。复核时用独立的测试服务器与密钥，覆盖同名分类、重复请求、不同步的字段、取消收藏、播放回退和混合密钥。发布后仍需在卓易通真机验证 WorkManager 延迟与进度往返。

## 2026-12-13 图文来源的图片查看器（0141）

Idol Complex Xun 和 Sankaku Complex Xun 的原图、GIF 在内置模式使用 ReaderPageImageView，支持手势缩放、点击隐藏控件、图集翻页。混合集合按实际解析结果选择图片或视频，滑到视频时手动播放。只在图片解码成功后按隐身设置登记历史和已看。图片临时文件在交给解码器前取消目录项，离页关闭。没有改动其它来源的媒体判定、外部播放器或下载格式。Mihon 直接使用漫画阅读器，Animeko 不加载这两个 Aniyomi 来源。

### 浏览返回和翻页（0142）

详情退出后保留协程取消，不再把已取消的推荐搜索或网址查询当错误报告。分页只在首屏无数据时走空结果提示，后续明确没有下一页的空列表正常结束。去重在写入本地成功后提交，写入失败可用同一页重试。网络和站点错误仍可见。
