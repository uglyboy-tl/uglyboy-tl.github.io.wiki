# 青龙面板
[青龙](https://github.com/whyour/qinglong),支持python3、javaScript、shell、typescript 的定时任务管理面板（A timed task management panel that supports typescript, javaScript, python3, and shell.）。

## Docker 部署：
``` yml
version: "3"

services :
  qinglong:
    image: whyour/qinglong
    container_name: qinglong
    environment:
      - UID=1000
      - GID=1000
      - ENABLE_HANGUP=true
      - ENABLE_WEB_PANEL=true
    volumes:
      - $QL_CONFIG/config:/ql/config
      - $QL_CONFIG/log:/ql/log
      - $QL_CONFIG/db:/ql/db
      - $QL_CONFIG/scripts:/ql/scripts
      - $QL_CONFIG/repo:/ql/repo
      - $QL_CONFIG/raw:/ql/raw
    ports:
      - 5700:5700
    restart: unless-stopped
```

## 重要的拉库命令：
wskey 转换库
```
ql repo https://github.com/Zy143L/wskey.git "wskey"
```
资产管理库
```
ql repo https://github.com/ccwav/QLScript2.git "jd_" "NoUsed" "ql|sendNotify|utils|USER_AGENTS|jdCookie|JS_USER_AGENTS"
```

以及已经无法正常使用的 JDJB 库：
```
ql repo https://github.com/nanmutou/JDJB.git "jd_|jx_|jdCookie" "activity|backUp" "^jd[^_]|USER|utils|function|sign|sendNotify|ql|JDJR
```

## 环境变量
JD_WSCK:pin=uglynpc;wskey=AAJhzD7rAECufayxA7N6Ly8fbWa13G_sQvXaiXKmMYxyqhaGQ-W2oUNzogB9inX3kIHrV6HIzsqw_10xF0jEkCJmxpdQKqf_;
JD_WSCK:pin=musiclyrics;wskey=AAJg75N_AED-9Fn2I05yl_emXJ1Oe6O1aPTfaYs6qLAohGOcV42_OehTxmBJz7-hhU744jCKw1dFo3BCDVHAx9VrN2SqA8-v;