# Syncthing | 开源跨平台文件同步工具
## 简介
随着数据的增长，我们对于文件的同步和备份需求也日趋强烈。各种网盘为我们在文件同步备份提供便利的同时，也在速度、安全和隐私等方面带来不小的限制和风险。

[Syncthing](https://syncthing.net/) 是一款开源免费跨平台的文件同步工具，是基于P2P技术实现设备间的文件同步，所以它的同步是去中心化的，即你并不需要一个服务器，故不需要担心这个中心的服务器给你带来的种种限制，而且类似于torrent协议，参与同步的设备越多，同步的速度越快。针对隐私问题，Syncthing软件只会将数据存储于个人信任的设备上，不会存储到服务器上。设备之间的通信均通过TLS进行，Syncthing还使用了完全正向保密技术来进一步保障你的数据安全。对于处于不同局域网之中的设备之间的文件同步，Syncthing也提供了支持。

Syncthing支持非常多的平台，包括Windwos、macOS、Android、Linux、FreeBSD、Solaris、群晖和威联通NAS等，但遗憾的是，在iOS上只有一个第三方客户端fsync。

## 安装
在树莓派上部署 syncthing，可以使用官方镜像[syncthing/syncthing](https://hub.docker.com/r/syncthing/syncthing)，为了便于统一管理，这里选用了 [LinuxServer](https://www.linuxserver.io/) 提供的镜像:
```yaml
version: "3"
services :
  syncthing:
    image: linuxserver/syncthing
    container_name: syncthing
    environment:
      - PUID=1000
      - PGID=100
      - TZ=Asia/Shanghai
      - UMASK_SET=022
    volumes:
      - $SYNCTHING_CONFIG:/config
      - $SYNCTHING_DATA:/data
    ports:
      - 8384:8384
      - 22000:22000
      - 21027:21027/udp
    restart: unless-stopped
```
访问 [http://localhost:8384/](http://localhost:8384/) 即可开始管理 Syncthing：

[![gs1.png](https://book.uglyboy.cn/uploads/images/gallery/2021-12/scaled-1680-/USxVj77TKvO9lf6N-gs1.png)](https://book.uglyboy.cn/uploads/images/gallery/2021-12/USxVj77TKvO9lf6N-gs1.png)

`Windows系统` 和 `MacOS` 推荐安装 **SyncTrayzor** ，拥有图形用户界面并可以最小化到托盘后台运行，并可以设置开机启动（默认即是随开机自动启动）。

在 `Windows系统` 推荐使用 [Scoop](https://scoop.sh/) 安装：
``` powershell
scoop install synctrayzor
```
## 共享
首先在所有运行 Syncthing 的设备上设置好共享文件夹，然后查看设备的ID：
1. 点击界面右上角的 **`Acthons`**（**`操作`**）；
2. 选择**`Show ID`**（**`显示 ID`**）；

在另一台设备上选择右下角的 **`Add Remote Device`**（**`添加远程设备`**），然后填入刚刚查找到的 ID，即可完成设备连接。然后选择共享的文件夹即可（注：另一台设备会出现申请共享的提示，需要执行确认的操作）。

![](https://img.uglyboy.cn/image/2021/12/31/olNDw7lfcTIVjUpI-gs2.png)

![](https://img.uglyboy.cn/image/2021/12/31/iO6BcZMwjMPTErpl-gs3.png)

同步成功时，文件夹和远程设备上都会出现绿色的最新提示：

![](https://img.uglyboy.cn/image/2021/12/31/rXzravRgbeAwmyDW-gs5.png)