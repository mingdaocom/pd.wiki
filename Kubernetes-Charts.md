### mingdaoyun（微服务应用 chart package）

支持自定义配置如下：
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
| service.clusterIP| 默认：~（空）|
| service.port | 默认：8880|
| service.nodePort | 默认：32100，~ 则使用随机端口，type 为 NodePort 时有效 |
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
| ingress.enabled| 是否开启 ingress，默认：false|
| ingress.host| 域名，开启 ingress 后，serviceUrl 需要进行对应修改 |
| ingress.tlsSecretName| tls 证书对应的 Secret 资源类型名称 |
| ingress.annotations| 默认：{}|
| setting.iframe| iframe 引用策略，默认 SAMEORIGIN (同域）|
| setting.workflow.consumerThreads | 工作流消息队列的消费线程数，默认：3|
| setting.workflow.webhookTimeout | 工作流中 Webhook 执行接口的超时时间，单位秒，默认：10|
| setting.workflow.parallelismThreads| 工作流并行消费线程池大小，默认：10|
| setting.session.timeoutMinutes| 会话过期时间，单位分，默认：10080|

### mingdaoyun-doc（文档预览服务 chart package）

支持自定义配置如下：
|字段|描述|
| :--------------------------------------- | :----------------------------------------------------------- |
| replicaCount | 副本数量，默认：1                  |
| serviceIntranetHost | mingdaoyun 服务内网访问 host（如：mingdaoyun:8880），mingdaoyun-doc 需要可访问 mingdaoyun 地址，如果不通，可通过设置此参数  |
| nodeSelector | 节点选择，默认：{} |
| image.repository | 镜像仓库                 |
| image.pullPolicy | 镜像拉取策略 |
| image.tag| 镜像版本 |
| resources.requests.cpu | 最小 CPU 核数要求，默认：0.1|
| resources.requests.memory| 最小内存要求，默认：1G|
| service.type | 服务类型，支持 NodePort（默认）、ClusterIP |
| service.clusterIP| 默认：~（空）|
| service.port | 默认：8000|
| service.nodePort | 默认：32101，~ 则使用随机端口，type 为 NodePort 时有效 |
| ingress.enabled| 是否开启 ingress，默认：false|
| ingress.host| 域名，开启 ingress 后，docUrl 需要进行对应修改 |
| ingress.tlsSecretName| tls 证书对应的 Secret 资源类型名称 |
| ingress.annotations| 默认：{}|

### mingdaoyun-file（文件存储服务 chart package）

支持自定义配置如下：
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
| storageComponent.redis.host| Redis地址，如：172.17.30.84，配置则开启缩略图缓存，建议配置 |
| storageComponent.redis.port| Redis端口，如：6379 |
| storageComponent.redis.password| Redis密码，可为空，如：123456 |