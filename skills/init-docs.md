# init-docs

初始化 docs 文档目录结构

## 功能说明

本 skill 负责初始化 docs 文档目录，包括：
- 创建 `docs/` 目录结构
- 生成 `docs/global/project-config.md` 模板（用户填写）
- 生成各子目录的 README.md

## 执行步骤

### Step 1: 创建目录结构

创建以下目录和文件：

```
docs/
├── CLAUDE.md
├── branches/
│   └── README.md
├── modules/
│   └── README.md
├── global/
│   ├── README.md
│   └── project-config.md
└── sql/
    ├── README.md
    └── versions/
        └── README.md
```

### Step 2: 生成 docs/CLAUDE.md 框架

写入完整开发规范的框架（11 个章节）：

```markdown
# 项目开发规范

**项目名称**: [待填写]
**项目定位**: [待填写]
**当前版本**: v1.0.0-dev
**最后更新**: 2026-05-07

---

## 📚 文档导航

本文档是完整的开发规范（供 AI 和开发者参考）。

### OpenSpec 规范文档（推荐优先查阅）

| 模块 | 说明 | 路径 |
|------|------|------|
| 项目概览 | 项目定位、核心边界、系统架构 | [openspec/specs/project-overview/](../openspec/specs/project-overview/spec.md) |
| 编码规范 | 编码规范、Controller 规范 | [openspec/specs/coding-standards/](../openspec/specs/coding-standards/spec.md) |
| 数据流转 | 数据流转架构、处理模型 | [openspec/specs/data-flow/](../openspec/specs/data-flow/spec.md) |
| 重试补偿 | 错误重试机制、补偿任务 | [openspec/specs/retry-compensation/](../openspec/specs/retry-compensation/spec.md) |

---

## 1. 项目定位与核心边界

[待填写：项目是什么、核心职责、边界约束]

---

## 2. 系统架构

[待填写：整体架构图、分层设计、模块划分]

---

## 3. 数据库设计规范

[待填写：表命名、字段命名、索引设计]

---

## 4. 编码规范

[待填写：包结构、类命名、方法命名、注释规范]

---

## 5. Controller 层规范

[待填写：@Operation 规范、@Parameter 规范、Bean Validation]

---

## 6. Service 层规范

[待填写：事务管理、业务逻辑封装、参数校验]

---

## 7. Repository 层规范

[待填写：MyBatis Plus/JPA 规范、SQL 编写规范]

---

## 8. API 设计规范

[待填写：RESTful 规范、URL 命名、状态码规范]

---

## 9. 测试规范

[待填写：单元测试、集成测试、测试覆盖率]

---

## 10. Git 规范

[待填写：分支管理、Commit Message、PR/MR 规范]

---

## 11. 部署规范

[待填写：环境配置、Docker、CI/CD、监控告警]

---

最后更新：2026-05-07
```

### Step 3: 生成 docs/global/project-config.md

写入项目配置模板（用户需要填写）：

```yaml
# 项目配置文件

本文件用于配置项目的基本信息，填写完成后运行 `generate-project-standards.md` 生成完整规范。

---

## 项目基本信息

```yaml
# 项目名称（英文，用于代码包名）
project_name: "your-project-name"

# 项目显示名称（中文）
project_display_name: "你的项目名称"

# 项目定位（一句话描述）
project_description: "一句话描述你的项目是什么"

# 项目类型（自动识别，也可手动指定）
# 可选值: java-spring-boot / nodejs / python / go / frontend / generic
project_type: "java-spring-boot"
```

---

## 技术栈

```yaml
tech_stack:
  # 编程语言
  language: "Java 17"

  # 主框架
  framework: "Spring Boot 3.2.5"

  # 数据库
  database: "MySQL 8.0"

  # 缓存
  cache: "Redis 7.0"

  # 消息队列（可选）
  mq: "RabbitMQ"

  # ORM 框架
  orm: "MyBatis Plus 3.5.5"

  # 其他依赖
  others:
    - "Nacos"
    - "Feign"
