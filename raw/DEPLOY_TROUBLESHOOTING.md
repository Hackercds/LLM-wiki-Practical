# 企业级微服务项目实战踩坑规范 v1.0

> 本规范是对 `MICRO_SERVICE_SPEC.md` 的补充，记录 resume-rag-service 项目从零到部署全流程中遇到的实际问题及解决方案。
> 面向 Agent：再操作本项目或类似项目时，先读此文档，避免重蹈覆辙。
> 最后更新：2026-05-07

---

## 一、Dockerfile 可靠性规范

### 1.1 多行 Python 代码禁止直接写在 RUN 中

**问题**：`RUN python -c "` 后跟换行，Docker 解析器会把下一行的 `import` / `from` 当成新指令，报 `parse error` 或 `FROM requires one or three arguments`。

**错误示例：**
```dockerfile
RUN python -c "
from huggingface_hub import snapshot_download
snapshot_download('model', local_dir='/build/models')
"
```

**正确做法：Python 代码 > 3 行时必须抽取为独立脚本文件**

```dockerfile
COPY docker/download_model.py /tmp/download_model.py
RUN python /tmp/download_model.py
```

**适用场景**：任何 `RUN python -c "..."` 超过一行的代码，包括模型下载、数据预处理、配置生成等。

### 1.2 依赖分层策略

**原则**：重依赖（torch/transformers 等 ~2GB）与轻依赖（fastapi/es 等 ~50MB）分开文件，独立 COPY + RUN 层，使代码改动时只重建源码层。

```
requirements.txt            # 全量（本地 pip install -r 一键安装）
requirements-base.txt       # 轻量依赖（fastapi, elasticsearch, pydantic, PyMuPDF, httpx, PyYAML, python-multipart）
requirements-ml.txt         # 重量 ML 依赖（sentence-transformers, numpy → 拉取 torch ~2GB）
```

**Dockerfile 分层：**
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

### 1.3 代理与镜像源支持

**原则**：所有网络下载（pip + HuggingFace）必须支持通过 `--build-arg` 传入代理和镜像源。

```dockerfile
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG PIP_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple

ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY}

# pip 走 --proxy，Python 脚本自动走 HTTP_PROXY 环境变量
RUN if [ -n "${HTTP_PROXY}" ]; then \
        pip install --proxy "${HTTP_PROXY}" ... ; \
    else \
        pip install ... ; \
    fi
```

**CI 构建时：**
```bash
# Jenkins: 全局环境变量 HTTP_PROXY 或 Pipeline 参数
# Makefile: HTTP_PROXY=http://192.168.3.2:20172 make docker-build
# 手动: docker build --build-arg HTTP_PROXY=... --build-arg HTTPS_PROXY=...
```

### 1.4 模型预下载方案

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

### 1.5 CI 构建层缓存

**原则**：Jenkins / GitLab CI 每次用新 workspace，Docker 层缓存不保留。必须配合 `--cache-from` + `docker pull`。

```bash
docker pull ${IMAGE}:latest 2>/dev/null || true
docker build --cache-from ${IMAGE}:latest -t ${IMAGE}:${TAG} -t ${IMAGE}:latest .
```

首次构建慢，之后代码改动仅重建源码层。

---

## 二、部署一致性规范

### 2.1 四统一原则

**所有部署文件（docker-compose.yml、Jenkinsfile、deploy.sh、.gitlab-ci.yml、Makefile）必须在以下四项保持一致，否则跨工具操作会残留容器、误杀服务、或连接失败。**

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

### 2.2 SKIP_ES 模式

已有 ES 时，所有部署方式必须支持 `SKIP_ES=true`：
- **docker-compose**: ES 服务加 `profiles: [full]`，默认不启动
- **deploy.sh**: `SKIP_ES=true ES_HOST=http://外部ES:9200`
- **Jenkinsfile**: `parameters { booleanParam(name: 'SKIP_ES', ...) }`
- **.gitlab-ci.yml**: `variables: { SKIP_ES: "true" }`

**关键**：`SKIP_ES=true` 时的失败清理**不能** `docker rm -f` ES 容器，那是外部服务。

### 2.3 远程部署健康检查

