# v2rayA | 一个易用而强大的，专注于 Linux 的 V2Ray 客户端
[v2rayA](https://github.com/v2rayA/v2rayA) 是一个支持全局透明代理的 V2Ray Linux 客户端，同时兼容SS、SSR、Trojan(trojan-go)、PingTunnel协议。 [\[SSR支持清单\]](https://github.com/v2rayA/dist/shadowsocksR/blob/master/README.md#ss-encrypting-algorithm)

`v2rayA` 致力于提供最简单的操作，满足绝大部分需求。

得益于 Web 客户端的优势，你不仅可以将其用于本地计算机，还可以轻松地将它部署在路由器或 NAS 上。

![](https://img.uglyboy.cn/image/2021/12/31/ofOGBfQZCIcYmGAx-68747470733a2f2f692e6c6f6c692e6e65742f323032302f30342f31392f6b70326f65645069537a567767484a2e706e67.png)

#### 部署
```yaml
# docker-compose.yml
version: "3"
services :
  v2ray:
    image: mzz2017/v2raya:1.5.4
    #image: mzz2017/v2raya
    container_name: v2ray
    volumes:
      - v2ray_data:/etc/v2ray
      - /etc/resolv.conf:/etc/resolv.conf
      - $V2RAY_CONFIG:/etc/v2raya
    ports:
      #- 2017:2017
      - 20170-20172:20170-20172
    restart: unless-stopped
    privileged: true
```
#### V2ray服务
我使用的是 [蚯蚓机场](https://qiuyin.xyz/) 提供的服务，因为我流量用得不多，所以使用的是 **【100G+无限期】** 套餐，但好像这个套餐已经下架了，现在只有按月订阅的方式购买服务了。但已有的订单是可以续订的。
