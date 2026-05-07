# HermesAgent - AI 驱动的项目规范初始化工具

让小白也能写出大师级代码的项目规范初始化工具集。

## 🎯 核心理念

通过自动化生成完整的开发规范体系，确保：
- ✅ 代码风格统一
- ✅ 架构设计清晰
- ✅ 最佳实践落地
- ✅ AI 辅助开发高效
- ✅ 团队协作顺畅

## 📦 包含内容

### 三大规范体系

1. **OpenSpec** - 模块化规范文档
   - 按 Requirements / Design / Examples 结构组织
   - 4 个核心模块：项目概览、编码规范、数据流转、重试补偿
   - 与 Claude Code 深度集成

2. **OpenWolf** - 项目上下文管理
   - anatomy.md：文件结构索引
   - cerebrum.md：项目经验积累
   - buglog.json：Bug 修复记录
   - memory.md：开发记录

3. **docs/** - 完整开发规范
   - CLAUDE.md：11 个章节的完整规范
   - branches/：分支开发记录
   - modules/：模块设计文档
   - global/：全局架构文档
   - sql/：SQL 版本管理

## 🚀 快速开始

### 前置要求

- Node.js 16+ 和 npm
- Claude Code CLI
- Git（推荐）

### 使用流程

#### 第一步：初始化基础结构

在新项目根目录下执行：

```bash
cd /path/to/your/new-project
claude code skill run /path/to/hermesagent/skills/init-all.md
```

这会自动完成：
- 执行 `openspec init` 初始化 OpenSpec 规范文档
- 执行 `openwolf init` 初始化 OpenWolf 上下文管理
- 安装必要的依赖（OpenSpec skills、OpenWolf）
- 启动 OpenWolf 守护进程
- 创建 `docs/` 目录结构
- 生成项目根目录 `CLAUDE.md`（说明工作机制和文档规范）

#### 第二步：填写项目信息

编辑 `docs/global/project-config.md`，填写你的项目信息：

```yaml
# 项目基本信息
project_name: "your-project-name"
project_description: "一句话描述你的项目"
project_type: "java-spring-boot"  # 或 nodejs/python/go/frontend

# 技术栈
tech_stack:
  language: "Java 17"
  framework: "Spring Boot 3.2.5"
  database: "MySQL 8.0"
  cache: "Redis 7.0"
  mq: "RabbitMQ"

# 更多配置...
```

#### 第三步：生成完整规范

填写完项目信息后执行：

```bash
claude code skill run /path/to/hermesagent/skills/generate-project-standards.md
```

这会根据你的项目配置，生成：
- 完整的 OpenSpec 规范文档（根据项目类型定制）
- 完整的 OpenWolf 上下文文件（包含项目特定的最佳实践）
- 完整的 docs/CLAUDE.md（11 个章节，根据项目定制）
- 更新项目 README.md

#### 第四步：提交到 Git

```bash
git add .
git commit -m "chore: 初始化项目规范体系（OpenSpec + OpenWolf + docs）"
git push
```

## 📁 生成的目录结构

```
your-project/
├── .claude/
│   └── rules/
│       └── openwolf.md                    # OpenWolf 规则
│
├── .wolf/
│   ├── OPENWOLF.md                        # OpenWolf 操作协议
│   ├── anatomy.md                         # 文件结构索引
│   ├── cerebrum.md                        # 项目经验积累
│   ├── buglog.json                        # Bug 修复记录
│   └── memory.md                          # 开发记录
│
├── openspec/
│   ├── INTEGRATION.md                     # OpenSpec 集成说明
│   └── specs/
│       ├── README.md                      # 规范文档总览
│       ├── project-overview/
│       │   └── spec.md                    # 项目概览规范
│       ├── coding-standards/
│       │   └── spec.md                    # 编码规范
│       ├── data-flow/
│       │   └── spec.md                    # 数据流转规范
│       └── retry-compensation/
│           └── spec.md                    # 重试补偿规范
│
├── docs/
│   ├── CLAUDE.md                          # 完整开发规范（11 章节）
│   ├── branches/
│   │   └── README.md                      # 分支开发记录说明
│   ├── modules/
│   │   └── README.md                      # 模块设计文档说明
│   ├── global/
│   │   ├── README.md                      # 全局架构文档说明
│   │   └── project-config.md              # 项目配置（用户填写）
│   └── sql/
│       ├── README.md                      # SQL 管理规范
│       └── versions/
│           └── README.md                  # 版本管理说明
│
├── CLAUDE.md                              # 规范入口（引用 OpenWolf）
└── README.md                              # 项目说明文档
```

## 🎨 支持的项目类型

- **Java Spring Boot** - 自动识别 pom.xml/build.gradle
- **Node.js** - 自动识别 package.json
- **Python** - 自动识别 requirements.txt/pyproject.toml
- **Go** - 自动识别 go.mod
- **前端项目** - React/Vue/Angular
- **通用项目** - 适用于任何项目

## 📚 规范内容特点

### 1. 专业且实用
- 基于业界最佳实践（Google Style Guide、Alibaba Java Coding Guidelines）
- 参考经典书籍（Clean Code、Effective Java）
- 结合实际项目经验

### 2. 详细且完整
- 每条规范都有说明和示例
- 包含正确示例 ✅ 和错误示例 ❌
- 说明为什么这样做（Why）

### 3. 可执行性强
- 提供具体的代码模板
- 提供检查清单
- 提供自动化工具配置（ESLint、Checkstyle、PMD 等）

### 4. AI 友好
- 结构化清晰，便于 AI 理解
- 包含完整的上下文
- 便于 AI 生成符合规范的代码

### 5. 让小白写出大师级代码
- 降低学习曲线
- 避免常见错误
- 培养良好习惯
- 提升代码质量

## 📖 规范内容示例

### 编码规范示例（Java）

```java
// ❌ 错误示例
public class user {
    private String name;
    public void setname(String n) {
        name = n;
    }
}

// ✅ 正确示例
/**
 * 用户实体类
 *
 * @author 张三
 * @since 2026-05-07
 */
