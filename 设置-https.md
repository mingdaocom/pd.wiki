明道云服务默认启动在 8880 端口（最终依据设置的端口而定）。如果需要配置 https 域名访问（**v1.1.0+ 后的版本支持**），需要自己添加一层代理（如：nginx）并配置好证书，然后代理到后端明道云服务的 IP 和 端口。但由于明道云服务本身的一些设计问题，需要再另外多配置一步，将域名设置为明道云服务的访问地址。

通过右上角头像下拉列表的 **系统配置**，在更多设置通过访问 **安装管理器**，在 **端口与访问地址设置** 功能进行设置，设置完成后重启即可生效，如下图：

![](https://user-images.githubusercontent.com/7261408/80687683-3f34b800-8afd-11ea-90a0-76fcf54ca956.png)

nginx 配置参考如下:

**mdy.domain.com.conf**
```
upstream mdy {
    server 服务器IP:8880;
}

server {
    listen 80;
    server_name mdy.domain.com;
    rewrite ^(.*)$  https://$host$1 permanent;
}

server {
    listen 443;
    server_name mdy.domain.com;
    access_log /data/logs/weblogs/mdy.domain.com.log main;
    error_log /data/logs/weblogs/mdy.domain.com.error.log;

    ssl          on;
    ssl_certificate         /etc/letsencrypt/live/domain.com/fullchain.pem;
    ssl_certificate_key     /etc/letsencrypt/live/domain.com/privkey.pem;
    underscores_in_headers on;

    location / {
        proxy_pass http://mdy;
    }

    # IM 需要
    location ^~/mds2 {
        proxy_set_header Host $http_host;
        proxy_hide_header X-Powered-By;
        proxy_set_header X-NginX-Proxy true;
        proxy_pass http://mdy;
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
    }
}
```
另外明道云中的文档预览服务是单独的容器服务，默认启动在服务器的 38880 端口，所以也需要进行代理，代理配置完成后在 `/data/mingdao/script/data/mingdao/script/docker-compose.yaml` 添加文档预览访问地址的环境变量 `ENV_MINGDAO_DOCURL`，如下图：

![](https://user-images.githubusercontent.com/7261408/80687486-f1b84b00-8afc-11ea-97bc-e9f0e8373821.png)

nginx 配置参考如下:

**mdydoc.domain.com.conf**
```
upstream mdydoc {
    server 服务器IP:38880;
}

server {
    listen 80;
    server_name mdydoc.domain.com;
    rewrite ^(.*)$  https://$host$1 permanent;
}

server {
    listen 443;
    server_name mdydoc.domain.com;
    access_log /data/logs/weblogs/mdydoc.domain.com.log main;
    error_log /data/logs/weblogs/mdydoc.domain.com.error.log;

    ssl          on;
    ssl_certificate         /etc/letsencrypt/live/domain.com/fullchain.pem;
    ssl_certificate_key     /etc/letsencrypt/live/domain.com/privkey.pem;
    underscores_in_headers on;

    location / {
        proxy_pass http://mdydoc;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 预览需要
    location ~ .*/websocket {
        proxy_set_header Host $http_host;
        proxy_hide_header X-Powered-By;
        proxy_set_header X-NginX-Proxy true;
        proxy_pass http://mdydoc;
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```



