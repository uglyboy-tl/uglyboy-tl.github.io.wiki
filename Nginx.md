关于 Nginx 的更详尽使用这里不赘述了，部署文件如下：
```yaml
# docker-compose.yml
version: "3"
services :
  nginx:
    image: linuxserver/nginx
    container_name: nginx
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Shanghai
    volumes:
      - nginx_config:/config
      - $NGINX_CONFIG/confs:/config/nginx/site-confs
      - $NGINX_CONFIG/ssl:/config/nginx/secret
```