public class User {

    /** 用户姓名 */
    private String name;

    /**
     * 设置用户姓名
     *
     * @param name 用户姓名，不能为空
     * @throws IllegalArgumentException 如果 name 为空
     */
    public void setName(@NotBlank String name) {
        if (StringUtils.isBlank(name)) {
            throw new IllegalArgumentException("用户姓名不能为空");
        }
        this.name = name;
    }
}
```

### Controller 规范示例

```java
@RestController
@RequestMapping("/admin/api/v1/users")
@Validated
@Tag(name = "用户管理", description = "用户的增删改查接口")
public class UserController {

    @GetMapping("/{id}")
    @Operation(
        summary = "查询用户详情",
        description = "根据用户ID查询用户详情。" +
                      "1）功能边界：只返回基本信息，不包含敏感字段（密码、Token）。" +
                      "2）参数影响：id 必须大于 0。" +
                      "3）副作用：无副作用，只读操作。"
    )
    public Rsp<UserVO> getUser(
        @Parameter(description = "用户ID", example = "1", required = true)
        @PathVariable(value = "id")
        @NotNull(message = "用户ID不能为空")
        @Min(value = 1, message = "用户ID必须大于0")
        Long id
    ) {
        // 实现逻辑
    }
}
```

## 🔧 Skills 说明

本工具集包含 5 个 Claude Code Skills：

1. **init-all.md** - 主入口，初始化所有基础结构
2. **init-openspec.md** - 初始化 OpenSpec 规范文档
3. **init-openwolf.md** - 初始化 OpenWolf 上下文管理
4. **init-docs.md** - 初始化 docs 文档目录
5. **generate-project-standards.md** - 根据项目配置生成完整规范

## ❓ 常见问题

### Q1: 如果没有安装 Node.js 怎么办？

A: Skills 会检测并提示安装指南：
- Windows: 下载 https://nodejs.org/
- macOS: `brew install node`
- Linux: `apt-get install nodejs npm`

### Q2: 生成的规范内容可以修改吗？

A: 可以，生成的规范是模板，建议根据实际项目调整：
- 修改项目名称、定位、技术栈
- 补充项目特有的业务规范
- 删除不适用的规范

### Q3: 如何更新规范内容？

A: 有两种方式：
1. 手动编辑规范文件
2. 修改 `docs/global/project-config.md` 后重新运行 `generate-project-standards.md`

### Q4: 支持已有项目吗？

A: 可以，但建议：
1. 先在新分支上运行
2. 对比生成的规范和现有规范
3. 合并有用的部分
4. 避免覆盖已有的重要文档

### Q5: OpenWolf 守护进程是什么？

A: OpenWolf 会启动一个后台进程，用于：
- 自动更新 anatomy.md（文件结构索引）
- 监控文件变化
- 提供实时的项目上下文

可以通过 `openwolf status` 查看状态。

## 🌟 参考项目

本工具集基于 `crm-distribute` 项目的规范体系创建：
- 项目类型：Java Spring Boot 微服务
- 规范章节：11 个章节，涵盖从架构到部署的全流程
- 已验证：262 个单元测试全通过

## 📝 更新日志

- 2026-05-07：创建 HermesAgent 工具集
- 2026-05-07：拆分为 5 个独立 skills
- 2026-05-07：支持多种项目类型自动识别
- 2026-05-07：添加 OpenWolf 守护进程支持

## 📄 License

MIT

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**维护者**：开发团队
**最后更新**：2026-05-07
**GitHub**：https://github.com/your-org/hermesagent
