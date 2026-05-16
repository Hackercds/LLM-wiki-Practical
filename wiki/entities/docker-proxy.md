---
title: Docker 代理配置
type: entity
tags: [docker, proxy, network, daemon]
created: 2026-05-16
updated: 2026-05-16
sources: [docker-proxy-notes.md, DEPLOY_TROUBLESHOOTING.md]
---

# Docker 代理配置

## 问题背景

Docker 拉取镜像和构建时需要代理，但代理配置有多个层级，容易冲突或失效。

---

## 方案 A：daemon.json（推荐）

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

**生效**：`sudo systemctl restart docker`

### 关键字段说明

| 字段 | 说明 |
|------|------|
| `dns` | 永远用 `1.1.1.1`，不要用 `8.8.8.8`（Google 返回 AAAA 导致 IPv6 超时） |
| `features.buildkit` | 禁用 buildkit，使其走 systemd 代理 |
| `proxies` | 注意是复数，不是 `http-proxy` |

---

## 方案 B：systemd 环境变量

`/etc/systemd/system/docker.service.d/http-proxy.conf`：
```ini
[Service]
Environment="HTTP_PROXY=http://192.168.3.2:20172"
Environment="HTTPS_PROXY=http://192.168.3.2:20172"
```

**注意**：daemon.json 和 systemd 同时配置时，以 daemon.json 优先。

---

## DNS 选择原则

| DNS | 行为 | 推荐 |
|-----|------|------|
| `1.1.1.1` (Cloudflare) | 返回可用 IPv4 或不返回 | ✅ |
| `8.8.8.8` (Google) | 返回 AAAA 记录，Docker 尝试 IPv6 | ❌ |
| `223.5.5.5` (阿里) | 国内 DNS，可能污染 | ⚠️ |

---

## buildkit vs legacy builder

| 操作 | buildkit | legacy |
|------|----------|--------|
| `docker pull` | ✅ 走代理 | ✅ 走代理 |
| `docker build` | ❌ 不走代理 | ✅ 走代理 |

**推荐**：禁用 buildkit，用 legacy builder，代理配置更简单。

---

## 快速恢复命令

```bash
echo '{
  "dns": ["1.1.1.1"],
  "features": {"buildkit": false}
}' | sudo tee /etc/docker/daemon.json && sudo systemctl restart docker
```

---

## 相关页面

- [[docker-best-practices]] — Docker 最佳实践
- [[resume-rag-service]] — RAG 微服务项目