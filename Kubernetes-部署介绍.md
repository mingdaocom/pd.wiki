![](https://user-images.githubusercontent.com/7261408/102315647-72a25500-3faf-11eb-8d21-61b01a46e190.png)

明道云在 kubernetes（**v1.14.1+**） 中部署需要通过 [Helm](https://helm.sh/)（**推荐使用 Helm 3**）的方式来安装，支持 [单实例](https://github.com/mingdaocom/private-deployment/wiki/Kubernetes-%E5%8D%95%E5%AE%9E%E4%BE%8B%E9%83%A8%E7%BD%B2) 和 [多实例](https://github.com/mingdaocom/private-deployment/wiki/Kubernetes-%E5%A4%9A%E5%AE%9E%E4%BE%8B%E9%83%A8%E7%BD%B2) 的部署模式，两种模式主要区别在数据存储组件依赖上。目前明道云主要提供 `mingdaoyun`、`mingdaoyun-doc`、`mingdaoyun-file` 3个 chart 包， [查看详细说明](https://github.com/mingdaocom/private-deployment/wiki/Kubernetes-Charts)。由于明道云私有部署是需要绑定许可证秘钥才可以正常使用，所以和 `docker-compose` 部署模式下类似，kubernetes 部署模式下也需要依赖安装管理器，它只有一个作用，生成服务器ID供挂载到 Pod 中，后续使用该服务器ID进行许可证秘钥申请和绑定。

另外建议在部署前先了解下[技术架构](https://github.com/mingdaocom/private-deployment/wiki/%E6%8A%80%E6%9C%AF%E7%99%BD%E7%9A%AE%E4%B9%A6#3%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84)。

