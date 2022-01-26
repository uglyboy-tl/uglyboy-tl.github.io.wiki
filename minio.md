# MinIO | 高性能对象存储
[MinIO](http://www.minio.org.cn/) 是一款高性能、分布式的对象存储系统。它最吸引人的特点是：**开源**, **S3 兼容**

MinIO在传统对象存储用例（例如辅助存储，灾难恢复和归档）方面表现出色。同时，它在机器学习、大数据、私有云、混合云等方面的存储技术上也独树一帜。当然，也不排除数据分析、高性能应用负载、原生云的支持。

## 部署
单机部署，所以没涉及分布式和灾难恢复相关的问题，直接将 Docker 镜像挂载的磁盘另行备份即可。

``` yaml
  minio:
    image: minio/minio:RELEASE.2020-11-25T22-36-25Z-arm
    container_name: minio
    command: server /data
    environment:
      - MINIO_ACCESS_KEY=<user>
      - MINIO_SECRET_KEY=<password>
    volumes:
      - $DATA/MinIO:/data
    restart: unless-stopped
    ports:
      - 9000:9000
```
arm 版本的官方镜像依然停留在 2020年11月份的版本，不过还好基本够用。

![](https://img.uglyboy.cn/image/2021/12/31/6SKWDA9P4kCwnVUs-16-12-2021-19590-cloud-uglyboy-cn.jpeg)

## 应用
所有支持 S3 对象存储系统的应用都可以使用 MinIO。

这里列举部分个人正在使用的应用：
* **[PicGo](https://github.com/PicGo/PicGo-Core)** 图床应用
  * 需要使用 [插件](https://github.com/Herbertzz/picgo-plugin-minio) 才能支持 MinIO。
  * 知名的 [Typora](https://www.typora.net/) 背后的图床应用就是 PicGo，所以也可以使用 MinIO 作为图床。
* **[Joplin](https://joplinapp.org/)** 开源笔记应用
  * 支持 S3 同步