# 基础设置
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