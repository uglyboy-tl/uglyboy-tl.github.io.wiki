### 安装 Docker
下载脚本：
``` shell
curl -fsSL https://get.docker.com -o get-docker.sh
```
使用阿里云镜像下载安装：
``` shell
sh get-docker.sh --mirror Aliyun
```
执行脚本后会自动识别 arm 架构，下载安装对应版本 docker，稍等片刻即可。

将当前用户加入docker 组：
``` shell
sudo usermod -aG docker $USER
```
退出当前终端并重新登录，此时操作 docker 不再需要加 sudo 权限。

注意：

**树莓派是 arm 架构的，所以不能使用x86平台的镜像，在使用 docker pull 拉取时，docker 会自动根据当前架构去查找是否有架构匹配的镜像，所以，如果是自制镜像，则需要分平台编译。**

### 安装 Docker-compose
一般 Docker-compose 的安装需要 Python 环境和 pip 命令：
``` shell
sudo apt-get install -y libffi-dev 
sudo pip install docker-compose
```
但这样一来，增加了太多的依赖。

所以本文推荐直接从 [LinuxServer.io](https://linuxserver.io/) 的 [Docker-compose 镜像](https://github.com/linuxserver/docker-docker-compose) 进行安装:
1. 下载 [Releases](https://github.com/linuxserver/docker-docker-compose/releases) 中对应内核的 docker-compose 可执行文件
2. 将文件放置到 `/usr/local/bin/docker-compose`
3. 添加运行权限 `sudo chmod +x /usr/local/bin/docker-compose`

检查安装的版本：
``` shell
root@raspberrypi:~# docker --version
root@raspberrypi:~# docker-compose --version
```

### 安装 ctop
[ctop](https://github.com/bcicen/ctop) 是一个命令行工具，作用是帮助我们查看和监控容器状态。[ctop](https://github.com/bcicen/ctop) 的意思也就是 container 的 top 命令。

![](https://img.uglyboy.cn/image/2021/12/31/ipdlN1tKKUYOtG7B-grid.gif)

安装步骤 在 [Github](https://github.com/bcicen/ctop) 中写得很清楚，这里为了减少依赖，我们还是通过 [Release](https://github.com/bcicen/ctop/releases) 下载二进制文件安装:
``` shell
sudo wget https://github.com/bcicen/ctop/releases/download/0.7.6/ctop-0.7.6-linux-arm -O /usr/local/bin/ctop
sudo chmod +x /usr/local/bin/ctop
```

### 部署 Docker 配套工具
- [[部署 Portainer|Portainer]]
- [[部署 Watchtower|Watchtower]]

### Docker 部署其他服务
- [[Docker 安装及其配套工具|Docker]]
- [[Traefik 使用说明|Tradfik]] 
- [[IPsec VPN 服务器|ipsec-vpn-server]]
- 媒体套件
  - [[Jellyfin]]
  - [[Jackett]]
  - [[Sonarr]]
  - [[Radarr]]
  - [[Bazarr]]
  - [[updxy]]
- [[Gogs]]
- [[Bitwarden：开源跨平台密码管理器|Bitwarden]]
- [[Miniflux]]
- [[Syncthing：开源跨平台文件同步工具|Syncthing]]
- [[MinIO：高性能对象存储|MinIO]]
- [[gollum]]
- [[n8n]]
- 重要基础服务：
  - [[Aria2]]
  - [[frp]]
  - [[v2rayA]]
  - [[CoreDNS]]
  - [[DDNS]]
  - [[Nginx]]