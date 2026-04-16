# Deep Stack Cline Config

> 🚀 让 Cline 插件从"能用"变成"好用"！基于 ECC 的深度配置方案。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Cline](https://img.shields.io/badge/Cline-Plugin-blue.svg)](https://docs.cline.bot/)
[![ECC](https://img.shields.io/badge/Powered%20by-ECC-green.svg)](https://github.com/affaan-m/everything-claude-code)

---

## 📖 这是什么？

这是一个 **Cline 插件的深度配置方案**，基于 [Everything Claude Code (ECC)](https://github.com/affaan-m/everything-claude-code) 项目。

通过这套配置，你的 Cline 插件将获得：

- ✅ **10 个核心规则** - 编码风格、Git 工作流、测试规范、安全指南等
- ✅ **3 个核心技能** - 先调研再编码、TDD 工作流、Git 最佳实践
- ✅ **自动同步** - 一键拉取 ECC 最新配置
- ✅ **开箱即用** - PowerShell 脚本自动配置

---

## 🎯 效果对比

| 配置前 | 配置后 |
|--------|--------|
| ❌ 代码风格不一致 | ✅ 遵循统一编码规范 |
| ❌ 直接开始写代码 | ✅ 先调研现有方案 |
| ❌ 测试覆盖率低 | ✅ TDD 工作流，80%+ 覆盖率 |
| ❌ Git 提交随意 | ✅ Conventional Commits |
| ❌ 安全问题易忽略 | ✅ 自动检测敏感信息 |

---

## 🚀 快速开始

### 前置要求

- Windows 10/11
- VS Code 已安装 Cline 插件
- Git 已安装
- PowerShell 5.0+

### 一键安装

```powershell
# 1. 克隆本仓库
git clone https://github.com/yanlin-cheng/deep-stack-cline-config.git
cd deep-stack-cline-config

# 2. 运行安装脚本
.\scripts\install.ps1
```

### 验证安装

1. **重启 VS Code**
2. 打开 Cline 插件
3. 点击 **Rules** 标签 - 应该能看到 10 个全局规则
4. 点击 **Skills** 标签 - 应该能看到 3 个技能
5. 点击 **Workflows** 标签 - 应该能看到工作流目录

---

## 📦 配置内容

### Rules (规则)

位置：`~/Documents/Cline/Rules/`

| 文件 | 说明 |
|------|------|
| `agents.md` | Agent 使用指南 - 如何使用 planner、code-reviewer 等子 agent |
| `code-review.md` | 代码审查规范 - 审查清单、严重等级 |
| `coding-style.md` | 编码风格 - KISS、DRY、YAGNI 原则 |
| `development-workflow.md` | 开发流程 - 研究、计划、TDD、审查 |
| `git-workflow.md` | Git 工作流 - 分支策略、提交规范 |
| `hooks.md` | 钩子说明 - 钩子类型和使用 |
| `patterns.md` | 设计模式 - 仓库模式、API 响应格式 |
| `performance.md` | 性能优化 - 模型选择、上下文管理 |
| `security.md` | 安全规范 - 密钥管理、输入验证 |
| `testing.md` | 测试要求 - TDD、80% 覆盖率 |

### Skills (技能)

位置：`~/.cline/skills/`

| 技能 | 说明 | 激活时机 |
|------|------|----------|
| `search-first` | 先调研再编码 | 需要实现新功能时 |
| `tdd-workflow` | 测试驱动开发 | 写代码、修复 bug 时 |
| `git-workflow` | Git 最佳实践 | Git 操作、PR 相关问题时 |

### Workflows (工作流)

位置：`~/Documents/Cline/Workflows/`

工作流是通过 `/workflow-name` 命令触发的可执行步骤序列。

可以创建的工作流示例：
- `release.md` - 发布新版本流程
- `deploy.md` - 部署流程
- `pr.md` - 创建 PR 流程
- `code-review.md` - 代码审查流程

### Hooks (钩子)

位置：`~/Documents/Cline/Hooks/`

钩子是在特定事件前后自动执行的脚本。

| 事件 | 触发时机 |
|------|----------|
| `beforeBash` | 执行 bash 命令前 |
| `afterBash` | 执行 bash 命令后 |
| `beforeEdit` | 编辑文件前 |
| `afterEdit` | 编辑文件后 |

---

## 🔄 更新配置

ECC 仓库会持续更新，定期同步以获取最新配置：

```powershell
# 同步最新配置
cd deep-stack-cline-config
.\scripts\sync.ps1
```

同步后会：
1. 从 ECC 仓库拉取最新代码
2. 复制所有配置到 Cline 全局目录
3. 提示重启 VS Code

---

## 🛠️ 项目结构

```
deep-stack-cline-config/
├── README.md              # 本文件
├── INSTALL.md             # 详细安装指南
├── scripts/
│   ├── install.ps1        # 安装脚本
│   └── sync.ps1           # 同步脚本
├── docs/
│   ├── rules.md           # Rules 详解
│   ├── skills.md          # Skills 详解
│   ├── workflows.md       # Workflows 详解
│   └── hooks.md           # Hooks 详解
└── configs/
    ├── rules/             # Rules 配置（链接到 ECC）
    ├── skills/            # Skills 配置
    ├── workflows/         # Workflows 配置
    └── hooks/             # Hooks 配置
```

---

## 📖 详细文档

- [Rules 配置详解](./docs/rules.md)
- [Skills 配置详解](./docs/skills.md)
- [Workflows 配置详解](./docs/workflows.md)
- [Hooks 配置详解](./docs/hooks.md)
- [故障排除](./INSTALL.md#故障排除)

---

## 🔧 自定义配置

### 添加项目专属 Rules

在项目根目录创建 `.clinerules/` 目录：

```
your-project/
├── .clinerules/
│   └── project-conventions.md  # 项目专属规则
└── src/
```

### 添加个人 Skills

在 `~/.cline/skills/` 下创建新的技能文件夹：

```bash
mkdir ~/.cline/skills/my-custom-skill
# 创建 SKILL.md 文件
```

### 创建工作流

在 `~/Documents/Cline/Workflows/` 下创建 `.md` 文件：

```markdown
---
name: my-workflow
description: 我的工作流
---

# My Workflow

1. 步骤 1
2. 步骤 2
3. 步骤 3
```

---

## ❓ 常见问题

### 配置后在 Cline 中看不到？

**解决**：重启 VS Code，Cline 插件需要重新加载配置。

### Skills 目录结构是怎样的？

每个 Skill 是一个文件夹，包含 `SKILL.md` 文件：

```
~/.cline/skills/
└── skill-name/
    └── SKILL.md
```

### 如何禁用某个配置？

在 Cline 插件界面中关闭对应的开关即可。

### 可以只配置部分 Rules 吗？

可以，只复制需要的规则文件到 `~/Documents/Cline/Rules/` 即可。

---

## 🎓 推荐学习路径

1. **第 1 天** - 安装配置，体验 Rules 带来的变化
2. **第 3 天** - 尝试使用 Skills，特别是 `search-first`
3. **第 1 周** - 开始使用 `tdd-workflow` 编写测试
4. **第 2 周** - 学习 Git 工作流，规范提交
5. **第 1 月** - 尝试创建工作流，自动化重复任务

---

## 🤝 贡献

欢迎贡献：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 许可证

本项目基于 [ECC](https://github.com/affaan-m/everything-claude-code) 配置，遵循 MIT 许可证。

---

## 🙏 致谢

- [Everything Claude Code (ECC)](https://github.com/affaan-m/everything-claude-code) - 提供高质量的配置模板
- [Cline](https://docs.cline.bot/) - 强大的 AI 编程助手

---

## 📬 联系方式

- 作者：[@yanlin-cheng](https://github.com/yanlin-cheng)
- GitHub：[deep-stack-cline-config](https://github.com/yanlin-cheng/deep-stack-cline-config)
- 问题反馈：[Issues](https://github.com/yanlin-cheng/deep-stack-cline-config/issues)

---

**祝你使用愉快！** 🎉