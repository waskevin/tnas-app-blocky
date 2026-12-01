# blocky for TerraMaster TOS

Blocky 是面向 TerraMaster TOS 的本地 DNS 代理、缓存和广告拦截服务。

## 应用简介

- 上游项目：https://0xerr0r.github.io/blocky/latest/
- Docker 镜像：spx01/blocky:development
- 项目仓库：https://github.com/waskevin/tnas-app-blocky
- 官方安装文档：https://0xerr0r.github.io/blocky/latest/installation/

## 双架构支持

本项目按双架构准备：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

Docker Hub 镜像支持多架构；当前打包版本固定为 `development`，不使用 `latest`。上游提供稳定标签时应在下一版本重新预检。

## Docker Compose

```bash
docker compose up -d
```

HTTP 统计入口为宿主 `10019` → 容器 `4000`；配置文件只读挂载到 `/app/config.yml`，缓存持久化到 `./cache`。本包不占用宿主 53 端口，避免与 NAS DNS 服务冲突。

## 配置与数据

- `config.yml` 按官方文档配置上游 DNS、阻断列表和监听端口。
- 不在仓库、镜像或 Compose 文件中写入密码、令牌和私钥。
- `./cache` 为持久化目录，升级或重启后保留缓存。

## 合规与维护

- 默认不使用 privileged 和 host network。
- 本仓库只包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。
- 版本：1.0.1 打包准备版本。

## 相关链接

- 上游：https://0xerr0r.github.io/blocky/latest/
- 镜像：https://hub.docker.com/r/spx01/blocky
