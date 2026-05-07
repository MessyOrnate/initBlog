# generate-project-standards

根据项目配置生成完整的开发规范内容

## 功能说明

本 skill 负责根据用户填写的项目配置，生成完整的开发规范内容，包括：
- 读取 `docs/global/project-config.md` 中的项目配置
- 根据项目类型生成定制化的规范内容
- 更新 OpenSpec 规范文档
- 更新 OpenWolf 上下文文件
- 生成完整的 docs/CLAUDE.md

## 前置条件

1. 已运行 `init-all.md` 创建基础目录结构
2. 已填写 `docs/global/project-config.md` 中的项目配置

## 执行步骤

### Step 1: 读取项目配置

读取 `docs/global/project-config.md`，解析以下配置：

```yaml
# 项目基本信息
project_name: "项目名称"
project_display_name: "项目显示名称"
project_description: "项目描述"
project_type: "java-spring-boot"

# 技术栈
tech_stack:
  language: "Java 17"
  framework: "Spring Boot 3.2.5"
  database: "MySQL 8.0"
  cache: "Redis 7.0"
  mq: "RabbitMQ"
  orm: "MyBatis Plus 3.5.5"

# 其他配置...
```

### Step 2: 识别项目类型

根据 `project_type` 或自动识别项目类型：

- **java-spring-boot**: 检测 pom.xml/build.gradle
- **nodejs**: 检测 package.json
- **python**: 检测 requirements.txt/pyproject.toml
- **go**: 检测 go.mod
- **frontend**: 检测 package.json + src/ 目录
- **generic**: 通用项目

### Step 3: 生成 OpenSpec 规范文档

根据项目类型和配置，生成 4 个核心模块的完整内容：

#### openspec/specs/project-overview/spec.md

```markdown
# Project Overview - 项目概览

## Requirements

### 项目定位

{project_display_name}，{project_description}。

### 核心职责

- ✅ [根据项目类型生成核心职责]
- ✅ [...]

### 核心边界

- ❌ [根据项目类型生成边界约束]
- ❌ [...]

---

## Design

### 系统架构

[根据项目类型生成架构图]

```
┌─────────────────────────────────────────────────────────────────────┐
│                         API网关 / 前端                              │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                     REST Controller Layer                           │
│  [根据项目类型生成 Controller 列表]                                 │
└───────┬──────────────────────────────────────────────────────────────┘
        │
[根据项目类型生成完整架构图]
```

### 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| 编程语言 | {tech_stack.language} | - |
| 主框架 | {tech_stack.framework} | - |
| 数据库 | {tech_stack.database} | - |
| 缓存 | {tech_stack.cache} | - |
| 消息队列 | {tech_stack.mq} | - |
| ORM | {tech_stack.orm} | - |

---

## Examples

[根据项目类型生成示例代码]
```

#### openspec/specs/coding-standards/spec.md

根据项目类型生成编码规范：

**Java Spring Boot 项目**：
- Java 17 规范
- Spring Boot 3.x 规范
- MyBatis Plus / JPA 规范
- Controller/Service/Repository 层规范
- Bean Validation 规范
- 异常处理规范

**Node.js 项目**：
- TypeScript / JavaScript 规范
- Express / Nest.js / Koa 规范
- ESLint / Prettier 配置
- 异步处理规范

**Python 项目**：
- Python 3.10+ 规范
- Django / Flask / FastAPI 规范
- PEP 8 规范
- Type Hints 规范

**Go 项目**：
- Go 1.21+ 规范
- Gin / Echo / Fiber 规范
- Go Modules 规范
- Error Handling 规范

**前端项目**：
- React / Vue / Angular 规范
- TypeScript 规范
- 组件设计规范
- 状态管理规范

#### openspec/specs/data-flow/spec.md

根据项目类型生成数据流转规范：

- 请求处理流程
- 异步处理模式（MQ/异步任务）
- 事务管理规范
- 幂等性保证
- 数据校验与清洗

#### openspec/specs/retry-compensation/spec.md

根据项目类型生成重试补偿规范：

- 错误重试机制（Spring Retry / Resilience4j / 其他）
- 死信队列处理
- 数据补偿任务
- 定时任务规范
- 监控告警规范

### Step 4: 生成 OpenWolf 上下文文件

#### .wolf/cerebrum.md

根据项目类型生成项目特定的最佳实践：

