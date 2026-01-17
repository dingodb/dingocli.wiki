使用 DingoCli 部署 DingoFS 集群
===

- [使用 DingoCli 部署 DingoFS 集群](#使用-dingocli-部署-dingofs-集群)
  - [第 1 步：环境准备](#第-1-步环境准备)
  - [第 2 步：在中控机上安装 DingoCli](#第-2-步在中控机上安装-dingocli)
  - [第 3 步：导入主机列表](#第-3-步导入主机列表)
    - [1. 准备主机列表](#1-准备主机列表)
    - [2. 导入主机列表](#2-导入主机列表)
  - [第 4 步：准备集群拓扑文件](#第-4-步准备集群拓扑文件)
  - [第 5 步：添加集群并切换集群](#第-5-步添加集群并切换集群)
      - [1. 添加 'my-cluster' 集群，并指定集群拓扑文件](#1-添加-my-cluster-集群并指定集群拓扑文件)
      - [2. 切换 'my-cluster' 集群为当前管理集群](#2-切换-my-cluster-集群为当前管理集群)
  - [第 6 步：部署集群](#第-6-步部署集群)
  - [第 7 步：查看集群运行情况](#第-7-步查看集群运行情况)
  - [第 8 步：验证集群健康状态](#第-8-步验证集群健康状态)

第 1 步：环境准备
---

* [软硬件环境需求](install-dingo#软硬件环境需求)
* [安装依赖](install-dingo#安装依赖)

第 2 步：在中控机上安装 DingoCli
---

* [安装 DingoCli](install-dingo#安装-dingo)


第 3 步：导入主机列表
---

用户需导入部署集群和客户端所需的机器列表，以便在之后的各类配置文件中填写部署服务的主机名，
请确保在之后各类配置文件出现的主机名都已导入，详见[主机管理][hosts]。

### 1. 准备主机列表

```shell
$ vim hosts.yaml
```

```yaml
global:
  user: dingo
  ssh_port: 22
  private_key_file: /home/dingo/.ssh/id_rsa

hosts:
  - host: server-host1
    hostname: 10.0.1.1
  - host: server-host2
    hostname: 10.0.1.2
  - host: server-host3
    hostname: 10.0.1.3
```

### 2. 导入主机列表
```shell
$ dingo hosts commit hosts.yaml
```

第 4 步：准备集群拓扑文件
---

我们根据常见的场景，给用户准备了不同的拓扑文件模板，用户可根据需求自行选择，并进行编辑调整：

* [单机部署][dingofs-stand-alone-topology]

  所有服务都运行在一台主机，一般用于体验或测试


* [多机部署][dingofs-cluster-topology]

  通用的多机部署的基础模板，可用于生产环境或测试

关于拓扑文件中的各项配置项，请参考 [DingoFS 集群拓扑][dingofs-topology]。

```shell
$ vim topology.yaml
```

```yaml
kind: dingofs
global:
  log_dir: ${home}/dingofs/logs/${service_role}
  data_dir: ${home}/dingofs/data/${service_role}
  raft_dir: ${home}/dingofs/raft/${service_role}
  default_replica_num: 3
  variable:
    home: /tmp
    machine1: server-host1
    machine2: server-host2
    machine3: server-host3

coordinator_services:
  config:
    container_image: dingodatabase/dingo-store:latest
    server.port: 6500
    raft.port: 7500
  deploy:
    - host: ${machine1}
    - host: ${machine2}
    - host: ${machine3}

store_services:
  config:
    container_image: dingodatabase/dingo-store:latest
    server.port: 6600
    raft.port: 7600
  deploy:
    - host: ${machine1}
    - host: ${machine2}
    - host: ${machine3}

mds_services:
  config:
    container_image: dingodatabase/dingofs:latest
    server.port: 6900
  deploy:
    - host: ${machine1}
    - host: ${machine2} 
    - host: ${machine3}

executor_services:
  config:
    container_image: dingodatabase/dingo:latest
    port: 8765
    mysqlPort: 3307
  deploy:
    - host: ${machine1}
```

第 5 步：添加集群并切换集群
---

#### 1. 添加 'my-cluster' 集群，并指定集群拓扑文件

```shell
$ dingo cluster add my-cluster -f topology.yaml
```

#### 2. 切换 'my-cluster' 集群为当前管理集群

```shell
$ dingo cluster checkout my-cluster
```

第 6 步：部署集群
---

```shell
$ dingo deploy
```

如果部署成功，将会输出类似 `Cluster 'my-cluster' successfully deployed ^_^.` 的字样。

> 📢 **注意：**
>
> 部署时默认会运行[预检模块][precheck]来提前检测那些可能导致用户部署失败的因素，以提高用户部署的成功率，当出现预检失败时，用户需要根据报告的[错误码][errno]以及其提供的解决方案一步步排除问题, 并最终通过所有预检。当然用户也可以通过添加 `-k` 选项跳过预检，但是这是我们极其不推介的，因为这将给之后的实际部署留下隐患，并产生难以排查的问题。

第 7 步：查看集群运行情况
---

```shell
$ dingo status
```

DingoCli 默认会显示服务 ID、服务角色、主机地址、已部署的副本服务数量、容器 ID、运行状态：

```shell
Get Service Status: [OK]

cluster name     : my-cluster
cluster kind     : dingofs
mds     addr     : 10.0.1.1:6900,10.0.1.2:6900,10.0.1.3:6900
coordinator addr : 10.0.1.1:6500,10.0.1.2:6500,10.0.1.3:6500

Id            Role         Host          Instances  Container Id  Status          
--            ----         ----          ---------  ------------  ------          
a494b41bde22  coordinator  server-host1  1/1        7f940eb5acb4  Up About an hour
f9376ae0e5fe  coordinator  server-host2  1/1        05bb973a717a  Up About an hour
04cb36f05829  coordinator  server-host3  1/1        347d60486eb0  Up About an hour
e5042851a16f  store        server-host1  1/1        514e6e97294d  Up About an hour
b1603e984e1e  store        server-host2  1/1        1f22ed5595ae  Up About an hour
4c8fddc79b43  store        server-host3  1/1        98ea6278baac  Up About an hour
505da008b59c  mds          server-host1  1/1        37c05bbb39af  Up About an hour         
e7bfb934182b  mds          server-host2  1/1        044b56281928  Up About an hour         
1b322781339c  mds          server-host3  1/1        b00481b9872d  Up About an hour         
b576046290c3  executor     server-host1  1/1        041e6573ae6e  Up About an hour
```

* 若想查看其余信息，如监听端口、日志目录、数据目录等，可添加 `-v` 参数
* 对于同一台主机上的[复制][replicas]服务来说，其状态默认是折叠的，可添加 `-s` 参数来显示每一个副本服务

第 8 步：验证集群健康状态
---

集群服务正常运行，并不意味着集群的健康，所以我们在每一个容器内内置了 `dingo` 工具。
该工具不仅可以查询集群的健康状态，还提供了许多其他特性，如显示各组件详细状态、创建/删除文件系统等。

首先，我们需要进入任意一个服务容器内（服务 ID 可通过 `dingo status` 查看）：

```shell
$ dingo enter <Id>
```

在该容器内执行以下命令查看：
```shell
$ dingo status
```

如果集群健康，在输出的最后会出现 `cluster is healthy` 的字样。

[hosts]: https://github.com/dingodb/dingo/wiki/hosts
[important-config]: https://github.com/dingodb/dingo/wiki/topology#dingofs-重要配置项
[dingofs-stand-alone-topology]: https://github.com/dingodb/dingo/blob/master/configs/fs/stand-alone/topology.yaml
[dingofs-cluster-topology]: https://github.com/dingodb/dingo/blob/master/configs/fs/cluster/topology.yaml
[dingofs-topology]: https://github.com/dingodb/dingo/wiki/topology#dingofs-集群拓扑
[precheck]: https://github.com/dingodb/dingo/wiki/precheck
[errno]: https://github.com/dingodb/dingo/wiki/errno
[replicas]: https://github.com/dingodb/dingo/wiki/topology#replicas