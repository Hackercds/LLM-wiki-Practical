# 企业级微服务项目代码规范 v1.0

> 本规范用于指导 Agent 独立完成可部署、可测试、可维护的微服务项目。
> 最后更新：2026-05-07（新增第十一章 部署实战补充）
> 基于行业标准（阿里云/CSDN/PingCode）整合

---

## 一、项目目录结构

### 1.1 根目录规范

```
project-name/
├── SPEC.md                      # 本规范文档（必须）
├── CHANGELOG.md                 # 变更记录（每次发版更新）
├── Makefile                     # 一键构建部署
├── .env.example                 # 环境变量示例
├── .editorconfig                # 编辑器规范
├── go.mod / pom.xml / package.json  # 依赖锁定
├── docker/                      # Docker 配置
│   ├── Dockerfile               # 生产环境
│   └── Dockerfile.dev           # 开发环境（可选）
├── config/                      # 配置目录（仅限 config.yaml）
├── bin/                         # 部署脚本（部署后生成）
├── internal/                    # 业务代码（核心）
└── pkg/                         # 公共库（可被外部引用）
```

**原则：根目录禁止放业务代码、临时文件、构建产物。**

### 1.2 分层目录结构（DDD 领域驱动设计）

```
internal/
├── handler/                     # 接口层（接收请求、参数校验）
├── service/                    # 业务逻辑层（核心业务规则）
├── repository/                 # 数据访问层（数据库操作）
├── model/                      # 数据模型（实体、值对象）
│   ├── entity/                 # 数据库映射实体
│   ├── dto/                     # 数据传输对象（请求/响应）
│   └── vo/                      # 视图对象（返回给前端）
├── middleware/                 # 中间件（鉴权、限流、日志）
├── pkg/                        # 内部工具包（禁止业务逻辑）
└── config/                     # 配置加载

pkg/                            # 公共库（无业务依赖）
├── logger/                     # 日志封装
├── errors/                     # 错误定义
├── trace/                      # 链路追踪
└── utils/                      # 通用工具
```

**依赖规则：**
- `handler` → `service` → `repository` → `model`
- `pkg` 可被任意层依赖
- `internal` 禁止横向依赖，只能单向调用

### 1.3 部署目录结构（运行时）

```
project-name/                   # 部署时目录
├── config/
│   └── config.yaml             # 唯一配置文件
├── bin/
│   ├── start.sh                # 启动脚本
│   ├── stop.sh                 # 停止脚本
│   └── health.sh               # 健康检查
├── scripts/
│   └── graceful-shutdown.sh    # 优雅退出脚本
├── log/                        # 日志目录
│   └── app.log.YYYYMMDD.bz2    # 分片日志
└── data/                       # 数据目录（可选）

### 1.4 空包与占位文件规范

**核心原则：禁止创建空目录或空包。每个目录必须有存在的意义。**

**空包处理规则：**
- 如果某个包（package）暂无可用代码，仍需包含该包的说明文件
- 说明文件命名为 `README.md`，放在对应包目录下
- 说明文件需说明：包的作用、规划功能、TODO 列表

```
internal/
├── service/                 # 业务逻辑层
│   ├── README.md            # 必须：说明当前功能及规划
│   ├── user_service.go      # 已有功能
│   └── order_service.go     # 已有功能
└── cache/                   # 缓存层（暂无实现）
    └── README.md            # 必须：说明缓存层规划
```

**空包 README 示例：**
```markdown
# internal/cache - 缓存层

## 作用
提供应用层缓存能力，支持 Redis/Memory 两种模式。

## 规划功能
- [ ] Redis 连接池管理
- [ ] 本地缓存（Caffeine）
- [ ] 缓存失效策略
- [ ] 多级缓存支持

## 当前状态
暂未实现，待业务层有明确缓存需求后补充。
```

### 1.5 规范适用性与灵活决策

**核心原则：本规范是指导而非强制，Agent 应根据实际情况灵活应用。**

**灵活决策场景：**
| 场景 | 处理方式 |
|------|---------|
| 规范不适用当前场景 | 跳过该规范，说明理由 |
| 架构与规范冲突 | 主动调整并说明原因 |
| 技术栈无法满足规范 | 上网搜索替代方案，向用户求助 |
| 边界情况无法判断 | 向用户说明并请求决策 |

**决策流程：**
```
1. 评估当前场景是否适用规范
2. 如不适用 → 搜索行业最佳实践
3. 搜索无果 → 向用户说明情况并请求决策
4. 决策后 → 更新 SPEC.md 记录变更
5. 重大架构调整 → 必须通知用户确认
```

**重大调整必须通知用户：**
- 数据库结构变更
- API 路由重组
- 认证授权机制变更
- 新增外部依赖
- 架构拆分或合并

```

---

## 二、配置规范

### 2.1 唯一配置文件 config.yaml

所有配置通过 `config.yaml` 注入，禁止硬编码。敏感信息通过环境变量注入。

