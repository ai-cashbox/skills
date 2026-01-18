# AI Skills

[English](./README.md) | 简体中文

AI 开发常用的技能包集合，为 AI 编程助手提供专业领域的增强能力。

## 简介

AI Skills 是一个开源的技能包仓库，旨在为 AI 编程助手提供可复用的专业技能定义。每个 Skill 都是一个独立的知识模块，包含特定领域的最佳实践、规范和工作流程。

## 特性

- 📦 **模块化设计** - 每个 Skill 独立封装，按需加载
- 🎯 **专业聚焦** - 针对特定技术栈或领域的深度优化
- 📝 **标准格式** - 统一的 SKILL.md 规范，易于理解和扩展
- 🔄 **持续更新** - 跟踪技术趋势，保持最佳实践的时效性

## 可用技能

| 技能名称 | 描述 |
|---------|------|
| [senior-frontend-engineer](./senior-frontend-engineer/) | 2026 高审美前端开发标准，涵盖 Tailwind CSS、shadcn/ui、Framer Motion 等 |

## 快速开始

### 使用方式

1. 浏览 [可用技能](#可用技能) 列表
2. 进入对应技能目录，查看 `SKILL.md` 了解详细规范
3. 将技能包导入到您的 AI 编程助手中使用

### 目录结构

```
skills/
├── README.md
├── README_ZH.md
├── LICENSE
├── CONTRIBUTING.md
├── SKILL_TEMPLATE.md          # 创建新技能的模板
└── <skill-name>/
    ├── SKILL.md               # 技能定义文件（必需）
    └── <skill-name>.zip       # 打包文件（可选）
```

## 技能格式规范

每个技能必须包含一个 `SKILL.md` 文件，格式如下：

```markdown
---
name: skill-name
description: 技能的简短描述
---

# 技能标题

详细的技能说明和使用指南...
```

详细规范请参考 [SKILL_TEMPLATE.md](./SKILL_TEMPLATE.md)。

## 贡献

我们欢迎社区贡献！请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解如何：

- 提交新的技能包
- 改进现有技能
- 报告问题和建议

## 许可证

本项目采用 [MIT License](./LICENSE) 开源许可证。

## 链接

- [GitHub 仓库](https://github.com/ai-cashbox/skills)
- [问题反馈](https://github.com/ai-cashbox/skills/issues)
- [变更日志](./CHANGELOG.md)
