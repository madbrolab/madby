# Madby

Madby is an Emby plugin release package. The current build is checked against official Emby 4.8.10.0, 4.9.5.0, 4.10.0.40 and 4.10.1.0 assemblies.

## Features

- DIAN115 media information lookup with native Emby scan fallback.
- Automatic batching for large scans on compatible DIAN115 servers.
- Media-info JSON snapshot persistence and restore.
- External subtitle scan and immediate registration after native Emby subtitle downloads.
- Media library checks, pinyin search and comparison of video versions.
- Per-library fast import and optional episode numbering from DIAN115.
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

## 最新更新 0.3.22

- 支持按媒体库开启快速入库，缺失封面可稍后补齐。大批量扫描自动合并媒体信息查询，减少限流等待。
- 播放时优先处理所选版本，需要探测时直接交给 Emby，避免等待后台重试。
- 设置整合为六个页签，新增拼音搜索、媒体版本对比、剧集组同步和失败条目批量重试。
- 修复片头片尾标记越界、单集样本误用于整季的问题。
- 修复异常回执导致通知丢失、检查更新时误保存其他设置的问题。

批量查询和剧集组同步需要支持相应功能的 DIAN115。旧版仍可单条查询。

SHA256

`ca140e156c59ea8d4414ce613952e5294b6506f7351604afefc992d01196fad7  Madby.dll`

## Install

1. Download `Madby.dll` from the latest release.
2. Stop Emby and copy `Madby.dll` into its `plugins` directory.
3. Start Emby.
4. Open the Madby plugin page in Emby and configure it.

## Note

This repository publishes only the project overview and release artifacts. Source code is not included.
