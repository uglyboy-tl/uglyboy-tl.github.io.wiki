# Miniflux | 简约高效的自建 RSS 服务
## 简介
[Miniflux](https://miniflux.app/) 是一个自建的 RSS 订阅服务，类似的服务还有：
- [Tiny Tiny RSS](https://tt-rss.org/)
- [FreshRSS](https://www.freshrss.org/)

与上述两款自建服务不同，它们是基于 PHP 的，而 Miniflux 是基于 Go 的，这也决定了他们之间的差别：上述两款应用的 web 界面要好看很多（也支持皮肤功能），而 Miniflux 则专注于功能和性能，朴实无华但胜在稳定可靠。

如官网的介绍，Miniflux 的主要特点如下：
- 使用 Go 编写；
- 后端使用 PostgreSQL
- 不使用任何 ORM
- 不适用任何复杂的框架
- 仅使用现代的Javascript（ES6 和 Fetch API）
- 单独的二进制文件，没有任何依赖
- 功能扩展方面是克制的

## 部署
Miniflux 使用 Docker 部署，是需要 Postgres 作为后端的，部署的代码如下：
``` yml
  miniflux:
    image: miniflux/miniflux:latest
    container_name: miniflux
    ports:
      - "8188:8080"
    environment:
      - DATABASE_URL=postgres://uglyboy:$DBPASSWD@db/miniflux?sslmode=disable
      - RUN_MIGRATIONS=1
      - CREATE_ADMIN=1
      - ADMIN_USERNAME=admin
      - ADMIN_PASSWORD=$PASSWORD
    restart: unless-stopped
```

## 配置
### 配置 Fever
1. 打开 Miniflux 的网页
2. 点击 `设置` 
3. 点击 `启用 Fever API`，并配置用户名和密码
4. 点击 `更新` 按钮
5. 现在即可使用支持 fever api 的阅读器订阅了，endpoint：`http://yourdomain/fever/`

### 客户端
Mac & iOS & iPadOS 推荐
- [Reeder5](https://www.reederapp.com/)

Windows 推荐
- [Fluent Reader](https://hyliu.me/fluent-reader/)