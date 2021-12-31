# IPsec VPN 服务器
本节介绍如何通过 Docker 搭建 IPsec VPN 服务器。

> 有关本服务的更详尽内容请参阅 Github 上的 [hwdsl2/docker-ipsec-vpn-server](https://github.com/hwdsl2/docker-ipsec-vpn-server/blob/master/README-zh.md)

通过私有云的 VPN 服务器，既可以安全的访问内网服务（也算某种内网穿透了，毕竟联通关闭了 80 和 443 端口），又可以搭配 V2rayA 等私有云上的代理服务器，免客户端配置的方式科学上网。

### 部署服务
``` yaml
# docker-compose.yml
version: '3'
services :
  ipsec:
    image: hwdsl2/ipsec-vpn-server
    container_name: ipsec-vpn
    restart: unless-stopped
    environment:
      - VPN_IPSEC_PSK=$VPN_IPSEC_PSK
      - VPN_USER=$VPN_USER
      - VPN_PASSWORD=$VPN_PASSWORD
      - VPN_DNS_SRV1=192.168.0.100 # 内网 DNS 服务器
      - VPN_DNS_SRV2=114.114.114.114 # 外网 DNS 服务器
    privileged: true
    ports:
      - 500:500/udp
      - 4500:4500/udp
```
#### 重要提示
Windows 用户 对于 IPsec/L2TP 模式，在首次连接之前需要 修改注册表，以解决 VPN 服务器或客户端与 NAT（比如家用路由器）的兼容问题。

同一个 VPN 账户可以在你的多个设备上使用。但是由于 IPsec/L2TP 的局限性，如果需要同时连接在同一个 NAT（比如家用路由器）后面的多个设备到 VPN 服务器，你必须使用 IKEv2 或者 IPsec/XAuth 模式。

如需添加，修改或者删除 VPN 用户账户，首先更新你的 `env` 文件，然后你必须删除并重新创建 Docker 容器。高级用户可以 绑定挂载 `env` 文件。
### 客户端配置
#### iOS
注： 你也可以使用 IKEv2（推荐）或者 IPsec/L2TP 模式连接。
1. 进入设置 -> 通用 -> VPN。
2. 单击 **添加VPN配置...**。
3. 单击 **类型** 。选择 **IPSec** 并返回。
4. 在 **描述** 字段中输入任意内容。
5. 在 **服务器** 字段中输入`你的 VPN 服务器 IP`。
6. 在 **帐户** 字段中输入`你的 VPN 用户名`。
7. 在 **密码** 字段中输入`你的 VPN 密码`。
7. 保持 **群组名称** 字段空白。
9. 在 **密钥** 字段中输入`你的 VPN IPsec PSK`。
10. 单击右上角的 **完成**。
11. 启用 **VPN** 连接。
VPN 连接成功后，会在通知栏显示图标。最后你可以到 [这里](https://www.ipchicken.com/) 检测你的 IP 地址，应该显示为`你的 VPN 服务器 IP`
#### Windows
1. 右键单击系统托盘中的无线/网络图标。
1.  选择 **打开"网络和 Internet"设置**，然后在打开的页面中单击 网络和共享中心。
1. 单击 **设置新的连接或网络**。
1. 选择 **连接到工作区**，然后单击 **下一步**。
1. 单击 **使用我的Internet连接 (VPN)**。
1. 在 **Internet地址** 字段中输入`你的 VPN 服务器 IP`。
1. 在 **目标名称** 字段中输入任意内容。单击 **创建**。
1. 返回 **网络和共享中心**。单击左侧的 **更改适配器设置**。
1. 右键单击新创建的 **VPN 连接**，并选择 **属性**。
1. 单击 **安全** 选项卡，从 **VPN 类型** 下拉菜单中选择 "使用 IPsec 的第 2 层隧道协议 (L2TP/IPSec)"。
1. 单击 **允许使用这些协议**。选中 "质询握手身份验证协议 (CHAP)" 和 "Microsoft CHAP 版本 2 (MS-CHAP v2)" 复选框。
1. 单击 **高级设置** 按钮。
1. 单击 **使用预共享密钥作身份验证** 并在 **密钥** 字段中输入`你的 VPN IPsec PSK`。
1. 单击 **确定** 关闭 **高级设置**。
1. 单击 **确定** 保存 VPN 连接的详细信息。

注： 在首次连接之前需要修改一次注册表（参见下一节），以解决 VPN 服务器 和/或 客户端与 NAT （比如家用路由器）的兼容问题。

要连接到 VPN：单击系统托盘中的无线/网络图标，选择新的 VPN 连接，然后单击 **连接**。如果出现提示，在登录窗口中输入 `你的 VPN 用户名` 和 `密码` ，并单击 **确定**。最后你可以到 [这里](https://www.ipchicken.com/) 检测你的 IP 地址，应该显示为`你的 VPN 服务器 IP`。

##### Windows 错误 809
> 错误 809：无法建立计算机与 VPN 服务器之间的网络连接，因为远程服务器未响应。这可能是因为未将计算机与远程服务器之间的某种网络设备(如防火墙、NAT、路由器等)配置为允许 VPN 连接。请与管理员或服务提供商联系以确定哪种设备可能产生此问题。

注： 仅当你使用 IPsec/L2TP 模式连接到 VPN 时，才需要进行下面的注册表更改。对于 IKEv2 和 IPsec/XAuth 模式，不需要进行此更改。

要解决此错误，在首次连接之前需要修改一次注册表，以解决 VPN 服务器 和/或 客户端与 NAT （比如家用路由器）的兼容问题。请以管理员身份运行命令提示符并运行以下命令。完成后必须重启计算机。

适用于 Windows Vista, 7, 8.x, 10 和 11
``` shell
REG ADD HKLM\SYSTEM\CurrentControlSet\Services\PolicyAgent /v AssumeUDPEncapsulationContextOnSendRule /t REG_DWORD /d 0x2 /f
```