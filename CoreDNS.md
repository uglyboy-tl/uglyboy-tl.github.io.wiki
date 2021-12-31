# CoreDNS | 用 GO 写的高性能，高扩展性的DNS服务
[CoreDNS](https://coredns.io/) 是一个用 [Go](https://golang.org/) 编写的开源 [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) 服务器,通过 `插件模式` 极大地扩展自身功能，从而适用于不同的 `场景`。
#### 基本部署
```yaml
# docker-compose.yml
version: "3"
services :
  coredns:
    image: coredns/coredns
    container_name: coredns
    volumes:
      - $COREDNS_CONFIG/hosts:/etc/hosts
      - $COREDNS_CONFIG/Corefile:/Corefile
    ports:
      - 192.168.0.100:53:53/tcp
      - 192.168.0.100:53:53/udp
    restart: unless-stopped
```
> 注意：端口映射时需要映射到主机在局域网的ip地址，否则vpn中可能无法使用内网的 DNS 服务。

#### 配置文件
Corefile 是 CoreDNS 的配置文件（源于 Caddy 框架的配置文件 Caddyfile），它定义了：

- DNS server以什么协议监听在哪个端口（可以同时定义多个server监听不同端口）；
- DNS负责哪个zone的权威（authoritative）DNS解析；
- DNS server将加载哪些插件。

通常，一个典型的Corefile格式如下：
``` caddyfile
ZONE:[PORT] {
[PLUGIN] ...
}
• ZONE：定义DNS server负责的zone，PORT是可选项，默认为53；
• PLUGIN：定义DNS server要加载的插件，每个插件可以有多个参数。
```
这里使用的一个非常简单的 Corefile 文件如下：
``` caddyfile
.:53 {
    hosts {
        fallthrough
    }
    forward . 223.5.5.5 223.6.6.6
    cache
}
```
[官网](https://coredns.io/) 有更多的 [插件](https://coredns.io/plugins/) 使用介绍.