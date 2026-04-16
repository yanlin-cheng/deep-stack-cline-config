# 安装指南

> 详细的安装和配置说明

---

## 前置要求

在开始之前，请确保满足以下条件：

- ✅ **Windows 10/11** - 操作系统
- ✅ **VS Code** - 已安装
- ✅ **Cline 插件** - 已在 VS Code 中安装
- ✅ **Git** - 已安装并可用
- ✅ **PowerShell 5.0+** - 通常 Windows 10/11 自带

### 检查 Git 是否安装

```powershell
git --version
```

如果显示版本号，说明 Git 已安装。否则，请从 [git-scm.com](https://git-scm.com/) 下载安装。

### 检查 Cline 插件是否安装

1. 打开 VS Code
2. 点击左侧活动栏的 **扩展** 图标（或按 `Ctrl+Shift+X`）
3. 搜索 "Cline"
4. 如果已安装，会显示 "已启用"；否则点击 "安装"

---

## 快速安装

### 步骤 1：克隆本仓库

```powershell
# 选择一个位置克隆仓库
cd C:\Users\你的用户名\Documents\GitHub
git clone https://github.com/你的用户名/deep-stack-cline-config.git
cd deep-stack-cline-config
```

### 步骤 2：运行安装脚本

```powershell
# 允许执行脚本（首次需要）
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# 运行安装脚本
.\scripts\install.ps1
```

### 步骤 3：重启 VS Code

关闭所有 VS Code 窗口，然后重新打开。

### 步骤 4：验证安装

1. 打开 Cline 插件（点击左侧活动栏的 Cline 图标）
2. 点击 **Rules** 标签 - 应该能看到 10 个全局规则
3. 点击 **Skills** 标签 - 应该能看到 3 个技能
4. 点击 **Workflows** 标签 - 应该能看到工作流目录
5. 点击 **Hooks** 标签 - 应该能看到钩子配置

---

## 手动安装

如果自动安装脚本无法运行，可以手动复制配置：

### 1. 创建目录

```powershell
mkdir "$env:USERPROFILE\Documents\Cline\Rules"
mkdir "$env:USERPROFILE\.cline\skills"
mkdir "$env:USERPROFILE\Documents\Cline\Workflows"
mkdir "$env:USERPROFILE\Documents\Cline\Hooks"
```

### 2. 复制 Rules

```powershell
$ECC_ROOT = "h:\AI-programming-modeling\harness\everything-claude-code"
xcopy "$ECC_ROOT\rules\common" "$env:USERPROFILE\Documents\Cline\Rules" /E /I /Y
```

### 3. 复制 Skills

```powershell
xcopy "$ECC_ROOT\skills\search-first" "$env:USERPROFILE\.cline\skills\search-first" /E /I /Y
xcopy "$ECC_ROOT\skills\tdd-workflow" "$env:USERPROFILE\.cline\skills\tdd-workflow" /E /I /Y
xcopy "$ECC_ROOT\skills\git-workflow" "$env:USERPROFILE\.cline\skills\git-workflow" /E /I /Y
```

### 4. 复制 Hooks

```powershell
xcopy "$ECC_ROOT\hooks" "$env:USERPROFILE\Documents\Cline\Hooks" /E /I /Y
```

---

## 故障排除

### 问题 1：脚本无法运行

**错误信息**：无法加载文件，因为在此系统上禁止运行脚本。

**解决**：

```powershell
# 允许执行本地脚本
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# 或者仅允许当前脚本运行
PowerShell -ExecutionPolicy Bypass -File .\scripts\install.ps1
```

### 问题 2：配置后在 Cline 中看不到

**解决**：

1. **重启 VS Code** - 这是最常见的原因
2. 检查文件是否在正确的位置：
   - Rules: `C:\Users\你的用户名\Documents\Cline\Rules\`
   - Skills: `C:\Users\你的用户名\.cline\skills\`
   - Workflows: `C:\Users\你的用户名\Documents\Cline\Workflows\`
   - Hooks: `C:\Users\你的用户名\Documents\Cline\Hooks\`

### 问题 3：Skills 目录结构不对

**检查**：每个 Skill 应该是一个文件夹，包含 `SKILL.md` 文件：

```
~/.cline/skills/
├── search-first/
│   └── SKILL.md
├── tdd-workflow/
│   └── SKILL.md
└── git-workflow/
    └── SKILL.md
```

### 问题 4：Git 克隆失败

**可能原因**：
- 网络连接问题
- ECC 仓库地址变更

**解决**：

```powershell
# 尝试使用镜像（如果有）
git clone https://gitee.com/mirror/everything-claude-code.git

# 或者手动下载 ZIP 解压
# 访问 https://github.com/affaan-m/everything-claude-code
# 点击 Code -> Download ZIP
```

### 问题 5：xcopy 命令不存在

**解决**：使用 `Copy-Item` 代替：

```powershell
Copy-Item -Path "$ECC_ROOT\rules\common\*" -Destination "$env:USERPROFILE\Documents\Cline\Rules\" -Recurse -Force
```

---

## 更新配置

### 自动同步（推荐）

```powershell
cd deep-stack-cline-config
.\scripts\sync.ps1
```

### 手动更新

```powershell
# 更新 ECC 仓库
cd h:\AI-programming-modeling\harness\everything-claude-code
git pull origin main

# 重新运行安装脚本
cd ..\deep-stack-cline-config
.\scripts\install.ps1
```

---

## 卸载

如果需要卸载配置：

```powershell
# 删除 Rules
Remove-Item -Path "$env:USERPROFILE\Documents\Cline\Rules" -Recurse -Force

# 删除 Skills
Remove-Item -Path "$env:USERPROFILE\.cline\skills" -Recurse -Force

# 删除 Workflows
Remove-Item -Path "$env:USERPROFILE\Documents\Cline\Workflows" -Recurse -Force

# 删除 Hooks
Remove-Item -Path "$env:USERPROFILE\Documents\Cline\Hooks" -Recurse -Force

# 重启 VS Code
```

---

## 下一步

安装完成后，建议：

1. **阅读 README.md** - 了解配置内容
2. **体验 Rules** - 让 Cline 帮你写代码，感受变化
3. **尝试 Skills** - 特别是 `search-first`，会让 Cline 先调研再编码
4. **学习 Workflows** - 创建工作流自动化重复任务
5. **加入社区** - 在 GitHub 上分享你的使用体验

---

## 获取帮助

如果遇到问题：

1. 查看 [README.md](./README.md) 常见问题部分
2. 查看 [GitHub Issues](https://github.com/你的用户名/deep-stack-cline-config/issues)
3. 创建新的 Issue 描述你的问题