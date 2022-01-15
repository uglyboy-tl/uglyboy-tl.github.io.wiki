#Home Assistant | 智能家居系统搭建指南
## 安装
``` yaml
version: '3'

volumes:
  db:
    driver_opts:
      type: none
      device: ./DB
      o: bind

services:
  homeassistant:
    image: homeassistant/home-assistant
    container_name: homeassistant
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./Config:/config
      - /etc/localtime:/etc/localtime:ro
    privileged: true
    network_mode: host
    depends_on:
      - db

  db:
    image: timescale/timescaledb:latest-pg12
    container_name: db
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
      - POSTGRES_USER=uglyboy
      - POSTGRES_PASSWORD=zudhr4ed
      - POSTGRES_DB=HomeAssistant
    volumes:
      - db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U uglyboy -d HomeAssistant"]
      interval: 10s
      timeout: 5s
      retries: 5
    ports:
      - 5432:5432
```

在 HomeAsstant 的配置文件 `Config/configuration.yaml` 中需要添加：
``` yaml
recorder:
  db_url: postgresql://uglyboy:zudhr4ed@localhost:5432/HomeAssistant
```