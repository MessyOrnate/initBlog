# init-all

HermesAgent 主入口 - 一键初始化项目规范体系

## 功能说明

本 skill 是 HermesAgent 的主入口，会依次调用以下三个 skills：
1. `init-openspec.md` - 初始化 OpenSpec 规范文档
2. `init-openwolf.md` - 初始化 OpenWolf 上下文管理
3. `init-docs.md` - 初始化 docs 文档目录

## 使用方式

在新项目根目录下执行：

```bash
cd /path/to/your/new-project
claude code skill run /path/to/hermesagent/init-all.md
```

或在 Claude Code 对话中：

```
帮我初始化项目规范，使用 hermesagent
```

## 执行步骤

### Step 1: 环境检查

1. 检查当前目录是否为项目根目录
2. 检查 Node.js 和 npm 是否已安装
   - 如果未安装，输出安装指南并暂停
3. 检查 Git 是否已安装（推荐但非必需）

### Step 2: 调用 init-openspec.md

初始化 OpenSpec 规范文档：
- 检查并安装 OpenSpec skills
- 创建 `openspec/` 目录结构
- 生成基础的规范文档框架

### Step 3: 调用 init-openwolf.md

初始化 OpenWolf 上下文管理：
- 检查并安装 OpenWolf（npm install -g openwolf）
- 启动 OpenWolf 守护进程
- 创建 `.wolf/` 目录结构
- 生成 OpenWolf 配置文件

### Step 4: 调用 init-docs.md

初始化 docs 文档目录：
- 创建 `docs/` 目录结构
- 生成 `docs/global/project-config.md` 模板
- 生成各子目录的 README.md

### Step 5: 生成项目根目录 CLAUDE.md

创建 `CLAUDE.md` 文件，说明项目的工作机制、文档规范和维护流程：

```markdown
# OpenWolf

@.wolf/OPENWOLF.md

This project uses OpenWolf for context management. Read and follow .wolf/OPENWOLF.md every session. Check .wolf/cerebrum.md before generating code. Check .wolf/anatomy.md before reading files.

---

## 📚 文档体系

本项目使用 **OpenSpec + OpenWolf + docs** 三层文档体系：

### 1. OpenSpec 规范文档（AI 优先）

**路径**: `openspec/specs/`

OpenSpec 是 AI 驱动的需求管理系统，采用 Requirements/Design/Examples 三段式结构：

| 模块 | 说明 | 路径 |
|------|------|------|
| 项目概览 | 项目定位、核心边界、系统架构 | [openspec/specs/project-overview/](openspec/specs/project-overview/spec.md) |
| 编码规范 | 编码规范、Controller 规范 | [openspec/specs/coding-standards/](openspec/specs/coding-standards/spec.md) |
| 数据流转 | 数据流转架构、处理模型 | [openspec/specs/data-flow/](openspec/specs/data-flow/spec.md) |
| 重试补偿 | 错误重试机制、补偿任务 | [openspec/specs/retry-compensation/](openspec/specs/retry-compensation/spec.md) |

**使用方式**：
- AI 开发前优先查阅 OpenSpec 规范
- 使用 `/openspec-propose` 提出变更
- 使用 `/openspec-explore` 探索需求
- 使用 `/openspec-apply-change` 实施变更

### 2. OpenWolf 项目大脑（上下文管理）

**路径**: `.wolf/`

OpenWolf 是项目上下文管理系统，记录项目经验和避坑指南：

| 文件 | 说明 |
|------|------|
| `.wolf/OPENWOLF.md` | OpenWolf 操作协议（AI 必读） |
| `.wolf/anatomy.md` | 文件结构索引（自动更新） |
| `.wolf/cerebrum.md` | 项目经验积累（用户偏好、关键学习、避坑指南） |
| `.wolf/buglog.json` | Bug 修复记录（错误-原因-修复） |
| `.wolf/memory.md` | 开发记录（时间线） |

**工作机制**：
- OpenWolf 守护进程自动监控文件变化，更新 anatomy.md
- AI 在读取文件前先查阅 anatomy.md，避免重复读取
- AI 在生成代码前先查阅 cerebrum.md，遵循项目约定
- AI 修复 Bug 后自动记录到 buglog.json

**守护进程管理**：
```bash
openwolf status   # 查看状态
openwolf start    # 启动守护进程
openwolf stop     # 停止守护进程
openwolf logs     # 查看日志
```

### 3. docs 文档目录（人类可读）

**路径**: `docs/`

docs 目录是完整的开发规范文档，供开发者和 AI 参考：

| 目录 | 说明 |
|------|------|
| `docs/CLAUDE.md` | 完整开发规范（11 个章节） |
| `docs/global/` | 全局架构文档、项目配置 |
| `docs/modules/` | 模块设计文档 |
| `docs/branches/` | 分支开发记录 |
| `docs/sql/` | SQL 脚本管理 |

**核心文件**：
- `docs/global/project-config.md` - 项目配置（用户填写）
- `docs/CLAUDE.md` - 完整开发规范（自动生成）

---

## 🔄 文档维护流程

### 初始化阶段

1. **运行初始化 skill**
   ```bash
   claude code skill run /path/to/hermesagent/init-all.md
   ```
   这会创建 OpenSpec、OpenWolf、docs 三层目录结构。

2. **填写项目配置**
   编辑 `docs/global/project-config.md`，填写项目基本信息、技术栈、模块划分等。

3. **生成完整规范**
   ```bash
   claude code skill run /path/to/hermesagent/generate-project-standards.md
   ```
   根据项目配置自动生成完整的开发规范内容。

### 日常维护

#### OpenSpec 规范变更
```bash
/openspec-propose    # 提出变更（生成 Requirements/Design/Examples）
/openspec-explore    # 探索需求（思考伙伴模式）
/openspec-apply-change    # 实施变更（按任务列表执行）
/openspec-archive-change  # 归档变更（完成后归档）
```

#### OpenWolf 自动学习
- AI 每次交互后自动更新 cerebrum.md（用户偏好、关键学习、避坑指南）
- AI 修复 Bug 后自动记录到 buglog.json
- 守护进程自动更新 anatomy.md（文件结构索引）

#### docs 文档更新
- **分支开发记录**：每个长期分支在 `docs/branches/{branch-name}/change_log.md` 记录变更
- **模块设计文档**：新增模块时在 `docs/modules/{module-name}/` 创建设计文档
- **SQL 脚本管理**：数据库变更记录在 `docs/sql/versions/{version}/`
- **全局规范更新**：修改 `docs/CLAUDE.md` 后同步到 OpenSpec 规范

---

## 📋 规范文档双份维护（强制）

**所有规范必须同时更新两个文件，缺一不可：**
- `docs/CLAUDE.md`（项目仓库内，完整详细版，供所有人和 AI 阅读）
- `.claude/memory/MEMORY.md`（Claude AI 快速参考，精简版）

**变更流程**：
1. 先改 `docs/CLAUDE.md`（主文档）
2. 再同步到 `.claude/memory/MEMORY.md`（可精简细节）

---

## 🎯 AI 工作规范

### 每次会话开始
1. 读取 `.wolf/OPENWOLF.md` 了解操作协议
2. 读取 `.wolf/cerebrum.md` 了解项目约定和避坑指南
3. 读取 `docs/CLAUDE.md` 了解完整开发规范

### 读取文件前
1. 先查阅 `.wolf/anatomy.md` 了解文件结构和 Token 估算
2. 如果描述足够，不读取完整文件
3. 如果需要读取，优先使用 Grep 搜索关键代码

### 生成代码前
1. 查阅 `.wolf/cerebrum.md` 的 Do-Not-Repeat 列表
2. 遵循 OpenSpec 规范和 docs/CLAUDE.md 规范
3. 参考 `.wolf/buglog.json` 避免已知错误

### 修复 Bug 后
1. 记录到 `.wolf/buglog.json`（错误信息、根因、修复方案）
2. 更新 `.wolf/cerebrum.md` 的 Do-Not-Repeat 列表
3. 更新 `.wolf/memory.md` 记录操作

### 用户纠正后
1. 立即更新 `.wolf/cerebrum.md`（用户偏好、关键学习、避坑指南）
2. 如果是规范变更，同步更新 `docs/CLAUDE.md` 和 OpenSpec 规范

---

## 🚀 快速开始

### 新成员加入
1. 阅读 `docs/CLAUDE.md` 了解完整开发规范
2. 阅读 `.wolf/cerebrum.md` 了解项目经验和避坑指南
3. 查看 `docs/modules/` 了解模块设计

### AI 开发
1. 每次会话开始读取 `.wolf/OPENWOLF.md` 和 `.wolf/cerebrum.md`
2. 开发前查阅 OpenSpec 规范和 `docs/CLAUDE.md`
3. 读取文件前先查阅 `.wolf/anatomy.md`
4. 修复 Bug 后记录到 `.wolf/buglog.json`

---

最后更新：2026-05-07
```

