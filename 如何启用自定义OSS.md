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
    **注意：目前明道云系统共使用 mdmedia、mdpic、mdpub、mdoc 4个 bucket，您可以在配置文件中映射实际使用的 bucket**

1. 挂载配置

    修改 `docker-compose.yaml`:
    
    **单机模式（默认 `/data/mingdao/script/docker-compose.yaml`）**
    ```
    volumes:    
      -${s3-config.json宿主机路径}:/usr/local/file/s3-config.json
    ```

    **集群模式**
    ```
    volumes:    
      -${s3-config.json宿主机路径}:/usr/local/private-storage/s3-config.json
    ```

1. 初始化预制文件
    
   下载地址：https://pdpublic.mingdao.com/private-deployment/source/1.0.0/file_init.tar.gz 

   你可以使用各OSS厂商所提供的工具，将预制文件包中的内容(mdmedia、mdpic、mdpub、mdoc 共4个文件夹)，上传到对应的 bucket 中(如配置文件中配置)。
   
   例: https://shimo.im/docx/PcX6DkKVWTrJXqYR/ 《明道云私有部署OSS接入说明v1.0》，使用阿里OSS浏览器，将基础文件上传至对应 bucket 中。
   
    