# awesome-dsh-plugin-cn

> DeepSeek Harness (dsh) 插件精选列表 — 中文社区维护，面向国内开发者

[![dsh-plugin](https://img.shields.io/badge/dsh--plugin-ecosystem-4D6BFE?style=flat-square)](https://github.com/topics/dsh-plugin)
[![awesome](https://img.shields.io/badge/awesome-list-FC60A8?style=flat-square)](https://github.com/sindresorhus/awesome)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

[English](README.en.md) | 中文

本列表收录 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 生态中值得关注的社区插件，每个插件附带**国内可用性评分**，帮助国内开发者快速筛选。

> **什么是 dsh？** DeepSeek Harness 是一个"一切皆插件"的 Agent 框架，基于 Cordis 构建。模型适配器、工具、沙箱、会话日志都是可热替换的插件。

---

## 国内可用性说明

| 标记 | 含义 |
|------|------|
| 🟢 国内可用 | 无需代理，国内网络直接使用 |
| 🟡 部分可用 | 核心功能可用，部分依赖需代理 |
| 🔴 需要代理 | 依赖海外服务，国内网络受限 |

---

## 目录

- [UI 增强](#ui-增强)
- [计费与用量统计](#计费与用量统计)
- [记忆与知识持久化](#记忆与知识持久化)
- [模型与提供方](#模型与提供方)
- [代码与开发工具](#代码与开发工具)
- [工作流与自动化](#工作流与自动化)
- [主题与皮肤](#主题与皮肤)
- [桌面与移动端](#桌面与移动端)
- [其他工具](#其他工具)

---

## UI 增强

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui) | DSH Web UI 皮肤与增强组件集合 | 4.6k | 🟢 国内可用 |

## 计费与用量统计

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-whale-meter](https://github.com/topics/dsh-plugin) | 用量等级（🐟→🐳）+ 可分享统计卡片，支持 46 个模型 | - | 🔴 需要代理（不含国内模型定价） |
| [dsh-bill](https://github.com/topics/dsh-plugin) | 逐轮成本明细 + 预算预警 + 基于 models.dev 的 8000+ 模型定价 | - | 🔴 需要代理 |

## 记忆与知识持久化

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [OpenViking](https://github.com/volcengine/OpenViking) | 字节跳动出品，自进化上下文数据库，跨会话 Agent 记忆 + RAG | 29.5k | 🟡 部分可用 |
| [EverOS](https://github.com/EverMind-AI/EverOS) | 便携记忆层，适配多种 Agent 框架 | 12.1k | 🔴 需要代理 |

## 模型与提供方

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-model-search](https://github.com/topics/dsh-plugin) | 模型搜索与切换面板 | - | 🟢 国内可用 |

## 代码与开发工具

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-code](https://github.com/topics/dsh-plugin) | VS Code 扩展，一键从编辑器触发 dsh headless 任务 | - | 🟢 国内可用 |
| [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) | 终端原生 AI 编程 Agent | 34.8k | 🟢 国内可用 |

## 工作流与自动化

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-pomodoro](https://github.com/topics/dsh-plugin) | 番茄工作法计时器，集成到 dsh 会话 | - | 🟢 国内可用 |

## 主题与皮肤

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-neo-skin](https://github.com/topics/dsh-plugin) | 科技感深色主题 | - | 🟢 国内可用 |

## 桌面与移动端

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) | DSH 插件生态桌面客户端 | 13.8k | 🟢 国内可用 |

## 其他工具

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [YAO](https://github.com/YaoApp/yao) | 多设备自托管 Agent 工作区 | 7.7k | 🟢 国内可用 |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | 官方英文精选列表（本列表的英文参考源） | 9k | 🟢 国内可用 |

---

## 本周新增

> 每周同步更新，追踪生态最新动向

- 暂无（首次发布）

---

## 如何提交插件

1. 确认你的仓库已添加 [`dsh-plugin`](https://github.com/topics/dsh-plugin) GitHub 话题
2. 在本仓库提交 [PR](CONTRIBUTING.md)，按对应分类添加一行
3. 请附上国内可用性说明

---

## 相关资源

- [DeepSeek Harness 官方仓库](https://github.com/deepseek-ai/deepseek-harness)
- [dsh-plugin GitHub 话题](https://github.com/topics/dsh-plugin)
- [DeepSeek Harness 官方文档](https://deepseek-harness.github.io/deepseek-harness/)
- [官方英文精选列表](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)

---

<p align="center">
  <sub>由中文社区维护 · 每周更新 · 欢迎 PR</sub>
</p>
