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