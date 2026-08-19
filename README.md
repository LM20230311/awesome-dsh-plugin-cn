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

- [🏆 高星推荐](#-高星推荐)
- [🎨 设计与创作](#-设计与创作)
- [🧠 记忆与知识持久化](#-记忆与知识持久化)
- [💻 代码与开发工具](#-代码与开发工具)
- [📊 计费与用量统计](#-计费与用量统计)
- [🖥️ UI 增强](#️-ui-增强)
- [🗂️ 工作区与桌面](#️-工作区与桌面)
- [🤖 Agent 与工作流](#-agent-与工作流)
- [📚 学习资源](#-学习资源)
- [🗃️ 插件导航](#️-插件导航)
- [🛠️ 我们维护的插件](#️-我们维护的插件)

---

## 🏆 高星推荐

Star 数最高、社区影响力最大的插件，优先了解。

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [open-design](https://github.com/nexu-io/open-design) | 开源 AI 设计工具，支持原型/落地页/幻灯片/视频生成，兼容 20+ AI CLI，可导出 HTML/PDF/PPTX/MP4 | 89.1k | 🔴 需代理 |
| [reactive-resume](https://github.com/amruthpillai/reactive-resume) | 隐私优先的开源简历生成器，支持 MCP/Agent Skills 集成 | 41.1k | 🟡 部分可用 |
| [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) | 终端 AI 编程 Agent，基于 prefix-cache 稳定性设计 | 34.8k | 🟢 国内可用 |
| [OpenViking](https://github.com/volcengine/OpenViking) | 字节跳动出品，自进化上下文数据库，跨会话记忆 + RAG + Skills | 29.7k | 🟡 部分可用 |
| [colleague-skill](https://github.com/titanwings/colleague-skill) | 将 AI 知识蒸馏为可复用 Skill，"数字同事"概念 | 23.5k | 🟢 国内可用 |
| [voyager](https://github.com/Nagi-ovo/voyager) | Gemini/Claude/ChatGPT 增强套件 + 提示词管理器，浏览器扩展 | 19.7k | 🔴 需代理 |

---

## 🎨 设计与创作

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [open-design](https://github.com/nexu-io/open-design) | 全功能 AI 设计工具，支持本地文件导出（HTML/PDF/PPTX/MP4），BYOK | 89.1k | 🔴 需代理 |
| [openpencil](https://github.com/ZSeven-W/openpencil) | AI 原生开源矢量设计工具，支持并发 Agent 团队协作 | 5.4k | 🟡 部分可用 |
| [archify](https://github.com/tt-a1i/archify) | 通过 Skill 生成架构/流程/时序图，导出自包含 HTML | 14.3k | 🟢 国内可用 |
| [awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | GPT-Image2 工业级提示词引擎，含 470+ 案例模板 | 11.3k | 🔴 需代理 |

---

## 🧠 记忆与知识持久化

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [OpenViking](https://github.com/volcengine/OpenViking) | 字节跳动出品，自进化上下文数据库，统一 Agent 记忆与 RAG | 29.7k | 🟡 部分可用 |
| [EverOS](https://github.com/EverMind-AI/EverOS) | 本地优先、Markdown 原生的跨应用 AI 记忆层 | 12.2k | 🟡 部分可用 |
| [MemOS](https://github.com/MemTensor/MemOS) | LLM/AI Agent 自进化记忆 OS，可节省约 35% token 消耗 | 10.8k | 🟡 部分可用 |

---

## 💻 代码与开发工具

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) | 终端 AI 编程 Agent，基于 prefix-cache 优化，稳定性强 | 34.8k | 🟢 国内可用 |
| [archify](https://github.com/tt-a1i/archify) | Agent Skill，一句话生成架构图/时序图/流程图 | 14.3k | 🟢 国内可用 |
| [dsh-review-cn](https://github.com/LM20230311/dsh-code-review) | 中文 AI 代码审查插件，四维度分析，支持自定义规则，`/review` 一键触发 | - | 🟢 国内可用 |

---

## 📊 计费与用量统计

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-billing-cn](https://github.com/LM20230311/dsh-billing-cn) | 人民币计费，支持国内六大模型，消费等级 🐟→🌊，`/bill` 查看账单 | - | 🟢 国内可用 |
| dsh-whale-meter | 用量等级（🐟→🐳）+ 可分享统计卡片，支持 46 个模型 | - | 🔴 需代理（不含国内模型定价）|
| dsh-bill | 逐轮成本明细 + 预算预警 + 基于 models.dev 的 8000+ 模型定价 | - | 🔴 需代理 |

---

## 🖥️ UI 增强

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui) | DSH Web UI 皮肤与增强组件集，含任务板/git 图/移动端/Token 统计 | 4.7k | 🟢 国内可用 |
| [petdex](https://github.com/crafter-station/petdex) | 面向 AI CLI 工具的动态宠物角色公开画廊，装饰性插件 | 3.9k | 🔴 需代理 |

---

## 🗂️ 工作区与桌面

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) | DSH 插件生态的现代化桌面客户端 | 14.3k | 🟢 国内可用 |
| [yao](https://github.com/YaoApp/yao) | 全设备自托管 AI Agent 工作区，支持任务看板 | 7.7k | 🟢 国内可用 |
| [iPolloWork](https://github.com/Devin-AXIS/iPolloWork) | 下一代 AI 工作区，集成 DSH 子代理委托 | 4.2k | 🟡 部分可用 |

---

## 🤖 Agent 与工作流

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [ouroboros](https://github.com/Q00/ouroboros) | Agent OS，支持自进化评估循环，兼容 13 种运行时 | 5.6k | 🟡 部分可用 |
| [colleague-skill](https://github.com/titanwings/colleague-skill) | 将专家知识蒸馏为可复用 Skill，实现"数字同事"分身 | 23.5k | 🟢 国内可用 |

---

## 📚 学习资源

| 资源 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | Harness 工程从零到一入门教程，适合新手 | 12.2k | 🟢 国内可用 |

---

## 🗃️ 插件导航

| 资源 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | 官方英文精选列表（本列表的参考源） | 9.5k | 🟢 国内可用 |
| [awesome-dsh-plugin-cn](https://github.com/LM20230311/awesome-dsh-plugin-cn) | 本列表 — 中文版，含国内可用性评分 | - | 🟢 国内可用 |

---

## 🛠️ 我们维护的插件

本列表作者维护的中文向插件：

| 插件 | npm | 描述 |
|------|-----|------|
| [dsh-billing-cn](https://github.com/LM20230311/dsh-billing-cn) | `npm i dsh-billing-cn` | 人民币计费，国内六大模型，消费等级 |
| [dsh-review-cn](https://github.com/LM20230311/dsh-code-review) | `npm i dsh-review-cn` | AI 代码审查，四维度，自定义规则 |

---

## 本周新增（2026-08-19）

- ✨ 大幅扩充插件列表，从 15 个增至 **25 个**
- 新增「高星推荐」分类，快速定位最热插件
- 新增 MemOS（10.8k ⭐）、ouroboros（5.6k ⭐）、iPolloWork（4.2k ⭐）等
- 新增「我们维护的插件」版块，收录 dsh-billing-cn 和 dsh-review-cn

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
