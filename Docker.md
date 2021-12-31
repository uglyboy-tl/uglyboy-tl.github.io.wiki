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

### 部署 Portainer
[Portainer](https://www.portainer.io/) 是 Docker 的图形化管理工具，提供状态显示面板、应用模板快速部署、容器镜像网络数据卷的基本操作（包括上传下载镜像，创建容器等操作）、事件日志显示、容器控制台操作、Swarm 集群和服务等集中管理和操作、登录用户管理和控制等功能。功能十分全面，基本能满足中小型单位对容器管理的全部需求。

有了 Docker 和 Docker-compose 我们可以通过 `docker-compose.yml` 来部署 Portainer：
``` yaml
version: '3'
volumes:
  portainer_data:

services :
  portainer:
    image: portainer/portainer-ce:alpine
    container_name: portainer
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
      - ./public:/public
```

其中 `portainer_data` 是持久化部署的存储空间（其实主要也就保存个用户名密码），`./public` 是汉化文件，可以从 [这里](https://gitee.com/g-devops/lang-replacement) 获取。

### 部署 Watchtower
[Watchtower](https://github.com/containrrr/watchtower) 是一个可以实现自动化更新 Docker 基础镜像与容器的实用工具。它监视正在运行的容器以及相关的镜像，当检测到registry中的镜像与本地的镜像有差异时，它会拉取最新镜像并使用最初部署时相同的参数重新启动相应的容器，一切好像什么都没发生过，就像更新手机上的APP一样。
``` yaml
  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - REPO_USER=<docker用户名>
      - REPO_PASS=<docker密码>
    command:
      - --cleanup
```
官方给出的默认启动命令在长期使用后会堆积非常多的标签为none的旧镜像，如果放任不管会占用大量的磁盘空间。要避免这种情况可以加入 `--cleanup` 选项，这样每次更新都会把旧的镜像清理掉。

如果需要排除某些容器，可以将 com.centurylinklabs.watchtower.enable 设置为 false 。即在docker run命令中加入 `–label=com.centurylinklabs.watchtower.enable=false` 参数

 
### Docker 部署服务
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