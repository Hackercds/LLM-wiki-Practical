---
title: Docker 最佳实践
type: concept
tags: [docker, devops, buildkit, proxy]
created: 2026-05-16
updated: 2026-05-16
sources: [DEPLOY_TROUBLESHOOTING.md, docker-proxy-notes.md]
---

# Docker 最佳实践

## 核心原则

### 1. Python 多行代码禁止写在 RUN 中

`RUN python -c "` 后跟换行时，Docker 解析器会把下一行的 `import`/`from` 当成新指令，导致 `parse error`。

**错误**：
```dockerfile
RUN python -c "
from huggingface_hub import snapshot_download
snapshot_download('model', local_dir='/build/models')
"
```

**正确**：Python 代码 > 3 行时抽取为独立脚本文件：
```dockerfile
COPY docker/download_model.py /tmp/download_model.py
RUN python /tmp/download_model.py
```

### 2. 依赖分层策略

重依赖（torch/transformers ~2GB）与轻依赖（fastapi/es ~50MB）分开。

```
requirements.txt            # 全量
requirements-base.txt      # 轻量依赖
requirements-ml.txt         # ML 重量依赖
```

分层的好处：代码改动时只重建源码层，依赖层缓存命中。

### 3. 代理与镜像源

所有网络下载（pip + HuggingFace）必须支持通过 `--build-arg` 传入代理和镜像源。

---

## DNS 选择

| DNS | 问题 |
|-----|------|
| `8.8.8.8` (Google) | 返回 AAAA 记录 → Docker 尝试 IPv6 → 超时 ❌ |
| `1.1.1.1` (Cloudflare) | 不返回/返回可用 IPv4 → 正常 ✅ |
| `223.5.5.5` (阿里) | 国内 DNS，可能污染 ⚠️ |

**结论：永远用 `1.1.1.1`**

---

## 代理配置

### daemon.json（推荐）

```json
{
  "dns": ["1.1.1.1"],
  "features": {"buildkit": false},
  "proxies": {
    "http-proxy": "http://192.168.3.2:20172",
    "https-proxy": "http://192.168.3.2:20172",
    "no-proxy": "localhost,127.0.0.1"
  }
}
```

**注意**：代理字段名是 `proxies`，不是 `http-proxy`/`https-proxy`。

### buildkit vs legacy builder

| 操作 | 走代理？ |
|------|---------|
| `docker pull` | ✅ 走 daemon.json |
| `docker build` (buildkit) | ❌ 不走 daemon 代理 |
| `docker build` (legacy) | ✅ 走 systemd proxy env |

**禁用 buildkit**：在 daemon.json 中设置 `"features": {"buildkit": false}`

---

## 镜像源选择

| 镜像 | 代理可达？ | 需要认证？ |
|------|----------|-----------|
| `docker.io` (官方) | ✅ 走代理通 | ❌ |
| `ghcr.io` | ✅ 走代理通 | ✅ 需 GitHub 账号，免费用户 403 |
| `ghcr.nju.edu.cn` | ❌ EOF | - 不稳定 |

**推荐**：用 Docker Hub 官方镜像，不走 ghcr.io

---

## 快速恢复

代理挂了 / daemon.json 被改坏 → 一条命令恢复：
```bash
echo '{"dns":["1.1.1.1"],"features":{"buildkit":false}}' | sudo tee /etc/docker/daemon.json && sudo systemctl restart docker
```

---

## 相关页面

- [[docker-proxy]] — Docker 代理配置实体
- [[microservices-architecture]] — 微服务架构