```yaml
app:
  name: "user-service"           # 服务名称
  host: "0.0.0.0"               # 监听地址
  port: 8080                     # 监听端口
  mode: "release"               # 运行模式：dev/release/test

log:
  level: "info"                 # 日志级别：debug/info/warn/error
  path: "./log"                 # 日志目录
  filename: "app.log"           # 日志文件名
  maxSize: 100                  # MB，单文件最大大小
  maxBackups: 30                # 分片保留数量
  maxAge: 7                     # 分片保留天数
  compress: true                # 历史日志压缩
  json: false                   # 生产环境建议 true

database:
  dsn: "root:${DB_PASSWORD}@tcp(localhost:3306)/db?charset=utf8mb4"
  maxOpenConns: 25
  maxIdleConns: 5
  connMaxLife: 3600

redis:
  addr: "localhost:6379"
  password: ""
  db: 0
  poolSize: 10

registry:
  enabled: true
  consul: "localhost:8500"

trace:
  enabled: true
  jaeger: "localhost:14268"
  samplingRate: 0.1

rateLimit:
  enabled: true
  qps: 1000

jwt:
  secret: "${JWT_SECRET}"
  expireHours: 720
```

### 2.2 环境变量注入规则

- 敏感信息（密码、Token、Secret）通过 `${ENV_VAR}` 注入
- `.env.example` 必须包含所有环境变量示例
- 配置加载优先级：`环境变量` > `config.yaml` > `默认值`

---

## 三、日志规范

### 3.1 日志分级

| 等级 | 使用场景 | 保留周期 |
|------|---------|---------|
| DEBUG | 开发调试、排查问题 | 仅开发环境 |
| INFO | 正常业务流程、接口调用 | 7 天 |
| WARN | 潜在问题、异常但可恢复 | 30 天 |
| ERROR | 错误、影响功能 | 90 天 |

### 3.2 日志格式（必须包含字段）

```
时间 | 级别 | traceId | 模块 | 消息 | 附加字段
2026-05-02 10:00:00.123 | INFO | abc123def | user-handler | 用户登录成功 | {"userId": 1001, "ip": "192.168.1.1", "duration": 45}
```

**必需字段：**
- `timestamp`：精确到毫秒
- `level`：DEBUG/INFO/WARN/ERROR
- `traceId`：全链路追踪 ID（贯穿请求全流程）
- `module`：模块名（定位日志来源）
- `message`：描述性消息
- `fields`：结构化附加数据（JSON 格式）

### 3.3 日志文件规范

- 输出路径：`/log/project-name.log`
- 分片规则：`project-name.log.YYYYMMDD.bz2`
- 单文件大小：`maxSize: 100MB`
- 禁止打印到 stdout（容器环境使用文件日志）

---

## 四、编码规范

### 4.1 注释规范

**包注释（必须）：**
```go
// Package model 定义用户相关的数据模型
// 用于用户注册、登录、信息管理等核心业务
package model
```

**结构体注释（必须）：**
```go
// UserQuery 用户查询条件
// 继承 BaseQuery，支持分页、排序、字段过滤
type UserQuery struct {
    BaseQuery
    Status  int    `json:"status"`   // 用户状态：1-正常 2-禁用
    Keyword string `json:"keyword"`  // 搜索关键词，支持昵称/手机号
}
```

**函数注释（必须）：**
```go
// GetUserByID 根据用户ID获取用户信息
// 返回用户实体，不存在返回 ErrUserNotFound
func GetUserByID(id int64) (*User, error)
```

### 4.2 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 项目名 | 小写、中划线 | `user-service`、`order-api` |
| 包名 | 小写、下划线可选 | `userService`、`http_util` |
| 结构体 | 大驼峰 | `UserService`、`LoginRequest` |
| 接口 | 大驼峰、以 `er` 结尾 | `Repository`、`Service` |
| 变量 | 小驼峰 | `userID`、`httpClient` |
| 常量 | 全大写、下划线分隔 | `MAX_RETRY_COUNT`、`DEFAULT_PAGE_SIZE` |
| 私有变量 | 小驼峰、下划线可选 | `cacheKey`、`_retryCount` |

### 4.3 错误处理规范

**错误定义（必须集中在 internal/errors/）：**
```go
package errors

var (
    ErrUserNotFound    = errors.New("用户不存在")
    ErrInvalidPassword = errors.New("密码错误")
    ErrUserDisabled    = errors.New("用户已禁用")
)
```

**错误包装（必须携带上下文）：**
```go
if err := r.db.First(&user, id).Error; err != nil {
    return nil, fmt.Errorf("查询用户失败, id=%d: %w", id, ErrUserNotFound)
}
```

**错误日志（只在入口记录一次）：**
```go
// 业务层不记录日志，向上返回
if err != nil {
    return nil, err
}

// 入口层统一记录
if err := handler.UserLogin(req); err != nil {
    log.WithError(err).Error("用户登录失败")
    return err
}
```

### 4.4 接口规范

**统一响应格式：**
```json
{
    "code": 0,
    "message": "success",
    "data": {},
    "requestId": "abc123def456",
    "timestamp": 1746134400000
}
```

**错误码规范：**

| 区间 | 用途 |
|------|------|
| 0 | 成功 |
| 40001-40099 | 参数错误 |
| 40101-40199 | 认证授权错误 |
| 40301-40399 | 权限错误 |
| 40401-40499 | 资源不存在 |
| 50001-50099 | 内部错误 |

**前后端分离时的接口文档要求：**
- 后端必须生成并维护接口文档（Swagger/OpenAPI、ApiDoc 或 similar）
- 接口文档应包含：请求方法、URL、请求参数、响应格式、错误码说明
- 文档存放位置：`docs/api.md` 或通过 Swagger UI 托管
- 每次接口变更必须同步更新文档，并通知前端团队
- 推荐使用注解生成（如 Go 的swag、Java 的SpringDoc）

