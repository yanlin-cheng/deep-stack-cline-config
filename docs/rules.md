# Rules 配置详解

> Rules 是 Cline 的行为准则，告诉 AI 如何写代码、如何思考。

---

## 什么是 Rules？

Rules（规则）是 Cline 插件的**核心配置**，它们定义了：

- AI 应该如何编写代码
- AI 应该遵循什么样的工作流程
- AI 在特定情况下应该如何决策
- 什么样的代码质量是可接受的

---

## Rules 存储位置

### 全局 Rules

位置：`~/Documents/Cline/Rules/`

对所有项目生效，适合存放：
- 个人编码偏好
- 通用最佳实践
- 安全规范

### 项目 Rules

位置：`项目根目录/.clinerules/`

仅对当前项目生效，适合存放：
- 团队规范
- 项目专属约定
- 技术栈特定规则

---

## 核心 Rules 说明

### 1. coding-style.md - 编码风格

**核心原则**：

| 原则 | 说明 |
|------|------|
| **KISS** | Keep It Simple, Stupid - 保持简单 |
| **DRY** | Don't Repeat Yourself - 不要重复 |
| **YAGNI** | You Aren't Gonna Need It - 不要过度设计 |

**关键规则**：
- 使用不可变模式（创建新对象，不修改现有对象）
- 函数小于 50 行
- 文件小于 800 行
- 嵌套不超过 4 层
- 使用 `camelCase` 命名变量和函数
- 使用 `PascalCase` 命名类和组件

### 2. git-workflow.md - Git 工作流

**提交规范**：

```
<type>(<scope>): <description>

[optional body]
```

**类型说明**：

| 类型 | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档更新 |
| `style` | 代码格式化 |
| `refactor` | 重构 |
| `test` | 测试 |
| `chore` | 杂项 |

**分支策略**：
- 推荐使用 GitHub Flow
- `main` 分支始终可部署
- 功能分支从 `main` 创建
- 通过 PR 合并回 `main`

### 3. testing.md - 测试要求

**测试覆盖率**：最低 80%

**测试类型**：

| 类型 | 说明 |
|------|------|
| **单元测试** | 测试单个函数/组件 |
| **集成测试** | 测试模块间交互 |
| **E2E 测试** | 测试完整用户流程 |

**TDD 流程**：
1. 写测试（RED）
2. 实现代码（GREEN）
3. 重构（IMPROVE）
4. 验证覆盖率

### 4. security.md - 安全规范

**必须遵守的规则**：

- ❌ 绝不硬编码密钥（API Keys、密码、Token）
- ✅ 始终使用环境变量
- ✅ 所有用户输入必须验证
- ✅ SQL 查询使用参数化
- ✅ 输出 HTML 时转义

**安全检查清单**：
- [ ] 代码中没有密钥
- [ ] 用户输入已验证
- [ ] SQL 注入已防护
- [ ] XSS 已防护
- [ ] CSRF 保护已启用

### 5. code-review.md - 代码审查

**审查清单**：

| 类别 | 检查项 |
|------|--------|
| **正确性** | 代码是否按预期工作？ |
| **可读性** | 代码是否清晰易懂？ |
| **可维护性** | 代码是否易于修改？ |
| **性能** | 是否有性能问题？ |
| **安全** | 是否有安全漏洞？ |
| **测试** | 是否有足够的测试？ |

### 6. development-workflow.md - 开发流程

**完整流程**：

```
1. 研究 (Research) → 2. 计划 (Plan) → 3. TDD → 4. 审查 (Review) → 5. 提交 (Commit)
```

**研究阶段**：
- 先搜索现有实现
- 查阅官方文档
- 寻找可复用的库

**计划阶段**：
- 创建实现计划
- 识别依赖和风险
- 分解为可执行的步骤

### 7. patterns.md - 设计模式

**推荐模式**：

| 模式 | 用途 |
|------|------|
| **Repository** | 封装数据访问 |
| **API Response Format** | 统一的 API 响应格式 |

**API 响应格式示例**：

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "metadata": {
    "total": 100,
    "page": 1,
    "limit": 10
  }
}
```

### 8. performance.md - 性能优化

**关键建议**：

- 选择合适的 AI 模型
  - 日常任务：Haiku
  - 复杂编码：Sonnet
  - 深度分析：Opus

- 避免上下文窗口溢出
  - 保持在 80% 以内
  - 大任务分多次完成

### 9. agents.md - Agent 使用

**可用 Agent**：

| Agent | 用途 |
|-------|------|
| planner | 实现计划 |
| code-reviewer | 代码审查 |
| security-reviewer | 安全分析 |
| tdd-guide | TDD 指导 |
| build-error-resolver | 修复构建错误 |

### 10. hooks.md - 钩子说明

**钩子类型**：

| 类型 | 触发时机 |
|------|----------|
| PreToolUse | 工具执行前 |
| PostToolUse | 工具执行后 |
| Stop | 会话结束时 |

---

## 自定义 Rules

### 创建个人 Rule

在 `~/Documents/Cline/Rules/` 下创建 `.md` 文件：

```markdown
# 我的编码规范

## 命名约定

- 变量使用 camelCase
- 常量使用 UPPER_SNAKE_CASE
- 类使用 PascalCase

## 函数规范

- 函数不超过 30 行
- 参数不超过 3 个
- 必须有返回值类型注解
```

### 创建项目 Rule

在项目根目录创建 `.clinerules/` 目录：

```
my-project/
├── .clinerules/
│   └── project-conventions.md
└── src/
```

---

## 最佳实践

### 1. 保持规则简洁

每条规则应该：
- 聚焦单一主题
- 使用清晰的示例
- 避免冗长的解释

### 2. 定期更新

每季度检查一次规则：
- 是否有过时的内容？
- 是否有需要补充的内容？
- 是否有需要删除的内容？

### 3. 团队协作

如果是团队项目：
- 确保所有成员理解规则
- 定期讨论规则是否合适
- 根据团队反馈调整规则

---

## 故障排除

### 问题：规则不生效

**检查清单**：
- [ ] 文件是否在正确的位置？
- [ ] 文件扩展名是否是 `.md`？
- [ ] 是否重启了 VS Code？
- [ ] 规则内容是否清晰明确？

### 问题：多条规则冲突

**解决**：
1. 检查规则优先级（项目规则 > 全局规则）
2. 合并冲突的规则
3. 删除过时的规则

---

## 参考资源

- [Cline 官方文档 - Rules](https://docs.cline.bot/customization/rules)
- [ECC Rules](https://github.com/affaan-m/everything-claude-code/tree/main/rules/common)