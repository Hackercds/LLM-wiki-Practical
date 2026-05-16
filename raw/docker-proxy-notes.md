# Docker 代理配置笔记

## 教训：不要乱动 /etc/docker/daemon.json

每次改这个文件都会导致 Docker 重启，期间 daemon.json 会被重置或覆盖。
**改之前先备份。**

---

## 有效的代理配置方案

### 方案 A：daemon.json + 正确的 DNS（推荐）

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

**生效方式：** `sudo systemctl restart docker`

### 方案 B：systemd 环境变量

`/etc/systemd/system/docker.service.d/http-proxy.conf`：
```ini
[Service]
Environment="HTTP_PROXY=http://192.168.3.2:20172"
Environment="HTTPS_PROXY=http://192.168.3.2:20172"
```

**注意：** systemd 和 daemon.json 同时配置会冲突，以 daemon.json 优先。

---

## DNS 坑

| DNS | 问题 |
|-----|------|
| `8.8.8.8` (Google) | 返回 AAAA 记录 → Docker 尝试 IPv6 → 超时 |
| `1.1.1.1` (Cloudflare) | 不返回/返回可用 IPv4 → 正常 |
| `223.5.5.5` (阿里) | 国内 DNS，可能污染 |

**结论：优先用 `1.1.1.1`，不要用 `8.8.8.8`**

---

## docker pull vs docker build 的代理行为

| 操作 | 走代理？ | 代理来源 |
|------|---------|---------|
| `docker pull` | ✅ | daemon.json / systemd proxy |
| `docker build` (buildkit) | ❌ | **不走 daemon 代理** |
| `docker build` (legacy builder) | ✅ | systemd proxy env |

**解决方案：buildkit 禁用后，构建时需要 Dockerfile 里写 ENV**

```dockerfile
ENV http_proxy=http://192.168.3.2:20172
ENV https_proxy=http://192.168.3.2:20172
```

---

## 镜像源选择

| 镜像 | 代理可达？ | 需要认证？ | 备注 |
|------|----------|-----------|------|
| `docker.io` (官方) | ✅ 走代理通 | ❌ | 需 DNS 正确 |
| `ghcr.io` | ✅ 走代理通 | ✅ 需 GitHub 账号 | 免费用户 403 |
| `ghcr.nju.edu.cn` | ❌ EOF | - | 南京大学镜像，不稳定 |
| `docker.metacubex.com` | 待测 | ❌ | 国内镜像 |

**推荐：用 Docker Hub 官方镜像（如 `metacubex/mihomo`），不走 ghcr.io**

---

## 快速恢复步骤

代理挂了 / daemon.json 被改坏 → 一条命令恢复：

```bash
echo '{
  "dns": ["1.1.1.1"],
  "features": {"buildkit": false}
}' | sudo tee /etc/docker/daemon.json && sudo systemctl restart docker
```

等 5 秒再操作 docker。

---

## 总结

1. **DNS 永远用 `1.1.1.1`**，不要用 `8.8.8.8`
2. **daemon.json 改完要 restart docker**，不 restart 不生效
3. **docker build 需要 Dockerfile 里写 ENV**，buildkit 不走 daemon 代理
4. **不要用 ghcr.io 免费匿名访问**，用 Docker Hub 的替代镜像
5. **daemon.json 里代理字段名是 `proxies`**，不是 `http-proxy`/`https-proxy`