## 五、测试规范

### 5.1 单元测试要求

- **核心业务逻辑（service 层）必须有单元测试**
- 使用表格驱动法
- Mock 外部依赖（数据库、Redis、第三方 API）
- 测试覆盖率目标：核心模块 ≥ 70%

```go
func TestUserService_Login(t *testing.T) {
    tests := []struct {
        name    string
        req     *LoginRequest
        mockFn  func(*MockUserRepo)
        want    *User
        wantErr error
    }{
        {
            name: "正常登录",
            req:  &LoginRequest{Mobile: "13800138000", Password: "123456"},
            mockFn: func(m *MockUserRepo) {
                m.On("GetByMobile", "13800138000").Return(&User{ID: 1}, nil)
            },
            want:    &User{ID: 1},
            wantErr: nil,
        },
        {
            name: "用户不存在",
            req:  &LoginRequest{Mobile: "13900000000", Password: "123456"},
            mockFn: func(m *MockUserRepo) {
                m.On("GetByMobile", "13900000000").Return(nil, ErrUserNotFound)
            },
            want:    nil,
            wantErr: ErrUserNotFound,
        },
    }
    // 执行测试...
}
```

### 5.2 集成测试

- 使用 test container 进行数据库集成测试
- 测试前后自动清理数据

### 5.3 Postman 脚本

- 每个接口必须生成 Postman Collection
- 放在 `tests/postman/` 目录
- 环境变量独立管理（禁止硬编码）

---

## 六、安全规范

### 6.1 依赖管理

**依赖锁定规则：**
- 所有语言依赖必须锁定版本
- `go.mod` 必须有 `replace` 声明临时依赖
- 定期检查漏洞：`go mod verify` / `npm audit`

```makefile
# go.mod 示例
require (
    github.com/gin-gonic/gin v1.9.1
    github.com/go-redis/redis/v8 v8.11.5
    gorm.io/gorm v1.25.5
)
```

### 6.2 安全检查清单

- [ ] SQL 参数化查询（禁止字符串拼接）
- [ ] 敏感信息不上传 Git（.gitignore 包含 secret、token）
- [ ] 接口有幂等性设计
- [ ] 限流熔断（/health 接口除外）
- [ ] 输入校验（binding tag）
- [ ] Token/密码加密存储（bcrypt）
- [ ] 外部调用有超时设置
- [ ] 禁止硬编码 IP/端口

### 6.3 敏感信息处理

```go
// 错误示例
dsn := "root:password@tcp(localhost:3306)/db"

// 正确示例
dsn := fmt.Sprintf("root:%s@tcp(%s:%d)/db",
    os.Getenv("DB_PASSWORD"),
    os.Getenv("DB_HOST"),
    os.Getenv("DB_PORT"))
```

### 6.4 安全编码规范

**输入校验与输出编码：**
- 所有用户输入必须校验类型、长度、格式，拒绝不符合预期的数据
- 输出到前端的数据必须做转义，防止 XSS（跨站脚本攻击）
- 文件上传必须校验文件类型、大小、内容（禁止仅靠扩展名判断）

**认证与授权：**
- 认证 token 必须设置过期时间，敏感操作需二次验证
- 基于角色的权限控制（RBAC），禁止仅靠前端隐藏做权限控制
- API 访问必须有幂等性设计，防止重复操作

**错误处理与日志：**
- 禁止向用户暴露堆栈信息，内部错误只记录日志、返回通用错误码
- 日志禁止打印密码、token、密钥等敏感信息
- 失败的操作必须回滚事务，不留脏数据

**并发与内存安全：**
- 使用线程安全的结构体（Go 的 sync 包、Java 的 concurrent 包）
- 防止竞态条件：共享资源访问必须加锁
- 禁止在 SQL 中拼接用户输入，使用参数化查询

**安全配置：**
- 生产环境关闭调试模式（debug=false）
- CORS 配置禁止使用 `*`，必须指定可信域名
- HTTPS 强制开启，禁止 HTTP 明文传输认证信息

---

## 七、部署规范

### 7.1 Dockerfile 要求

**核心原则：所有文件打包到容器内，不使用挂载。**

> ⚠️ **基础镜像版本锁定：必须使用 digest 而非 tag**
> - `alpine:latest` → `alpine@sha256:xxx`（tag 可被篡改，digest 不可变）
> - 获取 digest：`docker pull alpine:latest && docker inspect --format='{{index .RepoDigests 0}}' alpine:latest`
> - 示例：`FROM alpine:3.19.1@sha256:4e70b8b73784d3d08f1f1df4c48e2c9a2e7f1b3f5e6c7d8a9b0c1d2e3f4a5b6`

```dockerfile
# 多阶段构建
# FROM golang:1.21-alpine@sha256:xxxx  # 推荐使用 digest
FROM golang:1.21-alpine AS builder
WORKDIR /build
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o service ./cmd/server

# 运行镜像
# FROM alpine:3.19.1@sha256:xxxx  # 推荐使用 digest
FROM alpine:latest
RUN apk --no-cache add ca-certificates tzdata && \
    addgroup -S app && adduser -S app -G app
WORKDIR /app

# 打包所有必要文件到容器内
COPY --from=builder /build/service /app/
COPY config /app/config
COPY scripts /app/scripts
COPY bin /app/bin

# 设置可执行权限（在 COPY 后完成）
RUN chmod +x /app/bin/start.sh /app/bin/stop.sh

USER app
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD wget --quiet --tries=1 --spider http://localhost:8080/health || exit 1
ENTRYPOINT ["/app/bin/start.sh"]
```

