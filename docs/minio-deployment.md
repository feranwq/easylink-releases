# 使用 MinIO 和公网 IP 证书部署

旧版部署使用 `compose.minio.yaml` 启动 EasyLink Server、MinIO 和 Nginx。服务端数据库使用 SQLite，文件对象存放在 MinIO；客户端通过 S3 预签名链接直接上传和下载。

```bash
git clone --depth 1 https://github.com/feranwq/easylink-releases.git easylink-server
cd easylink-server
cp .env.minio.example .env
```

编辑 `.env`：设置 EasyLink 管理员和 MinIO 的强随机密码。公网 IP 证书方案还需填写固定公网 IPv4/IPv6 和证书通知邮箱。局域网方案可将 `PUBLIC_IP` 设为服务器的局域网 IPv4 地址。

已有 MinIO 部署继续使用原来的 `.env`、数据目录与证书。首次执行时请在原部署目录运行下列命令，以使用同一个 Compose 项目。

## 公网 IP + Let's Encrypt HTTPS

适用于有固定公网 IP 且可开放 TCP `80`、`443`、`9000` 的服务器，不需要域名。Let's Encrypt IP 证书有效期约 160 小时（约 6 天），需保持自动续期服务运行。端口 `80` 用于 ACME HTTP-01 验证，`443` 提供 API，`9000` 提供 TLS S3 API；MinIO 管理端口 `9001` 不对外开放。

在 `.env` 中填写 `PUBLIC_IP`、`ACME_EMAIL` 和密码，然后执行：

```bash
chmod 600 .env
mkdir -p server-data miniodata certbot/www letsencrypt
docker compose -f compose.minio.yaml --profile certificate-setup up -d easylink-server minio nginx-acme-bootstrap
docker compose -f compose.minio.yaml --profile certificate-setup run --rm certbot-issue
docker compose -f compose.minio.yaml --profile certificate-setup stop nginx-acme-bootstrap
docker compose -f compose.minio.yaml --profile certificate-renewal up -d nginx certbot-renew
docker compose -f compose.minio.yaml ps
docker compose -f compose.minio.yaml logs --tail=100 easylink-server nginx certbot-renew
```

## 更新、管理与备份

之后更新镜像：

```bash
docker compose -f compose.minio.yaml pull
docker compose -f compose.minio.yaml up -d easylink-server minio nginx
docker compose -f compose.minio.yaml logs --tail=100 easylink-server
```

管理页面为 `http(s)://<服务器地址>:<API端口>/admin/api-keys`；仅本机访问也可用 `http://127.0.0.1:5033/admin/api-keys`。Basic 用户名/密码只用于管理页面，客户端 API 必须使用创建时显示的 API Key。MinIO 管理端口 `9001` 不应映射到公网。

EasyLink 数据库及本地历史文件位于 `./server-data`，MinIO 对象位于 `./miniodata`，证书和续期状态位于 `./letsencrypt`；升级或迁移前应停止服务并备份这些目录。

`.env.minio.example` 默认保留当前部署使用的 Bitnami legacy MinIO 镜像以避免隐式换代；该镜像已归档且不再维护。新部署请在确认兼容性后通过 `MINIO_IMAGE` 选择维护中的 S3 兼容镜像。首次从旧版本升级前请完整备份；当前版本的通知频道移除迁移会清理旧通知设备、历史、投递与回执，较早版本也可能包含其他破坏性迁移。APNs/FCM 默认未启用，iOS 远程推送需要另行配置自己的 APNs 凭证。
