# Deskgram 2 Telegram 自动化平台

![Deskgram 2 Overview](assets/screenshots/hub__overview__zh.png)

Deskgram 2 是一个围绕 Telegram 自动化工作流构建的平台，包含账号管理、私信群发、AI 模块、受众收集、批量订阅、代理基础设施和任务控制面板。

[官网](https://deskgram2.com/) | [Telegram Bot](https://t.me/DG2welcomebot) | [Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=cn) | [优势说明](https://deskgram2.com/advantages)

## 交互式 Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Fhome&lang=cn)

在浏览器中体验这个模块: [打开 Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Fhome&lang=cn)

如果你想先判断这个模块是否适合当前场景，可以先打开 web preview，在浏览器里看看界面结构，再决定是否继续安装和配置。



## 平台概览

| 模块 | 用途 |
|---|---|
| 账号面板 | 管理 Telegram 账号、分组、筛选和基础工作区 |
| 任务面板 | 监控运行中的流程、状态和执行结果 |
| 设置 | 配置系统参数、API Key、AI 提供商和通知 |
| 私信群发 | 对准备好的受众执行私信触达流程 |
| 神经评论 | 对 Telegram 新帖子执行 AI 评论和跟进 |
| 受众收集 | 从群组、聊天或其他来源整理用户基础 |
| 批量订阅 | 批量加入频道、群组和文件夹 |

## Deskgram 2 适合做什么

- 构建 Telegram 自动化工作流；
- 管理多账号和代理基础设施；
- 为私信、邀请、收集和 AI 场景提供统一界面；
- 在一个工作区里集中处理任务、日志和状态。

## 快速开始

1. 先完成设置、账号和代理的基础准备。
2. 根据目标选择受众收集、私信群发、神经评论或批量订阅模块。
3. 在任务面板中跟踪执行状态和结果。
4. 通过相关模块之间的链接继续扩展工作流。

## 界面预览

### 平台总览

![Platform Overview](assets/screenshots/hub__overview__zh.png)

### 账号面板

![Accounts Panel](assets/screenshots/accounts-list__main__zh.png)

### 任务面板

![Tasks Panel](assets/screenshots/tasks-list__main__zh.png)

### 设置

![Settings Panel](assets/screenshots/settings__main__zh.png)

## 推荐阅读路径

| 目标 | 先看什么 |
|---|---|
| 做 Telegram 私信触达 | 受众收集 -> 私信群发 |
| 做帖子互动和 AI 评论 | 神经评论 |
| 批量加入频道或群组 | 批量订阅 |
| 搭建稳定基础设施 | 账号面板 -> 设置 |

## 执行型仓库

- [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh)
- [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh)
- [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh)
- [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh)

## 基础设施与控制仓库

- [邀请模块](https://github.com/Deskgram-2/telegram-invite-tool-deskgram-zh)
- [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh)
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh)
- [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)
- [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh)

## 已发布中文仓库之间怎么衔接

- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh) -> [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh) -> [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh) 构成基础设施层。
- [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) -> [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh) 是当前中文波次里最直接的触达链路。
- [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh) -> [邀请模块](https://github.com/Deskgram-2/telegram-invite-tool-deskgram-zh) 适合增长和环境准备。
- [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh) -> [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh) -> [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh) 是当前中文 AI/执行/控制链。

## 推荐工作流链路

- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh) -> [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh) -> [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh) -> [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) -> [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh)
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh) -> [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh) -> [邀请模块](https://github.com/Deskgram-2/telegram-invite-tool-deskgram-zh)
- [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh) -> [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh) -> [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)
- [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) -> [邀请模块](https://github.com/Deskgram-2/telegram-invite-tool-deskgram-zh) -> [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh) -> [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh) -> [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) -> [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh)

## 想最快拿到第一个结果，该怎么选

| 如果你最想先拿到的结果是 | 更推荐的路径 |
|---|---|
| 可用受众基础和私聊触达 | [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) -> [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh) |
| 社区增长和环境准备 | [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh) -> [邀请模块](https://github.com/Deskgram-2/telegram-invite-tool-deskgram-zh) |
| AI 驱动的帖子互动 | [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh) -> [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh) |
| 在任何执行前先把基础设施搭好 | [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh) -> [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh) -> [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh) |

## 相关仓库

- [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh)
- [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh)
- [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh)
- [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh)

## FAQ


### 可以先查看界面再决定是否安装吗？

可以。这个 README 里已经有直接的 web preview 链接，你可以先在浏览器中打开模块，看看界面和结构，再决定是否继续安装和配置账号。

### Deskgram 2 更像单个工具还是完整平台？

更接近完整平台，因为它把账号、基础设施、执行模块和任务控制放在同一个工作区里。

### 从哪个模块开始最合适？

通常先准备设置、账号和代理，然后再进入受众收集、私信群发或 AI 模块。

## 入门 FAQ

### 如果我还没有用户基础，应该先从哪里开始？

通常先把账号和基础设施准备好，然后在 [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) 和 [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)

## discovery 指南

- [频道与群组搜索](https://github.com/Deskgram-2/telegram-channel-search-deskgram-zh)
- [相似频道搜索](https://github.com/Deskgram-2/telegram-similar-channels-deskgram-zh)
- [评论受众收集](https://github.com/Deskgram-2/telegram-comment-audience-parser-deskgram-zh)
- [聊天活跃用户收集](https://github.com/Deskgram-2/telegram-active-chat-users-parser-deskgram-zh) 之间做选择，看你是先需要用户基础，还是先需要环境层。

### 哪条路线通常最容易最快看到结果？

最容易尽快看到结果的路线通常是 [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) -> [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh)，因为它能最快把准备好的基础变成可衡量的触达流程。

### 如果我暂时不用 AI，Deskgram 2 还有价值吗？

有。AI 只是平台的一部分。基础设施、受众收集、邀请、批量订阅和普通私信流程本身就已经很有价值。

