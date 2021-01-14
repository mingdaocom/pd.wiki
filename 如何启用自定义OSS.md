明道云支持使用自定义OSS，以代替原本的存储服务。仅需要按模版挂载一份配置文件，即可启用第三方OSS服务。

1. 创建配置文件 `s3-config.json`，模板如下：
    ```
    {
      "mode": 1,
      "accessKeyID": "${Key}",
      "secretAccessKey": "${Secret}",
      "bucketEndPoint": "oss-cn-beijing.aliyuncs.com",
      "bucketName": {
        "mdmedia": "oss-mdtest",
        "mdpic": "oss-mdtest",
        "mdpub": "oss-mdtest",
        "mdoc": "oss-mdtest"
      },
      "region": "oss-cn-beijing"
    }
    ```

1. 挂载配置

    修改 `docker-compose.yaml`:
    ```
    volumes:    
      -${s3-config.json宿主机路径}:/usr/local/file/s3-config.json
    ```