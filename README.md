<div align="center">

<img src="https://github.com/Agent-AI-Skills.png" width="160" alt="Agent-AI-Skills" />

# Agent-AI-Skills

**经过真实项目反复试错沉淀的 AI Agent 技能集**

Battle-tested agent skills (AgentSkills / Claude Code `SKILL.md` format) — every lesson paid for in production.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/Agent-AI-Skills/skills/blob/main/LICENSE)

</div>

---

## 这里不是教程合集

网上不缺「最佳实践」，缺的是**带真实报错样本的踩坑记录**。本组织每个 skill 都是生产环境实测迭代出来的规程——实际错误信息、根因分析、验证过的修复路径，而非泛泛而谈的 advice。

## 仓库导航

| 仓库 | 内容 |
|---|---|
| [interface-as-world](https://github.com/Agent-AI-Skills/interface-as-world) | 🏆 旗舰独立仓——界面即世界：让 AI Agent 做出「认不出是 AI 做的」界面。方法论蒸馏自 90 个 Apple 年度入围 App，附零依赖打磨环工具，实战验收于真实发布版本 |
| [skills](https://github.com/Agent-AI-Skills/skills) | 聚合主仓——全部 skill 按类别归档 |

## 技能地图（skills 聚合仓）

| 类别 | 代表技能 |
|---|---|
| **workflow** | 工程执行纪律 · 一手来源调研 · 业务系统七阶段流水线 · [界面即世界（旗舰）](https://github.com/Agent-AI-Skills/interface-as-world) |
| **windows-dev** | 多锚点文件手术 · Python CLI 开工 · Docker 产品化 · Inno 离线安装器 · CI 失败排障 |
| **frontend-vue** | SPA 开工连 FastAPI · 设计令牌清扫 · 暗色模式 · vue-i18n 迁移 |
| **audit** | 安全审计与修复 |
| **ai-rag** | RAG 与视频知识库 |
| **content-tools** | 内容处理工具 |
| **openclaw** | OpenClaw 平台专用 |

## 快速开始

```bash
# 克隆聚合仓到本地 skill 目录（AgentSkills 标准 / Claude Code 兼容）
git clone https://github.com/Agent-AI-Skills/skills.git ~/.agents/skills/agent-skills

# 旗舰仓单独安装
git clone https://github.com/Agent-AI-Skills/interface-as-world.git ~/.agents/skills/interface-as-world
```

Claude Code 用户快链：

```bash
mklink /J "%USERPROFILE%\.claude\skills\interface-as-world" "%USERPROFILE%\.agents\skills\interface-as-world"
```

## 设计立场

- **反 AI 味**：不用紫蓝渐变横幅、不堆 emoji、不写「最佳实践」空话——本 README 自己就遵守 [interface-as-world 的红线清单](https://github.com/Agent-AI-Skills/interface-as-world#反-ai-味红线)
- **零依赖**：工具脚本只用标准库；Windows 实测坑位（无头浏览器静默失效、GBK 双侧修复）全部文档化
- **带真实样本**：每个 skill 的失败模式都有实际报错信息与可复现的修复路径

## License

各仓库均为 MIT。