**关键要求：**
- 运行时容器内使用非 root 用户运行应用进程
- 构建阶段可在容器内使用 root（多阶段构建），但最终镜像切换到非 root
- 权限设置（chmod、chown）在 Dockerfile 中完成，不依赖外部挂载
- 健康检查（HEALTHCHECK）
- 所有文件打包到镜像内（禁止挂载）
- 多阶段构建减小镜像体积

### 7.2 优雅退出

```go
// 捕获 SIGTERM 信号
quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit

// 停止接收新请求
srv.Shutdown(ctx)

// 关闭资源（最长等 30 秒）
shutdownWithTimeout(30 * time.Second)
```

### 7.3 容器编排原则

**尽量不使用 Docker Compose（适用于单一服务场景）：**

- **优先使用原生 Docker 命令：** 单一服务的部署优先使用 `docker run` + 启动脚本，而非 docker compose
- **保持灵活性：** 不依赖 docker compose 可以更容易迁移到 Kubernetes、Swarm 等编排工具
- **简化调试：** 原生命令更易于问题排查和日志追踪

```bash
# 推荐方式：使用脚本管理单一容器
docker run -d --name app \
  -p 8080:8080 \
  --restart=unless-stopped \
  myapp:latest

# 场景需要时可用 docker compose（如本地开发多服务依赖）
# 但生产环境禁止依赖 compose
```

**使用场景区分：**
| 场景 | 推荐方式 |
|------|---------|
| 本地开发调试 | 可用 docker compose |
| 单一服务生产部署 | 启动脚本 + docker run |
| 多服务协同部署 | 使用 K8s/Swarm 等编排工具 |
| 临时测试环境 | 可用 docker compose |


### 7.4 一键部署脚本

**部署模式：**
- Jenkins 拉取代码 → 构建镜像 → 通过远程 Docker TCP 连接部署到目标机器
- 直接执行 `docker build` + `docker run`，不经过镜像仓库

```bash
#!/bin/bash
# bin/deploy.sh  # 部署脚本
set -e

APP_NAME="${APP_NAME:-app}"
APP_PORT="${APP_PORT:-8080}"
MAX_MEMORY="${MAX_MEMORY:-512m}"
DOCKER_HOST="${DOCKER_HOST:-tcp://192.168.1.100:2375}"  # 远程 Docker 地址

export DOCKER_HOST

# 停止旧容器
docker rm -f $APP_NAME 2>/dev/null || true

# 构建并启动（在远程 Docker 上执行）
docker build -t ${APP_NAME}:latest $(pwd)/docker
docker run -d \
    --name $APP_NAME \
    --memory=$MAX_MEMORY \
    -p $APP_PORT:8080 \
    --restart=unless-stopped \
    ${APP_NAME}:latest

# 健康检查
sleep 3
curl -sf http://localhost:${APP_PORT}/health && echo "OK" || echo "FAILED"

# 查看日志
docker logs -f $APP_NAME
```

**注意：**
- 日志直接输出到容器 stdout，可通过 `docker logs` 查看
- 确保远程 Docker 开启 TCP（`dockerd -H tcp://0.0.0.0:2375`）


## 八、变更记录规范

每次代码变更必须更新 `CHANGELOG.md`：

```markdown
## [1.0.1] - 2026-05-02

### Added
- 用户登录接口 `/api/v1/user/login`
- 限流中间件

### Changed
- 配置加载逻辑，支持环境变量覆盖

### Fixed
- 修复并发情况下连接泄漏问题

### Security
- 升级 gin 版本至 v1.9.1（修复 CVE-2024-XXXX）
```

---

## 九、架构调整通知

以下情况必须主动通知用户：

1. 数据库结构变更（影响现有数据）
2. API 路由重组（影响前端调用）
3. 认证授权机制变更
4. 新增外部依赖
5. 架构拆分或合并

**通知格式：**
```
⚠️ 架构调整预通知

变更内容：XXX
影响范围：XXX
可选方案：A / B / C
建议选择：A（理由：XXX）
请确认后我再继续开发。
```

---

## 十、CI/CD 集成

### 10.1 构建环境要求

**核心原则：所有构建必须在 Docker 容器内完成，Jenkins 节点仅负责调度和运行容器。**

> ⚠️ **禁止幻觉型配置**
> - 所有 Dockerfile、Jenkinsfile 中的语法和参数必须来自实际文档或已知可用的示例
> - 禁止凭空编造（如不存在的flag、不正确的JSON格式、未验证的Dockerfile语法）
> - 不确定时应查阅官方文档或搜索验证，而非猜测
> - 本文档中的示例均来自真实项目或官方文档，可直接引用

| 技术栈 | 构建方式 | 说明 |
|--------|---------|------|
| Python | `Dockerfile` 内安装 Python 环境 | 禁止依赖 Jenkins 节点 Python |
| Java/Maven | `Dockerfile` 内安装 Maven/JDK | 禁止依赖 Jenkins 节点 Java |
| Node.js/npm | `Dockerfile` 内安装 Node.js | 禁止依赖 Jenkins 节点 Node |
| Go | `Dockerfile` 内安装 Go | 禁止依赖 Jenkins 节点 Go |