```markdown
# Project Cerebrum - 项目大脑

本文件记录 {project_display_name} 的经验积累、用户偏好、关键学习和避坑指南。

## User Preferences - 用户偏好

### 代码风格
- 使用 {tech_stack.language} 官方推荐的代码风格
- [根据项目类型生成具体偏好]

### 工具选择
- IDE: [根据项目类型推荐]
- 构建工具: [根据项目类型推荐]
- 测试工具: [根据项目类型推荐]

---

## Key Learnings - 关键学习

### 项目约定

[根据项目类型生成通用约定]

**Java Spring Boot 项目**：
- Controller 必须加 @Validated 注解
- @RequestParam 和 @PathVariable 必须显式声明 value 属性（Java 17 要求）
- 列表查询必须使用 QO 对象，不能用多个 @RequestParam
- 异常统一继承 BusinessException

**Node.js 项目**：
- 使用 async/await 而不是 callback
- 错误处理使用 try-catch
- 使用 TypeScript 的严格模式

**Python 项目**：
- 使用 Type Hints
- 遵循 PEP 8 规范
- 使用 dataclass 定义数据类

**Go 项目**：
- 错误处理不使用 panic
- 使用 context 传递上下文
- 接口定义在使用方

### 框架特性

[根据项目类型生成框架特性说明]

---

## Do-Not-Repeat - 避坑指南

记录过去的错误，避免重复犯错。

### 通用避坑

[根据项目类型生成通用避坑指南]

**Java Spring Boot 项目**：
- ❌ 不要在 Controller 中直接操作数据库
- ❌ 不要在事务方法中调用外部 API
- ❌ 不要在循环中执行数据库查询
- ✅ 使用 Service 层封装业务逻辑
- ✅ 使用批量操作代替循环查询

**Node.js 项目**：
- ❌ 不要在循环中使用 await（使用 Promise.all）
- ❌ 不要忘记处理 Promise rejection
- ✅ 使用 async/await 处理异步操作

**Python 项目**：
- ❌ 不要使用可变对象作为默认参数
- ❌ 不要在循环中使用字符串拼接（使用 join）
- ✅ 使用列表推导式代替 map/filter

**Go 项目**：
- ❌ 不要忽略 error 返回值
- ❌ 不要在 goroutine 中使用循环变量
- ✅ 使用 defer 关闭资源

---

## Decision Log - 决策日志

记录重要的技术决策和架构选择。

### 2026-05-07 - 技术栈选型

**决策**: 选择 {tech_stack.framework} 作为主框架

**原因**:
- [根据项目类型生成选型原因]

**影响**:
- [根据项目类型生成影响分析]

---

最后更新：2026-05-07
```

#### .wolf/anatomy.md

触发 OpenWolf 守护进程更新文件结构索引：

```bash
openwolf scan
```

### Step 5: 生成完整的 docs/CLAUDE.md

根据项目类型生成 11 个章节的完整规范：

```markdown
# {project_display_name} - 开发规范

**项目名称**: {project_name}
**项目定位**: {project_description}
**当前版本**: v1.0.0-dev
**最后更新**: 2026-05-07

---

## 📚 文档导航

[文档导航内容]

---

## 1. 项目定位与核心边界

### 1.1 我们是什么

{project_description}

### 1.2 核心职责

[根据项目类型生成核心职责]

### 1.3 核心边界

[根据项目类型生成边界约束]

---

## 2. 系统架构

### 2.1 整体架构图

[根据项目类型生成架构图]

### 2.2 分层设计

[根据项目类型生成分层设计]

### 2.3 模块划分

[根据 modules 配置生成模块划分]

### 2.4 技术栈

[根据 tech_stack 配置生成技术栈说明]

---

## 3. 数据库设计规范

[根据 database 配置生成数据库规范]

### 3.1 表命名规范

- 表名前缀: {database.table_prefix}
- 表名格式: {table_prefix}{业务名称}
- 示例: t_user, t_order

### 3.2 字段命名规范

- 主键: id (BIGINT, AUTO_INCREMENT)
- 外键: {关联表名}_id
- 布尔字段: is_{字段名} 或 has_{字段名}
- 时间字段: {字段名}_at 或 {字段名}_time

### 3.3 审计字段规范

{#if database.audit_fields}
所有业务表必须包含以下审计字段：
- {database.audit_field_names.create_time}: 创建时间
- {database.audit_field_names.update_time}: 更新时间
- {database.audit_field_names.create_user}: 创建人
- {database.audit_field_names.update_user}: 更新人
{/if}

### 3.4 软删除规范

{#if database.soft_delete}
所有业务表必须包含软删除字段：
- {database.soft_delete_field}: 删除标记（0-未删除，1-已删除）
{/if}

---

## 4. 编码规范

[根据项目类型生成编码规范，包含大量示例代码]

---

## 5. Controller 层规范

[根据 api 配置生成 Controller 规范]

### 5.1 路径规范

- 后台管理接口: {api.admin_prefix}/{resource}
- 服务间 RPC 接口: {api.feign_prefix}/{resource}
- 外部开放接口: {api.openapi_prefix}/{resource}

### 5.2 响应格式

统一使用 {api.response_format} 格式：

[根据项目类型生成响应格式示例]

---

## 6. Service 层规范

[根据项目类型生成 Service 规范]

---

## 7. Repository 层规范

[根据 tech_stack.orm 生成 Repository 规范]

---

## 8. API 设计规范

[根据 api 配置生成 API 规范]

---

## 9. 测试规范

[根据 testing 配置生成测试规范]

### 9.1 单元测试框架

使用 {testing.unit_test_framework} 进行单元测试。

### 9.2 Mock 框架

使用 {testing.mock_framework} 进行 Mock。

### 9.3 测试覆盖率要求

测试覆盖率要求: {testing.coverage_requirement}

---

## 10. Git 规范

[根据 git 配置生成 Git 规范]

### 10.1 分支管理

- 主分支: {git.main_branch}
- 开发分支: {git.dev_branch_prefix}x.x.x
- 功能分支: {git.feature_branch_prefix}xxx
- 修复分支: {git.fix_branch_prefix}xxx

### 10.2 Commit Message 规范

格式: {git.commit_message_format}

---

## 11. 部署规范

[根据 deployment 配置生成部署规范]

### 11.1 部署方式

使用 {deployment.deploy_method} 进行部署。

### 11.2 环境列表

{#for env in deployment.environments}
- {env}
{/for}

### 11.3 CI/CD 工具

使用 {deployment.cicd_tool} 进行 CI/CD。

---

最后更新：2026-05-07
```

