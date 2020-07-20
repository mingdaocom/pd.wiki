# 明道云私有部署版

![logo](https://user-images.githubusercontent.com/7261408/82203093-67ae1600-9935-11ea-8cd9-89b61b47b38f.png)

[明道云](https://www.mingdao.com) 是一个微服务架构的 APaaS 平台，基于 Docker 镜像实现分布式与集群部署。在私有部署模式下，如果依然采用较多的独立服务就会过度复杂，为了简化部署过程，让更多用户可以自助高效完成部署，我们最终采用基于微服务架构的单体程序模式，将所有相关微服务镜像合并成一个镜像文件，镜像内包含各种依赖的支持性服务，如：`MySQL`、`MongoDB`、`Elasticsearch`、`Kafka`、`Zookeeper` 等，同时包含了基于 [MinIO](https://min.io/) 的文件对象存储 和 基于 [OnlyOffice](https://github.com/mingdaocom/Docker-DocumentServer) 的在线文档预览模块，实现一个命令启动整个明道云服务。

谈到单体程序模式就会涉及单点故障的问题，但明道云私有部署版的单体模式更多是使整个部署操作足够简洁，内部依然是一个微服务集合，所以为了较好的保证容器内各服务的可用性，在容器内部预置了健康检查线程，当某个微服务出现崩溃时能自动恢复，确保整体的可用性。查看 [单机部署模式架构](https://github.com/mingdaocom/private-deployment/wiki/%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6#%E5%8D%95%E6%9C%BA%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F%E6%9E%B6%E6%9E%84)

集群模式则是将单体程序中的组件部分独立与集群化，主要包括存储相关组件（`MySQL`、`MongoDB`、`Elasticsearch`、`Kafka`、`Zookeeper` 等）独立集群部署和明道云服务镜像多实例集群部署。明道云服务镜像本身是自适应单机与集群部署模式的，并不需要单独的镜像来实现集群部署，用户只需在镜像启动时设置特定的环境变量即可。查看 [集群部署模式架构](https://github.com/mingdaocom/private-deployment/wiki/%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6#%E9%9B%86%E7%BE%A4%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F%E6%9E%B6%E6%9E%84)

另外系统还会提供服务监控与告警，如因硬件资源问题，服务在指定周期内一直无法正常访问，则会自动将异常提醒通过 Webhook 进行推送。 

明道云私有部署版和明道云 SaaS 版功能上基本一致，一般 SaaS 版的迭代速度较快，但私有部署版的迭代也会尽量跟随 SaaS 版本的步伐，一般新版本的同步间隔需 2 周左右，这主要是因为版本合并、测试、新功能的缺陷修复等需要一定周期，目的也是确保私有部署新版本的稳定性，另外私有部署版的升级一般需要用户自己介入，频繁的升级也将消耗较多的时间成本。

# 快速体验

[单机模式快速安装](https://github.com/mingdaocom/private-deployment/wiki/%E5%8D%95%E6%9C%BA%E6%A8%A1%E5%BC%8F%E5%BF%AB%E9%80%9F%E5%AE%89%E8%A3%85)
