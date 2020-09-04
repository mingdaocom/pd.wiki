明道云在 kubernetes 中部署是通过 Helm（推荐使用 Helm 3） 来实现的。

1. 添加明道云提供的 Chart 仓库源

   ```
   helm repo add mingdaoyun-charts https://mingdaoyun.tencentcloudcr.com/chartrepo/charts
   helm repo update
   ```
1. 启动明道云安装管理器