### Step 6: 更新项目根目录 README.md

根据项目配置更新 README.md：

```markdown
# {project_display_name}

{project_description}

## 技术栈

- {tech_stack.language}
- {tech_stack.framework}
- {tech_stack.database}
- {tech_stack.cache}
- {tech_stack.mq}

## 快速开始

[根据项目类型生成快速开始指南]

## 项目结构

[根据 modules 配置生成项目结构]

## 文档导航

- [完整开发规范](docs/CLAUDE.md)
- [OpenSpec 规范文档](openspec/specs/README.md)
- [OpenWolf 项目大脑](.wolf/cerebrum.md)

## 开发指南

[根据项目类型生成开发指南]

---

最后更新：2026-05-07
```

### Step 7: 输出生成报告

输出以下信息：
- 项目类型识别结果
- 已生成/更新的文件列表
- 生成的规范内容概览
- 下一步操作建议

## 项目类型对应的规范内容

### Java Spring Boot 项目

生成内容包括：
- Java 17 编码规范
- Spring Boot 3.x 最佳实践
- MyBatis Plus / JPA 使用规范
- Controller/Service/Repository 三层架构
- Bean Validation 规范
- 异常处理规范（BusinessException + ErrorCode）
- Spring Retry 重试机制
- RabbitMQ 消息队列规范
- Redis 缓存规范
- 单元测试规范（JUnit 5 + Mockito）
- Maven / Gradle 构建规范

### Node.js 项目

生成内容包括：
- TypeScript / JavaScript 编码规范
- Express / Nest.js / Koa 框架规范
- ESLint / Prettier 配置
- 异步处理规范（async/await）
- 错误处理规范
- 中间件设计规范
- ORM 使用规范（TypeORM / Sequelize）
- 单元测试规范（Jest / Mocha）
- npm / yarn / pnpm 包管理规范

### Python 项目

生成内容包括：
- Python 3.10+ 编码规范
- PEP 8 规范
- Type Hints 规范
- Django / Flask / FastAPI 框架规范
- ORM 使用规范（Django ORM / SQLAlchemy）
- 异步处理规范（asyncio）
- 错误处理规范
- 单元测试规范（pytest / unittest）
- Poetry / pip 包管理规范

### Go 项目

生成内容包括：
- Go 1.21+ 编码规范
- Gin / Echo / Fiber 框架规范
- Error Handling 规范
- Goroutine 使用规范
- Context 使用规范
- 接口设计规范
- ORM 使用规范（GORM）
- 单元测试规范（testing / testify）
- Go Modules 包管理规范

### 前端项目

生成内容包括：
- React / Vue / Angular 编码规范
- TypeScript 规范
- 组件设计规范
- 状态管理规范（Redux / Vuex / NgRx）
- 路由设计规范
- API 调用规范
- 样式规范（CSS Modules / Styled Components）
- 单元测试规范（Jest / Vitest）
- 构建规范（Webpack / Vite）

## 注意事项

1. **会覆盖已存在的规范文件**：如果文件已存在，会询问是否覆盖
2. **需要先填写 project-config.md**：确保配置文件已填写完整
3. **可以多次运行**：如果不满意，修改配置后可以重新生成
4. **建议人工审核**：生成后建议人工审核并调整

## 执行命令

请 Claude 执行以下操作：

```
1. 读取 docs/global/project-config.md 中的项目配置
2. 识别项目类型（根据 project_type 或自动识别）
3. 根据项目类型和配置，生成 OpenSpec 规范文档（4 个核心模块）
4. 根据项目类型和配置，生成 OpenWolf 上下文文件（cerebrum.md）
5. 触发 OpenWolf 守护进程更新 anatomy.md（openwolf scan）
6. 根据项目类型和配置，生成完整的 docs/CLAUDE.md（11 个章节）
7. 根据项目配置，更新项目根目录 README.md
8. 输出生成完成报告
```
