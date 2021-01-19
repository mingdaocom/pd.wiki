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
    注意:目前明道共使用 mdmedia,mdpic,mdpub,mdoc共4个bucket，你可以在file服务s3的配置文件中配置需要映射存放的bucket目录



2. 挂载配置

    修改 `docker-compose.yaml`:
    ```
    volumes:    
      -${s3-config.json宿主机路径}:/usr/local/file/s3-config.json
    ```

3. 上传初始化基础文件包
    
   你可以使用各oss厂商所提供的工具,将基础文件包中的内容(mdmedia,mdpic,mdpub,mdoc 共4个文件夹)，上传到对应的bucket中(如配置文件中配置),
   
   例:
    https://shimo.im/docx/PcX6DkKVWTrJXqYR/ 《oss接入明道私有部署v1.0》
    使用阿里oss浏览器，将基础文件上传至对应bucket中。(上传file_init文件包中/data/mdmedia  中文件 至  oss-mdtest 中)


   基础文件包下载地址如下:http://pdpublic.mingdao.com/private-deployment/source/1.0.0/file_init.tar.gz



   
    