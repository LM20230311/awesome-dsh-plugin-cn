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

- [🏆 高星推荐（10k+）](#-高星推荐10k)
- [🎨 设计与创作](#-设计与创作)
- [🧠 记忆与知识持久化](#-记忆与知识持久化)
- [💻 代码与开发工具](#-代码与开发工具)
- [🖥️ 桌面客户端](#️-桌面客户端)
- [🤖 Agent 与工作流](#-agent-与工作流)
- [📊 计费与用量统计](#-计费与用量统计)
- [🖼️ UI 增强与主题](#️-ui-增强与主题)
- [🌐 内容发现与 Web](#-内容发现与-web)
- [⚙️ 配置与预设](#️-配置与预设)
- [📚 学习资源](#-学习资源)
- [🗃️ 插件导航](#️-插件导航)
- [🛠️ 我们维护的插件](#️-我们维护的插件)

---

## 🏆 高星推荐（10k+）

Star 数最高、社区影响力最大，优先了解。

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [open-design](https://github.com/nexu-io/open-design) | 开源 AI 设计工具，支持原型/落地页/幻灯片/视频生成，导出 HTML/PDF/PPTX/MP4，兼容 20+ AI CLI | 89.1k | 🔴 需代理 |
| [cherry-studio](https://github.com/CherryHQ/cherry-studio) | AI 生产力工作室，300+ 助手，统一接入主流大模型，含自主 Agent | 50.8k | 🟢 国内可用 |
| [CodeWhale](https://github.com/Hmbown/CodeWhale) | Rust 实现的开源 Agent 运行框架，社区驱动 | 40.8k | 🟢 国内可用 |
| [reactive-resume](https://github.com/amruthpillai/reactive-resume) | 隐私优先的开源简历生成器，支持 MCP/Agent Skills | 41.1k | 🟡 部分可用 |
| [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) | 终端 AI 编程 Agent，基于 prefix-cache 稳定性设计 | 34.8k | 🟢 国内可用 |
| [OpenViking](https://github.com/volcengine/OpenViking) | 字节跳动出品，自进化上下文数据库，跨会话记忆 + RAG + Skills | 29.7k | 🟡 部分可用 |
| [colleague-skill](https://github.com/titanwings/colleague-skill) | 将专家知识蒸馏为可复用 Skill，"数字同事"概念 | 23.5k | 🟢 国内可用 |
| [voyager](https://github.com/Nagi-ovo/voyager) | Gemini/Claude/ChatGPT 增强套件 + 提示词管理器 | 19.7k | 🔴 需代理 |
| [archify](https://github.com/tt-a1i/archify) | Agent Skill，生成架构/时序/数据流图，导出自包含 HTML | 14.3k | 🟢 国内可用 |
| [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) | DSH 插件生态现代化桌面客户端 | 14.3k | 🟢 国内可用 |
| [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | Harness 工程从零到一入门教程 | 12.2k | 🟢 国内可用 |
| [EverOS](https://github.com/EverMind-AI/EverOS) | 本地优先、Markdown 原生的跨应用 AI 记忆层 | 12.2k | 🟡 部分可用 |
| [awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | GPT-Image2 工业级提示词引擎，470+ 案例模板 | 11.3k | 🔴 需代理 |
| [MemOS](https://github.com/MemTensor/MemOS) | LLM/AI Agent 自进化记忆 OS，混合检索，节省 35%+ token | 10.8k | 🟡 部分可用 |

---

## 🎨 设计与创作

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [open-design](https://github.com/nexu-io/open-design) | 全功能 AI 设计工具，本地导出，BYOK，兼容 DSH/Claude Code/Cursor 等 | 89.1k | 🔴 需代理 |
| [openpencil](https://github.com/ZSeven-W/openpencil) | AI 原生开源矢量设计工具，支持并发 Agent 团队 | 5.4k | 🟡 部分可用 |
| [archify](https://github.com/tt-a1i/archify) | 一句话生成架构图/时序图/流程图，导出自包含 HTML | 14.3k | 🟢 国内可用 |
| [awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | GPT-Image2 工业级提示词引擎，470+ 案例模板 | 11.3k | 🔴 需代理 |
| [DSH Explore](https://github.com/beacon-ai-labs/dsh-explore) | 在对话里搜互动作品，侧栏试玩 3D 场景，再用可编辑的提示词改编支持的作品 | 80 | 🟡 部分可用，预览需访问独立内容域名 |

---

## 🧠 记忆与知识持久化

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [OpenViking](https://github.com/volcengine/OpenViking) | 字节跳动出品，自进化上下文数据库，统一 Agent 记忆与 RAG | 29.7k | 🟡 部分可用 |
| [EverOS](https://github.com/EverMind-AI/EverOS) | 本地优先、Markdown 原生的跨应用 AI 记忆层，零依赖 | 12.2k | 🟡 部分可用 |
| [MemOS](https://github.com/MemTensor/MemOS) | LLM/AI Agent 自进化记忆 OS，混合检索，节省 35%+ token | 10.8k | 🟡 部分可用 |

---

## 💻 代码与开发工具

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) | 终端 AI 编程 Agent，prefix-cache 优化，适合长会话 | 34.8k | 🟢 国内可用 |
| [CodeWhale](https://github.com/Hmbown/CodeWhale) | 开源社区驱动 Agent 运行框架（Rust 实现），高性能 | 40.8k | 🟢 国内可用 |
| [archify](https://github.com/tt-a1i/archify) | Agent Skill，一句话生成各类技术图表 | 14.3k | 🟢 国内可用 |
| [codeg](https://github.com/xintaofei/codeg) | 多 Agent 协作 AI 编码工作区，聚合 Claude Code/Codex/OpenCode 等会话 | 2.8k | 🟢 国内可用 |
| [EchoBird](https://github.com/edison7009/EchoBird) | 一键安装/切换 Claude Code、Codex、DSH、Kimi Code 等多种 AI 编码工具 | 3.1k | 🟢 国内可用 |
| [dsh-review-cn](https://github.com/LM20230311/dsh-code-review) | 中文 AI 代码审查插件，四维度分析，`/review` 一键触发 | - | 🟢 国内可用 |

---

## 🖥️ 桌面客户端

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) | DSH 官方 Web UI 的现代化桌面封装，macOS/Windows，<90MB | 14.3k | 🟢 国内可用 |
| [cherry-studio](https://github.com/CherryHQ/cherry-studio) | AI 生产力工作室，跨平台，300+ 助手预设，统一大模型接入 | 50.8k | 🟢 国内可用 |
| [desktop-cc-gui](https://github.com/zhukunpenglinyutong/desktop-cc-gui) | Tauri 多引擎 AI 编码桌面，整合 Claude Code/Codex/DSH | 4.0k | 🟢 国内可用 |
| [yao](https://github.com/YaoApp/yao) | 全设备自托管 AI Agent 工作区，含任务看板 | 7.7k | 🟢 国内可用 |

---

## 🤖 Agent 与工作流

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [colleague-skill](https://github.com/titanwings/colleague-skill) | 将专家知识蒸馏为可复用 Skill，构建"数字同事"分身 | 23.5k | 🟢 国内可用 |
| [ouroboros](https://github.com/Q00/ouroboros) | Agent OS，13 种运行时，含分级评估与自进化循环 | 5.6k | 🟡 部分可用 |
| [iPolloWork](https://github.com/Devin-AXIS/iPolloWork) | AI 工作台，支持代码/设计/演示/视频，集成 DSH 子 Agent 委派 | 4.2k | 🟡 部分可用 |
| [J-Space-Cognition-Suite](https://github.com/Tiger3807861189/J-Space-Cognition-Suite-V3.6) | 基于 Anthropic J-space 研究的 AI 认知增强 Skill 套件 | 2.4k | 🔴 需代理 |

---

## 📊 计费与用量统计

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-billing-cn](https://github.com/LM20230311/dsh-billing-cn) | 人民币计费，国内六大模型，消费等级 🐟→🌊，`/bill` 查账单 | - | 🟢 国内可用 |
| dsh-whale-meter | 用量等级（🐟→🐳）+ 可分享统计卡片，支持 46 个模型 | - | 🔴 需代理（不含国内模型定价）|
| dsh-bill | 逐轮成本明细 + 预算预警 + 8000+ 模型定价 | - | 🔴 需代理 |

---

## 🖼️ UI 增强与主题

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui) | DSH Web UI 皮肤与增强组件集，含任务板/Git 图/移动端 | 4.7k | 🟢 国内可用 |
| [petdex](https://github.com/crafter-station/petdex) | 面向 AI CLI 的动态宠物角色公开画廊，装饰性插件 | 3.9k | 🔴 需代理 |

---

## 🌐 内容发现与 Web

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [OpenBiliClaw](https://github.com/whiteguo233/OpenBiliClaw) | 本地优先、跨平台 AI 内容发现 Agent，支持 B 站/YouTube/Reddit | 2.9k | 🟢 国内可用（B 站部分）|

---

## ⚙️ 配置与预设

| 插件 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard) | 两阶段 DSH 预设配置，Project2 评分 98/99，开箱即用 | 3.6k | 🟢 国内可用 |

---

## 📚 学习资源

| 资源 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | Harness 工程从零到一入门教程，15 章，195+ 社区反馈 | 12.2k | 🟢 国内可用 |
| [dsh-handbook](https://github.com/Electricitysheep/dsh-handbook) | 安装/插件开发/性能调优/实测案例深度手册，中英 PDF | 280+ | 🟢 国内可用 |

---

## 🗃️ 插件导航

| 资源 | 描述 | Stars | 可用性 |
|------|------|-------|--------|
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | 官方英文精选列表 | 9.5k | 🟢 国内可用 |
| [awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) | 含 dsh-external/hub 的更大范围生态列表 | - | 🟢 国内可用 |
| [awesome-dsh-plugin-cn](https://github.com/LM20230311/awesome-dsh-plugin-cn) | 本列表 — 中文版，含国内可用性评分 | - | 🟢 国内可用 |

---

## 🛠️ 我们维护的插件

| 插件 | npm | 描述 |
|------|-----|------|
| [dsh-billing-cn](https://github.com/LM20230311/dsh-billing-cn) | `npm i dsh-billing-cn` | 人民币计费，国内六大模型，消费等级 |
| [dsh-review-cn](https://github.com/LM20230311/dsh-code-review) | `npm i dsh-review-cn` | AI 代码审查，四维度，自定义规则 |

---

## 本周新增（2026-08-19 更新）

- 🆕 新增 [cherry-studio](https://github.com/CherryHQ/cherry-studio)（50.8k ⭐）— AI 生产力工作室
- 🆕 新增 [CodeWhale](https://github.com/Hmbown/CodeWhale)（40.8k ⭐）— Rust Agent 运行框架
- 🆕 新增 [desktop-cc-gui](https://github.com/zhukunpenglinyutong/desktop-cc-gui)（4k ⭐）— 多引擎 AI 编码桌面
- 🆕 新增 [codeg](https://github.com/xintaofei/codeg)（2.8k ⭐）— 多 Agent 编码工作区
- 🆕 新增 [EchoBird](https://github.com/edison7009/EchoBird)（3.1k ⭐）— AI 编码工具一键切换
- 🆕 新增 [OpenBiliClaw](https://github.com/whiteguo233/OpenBiliClaw)（2.9k ⭐）— B 站 AI 内容发现
- 🆕 新增 [dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard)（3.6k ⭐）— 高分预设配置
- 🆕 新增 [dsh-handbook](https://github.com/Electricitysheep/dsh-handbook) — 中英深度手册
- 📊 插件总数：**35 个**（上次 25 个）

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