```

---

## 模块划分

```yaml
modules:
  - name: "api"
    description: "对外接口、DTO、枚举"

  - name: "server"
    description: "所有实现"
```

---

## 数据库设计

```yaml
database:
  # 表前缀
  table_prefix: "t_"

  # 是否使用软删除
  soft_delete: true

  # 软删除字段名
  soft_delete_field: "deleted"

  # 是否使用审计字段
  audit_fields: true

  # 审计字段名
  audit_field_names:
    create_time: "create_at"
    update_time: "update_at"
    create_user: "create_by"
    update_user: "update_by"
```

---

## API 设计

```yaml
api:
  # API 版本
  version: "v1"

  # 后台管理接口前缀
  admin_prefix: "/admin/api/v1"

  # 服务间 RPC 接口前缀
  feign_prefix: "/api/v1"

  # 外部开放接口前缀
  openapi_prefix: "/openapi/v1"

  # 响应格式
  response_format: "Rsp<T>"
```

---

## 异常处理

```yaml
exception:
  # 业务异常类名
  business_exception: "BusinessException"

  # 错误码枚举类名
  error_code_enum: "ErrorCode"

  # 错误码接口名
  error_code_interface: "IResultCode"
```

---

## 测试规范

```yaml
testing:
  # 单元测试框架
  unit_test_framework: "JUnit 5"

  # Mock 框架
  mock_framework: "Mockito"

  # 测试覆盖率要求
  coverage_requirement: "80%"
```

---

## Git 规范

```yaml
git:
  # 主分支名
  main_branch: "main"

  # 开发分支前缀
  dev_branch_prefix: "dev-"

  # 功能分支前缀
  feature_branch_prefix: "feature/"

  # 修复分支前缀
  fix_branch_prefix: "fix/"

  # Commit Message 格式
  commit_message_format: "type(scope): subject"
```

---

## 部署配置

```yaml
deployment:
  # 部署方式
  deploy_method: "Docker"

  # 环境列表
  environments:
    - "local"
    - "dev"
    - "test"
    - "prod"

  # CI/CD 工具
  cicd_tool: "GitLab CI"
```

---

## 其他配置

```yaml
# 是否使用多租户
multi_tenant: false

# 是否使用分库分表
sharding: false

# 是否使用读写分离
read_write_splitting: false
```

---

**填写说明**：
1. 请根据实际项目填写上述配置
2. 不确定的配置可以保持默认值
3. 填写完成后运行 `generate-project-standards.md` 生成完整规范
4. 生成后可以继续调整配置并重新生成

---

最后更新：2026-05-07
```

### Step 4: 生成 docs/branches/README.md

```markdown
# 分支开发记录

本目录用于记录各个分支的开发历史和变更内容。

## 目录结构

```
branches/
├── README.md                    # 本文件
├── dev-1.0.0/
│   └── change_log.md            # dev-1.0.0 分支的变更日志
├── feature-xxx/
│   └── change_log.md            # feature-xxx 分支的变更日志
└── ...
```

## 变更日志格式

每个分支的 `change_log.md` 应包含：

```markdown
# [分支名] 变更日志

**分支类型**: 开发分支 / 功能分支 / 修复分支
**创建时间**: YYYY-MM-DD
**合并状态**: 未合并 / 已合并到 main

---

## 变更概述

[一句话描述本分支的主要变更]

---

## 详细变更

### YYYY-MM-DD - 变更标题

**变更类型**: 新增功能 / Bug 修复 / 重构 / 文档更新

**变更内容**:
- 变更点 1
- 变更点 2

**涉及文件**:
- `path/to/file1.java`
- `path/to/file2.java`

**测试情况**:
- 单元测试：通过 / 未通过
- 集成测试：通过 / 未通过

---

## 遗留问题

- [ ] 问题 1
- [ ] 问题 2

---

最后更新：YYYY-MM-DD
```

## 使用建议

1. 每个长期分支（如 dev-1.0.0）都应该有自己的变更日志
2. 短期分支（如 feature-xxx）可以选择性记录
3. 合并到主分支后，应该归档变更日志
4. 定期回顾变更日志，总结经验教训

---

最后更新：2026-05-07
```