Jenkins 和 GitLab Runner 所在机器 ≠ Docker 部署目标机器时，`curl localhost` 是错的。

```bash
# 错误：Jenkins 上 curl 自己的 localhost
curl http://localhost:${BACKEND_PORT}/health

# 正确：用 DEPLOY_HOST 参数
HOST="${DEPLOY_HOST:-localhost}"
curl http://${HOST}:${BACKEND_PORT}/health
```

**规范**：所有部署脚本中 URL 只用变量，禁止裸 `localhost`。

### 2.4 硬编码 IP/域名

**禁止**在以下位置硬编码：
- `config/config.yaml` 中的 `elasticsearch.hosts`
- `Jenkinsfile` 中的参数默认值（`DOCKER_HOST_URI`、`ES_HOST`、`DEPLOY_HOST`）
- `.gitlab-ci.yml` 中的变量默认值
- CORS `allowed_origins` 中的非 localhost 地址

**规则**：默认值只能是 `localhost` / `127.0.0.1` / `0.0.0.0` / 空字符串。个人环境地址通过环境变量或构建参数传入。

---

## 三、Elasticsearch 操作规范

### 3.1 写入前确保 mapping 正确

**问题**：ES 有 `auto_create_index` 机制。如果直接 `bulk_insert` 到不存在的索引，ES 会动态生成 mapping——`file_name` 变 `text` 类型，`vector` 维度未知。后果：
- 聚合 `file_name` 报 `fielddata disabled`
- 向量检索维度不匹配

**规范**：`bulk_insert` 前**必须**先检查索引是否存在 + mapping 类型是否正确。

```python
def _ensure_correct_mapping(self):
    if not es.indices.exists(index=index):
        create_index()  # 用预定义的 keyword + dense_vector mapping
        return
    # 已存在的不动，list_file_names / delete 用自适应字段名兼容
```

### 3.2 字段类型自适应

```python
def _get_agg_field(self, field_name: str) -> str:
    """自动检测实际类型：text → .keyword 子字段, keyword → 原名"""
    mapping = es.indices.get_mapping(index=self.index)
    ftype = mapping[...][field_name]["type"]
    return f"{field_name}.keyword" if ftype == "text" else field_name
```

### 3.3 写入后强制 refresh

`bulk_insert` 末尾必须 `es.indices.refresh()`，否则前端列表不会实时更新。

### 3.4 索引不存在 = 空结果，不报错

`list_file_names()` 和 `count()` 在索引不存在时返回 `[]` 和 `{"total": 0}`，不抛异常。

---

## 四、配置源设计规范

### 4.1 单一配置源原则

```
config/config.yaml  ← 唯一应用配置源
    ↑ 环境变量可覆盖（ES_HOST, APP_PORT, APP_MODE, LOG_LEVEL）
    ↑
Python 代码默认值（config.py Pydantic model defaults）
```

**禁止**：`.env` 同时用于应用配置和 compose 编排。`.env` 仅供 docker-compose 端口映射。

### 4.2 配置加载优先级

```python
# config.py
def load_config():
    data = yaml.safe_load("config.yaml")  # 1. 文件
    if os.getenv("ES_HOST"):
        data["elasticsearch"]["hosts"][0] = os.getenv("ES_HOST")  # 2. 环境变量覆盖
    return Config(**data)  # 3. Pydantic 默认值兜底
```

### 4.3 CORS 双模式

```yaml
# dev 模式 → main.py 强制 allow_origins=["*"]
# release 模式 → 严格按 config.yaml cors.allowed_origins
```

release 模式必须同时包含 `localhost:8080`（后端面板）和 `localhost:5000`（nginx 前端）。

---

## 五、日志规范

### 5.1 容器环境 stdout

**原则**：Docker 容器日志通过 `docker logs` 查看，**stdout handler 不能限于 dev 模式**。

```python
# 错误：只在 dev 模式输出到 console
if os.getenv("APP_MODE") == "dev":
    logger.addHandler(StreamHandler())

# 正确：始终输出 stdout，层级别跟随 LOG_LEVEL
sh = StreamHandler(sys.stdout)
sh.setLevel(getattr(logging, level))
logger.addHandler(sh)
fh = FileHandler(log_path)  # 文件永远 DEBUG 级别
fh.setLevel(logging.DEBUG)
logger.addHandler(fh)
```

