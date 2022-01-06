## 安装
树莓派安装 OpenMediaVault 需要用命令行来安装：
```
sudo wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```
详情参见 [installation script](https://github.com/OpenMediaVault-Plugin-Developers/installScript)

~~不幸的是，安装 OpenMediaVault 可能会跟 Docker 的安装产生冲突，我的处理办法是：先执行 Docker 的安装脚本，然后对 OpenMediaVault 需要的软件包进行降级管理，来安装 OpenMediaVault。
记录一下涉及到的降级包：~~
```
agi nfs-common=1:1.3.4-5
agi libwbclient0=2:4.13.5+dfsg-1
```