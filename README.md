# B站充电视频下载器

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/zhaochengbiao005/mitnc/blob/main/LICENSE)

一个面向 Windows 桌面的 B站视频下载工具，支持视频解析、清晰度选择、批量下载、弹幕处理、音频导出和下载历史管理。

> 本项目仅用于个人学习、备份与技术研究。请遵守 B站用户协议、版权规则和内容创作者权益，不要用于未授权传播。

## 项目亮点

- 视频链接解析：支持普通 BV 链接、多个链接、合集/多 P 视频解析。
- 高清下载：支持 360P 到 1080P、1080P+、1080P60、4K、HDR、杜比视界、8K 等画质选项，实际可用画质取决于账号权限和视频源。
- 音频导出：支持音频下载与 MP3 转换。
- 弹幕处理：支持外挂 ASS 弹幕文件，也支持烧录弹幕到 MP4。
- 批量下载：支持合集内当前视频下载、全部下载和多任务队列。
- 本地登录：支持扫码登录，Cookie、配置和历史记录保存在本机。
- 开箱合并：打包时内置 FFmpeg 资源，用于视频/音频合并和弹幕烧录。
- 桌面体验：中文界面、下载历史、设置页、隐藏侧边栏、B站风格视觉。

## 下载安装

在 GitHub Releases 页面下载最新的 Windows 应用安装包，双击安装完成后即可使用。

安装完成后，打开“B站充电视频下载器”，粘贴 B站视频链接，解析成功后选择画质、线程数和弹幕处理方式，然后点击下载。

## 使用说明

- 普通公开视频可以直接解析和下载。
- 部分高清画质、充电专属内容或会员内容需要先在应用内登录 B站账号。
- 多 P 或合集视频解析成功后，可以下载当前视频，也可以批量下载全部视频。
- 在设置页可以调整同时下载的任务数（1–16，默认 2，保存后重启生效）。
- 勾选外挂弹幕会生成同名 ASS 弹幕文件；选择烧录弹幕会生成带弹幕的 MP4 文件。
- 下载完成后，可以在下载历史中查看记录并打开文件所在目录。

## 本地数据

安装版会优先把配置、历史、Cookie、日志和默认下载目录放在应用安装相关目录下，避免数据分散到多个系统目录。

常见数据包括：

- `config.json`：应用设置。
- `cookies.json`：登录 Cookie。
- `history.json`：下载历史。
- `downloads/`：默认下载目录。
- `logs/`：运行日志和崩溃日志。

## 从源码构建

需要 Node.js 18+ 和 Rust（stable，MSVC toolchain）：

```bash
cd rust-bilibili
npm install
npm run tauri dev      # 开发调试
npm run tauri build    # 打包 Windows 安装包
```

验证改动：

```bash
npm run lint && npm run build   # 前端类型检查 + 构建
cd src-tauri && cargo test      # Rust 单元测试
```

构建脚本会自动准备 FFmpeg 资源（`npm run prepare:ffmpeg`，基于 ffmpeg-static）。开发调试时若本机已安装 FFmpeg，也可直接使用系统 PATH 中的版本。

## 链接

- 我的 B站主页：[https://space.bilibili.com/228533833](https://space.bilibili.com/228533833)
- 项目仓库：[https://github.com/zhaochengbiao005/bilibili-charging-video-downloader](https://github.com/zhaochengbiao005/bilibili-charging-video-downloader)

## FFmpeg 相关许可说明

本应用依赖 FFmpeg 完成视频合并、音频转换和弹幕烧录等功能。FFmpeg 是独立的开源项目，相关版权和许可归 FFmpeg 项目及其贡献者所有。

随安装包分发的 FFmpeg 组件会保留对应的许可说明文件。使用本应用时，请同时遵守 FFmpeg 的相关许可条款。

FFmpeg 官网：[https://ffmpeg.org/](https://ffmpeg.org/)

## 开源许可

本项目基于 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（`LicenseRef-MITNC-1.0`）发布。
