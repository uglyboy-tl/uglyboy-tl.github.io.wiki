### [Aria2](http://aria2.github.io/)
[Aria2](http://aria2.github.io/) 是一款开源下载工具，可帮助简化不同设备和服务器之间的下载过程。它支持磁力链接、BT种子、http等类型的文件下载，与迅雷及QQ旋风相比，Aria2有着优秀的性能及较低的资源占用,架构本身非常轻巧，通常只需要4兆字节（HTTP下载）到9兆字节（用于BitTorrent交互）之间。最重要的一点是Aria2完全免费！

![](https://img.uglyboy.cn/image/2021/12/31/IdVJ7d7LTYqz1W9F-windows.png)

我选用的是 [superng6/aria2](https://hub.docker.com/r/superng6/aria2) 的镜像：
- `Docker Hub`：[https://hub.docker.com/r/superng6/aria2](https://hub.docker.com/r/superng6/aria2)
- `Github`：[https://www.github.com/SuperNG6/docker-aria2](https://www.github.com/SuperNG6/docker-aria2)
- `博客`：[Docker Aria2的最佳实践](https://sleele.com/2019/09/27/docker-aria2%E7%9A%84%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5/)

#### 部署
```yaml
version: "3"
services :
  aria2:
    image: superng6/aria2
    container_name: aria2
    restart: unless-stopped
    ports:
      - 6800:6800
      - 32516:32516
      - 32516:32516/udp
    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Shanghai
      - SECRET=<password>
      - CACHE=512M
      - UT=true
      - RUT=true
      - RECYCLE=true
      - SMD=true
      - FA=falloc
    volumes:
      - $DOWNLOAD:/downloads
      - $ARIA2_CONFIG:/config
```
#### 管理页面
镜像是支持开启 [AriaNg](https://github.com/mayswind/AriaNg) 管理 Aria2 的，但需要额外开启 8080 端口。而网页管理的能力只要静态页面即可实现，所以这里是使用的 Edge 的 **[Aria2 for Edge](https://microsoftedge.microsoft.com/addons/detail/aria2-for-edge/jjfgljkjddpcpfapejfkelkbjbehagbh) 扩展** 来管理 Aria2。

![](https://img.uglyboy.cn/image/2021/12/31/1Rp1OZZZQCoHyOx5-18-12-2021-83122-jjfgljkjddpcpfapejfkelkbjbehagbh.jpeg)