### Step 5: 生成 docs/modules/README.md

```markdown
# 模块设计文档

本目录用于记录各个模块的设计文档。

## 目录结构

```
modules/
├── README.md                    # 本文件
├── platform/
│   ├── overview.md              # 平台对接模块总览
│   ├── douyin.md                # 抖音平台对接文档
│   └── taobao.md                # 淘宝平台对接文档
├── channel/
│   └── adapter.md               # 渠道适配器设计文档
└── ...
```

## 模块文档格式

每个模块的设计文档应包含：

```markdown
# [模块名] 设计文档

**模块名称**: [模块名称]
**负责人**: [负责人]
**创建时间**: YYYY-MM-DD
**最后更新**: YYYY-MM-DD

---

## 模块定位

[一句话描述模块的作用]

---

## 核心职责

- 职责 1
- 职责 2

---

## 模块边界

**做什么**:
- 功能 1
- 功能 2

**不做什么**:
- 不做 1
- 不做 2

---

## 技术设计

### 类图

[类图或架构图]

### 核心类说明

#### ClassName1
- **职责**: [类的职责]
- **关键方法**: [关键方法说明]

#### ClassName2
- **职责**: [类的职责]
- **关键方法**: [关键方法说明]

---

## 接口设计

### 对外接口

| 接口 | 说明 | 调用方 |
|------|------|--------|
| API 1 | 说明 | 调用方 |

### 依赖接口

| 接口 | 说明 | 提供方 |
|------|------|--------|
| API 1 | 说明 | 提供方 |

---

## 数据模型

### 实体类

| 实体 | 说明 | 对应表 |
|------|------|--------|
| Entity1 | 说明 | t_table1 |

---

## 关键流程

### 流程 1

[流程图或文字描述]

---

## 配置说明

[配置项说明]

---

## 测试用例

[关键测试用例]

---

## 遗留问题

- [ ] 问题 1
- [ ] 问题 2

---

最后更新：YYYY-MM-DD
```

## 使用建议

1. 每个独立模块都应该有自己的设计文档
2. 设计文档应该在开发前编写
3. 开发过程中及时更新设计文档
4. 定期 Review 设计文档，确保与实现一致

---

最后更新：2026-05-07
```

### Step 6: 生成 docs/global/README.md

```markdown
# 全局架构文档

本目录用于存放全局性的架构文档和配置说明。

## 目录结构

```
global/
├── README.md                    # 本文件
├── project-config.md            # 项目配置（用户填写）
├── architecture.md              # 整体架构设计
├── database_conventions.md      # 数据库设计规范
├── api_conventions.md           # API 设计规范
└── deployment.md                # 部署架构文档
```

## 文档说明

### project-config.md
项目配置文件，用于配置项目的基本信息。填写完成后运行 `generate-project-standards.md` 生成完整规范。

### architecture.md
整体架构设计文档，包括：
- 系统架构图
- 分层设计
- 模块划分
- 技术选型

### database_conventions.md
数据库设计规范，包括：
- 表命名规范
- 字段命名规范
- 索引设计规范
- 数据类型选择

### api_conventions.md
API 设计规范，包括：
- RESTful 规范
- URL 命名规范
- 请求响应格式
- 错误码设计

### deployment.md
部署架构文档，包括：
- 部署架构图
- 环境配置
- Docker 配置
- CI/CD 流程

---

最后更新：2026-05-07
```

### Step 7: 生成 docs/sql/README.md

```markdown
# SQL 管理规范

本目录用于管理数据库 SQL 脚本。

## 目录结构

```
sql/
├── README.md                    # 本文件
└── versions/
    ├── README.md                # 版本管理说明
    └── v1.0.0/
        ├── CHANGELOG.md         # 变更日志
        ├── init_v1.0.0.sql      # 初始化脚本
        └── rollback.sql         # 回滚脚本
