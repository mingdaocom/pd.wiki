明道云在 kubernetes 中部署需要通过 [Helm](https://helm.sh/)（**推荐使用 Helm 3**）的方式来安装，支持单实例和多实例的部署模式，两种模式主要区别在数据存储上，目前明道云主要提供 `mingdaoyun`、`mingdaoyun-doc`、`mingdaoyun-file` 3个 chart 包， [查看详细说明](#chart-说明)。另外由于明道云私有部署是需要绑定许可证秘钥才可以正常使用，所以和 `docker-compose` 部署模式下类似，kubernetes 部署模式下也需要依赖安装管理器，它只有一个作用，生成服务器ID供挂载到 Pod 中，后续使用该服务器ID进行许可证秘钥申请和绑定。另外建议在部署前先了解下[技术架构](https://github.com/mingdaocom/private-deployment/wiki/%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6#3%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84)。

1. 启动安装管理器

   下载最新版 [安装管理器](https://github.com/mingdaocom/private-deployment/releases/latest) (推荐使用 kubernetes 集群外的一台机器部署安装管理器)，解压并执行启动命令：`bash ./service.sh start`，启动成功后默认服务器ID标识文件生成在 `/data/mingdao/data` 文件中，此文件接下来需要将挂载到 Pod 中（**注意：服务器ID标识文件内容会一直动态变化，所以不要以复制粘贴的方式来使用，否则系统将出现无法正常使用的情况**）

1. 将服务器ID标识文件共享，这里以 NFS 为例：

   在安装管理器部署服务器上创建 NFS 服务，并将 `/data/mingdao/data` mount 出去，因为 NFS 只能以目录的方式进行共享，所以这里将 `/data/mingdao/data` 重新 ln 到了新目录 mdy_svid 下：
   ```
   ln /data/mingdao/data /mdy_svid/data 
   ```

   `/etc/exports` 内容如下，请将 172.17.30.0/24 换成对应内网网段：

   ```
   /mdy_svid  172.17.30.0/24(insecure,rw,async,no_root_squash)
   ```

1. 在 Master 节点执行以下命令添加明道云提供的 chart 仓库源

   ```
   helm repo add mingdaoyun-charts https://mingdaoyun.tencentcloudcr.com/chartrepo/charts
   helm repo update
   ```

   可通过执行 `helm search repo mingdaoyun-charts` 命令查看源下相关 chart，如：

   ![](https://user-images.githubusercontent.com/7261408/94354028-a5703780-00a9-11eb-98cd-fcf481bf6f5c.png)

1. 在 Node 节点拉取以下镜像（镜像较大，不建议在启动时自动拉取，等待时间会比较长）
   ```
   docker pull registry.cn-hangzhou.aliyuncs.com/mdpublic/mingdaoyun-community:2.0.1
   docker pull registry.cn-hangzhou.aliyuncs.com/mdpublic/mingdaoyun-doc:1.1.0
   ```

1. 定义服务器ID标识文件挂载所需 PV
   
   在 `mingdaoyun` chart 模板定义中服务器ID标识文件已声明需要通过 PVC 的方式进行挂载，如下：
   ```
    persistence:
      svid:
        existingClaim: "" # 使用已存在的 pvc，accessMode 和 size 满足要求即可
        storageClass: "mingdaoyun-svid-sc" # 空代表自动绑定匹配条件的 PV
        accessMode: ReadOnlyMany # 需支持 ReadOnlyMany 的访问模式
        size: 10Mi
        annotations: {}
   ```
   如果是基于 NFS，可如下定义 PV：

   `mingdaoyun-svid-pv.yaml`
   ```
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: mingdaoyun-svid-pv  
    spec:
      nfs:
        path: /mdy_svid
        server: 172.17.30.83  # NFS 服务内网IP
      accessModes:
      - ReadOnlyMany
      capacity:
        storage: 10Mi
      storageClassName: mingdaoyun-svid-sc # 与 PVC 中声明的 storageClass 一致
   ``` 

1. 定义数据持久化的 PV （**如果启用外部存储组件，可忽略此步骤**）

   在 `mingdaoyun` chart 模板定义中数据持久化已声明需要通过 PVC 的方式进行挂载，默认如下，通常只需把 enabled 重置为 true：
   ```
    persistence:
      data:
        enabled: false
        existingClaim: "" # 使用已存在的 pvc，accessMode 和 size 满足要求即可
        storageClass: "mingdaoyun-data-sc" # 空代表自动绑定匹配条件的 PV
        accessMode: ReadWriteMany # 需支持 ReadOnlyMany 的访问模式
        size: 10Gi
        annotations: {}
   ```
   如果基于 NFS 定义 PV（基于性能上的考虑，在实际使用中数据挂载不建议使用 NFS，这里只是个例子），内容如下 ：

   `mingdaoyun-data-pv.yaml`
   ```
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: mingdaoyun-data-pv  
    spec:
      nfs:
        path: /mdy_data
        server: 172.17.30.83  # NFS 服务内网IP
      accessModes:
      - ReadWriteMany
      capacity:
        storage: 10Gi
      storageClassName: mingdaoyun-data-sc # 与 PVC 中声明的 storageClass 一致
   ``` 

   最终 `/etc/exports` 文件内容如下，修改后重启 NFS 服务：

   ```
   /mdy_svid  172.17.30.0/24(insecure,rw,async,no_root_squash)
   /mdy_data  172.17.30.0/24(insecure,rw,async,no_root_squash)
   ```

1. 安装 chart 

    **创建 PV**
    ```
    kubectl apply -f mingdaoyun-svid-pv.yaml
    kubectl apply -f mingdaoyun-data-pv.yaml # 启用外部存储组件时不需要
    ```

    **安装 mingdaoyun-doc**
    ```
    helm install mingdaoyun-doc mingdaoyun-charts/mingdaoyun-doc
    ```

    **安装 mindaoyun**，创建自定义参数文件 mingdaoyun-values.yaml，内容如下，将 $MASTER_NODE_IP 替换成当前 Kubernetes 集群的 Master Node IP。

    `mingdaoyun-values.yaml`:

    不启用外部存储组件时最简单配置如下（**这种情况下 replicaCount 固定为 1**）：
    ```
    serviceUrl: "http://$MASTER_NODE_IP:32100"
    docUrl: "http://$MASTER_NODE_IP:32101"
    persistence:
      data:
        enabled: true
    ```
    
    启用外部存储组件时最简单配置如下：
    
    file 可使用明道云提供的 [mingdaoyun-file chart](#文件存储mingdaoyun-file-chart) 包进行安装，其他组件需自行完成搭建，可参考 [集群模式搭建指南](https://github.com/mingdaocom/private-deployment/wiki/%E9%9B%86%E7%BE%A4%E6%A8%A1%E5%BC%8F%E6%90%AD%E5%BB%BA%E6%8C%87%E5%8D%97) 。
    ```
    replicaCount: 3
    serviceUrl: "http://$MASTER_NODE_IP:32100"
    docUrl: "http://$MASTER_NODE_IP:32101"
    storageComponent:
      enabled: true
      mongodb:
        uri: "mongodb://172.17.30.84:27017"
      mysql:
        host: "172.17.30.84"
        port: 3306
        username: "root"
        password: "123456"
      redis:
        host: "172.17.30.84"
        port: 6379
        password: "123456"
      kafka:
        uri: "172.17.30.84:9092"
      elasticsearch:
        uri: "172.17.30.84:9200"
        password: "123456"
      file:
        uri: "172.17.30.84:9000"
        accesskey: "mdstorage"
        secrectkey: "mdstorage@123"
    ```

    ```
    helm install -f mingdaoyun-values.yaml mingdaoyun mingdaoyun-charts/mingdaoyun
    ```
     
    > 注意：启用外部存储组件时，需要增加以下操作，部分存储模块有一些必要的初始化数据。
    ```
    kubectl exec -it mingdaoyun-0 bash
    source /entrypoint-cluster.sh && clusterInit
    ```

    最后确认所有 Pod 都已处于 Running 状态后，可通过 `http://$MASTER_NODE_IP:32100` 进行访问：

    ![](https://user-images.githubusercontent.com/7261408/92938713-83f33700-f47f-11ea-9541-bc308ec08f33.png)

### chart 说明：

#### 微服务应用（mingdaoyun chart）

|字段|描述|
| :--------------------------------------- | :----------------------------------------------------------- |
| serviceUrl | 系统访问地址，如果外层设置了代理，则配置代理地址                        |
| docUrl | 文档预览（mingdaoyun-doc）服务访问地址                     |
| replicaCount | 副本数量，默认：1    
| nodeSelector | 节点选择，默认：{} |              |
| image.repository | 镜像仓库                 |
| image.pullPolicy | 镜像拉取策略 |
| image.tag| 镜像版本 |
| resources.requests.cpu | 最小 CPU 核数要求，默认：2 |
| resources.requests.memory| 最小内存要求，默认：10G |
| service.type | 服务类型，支持 NodePort（默认）、ClusterIP |
| service.clusterIP| 默认:~，空 |
| service.port | 默认：8880|
| service.nodePort | 默认：32100，type 为 NodePort 时有效 |
| persistence.svid.existingClaim | 指定已存在的 PVC 名称，默认："" |
| persistence.svid.storageClass | 指定特定 storageClassName 的 PV，默认："mingdaoyun-svid-sc" |
| persistence.svid.accessMode | 访问模式，PV 需支持：ReadOnlyMany |
| persistence.svid.size| 存储大小，默认：10M |
| persistence.svid.annotations| 默认：{} |
| persistence.data.enabled | 是否持久化数据，默认：false |
| persistence.data.existingClaim | 指定已存在的 PVC 名称，默认："" |
| persistence.data.storageClass | 指定特定 storageClassName 的 PV，默认："mingdaoyun-data-sc" |
| persistence.data.accessMode | 访问模式，PV 需支持：ReadWriteMany|
| persistence.data.size| 存储大小，默认：10G |
| persistence.data.annotations| 默认：{} |
| storageComponent.enabled| 是否使用外部存储组件，默认：false，如果设置为 true，则需要配置 mongodb、mysql、redis、kafka、elasticsearch、file |
| storageComponent.mongodb.uri| MongoDB连接地址，如：mongodb://user:password@172.17.30.84:27017 |
| storageComponent.mysql.host| MySQL地址，如：172.17.30.84 |
| storageComponent.mysql.port| MySQL端口，如：3306 |
| storageComponent.mysql.username| MySQL用户名，如：root |
| storageComponent.mysql.password| MySQL密码，可为空，如：123456 |
| storageComponent.redis.host| Redis地址，如：172.17.30.84 |
| storageComponent.redis.port| Redis端口，如：6379 |
| storageComponent.redis.password| Redis密码，可为空，如：123456 |
| storageComponent.kafka.uri| Kafka连接地址，如：172.17.30.84:9092 |
| storageComponent.elasticsearch.uri| Elasticsearch连接地址，如：172.17.30.84:9200 |
| storageComponent.elasticsearch.password| Elasticsearch 密码，可为空，如：123456 |
| storageComponent.file.uri| 文件存储服务地址：172.17.30.84:9000 |
| storageComponent.file.accesskey| 访问 key，如：mdstorage |
| storageComponent.file.secrectkey| 访问密钥，如：mdstorage@123|

#### 文档预览（mingdaoyun-doc chart）

文档预览组件需要独立的 chart，安装成功后需要将 `mingdaoyun-doc` 服务的访问地址配置到 `mingdaoyun` 服务的 `docUrl` 字段上。安装示例如下：
```
helm install mingdaoyun-doc mingdaoyun-charts/mingdaoyun-doc
```

|字段|描述|
| :--------------------------------------- | :----------------------------------------------------------- |
| replicaCount | 副本数量，默认：1                  |
| nodeSelector | 节点选择，默认：{} |
| image.repository | 镜像仓库                 |
| image.pullPolicy | 镜像拉取策略 |
| image.tag| 镜像版本 |
| resources.requests.cpu | 最小 CPU 核数要求，默认：0.1|
| resources.requests.memory| 最小内存要求，默认：1G|
| service.type | 服务类型，支持 NodePort（默认）、ClusterIP |
| service.clusterIP| 默认:~，空 |
| service.port | 默认：8000|
| service.nodePort | 默认：32101，type 为 NodePort 时有效 |

#### 文件存储（mingdaoyun-file chart）

在不启用外部存储组件时不需要安装 `mingdaoyun-file`，集群模式下**至少设置 replicaCount 为 4**，安装示例如下：

`mingdaoyun-file-values.yaml`
```
serviceUrl: "http://$MASTER_NODE_IP:32100"
accesskey: "mdstorage"
secrectkey: "mdstorage@123"
replicaCount: 1
```

```
helm install -f mingdaoyun-file-values.yaml mingdaoyun-file mingdaoyun-charts/mingdaoyun-file
```

|字段|描述|
| :--------------------------------------- | :----------------------------------------------------------- |
| serviceUrl | 系统访问地址，如果外层设置了代理，则配置代理地址，同 mingdaoyun serviceUrl 字段                |
| accesskey| 访问 key，默认：mdstorage，3个字符以上 |
| secrectkey| 访问密钥，默认：mdstorage@123，8~40个字符 |
| replicaCount | 副本数量，默认：1  |
| nodeSelector | 节点选择，默认：{} |
| image.repository | 镜像仓库，registry.cn-hangzhou.aliyuncs.com/mdpublic/mingdaoyun-file |
| image.pullPolicy | 镜像拉取策略，默认：IfNotPresent |
| image.tag| 镜像版本 |
| resources.requests.cpu | 最小 CPU 核数要求，默认：0.1|
| resources.requests.memory| 最小内存要求，默认：1G|
| service.port | 默认：9000，Headless Service |
| persistence.existingClaim | 指定已存在的 PVC 名称，默认："" |
| persistence.storageClass | 指定特定 storageClassName 的 PV，默认："mingdaoyun-file-sc"，集群模式下需要预先创建与 replicaCount 数量匹配的 PV  |
| persistence.accessMode | 访问模式，PV 需支持：ReadWriteMany |
| persistence.size| 存储大小，默认：1Gi |
| persistence.annotations| 默认：{} |