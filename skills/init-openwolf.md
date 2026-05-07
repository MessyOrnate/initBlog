# init-openwolf

初始化 OpenWolf 项目上下文管理系统

## 功能说明

本 skill 负责初始化 OpenWolf 上下文管理，包括：
- 检查并安装 OpenWolf
- 启动 OpenWolf 守护进程
- 创建 `.wolf/` 目录结构
- 生成 OpenWolf 配置文件

## 执行步骤

### Step 1: 检查 OpenWolf 是否已安装

检查 OpenWolf 是否已安装：

```bash
openwolf --version
```

如果未安装，自动执行安装：

```bash
npm install -g openwolf
```

### Step 2: 初始化 OpenWolf

在项目根目录执行：

```bash
openwolf init
```

这会自动创建：
- `.wolf/` 目录
- `.wolf/OPENWOLF.md` - OpenWolf 操作协议
- `.wolf/anatomy.md` - 文件结构索引（初始为空）
- `.wolf/cerebrum.md` - 项目经验积累（初始模板）
- `.wolf/buglog.json` - Bug 修复记录（空数组）
- `.wolf/memory.md` - 开发记录（初始模板）

### Step 3: 启动 OpenWolf 守护进程

启动 OpenWolf 守护进程，用于：
- 自动更新 anatomy.md（监控文件变化）
- 提供实时的项目上下文
- 支持 Claude Code 查询

```bash
openwolf start
```

检查守护进程状态：

```bash
openwolf status
```

### Step 5: 创建 .claude/rules/openwolf.md

创建 Claude Code 规则文件，让 Claude 自动遵循 OpenWolf 协议：

```markdown
- Check .wolf/anatomy.md before reading any project file
- Check .wolf/cerebrum.md Do-Not-Repeat list before generating code
- After writing or editing files, update .wolf/anatomy.md and append to .wolf/memory.md
- After receiving a user correction, update .wolf/cerebrum.md immediately (Preferences, Learnings, or Do-Not-Repeat)
- LEARN from every interaction: if you discover a convention, user preference, or project pattern, add it to .wolf/cerebrum.md. Low threshold — when in doubt, log it.
- BEFORE fixing any bug or error: read .wolf/buglog.json for known fixes
- AFTER fixing any bug, error, failed test, failed build, or user-reported problem: ALWAYS log to .wolf/buglog.json with error_message, root_cause, fix, and tags
- If you edit a file more than twice in a session, that likely indicates a bug — log it to .wolf/buglog.json
```

### Step 6: 输出初始化报告

输出以下信息：
- OpenWolf 安装状态
- 守护进程状态（运行中/已停止）
- 已创建的目录和文件列表
- 如何查看守护进程日志
- 如何停止守护进程

## OpenWolf 守护进程管理

### 查看状态
```bash
openwolf status
```

### 停止守护进程
```bash
openwolf stop
```

### 重启守护进程
```bash
openwolf restart
```

### 查看日志
```bash
openwolf logs
```

## 注意事项

1. **需要 npm 环境**：OpenWolf 通过 npm 安装
2. **守护进程会自动启动**：初始化后会自动启动守护进程
3. **anatomy.md 自动更新**：守护进程会监控文件变化，自动更新 anatomy.md
4. **不会覆盖已存在的文件**：如果文件已存在，会跳过创建

## 执行命令

请 Claude 执行以下操作：

```
1. 检查 OpenWolf 是否已安装，如果未安装则执行 npm install -g openwolf
2. 执行 openwolf init 初始化 .wolf/ 目录
3. 执行 openwolf start 启动守护进程
4. 创建 .claude/rules/openwolf.md
5. 执行 openwolf status 检查守护进程状态
6. 输出初始化完成报告
```

**注意**：openwolf init 会自动生成 cerebrum.md、memory.md、buglog.json 等文件，无需手动创建。
