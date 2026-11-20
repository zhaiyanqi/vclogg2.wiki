# VCLogg2 日志查看指南

[English](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Home)

一次请求超时了，哪一行能看出它在等谁？在 VCLogg2 里打开日志，搜索 `timeout`，点一下命中行，就能连同前后的记录一起读。Windows、macOS 和 Linux 都可以在本机完成这次排查。

![操作示意：搜索命中第 2、4 行，选中结果第 4 行，在上方原文看到同一行及其上下文](https://raw.githubusercontent.com/wiki/zhaiyanqi/vclogg2/images/zh-CN/search-context.png)

## 跟着示例查一次

| 手头的线索 | 可以查出什么 |
| --- | --- |
| 一份五行日志 | 找到超时前一行的上游服务名，再把那一行标出来。[开始第一次排查](https://github.com/zhaiyanqi/vclogg2/wiki/Getting-Started) |
| 同一请求经过网关和支付服务 | 在目录里找出四条相关记录，按时间读出哪一端先报错。[下载两份日志并搜索](https://github.com/zhaiyanqi/vclogg2/wiki/Search-and-Filters#在磁盘目录里找同一笔请求) · [对照合并时间线](https://github.com/zhaiyanqi/vclogg2/wiki/Result-Export#把两个服务的记录排成一条时间线) |

第一次使用可以先[按平台选择安装包](https://github.com/zhaiyanqi/vclogg2/wiki/Installation)。

## 你想做什么？

| 我手头的任务 | 从这里开始 |
| --- | --- |
| 打开一个文件、一批日志，或接着读昨天的文件 | [打开文件与文件夹](https://github.com/zhaiyanqi/vclogg2/wiki/Opening-Files) |
| 在当前日志或整个目录里找一句话 | [搜索日志](https://github.com/zhaiyanqi/vclogg2/wiki/Search-and-Filters) |
| 用同事分享的过滤器查自己的日志 | [下载和使用在线过滤器](https://github.com/zhaiyanqi/vclogg2/wiki/Cloud-Filters) |
| 记住一行，并留下它值得关注的原因 | [行标记、颜色与高亮](https://github.com/zhaiyanqi/vclogg2/wiki/Marks-and-Highlighting) |
| 字太小、行太密，想换一种读法 | [调整字体与行距](https://github.com/zhaiyanqi/vclogg2/wiki/Settings) |
| 用键盘查找、跳行或做标记 | [快捷键速查](https://github.com/zhaiyanqi/vclogg2/wiki/Keyboard-Shortcuts) |

服务还在运行时，可以跟到最新一行；要把排查结果发给同事，可以只导出相关行。[跟随动态日志](https://github.com/zhaiyanqi/vclogg2/wiki/Live-Logs) · [导出结果](https://github.com/zhaiyanqi/vclogg2/wiki/Result-Export) · [更多排查场景](https://github.com/zhaiyanqi/vclogg2/wiki/User-Guide)

## 帮助与开发

[常见问题](https://github.com/zhaiyanqi/vclogg2/wiki/Troubleshooting) · [隐私说明](https://github.com/zhaiyanqi/vclogg2/wiki/Privacy-Notice) · [架构](https://github.com/zhaiyanqi/vclogg2/wiki/Architecture) · [从源码构建](https://github.com/zhaiyanqi/vclogg2/wiki/Building) · [参与贡献](https://github.com/zhaiyanqi/vclogg2/wiki/Contributing)