**错误做法：**
```bash
# Jenkins 节点直接运行（禁止）
python -m pip install -r requirements.txt
mvn clean package
npm run build
```

**正确做法：**
```bash
# Jenkins 通过远程 Docker TCP 执行构建和启动
docker build -t ${IMAGE} -f docker/Dockerfile .
docker stop ${SERVICE_NAME} || true
docker rm ${SERVICE_NAME} || true
docker run -d --name ${SERVICE_NAME} -p 8080:8080 ${IMAGE}
```

### 10.2 多语言 Dockerfile 示例

**Python 示例：**
```dockerfile
# FROM python:3.11-slim@sha256:xxxx  # 推荐使用 digest
FROM python:3.11-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/

# FROM python:3.11-slim@sha256:xxxx  # 推荐使用 digest
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY . .
RUN useradd -m app && chown -R app:app /app
USER app
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/health')" || exit 1
CMD ["python", "main.py"]
```

**Java/Maven 示例：**
```dockerfile
# FROM maven:3.9-eclipse-temurin-21@sha256:xxxx  # 推荐使用 digest
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# FROM eclipse-temurin:21-jre@sha256:xxxx  # 推荐使用 digest
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
RUN addgroup -S app && adduser -S app -G app
USER app
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD wget --quiet --tries=1 --spider http://localhost:8080/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Node.js 示例：**
```dockerfile
# FROM node:20-alpine@sha256:xxxx  # 推荐使用 digest
FROM node:20-alpine AS builder
WORKDIR /build
COPY package*.json .
RUN npm ci --registry=https://registry.npmmirror.com
COPY . .
RUN npm run build

# FROM node:20-alpine@sha256:xxxx  # 推荐使用 digest
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /build/dist ./dist
COPY --from=builder /build/node_modules ./node_modules
RUN addgroup -S app && adduser -S app -G app
USER app
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD node -e "require('http').get('http://localhost:8080/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1))"
CMD ["node", "dist/main.js"]
```

**核心原则：**
- 所有构建在 Dockerfile 内完成，不依赖 Jenkins 节点语言环境
- 构建完成后直接通过远程 Docker TCP 部署到目标机器，不经过镜像仓库
- Jenkins 节点只需具备 Docker 调度能力（配置 `DOCKER_HOST` 指向远程 Docker）


### 10.3 Jenkinsfile 规范

**核心模式：** Jenkins → 远程 Docker（通过 TCP）→ 直接部署多容器

```groovy
pipeline {
    agent any

    environment {
        PROJECT_NAME = 'your-project'
        NETWORK = 'your-network'
        HOST_IP = '192.168.3.55'
        BACKEND_PORT = '8080'
        MYSQL_VOLUME = "mysql-data-${BUILD_NUMBER}"
    }

    stages {
        stage('代码检出') {
            steps {
                checkout scm
            }
        }

        stage('Docker镜像构建') {
            steps {
                sh '''
                    docker build -t your-backend ./backend
                    docker build -t your-frontend ./frontend
                '''
            }
        }

        stage('部署服务') {
            steps {
                sh '''
                    # 创建网络
                    docker network create ${NETWORK} 2>/dev/null || true

                    # 删除旧容器
                    docker rm -f your-mysql your-redis your-backend your-frontend 2>/dev/null || true
                    sleep 3

                    # 清理旧数据卷
                    docker volume rm ${MYSQL_VOLUME} 2>/dev/null || true
                    docker volume create ${MYSQL_VOLUME}

                    # 启动 MySQL
                    docker run -d \
                        --name your-mysql \
                        --network ${NETWORK} \
                        --network-alias mysql \
                        -p 3306:3306 \
                        -e MYSQL_ROOT_PASSWORD=your-password \
                        -e MYSQL_DATABASE=your_db \
                        -v ${MYSQL_VOLUME}:/var/lib/mysql \
                        mysql:8.0

                    # 等待 MySQL 就绪
                    for i in $(seq 1 60); do
                        if docker exec your-mysql mysqladmin ping -h 127.0.0.1 -uroot -pyour-password 2>/dev/null; then
                            echo "MySQL已就绪"
                            break
                        fi
                        echo "等待MySQL... ($i/60)"
                        sleep 2
                    done

                    # 启动 Redis
                    docker run -d \
                        --name your-redis \
                        --network ${NETWORK} \
                        --network-alias redis \
                        -p 6379:6379 \
                        redis:7-alpine

                    # 启动后端
                    docker run -d \
                        --name your-backend \
                        --network ${NETWORK} \
                        --network-alias backend \
                        -p ${BACKEND_PORT}:${BACKEND_PORT} \
                        -e DB_HOST=mysql \
                        -e DB_PORT=3306 \
                        -e REDIS_HOST=redis \
                        your-backend

                    # 启动前端
                    docker run -d \
                        --name your-frontend \
                        --network ${NETWORK} \
                        -p 80:80 \
                        your-frontend
                '''
            }
        }

        stage('健康检查') {
            steps {
                sh '''
                    sleep 30
                    for i in $(seq 1 30); do
                        http_code=$(curl -s -o /dev/null -w "%{http_code}" http://${HOST_IP}:${BACKEND_PORT}/health 2>/dev/null || echo "000")
                        if [ "$http_code" = "200" ]; then
                            echo "健康检查通过"
                            break
                        fi
                        echo "等待服务就绪... ($i/30)"
                        sleep 5
                    done
                '''
            }
        }
    }
}
```

**关键点：**
- Jenkins 通过远程 Docker TCP 执行命令（Jenkins 系统配置 `DOCKER_HOST`）
- 多容器使用 `--network` 统一网络，`--network-alias` 互相访问（DB_HOST=mysql 即可连接）
- 使用 Docker volume 管理数据持久化，构建号隔离不同版本
- MySQL 等服务需等待就绪后再启动依赖服务
- **构建失败时清理：** 使用 `post { always { cleanDir() } }` 或手动清理工作空间，避免残留容器/镜像占用资源
### 10.4 安全扫描

- 构建后启动前必须执行漏洞扫描
- 高危/严重漏洞必须修复才能发布

```bash
# 镜像漏洞扫描（在远程 Docker 上执行）
trivy image --severity HIGH,CRITICAL ${SERVICE_NAME}:latest --exit-code 1

