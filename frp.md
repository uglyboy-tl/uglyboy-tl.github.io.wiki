# frp | 一个可用于内网穿透的高性能的反向代理应用
[frp](https://gofrp.org/) 是一个专注于内网穿透的高性能的反向代理应用，支持 TCP、UDP、HTTP、HTTPS 等多种协议。可以将内网服务以安全、便捷的方式通过具有公网 IP 节点的中转暴露到公网。

frp 采用 C/S 模式，将服务端（frps）部署在具有公网 IP 的机器上，客户端（frpc）部署在内网或防火墙内的机器上。

其中服务端，笔者选用了 [Sakura Frp](https://www.natfrp.com/) 提供的免费服务。

![](https://img.uglyboy.cn/image/2021/12/31/r0j8oVAqPJXBLigC-18-12-2021-8512-www-natfrp-com.jpeg)

客户端（arm版）的配置：
```yaml
# docker-compose.yml
version: "3"
services :
  frpc:
    image: snowdreamtech/frpc
    container_name: frpc
    volumes:
      - ./frpc.ini:/etc/frp/frpc.ini
    network_mode: "host"
    restart: unless-stopped
```
配置文件 frpc.ini 的内容，可以参考 [Sakura Frp](https://www.natfrp.com/tunnel/) 中提供的配置文件进行修改。