# 商网应用门户网站 Docker 离线部署

这个目录用于在内网 Linux 服务器部署。

## 文件

- `muximux-local-latest.tar`: 已构建好的 Docker 镜像
- `docker-compose.yml`: 内网服务器直接使用的 compose 文件
- `data/config.yaml`: 当前已初始化配置，会挂载到容器 `/app/data`

## 部署步骤

把整个 `docker-offline` 目录复制到 Linux 服务器，例如 `/opt/muximux`。

```bash
cd /opt/muximux
docker load -i muximux-local-latest.tar
docker compose up -d
docker compose ps
```

访问：

```text
http://服务器IP:8888
```

## 常用命令

```bash
docker compose logs -f muximux
docker compose restart muximux
docker compose down
```

## 数据持久化

配置保存在 `./data` 目录。更新镜像或重建容器不会清空配置，只要不要删除这个目录即可。

如果想重新走首次初始化，停止容器后删除 `./data/config.yaml`，再启动容器。新的 setup token 可用以下命令查看：

```bash
cat ./data/.setup-token
docker compose logs muximux | grep "setup token"
```