# 依赖扫描
pip-audit -r requirements.txt
npm audit --audit-level=high
```

---

## 附录：常见错误避免

---

## 十一、部署实战补充（基于 resume-rag-service 项目踩坑）

> 本节是对上述规范的实战补充，来源于真实项目从零到部署全流程中遇到的问题。
> 与前述规范冲突时，以本节为准（实战经验优先于理论规范）。
> 最后更新：2026-05-07

### 11.1 Dockerfile 实战规范

#### 11.1.1 多行 Python 代码禁止直接写在 RUN 中

**问题**：`RUN python -c "` 后跟换行，Docker 解析器会把下一行的 `import` / `from` 当成新指令，报 `parse error` 或 `FROM requires one or three arguments`。

**规则**：Python 代码超过 3 行时必须抽取为独立脚本文件。

```dockerfile
# 错误
RUN python -c "
from huggingface_hub import snapshot_download
snapshot_download('model', local_dir='/build/models')
"

# 正确：抽取为脚本文件
COPY docker/download_model.py /tmp/download_model.py
RUN python /tmp/download_model.py
```

#### 11.1.2 依赖分层策略

**原则**：重依赖（torch/transformers 等 ~2GB）与轻依赖（fastapi/es 等 ~50MB）分开文件，独立 COPY + RUN 层，使代码改动时只重建源码层。

```
requirements.txt            # 全量（本地 pip install -r 一键安装）
requirements-base.txt       # 轻量依赖（fastapi, elasticsearch, pydantic 等）
requirements-ml.txt         # 重量 ML 依赖（sentence-transformers, numpy → 拉取 torch ~2GB）
```

```dockerfile
# Layer 1: 轻量（几乎不变 → 100% 缓存命中）
COPY requirements-base.txt .
RUN pip install -r requirements-base.txt ...

# Layer 2: ML 重依赖（很少变 → 高缓存命中率）
COPY requirements-ml.txt .
RUN pip install -r requirements-ml.txt ...

# Layer 3: 源码（经常变 → 仅此层重建）
COPY . .
```

**注意**：Layer 1 和 Layer 2 的依赖**不能有交集**，否则 Layer 2 会重复安装 Layer 1 已有的包。

#### 11.1.3 代理与镜像源支持

**原则**：所有网络下载（pip + HuggingFace）必须支持通过 `--build-arg` 传入代理和镜像源。

```dockerfile
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG PIP_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple

ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY}

RUN if [ -n "${HTTP_PROXY}" ]; then \
        pip install --proxy "${HTTP_PROXY}" ... ; \
    else \
        pip install ... ; \
    fi
```

#### 11.1.4 模型预下载方案

**问题**：`SentenceTransformer(model_name, cache_folder=path)` 的缓存路径和查找路径不一致，构建时有模型、运行时找不到。

**根因**：`cache_folder` 下载时用 HuggingFace 缓存格式（`models--org--repo/`），但 `SentenceTransformer` 查找用不同路径规则。`SENTENCE_TRANSFORMERS_HOME` 环境变量在不同版本行为不一致。

**正确方案**：使用 `snapshot_download(local_dir=...)` 下载到显式目录，运行时直接传本地路径。

```python
# 构建阶段（docker/download_model.py）
from huggingface_hub import snapshot_download
snapshot_download('BAAI/bge-small-zh-v1.5', local_dir='/build/bge-model')

# 运行阶段（embedding_service.py）
local_path = os.path.join(cache_folder, "bge-model")
if os.path.isdir(local_path) and os.path.isfile(f"{local_path}/config.json"):
    model = SentenceTransformer(local_path)           # 本地加载，零网络
else:
    model = SentenceTransformer("BAAI/bge-small-zh-v1.5")  # 兜底下载
```

**验证**：构建脚本必须列出关键文件及大小——`config.json`, `model.safetensors`, `tokenizer.json`, `sentence_bert_config.json`。

#### 11.1.5 CI 构建层缓存

**原则**：Jenkins / GitLab CI 每次用新 workspace，Docker 层缓存不保留。必须配合 `--cache-from` + `docker pull`。

```bash
docker pull ${IMAGE}:latest 2>/dev/null || true
docker build --cache-from ${IMAGE}:latest -t ${IMAGE}:${TAG} -t ${IMAGE}:latest .
```

### 11.2 部署一致性规范

#### 11.2.1 四统一原则

