明道云在 kubernetes 中部署是通过 Helm（推荐使用 Helm 3） 来安装的。支持单实例和多实例部署，两种模式主要在数据存储上有较大的区别。

明道云私有部署是需要绑定许可证秘钥才可以正常使用的，所以和 `docker-compose` 部署模式下类似，都需要依赖明道云私有部署安装管理器（作用：根据生成的服务器ID进行秘钥申请与绑定），安装管理器的安装非常简单，可以指定 kubernetes 集群外的一台机器作为服务器ID标识机器，默认服务器ID标识文件生成在服务器的 /data/mingdao/data 文件中，之后需要将该文件挂载到 Pod 内（此文件会一直动态变化，所以不要进行复制粘贴到其他位置，否则系统将无法正常访问）。

1. 添加明道云提供的 Chart 仓库源

   ```
   helm repo add mingdaoyun-charts https://mingdaoyun.tencentcloudcr.com/chartrepo/charts
   helm repo update
   ```
1. 启动明道云安装管理器
