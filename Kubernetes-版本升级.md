推荐安装时使用明道云提供的 chart 仓库源：
```
helm repo add mingdaoyun-charts https://mingdaoyun.tencentcloudcr.com/chartrepo/charts
```

升级前需先同步最新的 chart 版本：
```
helm repo update
```

### `mingdaoyun` chart 升级

拉取目标版本镜像，如：
```
docker pull registry.cn-hangzhou.aliyuncs.com/mdpublic/mingdaoyun-community:${版本号}
```

升级（mingdaoyun-values.yaml 是 install 时创建的自定义配置文件）：
```
helm upgrade -f mingdaoyun-values.yaml mingdaoyun mingdaoyun-charts/mingdaoyun
```

### `mingdaoyun-doc` chart 升级

**此服务一般不需要升级，除非有特殊说明**

拉取目标版本镜像，如：
```
docker pull registry.cn-hangzhou.aliyuncs.com/mdpublic/mingdaoyun-doc:${版本号}
```

升级：
```
helm upgrade mingdaoyun-doc mingdaoyun-charts/mingdaoyun-doc
```

### `mingdaoyun-file` chart 升级

**此服务一般不需要升级，除非有特殊说明**

拉取目标版本镜像，如：
```
docker pull registry.cn-hangzhou.aliyuncs.com/mdpublic/mingdaoyun-file:${版本号}
```

升级（mingdaoyun-file-values.yaml 是 install 时创建的自定义配置文件）：
```
helm upgrade -f mingdaoyun-file-values.yaml mingdaoyun-file mingdaoyun-charts/mingdaoyun-file
```
