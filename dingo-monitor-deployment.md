部署 DingoFS 监控
===

- [部署 DingoFS 监控](#部署-dingofs-监控)
  - [第 1 步：环境准备](#第-1-步环境准备)
  - [第 2 步：准备配置文件](#第-2-步准备配置文件)
  - [第 3 步：部署监控系统](#第-3-步部署监控系统)
  - [第 4 步：查看监控面板](#第-4-步查看监控面板)

第 1 步：环境准备
---

部署监控系统的机器需要[安装 Docker](https://yeasy.gitbook.io/docker_practice/install)，并确保 Docker Daemon 已经运行。

你可以在服务器上运行以下命令来检测：

```shell
sudo docker run --rm hello-world
```

这个命令会下载一个测试映像，并在容器中运行它。当容器运行时，它打印一条消息并退出。

第 2 步：准备配置文件
---

```shell
vim monitor.yaml
```

```yaml
monitor_sync:
  config:
    container_image: dingodatabase/dingofs:latest # 该容器提供监控面板等配置
    data_dir: /mnt/data/monitor/sync # 监控信息的存储数据目录

node_exporter:
  config:
    container_image: dingodatabase/node-exporter:latest
    listen_port: 9100
  deploy:
    - host: server-1
    - host: server-2
    - host: server-3

prometheus:
  config:
    container_image: dingodatabase/prometheus:latest
    listen_port: 9090
    retention.time: 7d # 监控信息存储的时间，过期删除
    retention.size: 100GB # 监控信息存储的容量限制
  deploy:
    - host: server-1

grafana:
  config:
    container_image: harbor.zetyun.cn/dingofs/grafana:latest
    listen_port: 3001
  deploy:
    - host: server-1
```

第 3 步：部署监控系统
---

- 管理监控的具体命令可使用如下命令查看

```shell
dingo monitor -h
dingo monitor deploy -h
```

- 部署监控

```shell
dingo monitor deploy -c monitor.yaml
```

- 查看监控状态

```shell
dingo monitor status
```

- 停止监控服务

```shell
dingo monitor stop
```

- 启动监控服务

```shell
dingo monitor start
```

- 清理监控服务

```shell
dingo monitor clean
```

第 4 步：查看监控面板
---

部署成功后，即可以访问grafana服务（`http://ip:port` ip为部署grafana服务机器的ip，port为配置文件中为grafana配置的端口）