### 5.2 模块加载诊断

Embedding 模型加载必须在 DEBUG 级别打印完整诊断信息：
- 当前工作目录 `os.getcwd()`
- `cache_folder` 绝对路径
- 本地模型路径是否存在
- 路径下的文件列表（前 20 个）
- 每个关键文件（config.json / model.safetensors / tokenizer.json）的存在性和大小

---

## 六、前端与后端通信规范

### 6.1 跨组件数据传递

**问题**：Vue3 `props` 传递 reactive 对象时，子组件 `emit('update:xxx', newObj)` 需要父组件 `v-model:xxx` 才能双向绑定。用 `:xxx` 是单向的。

**结论**：传递 reactive 对象给子组件时，子组件**直接修改属性**（`this.obj.key = val`），不再 emit 新对象。

```javascript
// 子组件
methods: {
    update(key, val) { this.apiConfig[key] = val; }  // 直接改引用
}
```

### 6.2 API 请求模式

- **生产**：nginx 反向代理 `/api/* → backend:8080`，前端用相对路径 `''` 作为 API_BASE
- **开发**：FastAPI `StaticFiles` 挂载 `frontend/`，CORS 放开
- **跨域**：release 模式 CORS 必须显式列出前端域名

### 6.3 Vue3 CDN 模式

不用构建工具时：
```html
<script src="https://unpkg.com/vue@3.5.13/dist/vue.global.prod.js"></script>
<script type="module" src="src/main.js"></script>
```

`main.js` 用 `const { createApp, ... } = Vue` 获取全局 Vue 实例。

---

## 七、查询增强规范

### 7.1 多实体关系查询（查询分解）

**问题**：向量检索对「张三和李四的关系」可能匹配到「关系」语义但漏掉「张三」「李四」的具体 chunk。

**方案**：检索结果 < 3 条 + 问题含 ≥ 2 个关键词 → 自动查询分解。

```
原问题 → 去停用词 + 拆分 → ["张三", "李四"]
每个关键词 → BM25 精确关键词检索
组合检索 → "张三 李四" BM25
去重合并 → 补充到原结果中
```

**关键**：只在结果不足时触发，正常查询 0 额外时延。

### 7.2 关键词提取

```python
# 拆分词：和/与/或/及/对比/比较/区别/不同/相同
# 去停用词：的/了/是/什么/哪些/怎么/可以/能/会
# 保留 ≥ 2 字符的词
# 不限数据类型：人名、技术名、公司名、项目名
```

---

## 八、Jenkinsfile 编写规范

### 8.1 参数默认值

```groovy
// ✓ 正确：默认空，构建时填
string(name: 'DEPLOY_HOST', defaultValue: '', description: '部署目标 IP')

// ✗ 错误：硬编码特定环境 IP
string(name: 'DOCKER_HOST', defaultValue: 'tcp://192.168.3.188:2375')
```

### 8.2 远程部署变量传递

`environment` 块中 `DOCKER_HOST` 变量对 `sh` 步骤自动生效，无需在 shell 中 export。

### 8.3 SKIP_ES 清理安全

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

---

## 九、GitLab CI/CD 编写规范

### 9.1 必要变量声明

```yaml
variables:
  DEPLOY_HOST: ""        # 必须通过 Settings → CI/CD → Variables 设置
  DOCKER_PORT: "2375"
```

### 9.2 前置校验

```yaml
before_script:
  - |
    if [ -z "${DEPLOY_HOST}" ]; then
      echo "✗ DEPLOY_HOST 未设置" && exit 1
    fi
  - docker info || (echo "✗ 无法连接 Docker" && exit 1)
```

### 9.3 构建阶段 vs 部署阶段 DOCKER_HOST

- **构建阶段**：`DOCKER_HOST: "tcp://docker:2376"`（dind 服务）
- **部署阶段**：`DOCKER_HOST: "tcp://${DEPLOY_HOST}:${DOCKER_PORT}"`（目标机器）

---

## 十、常见错误避免速查表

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
