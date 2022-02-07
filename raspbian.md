# 基础设置
## 修改软件源
### 64位系统的软件源
树莓派终于出正式版的 64 位系统了，但是实际使用来看，核心源都在原生的 Debain 系统中，所以软件源的修改方式和曾经的[清华源](https://mirrors.tuna.tsinghua.edu.cn/help/raspbian/)描述的修改方式有一些不同，主要源的内容在[Debain 清华源](https://mirrors.tuna.tsinghua.edu.cn/help/debian/)中，具体修改如下：
```
# 编辑 `/etc/apt/sources.list` 文件，删除原文件所有内容，用以下内容取代：
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye main contrib non-free
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye-updates main contrib non-free
deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bullseye-security main contrib non-free
deb [arch=arm64] http://mirrors.tuna.tsinghua.edu.cn/raspbian/multiarch/ bullseye main

# 编辑 `/etc/apt/sources.list.d/raspi.list` 文件，删除原文件所有内容，用以下内容取代：
deb http://mirrors.tuna.tsinghua.edu.cn/raspberrypi/ bullseye main
```
如果在进行 sudo apt-get update 的时候出现了这个错误
``` shell
the following signatures couldn’t be verified because the public key is not available: NO_PUBKEY 8D5A09DC9B929006
```

我们把这个公钥添加到服务器就行了
``` shell
// 8D5A09DC9B929006 是我的缺少的公钥，你写你缺少的公钥就行
// 如果缺少多个就多次执行下面的命令，只是需要修改成相应的公钥就ok
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8D5A09DC9B929006
```

## root 账户 ssh 权限（为了修改默认用户名）
1. 修改 `/etc/ssh/sshd_config` 文件：
 ``` shell
 sudo vim /etc/ssh/sshd_config
 ```
2. 添加如下行到文件：
 ```
 PermitRootLogin yes
 ```
3. 保存文件并退出
4. 重启 SSH 服务：
  ```
  sudo systemctl restart sshd
  ```
  或
  ```
  sudo service sshd restart
  ```
> 注意，用 root 用户登陆前，记得给 root 用户设置密码：
> ```
> sudo passwd root
> ```

## 修改用户名和用户组名
### 修改用户名
```
usermod -l new_username old_username
```
### 修改家目录
```
usermod -d /home/susan -m susan
```
### 修改用户 UID
```
usermod -u 2000 susan
```
### 修改用户组名
要把用户组名从 `dan` 修改为 `susan`：
```
groupmod -n susan dan
```