```

## SQL 脚本命名规范

```
{序号}_{操作类型}_{描述}.sql

序号: 001, 002, 003, ...（按执行顺序递增）
操作类型:
  - create_tables: 创建表
  - init_data: 初始化数据
  - alter_tables: 修改表结构
  - add_indexes: 添加索引

示例:
  ✅ 001_create_tables.sql
  ✅ 002_init_data.sql
  ❌ create_tables.sql (缺少序号)
```

## 版本管理规范

### 版本号规则

```
v{主版本}.{次版本}.{修订号}

主版本 (Major): 大功能升级（破坏性变更）
次版本 (Minor): 新功能添加（向后兼容）
修订号 (Patch): Bug 修复（向后兼容）
```

### 每个版本的必需文件

```
versions/v1.0.0/
├── CHANGELOG.md              # 变更日志
├── 001_create_tables.sql     # 创建表
├── 002_init_data.sql         # 初始化数据（可选）
└── rollback.sql              # 回滚脚本
```

## 执行流程

### 本地开发环境

```bash
# 第一次启动
mysql -u root -p database_name < versions/v1.0.0/001_create_tables.sql
mysql -u root -p database_name < versions/v1.0.0/002_init_data.sql

# 升级到 v1.1.0
mysql -u root -p database_name < versions/v1.1.0/001_alter_tables.sql
```

### 生产环境升级

```bash
# 1. 备份
mysqldump -u root -p database_name > backup_v1.0.0.sql

# 2. 升级
mysql -u root -p database_name < versions/v1.1.0/001_alter_tables.sql

# 3. 验证
# 检查表结构、数据完整性、运行测试

# 4. 失败回滚
mysql -u root -p database_name < backup_v1.0.0.sql
```

---

最后更新：2026-05-07
```

### Step 8: 生成 docs/sql/versions/README.md

```markdown
# SQL 版本管理

本目录用于管理不同版本的 SQL 脚本。

## 版本列表

| 版本 | 发布日期 | 说明 |
|------|---------|------|
| v1.0.0 | YYYY-MM-DD | 初始版本 |

## 版本目录结构

每个版本目录应包含：

```
v1.0.0/
├── CHANGELOG.md              # 变更日志
├── 001_create_tables.sql     # 创建表
├── 002_init_data.sql         # 初始化数据
└── rollback.sql              # 回滚脚本
```

## CHANGELOG.md 格式

```markdown
# V1.0.0 数据库变更日志

**版本**: v1.0.0
**发布日期**: YYYY-MM-DD
**包含脚本**: 001_create_tables.sql, 002_init_data.sql

## 新增

### 创建表
- t_table1 - 表1说明
- t_table2 - 表2说明

### 创建索引
- idx_table1_field1
- idx_table2_field2

## 变更历史

### YYYY-MM-DD - Task #X: 功能描述
- 变更内容 1
- 变更内容 2

## 执行指南

### 升级步骤
1. 备份数据库
2. 执行 001_create_tables.sql
3. 执行 002_init_data.sql
4. 验证数据

### 回滚步骤
1. 执行 rollback.sql
2. 恢复备份
```

---

最后更新：2026-05-07
```

### Step 9: 输出初始化报告

输出以下信息：
- 已创建的目录和文件列表
- project-config.md 的路径
- 下一步操作提示

## 注意事项

1. **不会覆盖已存在的文件**：如果文件已存在，会跳过创建
2. **只创建框架**：具体内容由 `generate-project-standards.md` 生成
3. **project-config.md 需要用户填写**：这是生成完整规范的关键

## 执行命令

请 Claude 执行以下操作：

```
1. 创建 docs/ 目录结构
2. 生成 docs/CLAUDE.md 框架（11 个章节）
3. 生成 docs/global/project-config.md 模板（用户需要填写）
4. 生成 docs/branches/README.md
5. 生成 docs/modules/README.md
6. 生成 docs/global/README.md
7. 生成 docs/sql/README.md
8. 生成 docs/sql/versions/README.md
9. 输出初始化完成报告
```
