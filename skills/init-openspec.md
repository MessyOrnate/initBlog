# init-openspec

初始化 OpenSpec 规范文档体系

## 功能说明

本 skill 负责初始化 OpenSpec 规范文档，包括：
- 检查并安装 OpenSpec skills
- 创建 `openspec/` 目录结构
- 生成基础的规范文档框架

## 执行步骤

### Step 1: 初始化 OpenSpec

使用 OpenSpec 官方命令初始化：

```bash
openspec init
```

这会自动创建 `openspec/` 目录结构和基础配置文件。

### Step 2: 检查 OpenSpec skills

检查以下 skills 是否已安装：
- openspec-propose
- openspec-explore
- openspec-apply-change
- openspec-archive-change

如果未安装，自动执行安装：

```bash
claude code skill install openspec-propose
claude code skill install openspec-explore
claude code skill install openspec-apply-change
claude code skill install openspec-archive-change
```

### Step 3: 创建目录结构

创建以下目录和文件：

```
openspec/
├── INTEGRATION.md
└── specs/
    ├── README.md
    ├── project-overview/
    │   └── spec.md
    ├── coding-standards/
    │   └── spec.md
    ├── data-flow/
    │   └── spec.md
    └── retry-compensation/
        └── spec.md
```

### Step 4: 生成 INTEGRATION.md

写入 OpenSpec 集成说明：
- OpenSpec 和 OpenWolf 的作用
- 文档结构说明
- 使用方式
- 文档维护原则

### Step 5: 生成 specs/README.md

写入规范文档总览：
- 4 个核心模块的说明
- 每个模块的路径和用途
- 如何查阅规范

### Step 6: 生成规范文档框架

为 4 个核心模块生成基础框架（不包含具体内容）：

#### project-overview/spec.md
```markdown
# Project Overview - 项目概览

## Requirements

### 项目定位

[待填写：项目是什么]

### 核心职责

[待填写：项目的核心职责]

### 核心边界

[待填写：项目不做什么]

---

## Design

### 系统架构

[待填写：系统架构图]

### 技术栈

[待填写：技术栈选型]

---

## Examples

[待填写：示例代码]
```

#### coding-standards/spec.md
```markdown
# Coding Standards - 编码规范

## Requirements

### 编程语言规范

[待填写：语言版本、特性使用]

### 代码风格规范

[待填写：命名、注释、格式]

---

## Design

### 包结构规范

[待填写：包结构设计]

### 分层规范

[待填写：Controller/Service/Repository]

---

## Examples

[待填写：正确示例 vs 错误示例]
```

#### data-flow/spec.md
```markdown
# Data Flow - 数据流转

## Requirements

### 数据流转架构

[待填写：数据如何流转]

### 请求处理流程

[待填写：请求处理步骤]

---

## Design

### 异步处理模式

[待填写：MQ/异步任务]

### 幂等性保证

[待填写：如何保证幂等]

---

## Examples

[待填写：数据流转示例]
```

#### retry-compensation/spec.md
```markdown
# Retry and Compensation - 重试与补偿

## Requirements

### 错误重试机制

[待填写：重试策略]

### 数据补偿任务

[待填写：补偿机制]

---

## Design

### Spring Retry 配置

[待填写：重试配置]

### 死信队列处理

[待填写：DLQ 处理]

---

## Examples

[待填写：重试示例代码]
```

### Step 7: 输出初始化报告

输出以下信息：
- OpenSpec skills 安装状态
- 已创建的目录和文件列表
- 下一步操作提示

## 注意事项

1. **不会覆盖已存在的文件**：如果文件已存在，会跳过创建
2. **只创建框架**：具体内容由 `generate-project-standards.md` 生成
3. **需要 Claude Code CLI**：确保已安装 Claude Code CLI

## 执行命令

请 Claude 执行以下操作：

```
1. 执行 openspec init 初始化 OpenSpec
2. 检查 OpenSpec skills 是否已安装，如果未安装则自动安装
3. 创建 openspec/ 目录结构（如果 openspec init 未创建）
4. 生成 INTEGRATION.md
5. 生成 specs/README.md
6. 为 4 个核心模块生成基础框架（project-overview, coding-standards, data-flow, retry-compensation）
7. 输出初始化完成报告
```
