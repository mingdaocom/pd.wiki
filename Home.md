# 明道云私有部署版

<img src="https://user-images.githubusercontent.com/7261408/82203093-67ae1600-9935-11ea-8cd9-89b61b47b38f.png" alt="logo" height="200px" align="center"/>

[明道云](https://www.mingdao.com) 是一个基于微服务架构的 APaaS 平台，采用 Docker 镜像进行部署，所以在部署上必然涉及较多的微服务分布，每个微服务的实例数量与调度情况都可能不同。而在私有部署模式下，如果依然采用较多的独立服务的方式来部署就会过于复杂，如：服务之间的调用关系、配置信息的变更维护等。综合考虑，为了实现在系统稳定性有保障的情况下又能降低部署难度，让更多用户可以自助高效完成部署，我们最终采用基于微服务架构的单体程序模式，将所有相关微服务镜像合并成一个镜像文件，同时镜像内包含了依赖的存储组件（单机部署模式下可直接使用），如：`MySQL`、`MongoDB`、`Elasticsearch`、`Kafka`、`Zookeeper` 等，同时包含了基于 [MinIO](https://min.io/) 的文件对象存储 和 基于 [OnlyOffice](https://github.com/mingdaocom/Docker-DocumentServer) 的在线文档预览模块，实现一个命令启动整个明道云服务。

谈到单体程序模式就会涉及单点故障的问题，但明道云私有部署版的单体模式更多是使整个部署操作足够简洁，内部依然是一个微服务集合（*类似 K8S 中的 Pod*），所以为了较好的保证容器内各服务进程的可用性，在容器内部预置了健康检查线程，当某服务出现崩溃时能自动恢复。查看 [单机部署模式](https://github.com/mingdaocom/private-deployment/wiki/%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6#%E5%8D%95%E6%9C%BA%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F)

集群模式则是将单体程序中的组件部分独立与集群化，主要包括存储相关组件（`MySQL`、`MongoDB`、`Elasticsearch`、`Kafka`、`Zookeeper` 等）独立集群部署和明道云服务镜像多实例集群部署。明道云服务镜像本身是自适应单机与集群部署模式的，并不需要单独的镜像来实现集群部署，用户只需在镜像启动时设置特定的环境变量即可。查看 [集群部署模式](https://github.com/mingdaocom/private-deployment/wiki/%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6#%E9%9B%86%E7%BE%A4%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F)

另外明道云系统也提供了服务状态监控与告警，用户只需要配置 Webhook 接收状态通知，然后可实现自定义通知，甚至与其他监控系统集成。 

明道云私有部署版和明道云 SaaS 版功能上基本一致，一般 SaaS 版的迭代速度较快，但私有部署版的迭代也会尽量跟随 SaaS 版本的步伐，一般新版本的同步间隔需 2 周左右，这主要是因为版本合并、测试、新功能的缺陷修复等需要一定周期，目的也是确保私有部署新版本的稳定性。

# 安装流程图

![安装流程图](https://user-images.githubusercontent.com/7261408/88251002-fe9fa180-ccdb-11ea-9ef3-224a1aff5a95.png)
