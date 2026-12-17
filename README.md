# Madby

Madby is an Emby plugin release package. The current build is checked against official Emby 4.8.10.0, 4.9.5.0, 4.10.0.40, 4.10.1.0, 4.11.0.13, 4.11.0.21, 4.11.0.24 and 4.11.0.26 assemblies.

## Features

- DIAN115 media information lookup with native Emby scan fallback.
- Automatic batching for large scans on compatible DIAN115 servers.
- Media-info JSON snapshot persistence and restore.
- External subtitle scan and immediate registration after native Emby subtitle downloads.
- Media library checks, pinyin search and comparison of video versions.
- Per-library fast import and independent TMDB episode group matching.
- Scheduled numbering checks, per-series overrides and mapping previews.
- Intro and credits detection with separate library scopes.
- Missing primary image refresh for movies, series, seasons, episodes and videos.
- Chapter marker cleanup and media-library maintenance tasks.
- Memory cleanup and batch-task resource recovery.
- Optional hiding of media libraries with no indexed media items.
- Built-in auto update from GitHub Releases.

## Latest Build

Download:

- [Latest release](https://github.com/madbrolab/madby/releases/latest)

Download the single plugin file [Madby.dll](https://github.com/madbrolab/madby/releases/latest/download/Madby.dll).

## 最新更新 0.3.24

- 修复 Emby 4.11 部分版本深度删除补丁加载失败的问题，避免同一条目在一次删除中重复清理。
- 恢复播放优先探测、入库预探测和 ISO 外部探测工具路径设置。
- 修复无头像人物和空媒体库过滤失效，以及 TMDB 图片请求未按配置转发的问题。
- 修复片头识别和整季标记更新，适配 Emby 4.11.0.26。

已验证 Emby 4.11.0.21、4.11.0.24 和 4.11.0.26。无需更新 DIAN115。

SHA256

`5e26a2320df80fa08b8d85cd330978c7b5260e0564c6f7975bb2803c030898c6  Madby.dll`

## Install

1. Download `Madby.dll` from the latest release.
2. Stop Emby and copy `Madby.dll` into its `plugins` directory.
3. Start Emby.
4. Open the Madby plugin page in Emby and configure it.

## Note

This repository publishes only the project overview and release artifacts. Source code is not included.
