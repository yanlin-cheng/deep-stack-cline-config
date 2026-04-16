# Skills 配置详解

> Skills 是 Cline 的可重用指令集，在任务匹配特定领域时自动激活。

---

## 什么是 Skills？

Skills（技能）是 Cline 插件的**知识库**，它们：

- 在特定场景下**自动激活**
- 提供**领域专业知识**
- 指导 Cline 使用**最佳实践**
- 帮助 Cline 做出**更明智的决策**

---

## Skills vs Rules

| 特性 | Rules | Skills |
|------|-------|--------|
| **激活方式** | 始终生效 | 场景匹配时自动激活 |
| **内容** | 行为规范 | 领域知识 |
| **格式** | Markdown 文件 | SKILL.md 文件（在文件夹中） |
| **用途** | 告诉 AI"怎么做" | 告诉 AI"知道什么" |

---

## Skills 存储位置

### 全局 Skills

位置：`~/.cline/skills/`

对所有项目生效。

### 项目 Skills

位置：`项目根目录/.cline/skills/`

仅对当前项目生效。

---

## Skill 格式

每个 Skill 是一个文件夹，包含 `SKILL.md` 文件：

```
~/.cline/skills/
└── skill-name/
    └── SKILL.md
```

### SKILL.md 结构

```markdown
---
name: skill-name
description: 技能的简短描述
---

# Skill 名称

## 何时激活

- 场景 1
- 场景 2

## 核心内容

详细内容...

## 示例

示例代码或场景...
```

---

## 核心 Skills 说明

### 1. search-first

**描述**：先调研再编码 - 避免重复造轮子

**何时激活**：
- 需要实现新功能时
- 遇到不熟悉的技术问题时
- 需要选择库或工具时

**核心原则**：

```
1. GitHub 搜索第一
   - 搜索现有实现
   - 查找可复用的代码

2. 官方文档第二
   - 查阅 API 文档
   - 确认使用方法

3. 网络搜索第三
   - 搜索最佳实践
   - 查找教程和示例
```

**使用前后的区别**：

| 使用前 | 使用后 |
|--------|--------|
| ❌ 直接开始写代码 | ✅ 先搜索现有方案 |
| ❌ 可能重复造轮子 | ✅ 复用成熟库 |
| ❌ 可能使用错误 API | ✅ 确认官方用法 |

### 2. tdd-workflow

**描述**：测试驱动开发 - 保证代码质量

**何时激活**：
- 编写新功能时
- 修复 Bug 时
- 重构代码时

**核心流程**：

```
RED → GREEN → REFACTOR

1. RED (红)
   - 编写失败的测试
   - 确认测试失败

2. GREEN (绿)
   - 编写最小实现
   - 测试通过

3. REFACTOR (重构)
   - 清理代码
   - 保持测试通过
```

**测试要求**：
- 覆盖率 ≥ 80%
- 单元测试 + 集成测试 + E2E 测试

### 3. git-workflow

**描述**：Git 最佳实践 - 规范的版本控制

**何时激活**：
- Git 操作相关问题
- 创建 PR 时
- 解决冲突时
- 编写提交消息时

**核心内容**：

**分支策略**：
```
main (受保护，始终可部署)
  │
  ├── feature/user-auth  → PR → 合并到 main
  ├── feature/payment    → PR → 合并到 main
  └── fix/login-bug      → PR → 合并到 main
```

**提交规范**：
```
feat(auth): 添加 OAuth2 登录

- 实现 Google OAuth2 登录
- 添加用户会话管理
- 更新登录页面 UI

Closes #123
```

---

## 自定义 Skills

### 创建个人 Skill

1. 在 `~/.cline/skills/` 下创建文件夹：

```bash
mkdir ~/.cline/skills/my-custom-skill
```

2. 创建 `SKILL.md` 文件：

```markdown
---
name: my-custom-skill
description: 我的自定义技能
---

# 我的技能

## 何时激活

- 特定场景 1
- 特定场景 2

## 核心知识

详细内容...
```

### 示例：React 组件开发 Skill

```markdown
---
name: react-component-dev
description: React 组件开发最佳实践
---

# React 组件开发

## 何时激活

- 创建新的 React 组件时
- 修改现有组件时
- 组件性能优化时

## 组件规范

### 文件结构

```
src/components/
├── ComponentName/
│   ├── ComponentName.tsx    # 主组件
│   ├── ComponentName.test.tsx  # 测试
│   ├── ComponentName.stories.tsx  # Storybook
│   └── index.ts             # 导出
```

### 组件编写

- 使用函数组件 + Hooks
- Props 使用 TypeScript 接口
- 使用 useMemo/useCallback 优化性能

### 测试要求

- 渲染测试
- 交互测试
- 边界情况测试
```

---

## 最佳实践

### 1. 技能命名

- 使用小写字母和连字符
- 名称要有描述性
- 避免通用名称（如 `utils`、`helpers`）

**好**：`react-component-dev`、`api-security-check`
**不好**：`my-skill`、`utils`

### 2. 技能描述

描述应该：
- 简明扼要（1 句话）
- 说明技能的用途
- 突出技能的价值

### 3. 激活条件

明确列出：
- 哪些场景应该激活
- 哪些场景不应该激活
- 优先级如何

### 4. 内容组织

- 使用清晰的标题
- 提供具体示例
- 包含代码片段
- 列出常见错误

---

## 故障排除

### 问题：Skill 不激活

**检查清单**：
- [ ] `SKILL.md` 文件是否存在？
- [ ] 文件是否在正确的目录？
- [ ] 文件头部的 YAML 格式是否正确？
- [ ] 场景描述是否清晰？

### 问题：多个 Skill 冲突

**解决**：
1. 检查技能的激活条件是否有重叠
2. 调整技能的优先级
3. 合并相关的技能

---

## 参考资源

- [Cline 官方文档 - Skills](https://docs.cline.bot/customization/skills)
- [ECC Skills](https://github.com/affaan-m/everything-claude-code/tree/main/skills)