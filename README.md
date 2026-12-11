# EasyLink

EasyLink 用于个人设备之间同步剪贴板、文件和通知。本仓库发布客户端二进制，并提供个人自部署说明。

## 下载客户端

- [macOS Apple Silicon（M 系列）](https://github.com/feranwq/easylink-releases/releases/latest/download/easylink_macos_arm64.dmg)
- [macOS Intel](https://github.com/feranwq/easylink-releases/releases/latest/download/easylink_macos_x64.dmg)
- [所有版本与实际已发布的平台文件](https://github.com/feranwq/easylink-releases/releases)

打开 DMG 后将 `EasyLink.app` 拖入“应用程序”。客户端需要配置自己部署的服务器地址和 API Key。Windows 安装包由 Windows 构建后发布，以 Release 中实际列出的文件为准。

客户端更新检查使用本仓库的 GitHub 最新稳定 Release。macOS 下载的是 DMG；未集成 Sparkle 的安装包仍需按提示完成安装，不会静默替换应用。GitHub 无法访问时更新检查会失败，但不影响已配置的自建服务器同步。

## Docker Compose 部署服务端

默认使用 **IP 自签名 HTTPS + 本地文件存储**。准备 Docker、Docker Compose 和 OpenSSL，再选一个客户端能访问的服务器 IPv4 地址。对外使用 TCP `8443`，无需域名或开放主机的 `80`、`443`。SQLite 数据库和文件都保存在 `./server-data`。

### 1. 配置管理员和 API Key

首次部署时执行以下命令，生成管理密码和客户端可以直接使用的 API Key。

```bash
git clone --depth 1 https://github.com/feranwq/easylink-releases.git easylink-server
cd easylink-server
umask 077
{
  printf 'EASYLINK_ADMIN_USERNAME=admin\n'
  printf 'EASYLINK_ADMIN_PASSWORD=%s\n' "$(openssl rand -hex 24)"
  printf 'EASYLINK_ADMIN_API_KEY=sk-%s\n' "$(openssl rand -hex 32)"
} > .env
```

也可复制 [`.env.example`](.env.example) 后自行填写。将已有的 `sk-` 开头的密钥写入 `EASYLINK_ADMIN_API_KEY` 即可指定管理员数据空间的同步密钥。留空时可登录 `/admin/api-keys`，使用管理账号和密码创建客户端密钥。管理页面始终使用账号和密码登录。

### 2. 生成证书并启动

把示例地址换成客户端实际访问的 IPv4 地址。证书有效期为一年。IP 变更或证书到期前，重新生成证书并执行 `docker compose restart nginx`。

```bash
server_ip=192.168.1.20
umask 077
mkdir -p tls server-data
openssl req -x509 -newkey rsa:2048 -sha256 -nodes -days 365 \
  -subj "/CN=$server_ip" -addext "subjectAltName=IP:$server_ip" \
  -keyout tls/server.key -out tls/server.crt
docker compose up -d
docker compose ps
```

如果 `8443` 不可用，在 `.env` 中加上 `EASYLINK_HTTPS_BIND=10443:443`，再按实际端口配置客户端。

### 3. 连接客户端

在客户端填入 `https://192.168.1.20:8443`（换成实际 IP 和端口），以及 `.env` 里的 `EASYLINK_ADMIN_API_KEY`。macOS、Android `1.0.25` 和 iOS `1.0.4`（TestFlight）支持在服务器设置里开启「忽略 HTTPS 证书错误」。自签名方案可以直接使用此开关，无需安装证书。开启后 TLS 仍加密传输，但客户端无法验证服务器身份，主动中间人可以冒充服务器。在不可信网络上请使用受信任的 HTTPS 证书。

客户端的 API 地址也可用于打开管理页，例如 `https://192.168.1.20:8443/admin/api-keys`。在服务器上可访问 `http://127.0.0.1:5033/admin/api-keys`。

### 可选：可信局域网 HTTP

将实际局域网 IPv4 地址写入 `.env`，例如 `LAN_IP=192.168.1.20`。这个方式需要 Docker Compose 2.24.4 或更新版本，可跳过生成证书的步骤。

```bash
docker compose -f compose.yaml -f compose.http.yaml up -d
docker compose -f compose.yaml -f compose.http.yaml ps
```

客户端填入 `http://192.168.1.20:8080` 和同一个 API Key。iOS 如提示访问本地网络，请允许。HTTP 会明文传输密钥、剪贴板和文件，仅在可信局域网使用。可用 `EASYLINK_HTTP_PORT` 变更主机端口。后续操作继续传入同一组 `-f` 参数。

### 更新与备份

```bash
docker compose pull
docker compose up -d
docker compose logs --tail=100 easylink-server
```

修改或删除 `.env` 中的 `EASYLINK_ADMIN_API_KEY` 后，运行 `docker compose up -d` 重新应用配置。该密钥由环境变量管理。在管理页创建的其他密钥可独立使用和撤销。

备份时先停止容器，再保存 `./server-data`、`./tls` 与 `.env`，并妥善保管其中的密钥。iOS 远程通知使用 EasyLink 服务端内置的 Production APNs 凭据，Compose 默认开启原生通知模块，不需要自行配置 APNs `.p8`；可通过 `AppSettings__NativeNotification__Enabled` 关闭。该凭据仅适用于 App Store/TestFlight 的 Production 推送，Xcode 开发版 Sandbox token 不适用。Android FCM 仍需按需单独配置 Firebase 凭据。

**已有 MinIO 部署请继续使用 [MinIO 部署说明](docs/minio-deployment.md)。** 切换到默认 Compose 不会迁移旧文件。需要 S3 直传的多文件组合上传也应继续使用 MinIO。

## 授权与致谢

EasyLink 基于开源项目 [SyncClipboard](https://github.com/Jeric-X/SyncClipboard) 二次开发。客户端中可查看开源依赖与授权说明；发布文件的版本及平台以各 Release 描述为准。