**所有部署文件（docker-compose.yml、Jenkinsfile、deploy.sh、.gitlab-ci.yml、Makefile）必须在以下四项保持一致。**

| 配置项 | 统一值 | 说明 |
|--------|--------|------|
| 容器名 | `rag-es`, `rag-backend`, `rag-frontend` | 不用 `resume-rag-service-es` 等长名 |
| 网络名 | `rag-network` | Docker 内部 DNS |
| 后端端口 | `8080`（主机）→ `8080`（容器） | |
| 前端端口 | `5000`（主机）→ `80`（容器） | |
| ES 端口 | `9200`（主机）→ `9200`（容器） | |
| ES_HOST 默认 | `http://elasticsearch:9200` | Docker 内部 DNS；本地运行时用 `http://localhost:9200` |

**验证命令：**
```bash
grep -rn "rag-es\|rag-backend\|rag-frontend" docker-compose.yml Jenkinsfile deploy.sh .gitlab-ci.yml Makefile
grep -rn "rag-network" docker-compose.yml Jenkinsfile deploy.sh .gitlab-ci.yml
```

#### 11.2.2 SKIP_ES 模式

已有 ES 时，所有部署方式必须支持 `SKIP_ES=true`：
- **docker-compose**: ES 服务加 `profiles: [full]`，默认不启动
- **deploy.sh**: `SKIP_ES=true ES_HOST=http://外部ES:9200`
- **Jenkinsfile**: `parameters { booleanParam(name: 'SKIP_ES', ...) }`
- **.gitlab-ci.yml**: `variables: { SKIP_ES: "true" }`

**关键**：`SKIP_ES=true` 时的失败清理**不能** `docker rm -f` ES 容器，那是外部服务。

#### 11.2.3 远程部署健康检查

Jenkins 和 GitLab Runner 所在机器 ≠ Docker 部署目标机器时，`curl localhost` 是错的。

```bash
# 错误：Jenkins 上 curl 自己的 localhost
curl http://localhost:${BACKEND_PORT}/health

# 正确：用 DEPLOY_HOST 参数
HOST="${DEPLOY_HOST:-localhost}"
curl http://${HOST}:${BACKEND_PORT}/health
```

**规范**：所有部署脚本中 URL 只用变量，禁止裸 `localhost`。

#### 11.2.4 硬编码 IP/域名禁止

**禁止**在以下位置硬编码非 `localhost` 的个人环境地址：
- `config/config.yaml` 中的 `elasticsearch.hosts`
- `Jenkinsfile` 中的参数默认值（`DOCKER_HOST_URI`、`ES_HOST`、`DEPLOY_HOST`）
- `.gitlab-ci.yml` 中的变量默认值
- CORS `allowed_origins` 中的非 localhost 地址

**规则**：默认值只能是 `localhost` / `127.0.0.1` / `0.0.0.0` / 空字符串。个人环境地址通过环境变量或构建参数传入。

### 11.3 Elasticsearch 操作规范

#### 11.3.1 写入前确保 mapping 正确

**问题**：ES 有 `auto_create_index` 机制。如果直接 `bulk_insert` 到不存在的索引，ES 会动态生成 mapping——`file_name` 变 `text` 类型，`vector` 维度未知。后果：聚合 `file_name` 报 `fielddata disabled`，向量检索维度不匹配。

**规范**：`bulk_insert` 前**必须**先检查索引是否存在 + mapping 类型是否正确。

```python
def _ensure_correct_mapping(self):
    if not es.indices.exists(index=index):
        create_index()  # 用预定义的 keyword + dense_vector mapping
        return
    # 已存在的不动，list_file_names / delete 用自适应字段名兼容
```

#### 11.3.2 字段类型自适应

```python
def _get_agg_field(self, field_name: str) -> str:
    """自动检测实际类型：text → .keyword 子字段, keyword → 原名"""
    mapping = es.indices.get_mapping(index=self.index)
    ftype = mapping[...][field_name]["type"]
    return f"{field_name}.keyword" if ftype == "text" else field_name
```

#### 11.3.3 写入后强制 refresh

`bulk_insert` 末尾必须 `es.indices.refresh()`，否则前端列表不会实时更新。

#### 11.3.4 索引不存在 = 空结果，不报错

`list_file_names()` 和 `count()` 在索引不存在时返回 `[]` 和 `{"total": 0}`，不抛异常。

### 11.4 日志实战规范

#### 11.4.1 容器环境 stdout

**原则**：Docker 容器日志通过 `docker logs` 查看，**stdout handler 不能限于 dev 模式**。

```python
# 错误：只在 dev 模式输出到 console
if os.getenv("APP_MODE") == "dev":
    logger.addHandler(StreamHandler())

# 正确：始终输出 stdout，层级别跟随 LOG_LEVEL
sh = StreamHandler(sys.stdout)
sh.setLevel(getattr(logging, level))
logger.addHandler(sh)
```

#### 11.4.2 模块加载诊断

Embedding 模型加载必须在 DEBUG 级别打印完整诊断信息：
- 当前工作目录 `os.getcwd()`
- `cache_folder` 绝对路径
- 本地模型路径是否存在
- 路径下的文件列表（前 20 个）
- 每个关键文件（config.json / model.safetensors / tokenizer.json）的存在性和大小

### 11.5 CI/CD 实战规范

#### 11.5.1 Jenkinsfile 参数默认值

