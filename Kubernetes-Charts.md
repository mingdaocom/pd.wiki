#### mingdaoyun（微服务应用 chart package）

支持的自定义配置如下：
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

#### mingdaoyun-doc（文档预览服务 chart package）

文档预览组件是独立的 chart，安装成功后需要将 `mingdaoyun-doc` 服务的访问地址配置到 `mingdaoyun` 服务的 `docUrl` 字段上。安装示例如下：
```
helm install mingdaoyun-doc mingdaoyun-charts/mingdaoyun-doc
```

支持的自定义配置如下：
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

#### mingdaoyun-file（文件存储服务 chart package）

在不启用自定义存储组件时不需要安装 `mingdaoyun-file`，集群模式下**至少设置 replicaCount 为 4**，安装示例如下 `mingdaoyun-file-values.yaml` ：

```
serviceUrl: "http://$MASTER_NODE_IP:32100"
accesskey: "mdstorage"
secrectkey: "mdstorage@123"
replicaCount: 1
```

```
helm install -f mingdaoyun-file-values.yaml mingdaoyun-file mingdaoyun-charts/mingdaoyun-file
```

支持的自定义配置如下：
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