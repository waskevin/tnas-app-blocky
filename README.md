# blocky for TerraMaster TOS

Blocky 本地 DNS 代理、缓存和广告拦截服务 是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

blocky 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://0xerr0r.github.io/blocky/latest/
- Docker 镜像：spx01/blocky:development
- 项目仓库：https://github.com/waskevin/tnas-app-blocky
- 官方安装文档：https://0xerr0r.github.io/blocky/latest/installation/

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 development，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name blocky --restart unless-stopped -e TZ=Asia/Shanghai spx01/blocky:development
```

HTTP 统计入口为宿主 `10019` → 容器 `4000`；配置文件只读挂载到 `/app/config.yml`，缓存持久化到 `./cache`。本包不占用宿主 53 端口，避免与 NAS DNS 服务冲突。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 blocky 上游项目许可证为准。

## 相关链接

- 上游：https://0xerr0r.github.io/blocky/latest/
- 镜像：https://hub.docker.com/r/spx01/blocky


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
