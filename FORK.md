# 本 fork 的定制说明

本仓库是 [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) 的 fork。所有上游跟踪的文件都与上游保持一致，定制只放在上游没有的独立文件里，因此合并上游不会产生冲突。

## 定制文件

| 文件 | 作用 |
| --- | --- |
| `docker-compose.override.yml` | 让 Compose 使用 GHCR 预构建镜像，不在本地构建 |
| `.github/workflows/publish-ghcr.yml` | 推送 `main` 或 `v*` 标签时构建镜像并发布到 GHCR |
| `.github/workflows/sync-upstream.yml` | 每天合并上游 `main`，然后派发镜像构建 |
| `.env.example.zh-CN` | `.env.example` 的简体中文对照版（变量名和取值与原文件一致） |

## Docker 部署

Docker Compose 会自动把 `docker-compose.override.yml` 合并到 `docker-compose.yml` 之上，`openmaic` 和 `runtime` 两个服务因此使用预构建镜像，而不是 `docker-compose.yml` 里的 `build` 段：

```bash
docker compose pull && docker compose up -d
```

- 默认镜像是 `ghcr.io/realkiro/openmaic:latest`。用 `OPENMAIC_IMAGE` 可以指定其他标签，例如固定某次构建：`OPENMAIC_IMAGE=ghcr.io/realkiro/openmaic:sha-<commit>`。
- `OPENMAIC_PULL_POLICY` 默认是 `always`；设为 `missing` 可以复用已经拉取的本地镜像。
- `NEXT_PUBLIC_*` 这类构建期开关在镜像构建时确定。修改仓库 Variables 之后，需要重新运行 `Publish main image to GHCR` 再拉取新镜像。
- 可选的 `render-service`（`video-export` profile）仍按 `docker-compose.yml` 在本地构建。

## 同步上游

`Sync upstream and publish` 每天北京时间 06:00 运行：有新的上游提交时合并并推送到 `main`，随后总是派发一次 `Publish main image to GHCR`。合并出现冲突时，该次运行会失败并中止合并，需要在本机手动解决。

fork 里只启用 `Publish main image to GHCR` 和 `Sync upstream and publish` 两个工作流。上游自己的 CI、发布和议题提醒类工作流已停用；上游合并进来新的工作流时，同步工作流会自动把它停用。这是 GitHub 侧的开关，不改动任何文件。
