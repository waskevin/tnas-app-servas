# Servas for TerraMaster TOS

Servas  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Servas 是一个基于 Laravel 的自托管书签管理器，支持标签、分组、导入导出、多用户和浏览器扩展。

- 上游项目：https://github.com/beromir/Servas
- Docker 镜像：beromir/servas:1
- 项目仓库：https://github.com/waskevin/tnas-app-servas

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 1，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name servas --restart unless-stopped -e TZ=Asia/Shanghai beromir/servas:1
```

官方生产 compose 使用容器端口 80，并将 SQLite 数据保存到 `/app/database/sqlite`。本 TOS 包映射为宿主端口 10019，并将 `./data` 持久化到该目录；首次启动后访问 `http://NAS_IP:10019` 完成注册。

## 配置与数据

- `APP_URL` 默认 `http://localhost:10019`，可按 NAS 地址覆盖。
- `SERVAS_ENABLE_REGISTRATION` 默认开启，完成首个账户注册后建议关闭。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Servas 上游项目许可证为准。

## 相关链接

- 上游：https://github.com/beromir/Servas
- 镜像：https://hub.docker.com/r/beromir/servas


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
