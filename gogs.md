# Gogs | 一款极易搭建的自助 Git 服务
## 简介
[Gogs](https://gogs.io/) 是一款由国人维护的高性能 git 自助服务，性能优越，基础功能完备，尤其适合在低性能的 NAS 设备上（对，树莓派，就是说你）使用。

官网对于相关的使用信息都有非常完备的介绍，这里就不赘述了

## 部署
使用 Docker 部署，直接支持自动备份功能，不用担心部署在个人机器上维护不当导致的代码遗失。
``` yml
  gogs:
    image: gogs/gogs
    container_name: gogs
    privileged: true
    environment:
      - TZ=Asia/Shanghai
      - RUN_CROND=true
      - BACKUP_INTERVAL=1d
      - BACKUP_REENTION=7d
    volumes:
      - $GOGS_DATA:/data
      - $DATA/Gogs:/backup
    restart: unless-stopped
    ports:
      - "10022:22"
```
其中，如果后端需要使用 Postgres 或者 Redis 等支持，需要自己修改 config/app.ini 文件，这里有一份完整的 [`配置文件`](https://github.com/gogs/gogs/blob/main/conf/app.ini) 供参考。

## 其他文档
- [基于Gogs+Drone搭建的私有CI/CD平台](http://www.mdslq.cn/archives/1a623683.html)
- [Jenkins+Gogs搭建自动化部署平台](https://www.jianshu.com/p/14e356cf8bb4)