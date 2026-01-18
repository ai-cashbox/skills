# 贡献指南

感谢您对 AI Skills 项目的关注！我们欢迎任何形式的贡献。

## 如何贡献

### 报告问题

如果您发现了 bug 或有功能建议，请在 [GitHub Issues](https://github.com/ai-cashbox/skills/issues) 中提交。

提交 Issue 时请包含：
- 清晰的标题和描述
- 复现步骤（如果是 bug）
- 期望的行为
- 实际的行为
- 相关的技能名称

### 提交新技能

1. **Fork 仓库**
   ```bash
   git clone https://github.com/ai-cashbox/skills.git
   cd skills
   ```

2. **创建分支**
   ```bash
   git checkout -b feature/new-skill-name
   ```

3. **创建技能目录**
   ```bash
   mkdir your-skill-name
   ```

4. **编写 SKILL.md**
   
   参考 [SKILL_TEMPLATE.md](./SKILL_TEMPLATE.md) 创建您的技能定义文件。

5. **测试技能**
   
   在实际的 AI 编程助手中测试您的技能，确保：
   - 描述清晰准确
   - 示例代码可正确执行
   - 最佳实践切实可行

6. **提交更改**
   ```bash
   git add .
   git commit -m "feat: add your-skill-name skill"
   git push origin feature/new-skill-name
   ```

7. **创建 Pull Request**
   
   在 GitHub 上创建 PR，并填写：
   - 技能的用途和目标用户
   - 主要功能和特点
   - 测试情况说明

### 改进现有技能

1. Fork 并克隆仓库
2. 创建功能分支
3. 修改相关 SKILL.md 文件
4. 提交 PR 并说明改进内容

## 技能编写规范

### 文件结构

```
your-skill-name/
├── SKILL.md          # 必需：技能定义文件
└── your-skill-name.zip  # 可选：打包文件
```

### SKILL.md 规范

#### 必需的 Frontmatter

```yaml
---
name: skill-name           # 技能唯一标识，使用 kebab-case
description: 简短描述       # 一句话描述技能用途
---
```

#### 内容要求

1. **标题** - 清晰的技能名称
2. **简介** - 说明技能的目的和适用场景
3. **技术栈** - 列出涉及的技术和工具
4. **规范/指南** - 详细的最佳实践和规则
5. **代码示例** - 提供正确和错误的对比示例
6. **检查清单** - 帮助验证是否符合规范

### 命名约定

- 技能目录名：`kebab-case`（如 `senior-frontend-engineer`）
- 技能文件：`SKILL.md`（大写）
- 描述语言：建议使用英文，便于国际化

### 质量标准

- ✅ 内容准确、专业
- ✅ 示例代码可运行
- ✅ 格式规范统一
- ✅ 无拼写错误
- ✅ 包含实际可操作的指南

## Commit 规范

请使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
feat: 添加新技能
fix: 修复技能中的错误
docs: 更新文档
refactor: 重构技能内容
chore: 其他维护性更改
```

示例：
```
feat: add python-backend-engineer skill
fix: correct code example in senior-frontend-engineer
docs: update README with new skill list
```

## 代码审查

所有 PR 都需要经过审查，审查要点包括：

- 技能是否有实际价值
- 内容是否准确专业
- 格式是否符合规范
- 是否与现有技能重复

## 社区准则

请遵守我们的 [行为准则](./CODE_OF_CONDUCT.md)，保持友善、专业的交流氛围。

## 问题咨询

如有任何问题，欢迎：
- 在 [GitHub Issues](https://github.com/ai-cashbox/skills/issues) 中提问
- 参与 [GitHub Discussions](https://github.com/ai-cashbox/skills/discussions)

感谢您的贡献！
