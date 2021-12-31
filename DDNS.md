 [DDNS](https://github.com/NewFuture/DDNS)  可以自动更新 DNS 解析 到本机 IP 地址,支持 ipv4 和 ipv6 以 本地(内网)IP 和 公网 IP。 代理模式,支持自动创建域名记录。

目前支持：
* [DNSPOD](https://www.dnspod.cn/)
* [阿里 DNS](http://www.alidns.com/)
* [DNS.COM](https://www.dns.com/) (@loftor-git)
* [DNSPOD 国际版](https://www.dnspod.com/)
* [CloudFlare](https://www.cloudflare.com/)  (@tongyifan)
* [HE.net](https://dns.he.net/) (@NN708) (不支持自动创建记录)
* [华为云](https://huaweicloud.com/) (@cybmp3)

#### 部署
``` yaml
# docker-compose.yml
version: "3"
services :
  ddns:
    image: newfuture/ddns
    container_name: ddns
    volumes:
      - $DDNS_CONFIG:/config.json
    restart: unless-stopped
```
#### 快速配置
config.json 配置文件
* 首次运行会自动生成一个模板配置文件
* 推荐使用 vscode 等支持 JsonSchema 的编辑器编辑配置文件

配置方法：

1.  申请 api `token`,填写到对应的 `id` 和 `token` 字段:
    
    - [DNSPOD(国内版)创建 token](https://support.dnspod.cn/Kb/showarticle/tsid/227/)
    - [阿里云 accesskey](https://help.aliyun.com/document_detail/28637.html)
    - [DNS.COM API Key/Secret](https://www.dns.com/member/apiSet)
    - [DNSPOD(国际版)](https://www.dnspod.com/docs/info.html#get-the-user-token)
    - [CloudFlare API Key](https://support.cloudflare.com/hc/en-us/articles/200167836-Where-do-I-find-my-Cloudflare-API-key-)  (除了 `email + API KEY`,也可使用 `Token` 需要列出 Zone 权限)
    - [HE.net DDNS 文档](https://dns.he.net/docs.html)（仅需将设置的密码填入 `token` 字段，`id` 字段可留空）
    - [华为 APIKEY 申请](https://console.huaweicloud.com/iam/)（点左边访问密钥，然后点新增访问密钥）
    - 自定义回调的参数填写方式请查看下方的自定义回调配置说明
2.  修改配置文件,`ipv4`和`ipv6`字段，为待更新的域名,详细参照配置说明

#### 详细配置
配置参数表

| key | type | required | default | description | tips |
| --- | --- | --- | --- | --- | --- |
| id  | string | √   | 无   | api 访问 ID | Cloudflare 为邮箱(使用 Token 时留空)<br>HE.net 可留空 |
| token | string | √   | 无   | api 授权 token | 部分平台叫 secret key ,  **反馈粘贴时删除** |
| dns | string | No  | `"dnspod"` | dns 服务商 | 阿里`alidns`,<br>dns.com 为`dnscom`,<br>DNSPOD 国际版`dnspod_com`,<br>HE.net 为`he`，华为 DNS 为`huaweidns`，<br>自定义回调为`callback` |
| ipv4 | array | No  | `[]` | ipv4 域名列表 | 为`[]`时,不会获取和更新 IPv4 地址 |
| ipv6 | array | No  | `[]` | ipv6 域名列表 | 为`[]`时,不会获取和更新 IPv6 地址 |
| index4 | string\|int\|array | No  | `"default"` | ipv4 获取方式 | 可设置`网卡`,`内网`,`公网`,`正则`等方式 |
| index6 | string\|int\|array | No  | `"default"` | ipv6 获取方式 | 可设置`网卡`,`内网`,`公网`,`正则`等方式 |
| ttl | number | No  | `null` | DNS 解析 TTL 时间 | 不设置采用 DNS 默认策略 |
| proxy | string | No  | 无   | http 代理`;`分割 | 多代理逐个尝试直到成功,`DIRECT`为直连 |
| debug | bool | No  | `false` | 是否开启调试 | 运行异常时,打开调试输出,方便诊断错误 |
| cache | bool | No  | `true` | 是否缓存记录 | 正常情况打开避免频繁更新 |
