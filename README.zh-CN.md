# Gatefold

[![Release](https://img.shields.io/github/v/release/wenhaiz/Gatefold-releases)](https://github.com/wenhaiz/Gatefold-releases/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2014%2B-lightgrey)](https://www.apple.com/macos/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-lightgrey)](LICENSE)

[English](README.md) | 简体中文

一个轻量级 macOS 菜单栏应用：实时感应 Apple Music 当前播放的曲目，在你点开需要时，调用大模型流式生成「唱片内页（Liner Notes）」风格的歌曲背景导读，并持久化到本地缓存。

## 核心特性

- **实时感应，不打扰**：监听系统 `com.apple.Music.playerInfo` 通知与 Apple Music 进程状态；Apple Music 未运行时不会主动拉起它。
- **按需生成，省额度**：切歌只更新当前曲目与查询本地缓存，只有点击「生成背景介绍」或「重新生成」时才请求模型，并逐字流式渲染。
- **OpenAI 兼容接口（API Key 可选）**：支持自定义 `Base URL`、`Model` 与 `API Key`，兼容 OpenAI、DeepSeek、OpenRouter、Gemini（OpenAI 兼容接口），以及 Ollama、本地网关等免鉴权服务。
- **本地 CLI 订阅复用**：支持直接调用本机已登录的 `claude`（Claude Code）、`codex`（Codex CLI）或 `agy`（Antigravity CLI），无需额外 API Key，支持自动路径探测、自定义路径、模型覆盖与流式输出。
- **专辑封面自动回退与缓存**：优先读取 Apple Music 本地封面，不可用时自动回退到 iTunes Search API 获取，并做内存与磁盘 LRU 缓存。
- **本地优先存储**：API Key 保存在 macOS 钥匙串（`com.wenhaiz.app.Gatefold`），曲目导读与封面缓存保存在 `~/Library/Application Support/Gatefold/`。
- **自动检查更新**：支持启动时与每 24 小时自动检查 GitHub Releases 最新版本，也可在设置页手动检查并一键下载安装包。

## 系统要求

- macOS 14.0（Sonoma）及以上
- Apple Music 应用
- 一个 OpenAI 兼容接口或已登录的本地 CLI（`claude`、`codex` 或 `agy`）

## 安装方式

1. 前往 [GitHub Releases](https://github.com/wenhaiz/Gatefold-releases/releases) 下载最新的 `Gatefold-<version>-macos.zip`（通用二进制，支持 Apple Silicon 与 Intel）。
2. *（可选）* 使用同目录下的 `.sha256` 文件校验完整性：

   ```bash
   shasum -a 256 -c Gatefold-<version>-macos.zip.sha256
   ```

3. 解压并将 `Gatefold.app` 拖入 `/Applications`。

> **关于 macOS Gatekeeper 提示**：从 v0.0.2 起，预编译包使用 Developer ID 签名并通过 Apple 公证，可以直接打开，不会被系统拦截。

## 首次使用配置

### Apple Music 自动化权限

首次读取 Apple Music 曲目时，macOS 会弹出「Gatefold 想要控制“音乐”」权限确认框，点击允许即可；若误拒，可前往「系统设置 → 隐私与安全性 → 自动化」中重新勾选。

### 配置大模型提供方

从菜单栏打开 Gatefold 并进入设置页，可二选一配置：

#### 方式一：OpenAI 兼容接口

填写 `Base URL`、`Model` 与 `API Key`（非 `api.openai.com` 端点如本地网关可留空）：

| 提供方 | Base URL 示例 | Model 示例 |
| --- | --- | --- |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o-mini` |
| DeepSeek | `https://api.deepseek.com` | `deepseek-chat` |
| OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini` |
| Gemini（OpenAI 兼容） | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-2.5-flash` |
| Ollama（本地） | `http://127.0.0.1:11434/v1` | `qwen2.5:7b` |

#### 方式二：本地 CLI

选择「本地 CLI」并选用已安装的工具：

- `claude`（Claude Code）
- `codex`（Codex CLI）
- `agy`（Antigravity CLI）

应用会自动探测可执行文件路径，也支持在设置中指定自定义路径或覆盖默认模型。

## 本地存储与隐私

- **API Key**：保存在 macOS 钥匙串，service 为 `com.wenhaiz.app.Gatefold`。
- **导读缓存**：`~/Library/Application Support/Gatefold/cache.json`
- **封面缓存**：`~/Library/Application Support/Gatefold/artwork/`
- **网络请求边界**：不包含任何统计或遥测；仅在你主动点击生成/重新生成时请求已配置的 LLM，仅在本地封面缺失时查询 iTunes Search API，以及定时查询 GitHub Releases API 检查更新。详见 [SECURITY.md](SECURITY.md)。

## 问题反馈

如遇到问题或有功能建议，欢迎前往公开仓库提交 [GitHub Issue](https://github.com/wenhaiz/Gatefold-releases/issues)。版本变更记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可说明

Copyright (c) 2026 wenhaiz. 保留所有权利。Gatefold 为闭源免费软件，详见 [LICENSE](LICENSE)。
