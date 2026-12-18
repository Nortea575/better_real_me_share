# 更好的真实生活分享服务

这是 Better Real Me 1.3.0 配套的只读分享服务。它接收插件选定的生活快照，为访客提供匿名只读页面；分享默认关闭。服务版本为 `0.2.0`，使用分享协议 `1`。

访客打开公开页面时，服务会通过插件的在线事件连接请求一次最新快照；多人同时访问会合并为一次请求。没有访客时不会导出或上传快照。插件未连接时，页面仍可显示最近一次保存的数据，并会标明这次访问没有取得新数据。

## 快速开始：Linux 原生安装

需要 Linux `amd64` 或 `arm64` 与 systemd。安装包已包含静态服务程序、SQLite 存储和网页资源，无需安装 Go、Node.js 或数据库服务。

1. 下载并解压服务包。安装器会按当前 CPU 架构选择程序。
2. 首次可先用服务器 IP 和 `18766` 端口完成独立 HTTP 测试，然后以 root 运行：

   ```sh
   sudo env REAL_ME_PUBLIC_URL="http://203.0.113.10:18766/" sh ./install.sh
   ```

   将示例 IP 换成服务器可达地址。安装器默认监听 `0.0.0.0:18766`，仅检查并管理自己的 `real-me-add.service`。程序、数据、服务单元正文位于 `/opt/real_me_add`；systemd 在 `/etc` 下只登记这个服务的链接。安装器不会改动已有网站、反向代理、80/443 端口、防火墙或证书配置。

   ### 使用已有网关隐藏端口

   为域名添加一条独立网关路由，访客 URL 可以是 `http://share.example.com/` 或 `https://share.example.com/`，上游则指向网关可达的服务接口。网关与原生服务在同一主机时可用 `127.0.0.1:18766`；若网关运行在 Docker 容器内，容器自己的 `127.0.0.1` 指向该容器，应改用宿主机网关地址或可达的 Docker bridge 地址。

   例如，若网关可通过 `172.20.0.1` 访问宿主机：

   ```sh
   sudo env \
     REAL_ME_PUBLIC_URL="https://share.example.com/" \
     REAL_ME_LISTEN="172.20.0.1:18766" \
     sh ./install.sh
   ```

   然后在已有网关中单独将该域名转发到 `http://172.20.0.1:18766/`。安装器不会为域名配置路由。

   若由本服务直接提供 HTTPS，访客 URL 需要包含服务端口，例如 `https://share.example.com:18766/`；也可显式将监听地址改到其他可用端口。传入证书文件：

   ```sh
   sudo env \
     REAL_ME_PUBLIC_URL="https://share.example.com:18766/" \
     REAL_ME_TLS_CERT="/path/to/fullchain.pem" \
     REAL_ME_TLS_KEY="/path/to/private-key.pem" \
     sh ./install.sh
   ```

3. 安装器会在终端打印一次性管理员设置链接。私下打开链接并创建管理员密码，链接使用后立即失效。
4. 登录后创建分享连接，将一次性绑定链接粘贴到 Better Real Me 插件的分享设置中。绑定链接 20 分钟内有效；打开链接不会消耗票据。
5. 在插件中选择公开范围并启用分享，再复制管理页面给出的公开链接。服务确认关闭后公开链接返回 404。若网络中断，状态会显示待关闭并持续重试，收到服务确认前旧快照仍可能可见。

安装前如果 `18766` 已被占用，安装器会停止并保留现状。首次安装完成后，数据保存在 `/opt/real_me_add/data`。升级时使用新版本安装包再次运行 `install.sh`；安装器只替换它自己管理的程序和服务单元，然后重启该服务。

服务状态可用以下命令查看：

```sh
sudo systemctl status real-me-add.service
sudo systemctl restart real-me-add.service
```

## Docker Compose（可选）

Compose 使用预编译的静态程序和持久化命名卷。宿主机端口只绑定到回环地址，HTTPS 由你配置的反向代理提供：

```sh
export REAL_ME_PUBLIC_URL="https://share.example.com/"
docker compose up -d --build
docker compose exec share /brm-share setup-link --data-dir /data --public-url "$REAL_ME_PUBLIC_URL"
```

终端会输出一次性管理员设置链接。公开域名的反向代理上游应指向宿主机 `127.0.0.1:18766`。持久数据保存在 `share_data` 卷中。

## 服务命令

手动运行服务时，公开 URL 必须与访客实际使用的协议、主机名和基础路径一致：

```sh
/opt/real_me_add/brm-share serve \
  --data-dir /opt/real_me_add/data \
  --listen 0.0.0.0:18766 \
  --public-url "http://203.0.113.10:18766/"
```

也可设置 `REAL_ME_DATA_DIR`、`REAL_ME_LISTEN`、`REAL_ME_PUBLIC_URL` 环境变量；直接 TLS 服务可额外设置 `REAL_ME_TLS_CERT` 与 `REAL_ME_TLS_KEY`。管理员会话、绑定票据和发布者凭证在数据库中只保存哈希；服务只保留每个连接的最新快照。
