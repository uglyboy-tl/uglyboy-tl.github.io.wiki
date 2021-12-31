# Bitwarden | 开源跨平台密码管理器
[Bitwarden](https://bitwarden.com/) 是一款开源的密码管理器，支持 Web、Chrome，Firefox、Opera 以及 Edge 浏览器插件，拥有 iOS、Android 客户端，采用本地加密，云同步的方式，支持自建服务端。
![](https://img.uglyboy.cn/image/2021/12/31/401nRQvd6jCkVSSx-6d5dff4873e10a84447164a9bfe30ac7.png)

## 部署服务端
[vaultwarden](https://github.com/dani-garcia/vaultwarden) 是使用 Rust 编写的高性能 Bitwarden 后端，这里用 vaultwarden 部署
``` yaml
version: "3"
services :
  bitwarden:
    image: vaultwarden/server
    container_name: bitwarden
    restart: unless-stopped
    volumes:
      - $BITWARDEN_DATA:/data
    environment:
      - WEBSOCKER_ENABLE:true
      - SIGNUPS_ALLOWED:true
      - WEB_VAULT_ENABLE:true
```
需要注意的是，服务端需要 https 才能正常访问和使用。

> 另外，vaultwarden 是支持 ProstgresQL 数据库的，但笔者使用 ProstgresQL 后，每次一段时间后，就无法登录，还不知道什么问题。

## 使用客户端
[官网](https://bitwarden.com/) 可以 [下载](https://bitwarden.com/download/) 各平台的客户端，尤其值得说的是，电脑上其实只要安装浏览器扩展即可使用。

配置时注意：

1. 登录页面的边角上一般都有一个设置入口，可以将服务端的地址修改为本地部署的地址。
2. 浏览器插件可以设置登录后不需要再次验证，对于家用电脑或者电脑已有安全措施的设备而言，可以方便很多。