### Step 6: 生成或更新 README.md

如果项目根目录没有 README.md，创建基础模板：

```markdown
# 项目名称

项目描述（一句话）

## 技术栈

- 编程语言
- 主框架
- 数据库
- 缓存
- 消息队列

## 快速开始

[待填写：如何启动项目]

## 项目结构

[待填写：目录结构说明]

## 文档导航

- [完整开发规范](docs/CLAUDE.md)
- [OpenSpec 规范文档](openspec/specs/README.md)
- [OpenWolf 项目大脑](.wolf/cerebrum.md)
- [项目工作机制](CLAUDE.md)

## 开发指南

[待填写：开发指南]

---

最后更新：2026-05-07
```

如果 README.md 已存在，在文件末尾添加文档导航链接（如果不存在）。

### Step 7: 创建 .gitignore

如果项目根目录没有 .gitignore，创建基础模板（根据项目类型）。

### Step 8: 输出初始化报告

输出以下信息：
- 已创建的目录和文件列表
- 依赖安装状态
- OpenWolf 守护进程状态
- 下一步操作提示

## 下一步操作

初始化完成后，请按照以下步骤继续：

1. **填写项目配置**
   ```bash
   # 编辑项目配置文件
   vim docs/global/project-config.md
   ```

2. **生成完整规范**
   ```bash
   # 根据项目配置生成完整规范
   claude code skill run /path/to/hermesagent/generate-project-standards.md
   ```

3. **提交到 Git**
   ```bash
   git add .
   git commit -m "chore: 初始化项目规范体系（OpenSpec + OpenWolf + docs）"
   ```

## 注意事项

1. **不会覆盖已存在的文件**：如果文件已存在，会跳过创建
2. **需要 Node.js 环境**：如果未安装 Node.js，会提示安装指南
3. **OpenWolf 需要守护进程**：会自动启动，可通过 `openwolf status` 查看状态
4. **内容生成需要第二步**：本 skill 只创建框架，完整内容由 `generate-project-standards.md` 生成

## 执行命令

请 Claude 执行以下操作：

```
1. 检查环境（Node.js/npm/Git）
2. 调用 init-openspec.md
3. 调用 init-openwolf.md
4. 调用 init-docs.md
5. 生成项目根目录 CLAUDE.md（说明工作机制和文档规范）
6. 生成或更新 README.md（添加文档导航）
7. 创建 .gitignore（如果不存在）
8. 输出初始化完成报告
9. 提示用户下一步操作
```
7. 提示用户下一步操作
```
