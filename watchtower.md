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