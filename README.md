# Madby

Madby is an Emby plugin release package. The current build is checked against official Emby 4.8.10.0, 4.9.5.0, 4.10.0.40 and 4.10.1.0 assemblies.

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

## 最新更新 0.3.23

- Madby 可独立使用剧集组，自动匹配 TMDB 编号，支持按计划核对已有媒体库。
- 可按剧预览并固定顺序，批量调整连续集数。已同步且校验通过的旧规则自动保留。
- 单集资料和剧照按映射补齐，同一本地季跨多个官方季时，片头片尾分开识别和继承。

在「Madby → 元数据」开启「启用剧集组」并保存即可，无需配置 DIAN115。

SHA256

`26ff5caca99667011800cf734d71c4a38922f046ff5af1c619c7e874b41f3e62  Madby.dll`

## Install

1. Download `Madby.dll` from the latest release.
2. Stop Emby and copy `Madby.dll` into its `plugins` directory.
3. Start Emby.
4. Open the Madby plugin page in Emby and configure it.

## Note

This repository publishes only the project overview and release artifacts. Source code is not included.