```groovy
// ✓ 正确：默认空，构建时填
string(name: 'DEPLOY_HOST', defaultValue: '', description: '部署目标 IP')

// ✗ 错误：硬编码特定环境 IP
string(name: 'DOCKER_HOST', defaultValue: 'tcp://192.168.3.188:2375')
```

#### 11.5.2 SKIP_ES 清理安全

```groovy
post {
    failure {
        sh '''
            docker rm -f ${CN_BACKEND} ${CN_FRONTEND}  # 总是删业务容器
            if [ "${SKIP_ES}" != "true" ]; then
                docker rm -f ${CN_ES}  # 只删自己起的 ES
            fi
        '''
    }
}
```

#### 11.5.3 GitLab CI 必要变量声明

```yaml
variables:
  DEPLOY_HOST: ""        # 必须通过 Settings → CI/CD → Variables 设置
  DOCKER_PORT: "2375"
```

#### 11.5.4 GitLab CI 前置校验

```yaml
before_script:
  - |
    if [ -z "${DEPLOY_HOST}" ]; then
      echo "✗ DEPLOY_HOST 未设置" && exit 1
    fi
  - docker info || (echo "✗ 无法连接 Docker" && exit 1)
```

#### 11.5.5 构建阶段 vs 部署阶段 DOCKER_HOST

- **构建阶段**：`DOCKER_HOST: "tcp://docker:2376"`（dind 服务）
- **部署阶段**：`DOCKER_HOST: "tcp://${DEPLOY_HOST}:${DOCKER_PORT}"`（目标机器）

### 11.6 常见错误避免速查表（实战）

| 错误 | 表现 | 修复 |
|------|------|------|
| Dockerfile `python -c"` 多行 | `parse error: FROM requires...` | 抽到独立 .py 脚本 |
| `SENTENCE_TRANSFORMERS_HOME` 路径不一致 | 构建有模型、运行找不到 | `snapshot_download(local_dir=...)` 显式目录 |
| ES auto_create 索引 | `fielddata disabled` 聚合报错 | `bulk_insert` 前确保 mapping 正确 |
| `file_name` 字段 text 类型 | 聚合/删除均失败 | `_get_agg_field()` 自适应检测 |
| BGE 维度写错（1024 vs 512） | 向量写入失败 | config.yaml + config.py 默认值均为 512 |
| 子组件 emit + 父组件 :prop 单向 | 输入框值不保存 | 子组件直接修改 reactive 对象引用 |
| ES 写入后前端不刷新 | 列表延迟 ~1s | `es.indices.refresh()` |
| 容器 stdout 不输出日志 | `docker logs` 为空 | logger stdout handler 不区分 dev/release |
| `docker rm -f` 容器名不一致 | 跨工具残留容器 | 所有部署文件统一容器名 |
| 远程部署 `curl localhost` | 健康检查永远失败 | 用 `DEPLOY_HOST` 变量 |
| Jenkins 每次重建下载 2GB | 构建 > 10 分钟 | `--cache-from` + 依赖分层 |

### 11.7 前端与后端通信实战

#### 11.7.1 跨组件数据传递（Vue3）

**问题**：Vue3 `props` 传递 reactive 对象时，子组件 `emit('update:xxx', newObj)` 需要父组件 `v-model:xxx` 才能双向绑定。用 `:xxx` 是单向的。

**结论**：传递 reactive 对象给子组件时，子组件**直接修改属性**（`this.obj.key = val`），不再 emit 新对象。

```javascript
// 子组件
methods: {
    update(key, val) { this.apiConfig[key] = val; }  // 直接改引用
}
```

#### 11.7.2 API 请求模式

- **生产**：nginx 反向代理 `/api/* → backend:8080`，前端用相对路径 `''` 作为 API_BASE
- **开发**：FastAPI `StaticFiles` 挂载 `frontend/`，CORS 放开
- **跨域**：release 模式 CORS 必须显式列出前端域名

### 11.8 查询增强实战（适用于 RAG 类项目）

#### 11.8.1 多实体关系查询（查询分解）

**问题**：向量检索对「张三和李四的关系」可能匹配到「关系」语义但漏掉「张三」「李四」的具体 chunk。

**方案**：检索结果 < 3 条 + 问题含 ≥ 2 个关键词 → 自动查询分解。

```
原问题 → 去停用词 + 拆分 → ["张三", "李四"]
每个关键词 → BM25 精确关键词检索
组合检索 → "张三 李四" BM25
去重合并 → 补充到原结果中
```

**关键**：只在结果不足时触发，正常查询 0 额外时延。

#### 11.8.2 关键词提取规则

```python
# 拆分词：和/与/或/及/对比/比较/区别/不同/相同
# 去停用词：的/了/是/什么/哪些/怎么/可以/能/会
# 保留 ≥ 2 字符的词
# 不限数据类型：人名、技术名、公司名、项目名
```

| 错误类型 | 正确做法 |
|---------|---------|
| 硬编码 | 配置文件或环境变量 |
| 空指针 | 初始化检查 + 错误包装 |
| 资源泄漏 | defer 关闭 + 连接池管理 |
| 并发问题 | 使用 sync.Mutex 或 channel |
| SQL 注入 | 参数化查询 |
| 日志缺失 | 结构化日志 + traceId |
| 重复代码 | 提取公共函数到 pkg/ |
| 循环依赖 | 依赖单向，禁止横向依赖 |