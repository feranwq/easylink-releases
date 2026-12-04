# EasyLink

EasyLink 用于个人设备之间同步剪贴板、文件和通知。本仓库发布客户端二进制，并提供个人自部署说明。

## 下载客户端

- [macOS Apple Silicon（M 系列）](https://github.com/feranwq/easylink-releases/releases/latest/download/easylink_macos_arm64.dmg)
- [macOS Intel](https://github.com/feranwq/easylink-releases/releases/latest/download/easylink_macos_x64.dmg)
- [所有版本与实际已发布的平台文件](https://github.com/feranwq/easylink-releases/releases)

打开 DMG 后将 `EasyLink.app` 拖入“应用程序”。客户端需要配置自己部署的服务器地址和 API Key。Windows 安装包由 Windows 构建后发布，以 Release 中实际列出的文件为准。

客户端更新检查使用本仓库的 GitHub 最新稳定 Release。macOS 下载的是 DMG；未集成 Sparkle 的安装包仍需按提示完成安装，不会静默替换应用。GitHub 无法访问时更新检查会失败，但不影响已配置的自建服务器同步。

## Docker Compose 部署服务端

`compose.yaml` 部署 EasyLink Server、MinIO 和 Nginx。服务端数据库使用 SQLite，文件对象存放在 MinIO；客户端通过 S3 预签名链接直接上传和下载。

```bash
git clone --depth 1 https://github.com/feranwq/easylink-releases.git easylink-server
cd easylink-server
cp .env.example .env
```

编辑 `.env`：设置 EasyLink 管理员和 MinIO 的强随机密码。公网 IP 证书方案还需填写固定公网 IPv4/IPv6 和证书通知邮箱。局域网方案可将 `PUBLIC_IP` 设为服务器的局域网 IPv4 地址。

### 方案一：公网 IP + Let's Encrypt HTTPS（推荐）

适用于有固定公网 IP 且可开放 TCP `80`、`443`、`9000` 的服务器，不需要域名。Let's Encrypt IP 证书有效期约 160 小时（约 6 天），需保持自动续期服务运行。端口 `80` 用于 ACME HTTP-01 验证，`443` 提供 API，`9000` 提供 TLS S3 API；MinIO 管理端口 `9001` 不对外开放。

在 `.env` 中填写 `PUBLIC_IP`、`ACME_EMAIL` 和密码，然后执行：

```bash
chmod 600 .env
mkdir -p server-data miniodata certbot/www letsencrypt
docker compose --profile certificate-setup up -d easylink-server minio nginx-acme-bootstrap
docker compose --profile certificate-setup run --rm certbot-issue
docker compose --profile certificate-setup stop nginx-acme-bootstrap
docker compose --profile certificate-renewal up -d nginx certbot-renew
docker compose ps
docker compose logs --tail=100 easylink-server nginx certbot-renew
```

### 方案二：无域名或 443 不可用时使用自签名 HTTPS

HTTPS 不要求域名或固定使用 `443`。下面示例使用 IP 地址作为证书名称，并将 HTTPS API 和 S3 分别发布到 `8443`、`9443`。请确认这两个端口可从客户端访问；也可换成网络允许的端口，并同步修改 `.env`。

先在服务器生成自己的根 CA，并用它签发含服务器 IP SAN 的证书。将 `<服务器IP>` 替换为客户端实际连接的 IPv4 地址：

```bash
mkdir -p tls letsencrypt/live/easylink-ip
openssl req -x509 -newkey rsa:4096 -nodes -days 3650 \
  -keyout tls/rootCA.key -out tls/rootCA.crt \
  -subj "/CN=EasyLink Private Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
openssl req -new -newkey rsa:2048 -nodes \
  -keyout letsencrypt/live/easylink-ip/privkey.pem \
  -out tls/server.csr -subj "/CN=<服务器IP>"
cat > tls/server-ext.cnf <<'EOF'
[server_cert]
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=IP:<服务器IP>
EOF
openssl x509 -req -in tls/server.csr \
  -CA tls/rootCA.crt -CAkey tls/rootCA.key -CAcreateserial \
  -out tls/server.crt -days 365 -sha256 \
  -extfile tls/server-ext.cnf -extensions server_cert
cat tls/server.crt tls/rootCA.crt > letsencrypt/live/easylink-ip/fullchain.pem
chmod 600 tls/rootCA.key letsencrypt/live/easylink-ip/privkey.pem
openssl x509 -in tls/rootCA.crt -noout -fingerprint -sha256
```

将上面 `tls/server-ext.cnf` 中的 `<服务器IP>` 也替换成实际 IP。通过可信渠道将 `tls/rootCA.crt` 安装到需要连接的设备，并用另一可信渠道核对 SHA-256 指纹；**不要**分发或安装 `tls/rootCA.key`。然后在 `.env` 中填写：

```dotenv
HTTP_BIND=127.0.0.1:8080:80
HTTPS_BIND=8443:443
S3_BIND=9443:9000
S3_PUBLIC_BASE_URL=https://<服务器IP>:9443
```

启动服务（此方案不运行 Certbot）：

```bash
chmod 600 .env
mkdir -p server-data miniodata certbot/www
docker compose up -d easylink-server minio nginx
docker compose ps
docker compose logs --tail=100 easylink-server nginx
```

客户端 API 地址为 `https://<服务器IP>:8443`。证书中的 IP SAN 必须与客户端填写的 IP 一致。服务器证书有效期为一年；到期前重新签发并重启 Nginx，根 CA 不需要随服务器证书一起重新安装。

### 方案三：仅限可信局域网的 HTTP

如果客户端和服务器只在可信家庭/办公局域网内使用，且无法部署可信证书，可使用 HTTP。HTTP 不加密 API Key、剪贴板内容和文件传输；**不要**用于公网或不可信 Wi-Fi，也不要把以下端口转发到公网。

编辑 `.env`，将 `<服务器局域网IP>` 替换为固定的局域网 IPv4 地址：

```dotenv
NGINX_CONFIG=nginx/lan-http.conf.template
HTTP_BIND=<服务器局域网IP>:8080:80
HTTPS_BIND=127.0.0.1:8443:443
S3_BIND=<服务器局域网IP>:9000:9000
S3_PUBLIC_BASE_URL=http://<服务器局域网IP>:9000
```

启动服务：

```bash
chmod 600 .env
mkdir -p server-data miniodata certbot/www letsencrypt
docker compose up -d easylink-server minio nginx
docker compose ps
```

客户端服务器地址填写 `http://<服务器局域网IP>:8080`。`8080` 和 `9000` 可改为其他可用端口，但需同时修改对应的 `*_BIND` 和 `S3_PUBLIC_BASE_URL`。示例将明文端口绑定到服务器的局域网 IP，避免监听其他网卡；再用主机防火墙限制为可信局域网设备。

**客户端限制：**当前 Android 客户端允许 HTTP，可使用该方案。当前 iOS 客户端的 `URLSession` 受 App Transport Security（ATS）限制，应用没有配置 HTTP 例外，因此不能使用此 HTTP 方案；iOS 设备请使用受信任的 HTTPS 证书，或使用上面的自签名 HTTPS 并在 iOS 上信任私有根 CA。

## Android 与 iOS 的证书校验

不要让客户端忽略或关闭证书校验。当前 Android 客户端使用 OkHttp 默认 TLS 校验；其网络安全配置允许明文 HTTP，但信任锚仍使用系统 CA。当前 iOS 客户端使用系统 `URLSession` 默认信任评估，没有跳过校验的处理。

- **iOS**：可安装上面生成的 `tls/rootCA.crt`，并在“设置 → 通用 → 关于本机 → 证书信任设置”中启用该根证书的完全信任。证书还必须在 SAN 中匹配服务器 IP。
- **Android**：系统设置安装的用户 CA 不会被当前 Android 客户端默认信任。因此当前版本不能仅靠安装这张 CA 使用该自签名 HTTPS 方案；需要应用增加并发布对私有 CA 的显式信任支持，或把 CA 作为系统证书部署到受控设备。局域网 HTTP 可用于封闭可信网络。
- 自签名 HTTPS 也会影响其他客户端：只有信任该 CA 且验证服务器名称/IP 匹配的客户端才能连接。若客户端没有自定义 CA 支持，请使用受信任证书或可信局域网 HTTP。

平台说明：[Android 网络安全配置](https://developer.android.com/privacy-and-security/security-config) · [Apple 手动安装证书的信任设置](https://support.apple.com/102390) · [Apple App Transport Security](https://developer.apple.com/documentation/security/preventing-insecure-network-connections)

## 更新、管理与备份

之后更新镜像：

```bash
docker compose pull
docker compose up -d easylink-server minio nginx
docker compose logs --tail=100 easylink-server
```

管理页面为 `http(s)://<服务器地址>:<API端口>/admin/api-keys`；仅本机访问也可用 `http://127.0.0.1:5033/admin/api-keys`。Basic 用户名/密码只用于管理页面，客户端 API 必须使用创建时显示的 API Key。MinIO 管理端口 `9001` 不应映射到公网。

EasyLink 数据库及本地历史文件位于 `./server-data`，MinIO 对象位于 `./miniodata`，证书和续期状态位于 `./letsencrypt`；升级或迁移前应停止服务并备份这些目录。自签名方案还应离线备份 `./tls/rootCA.key`，妥善保管私钥。

`.env.example` 默认保留当前部署使用的 Bitnami legacy MinIO 镜像以避免隐式换代；该镜像已归档且不再维护。新部署请在确认兼容性后通过 `MINIO_IMAGE` 选择维护中的 S3 兼容镜像。首次从旧版本升级前请完整备份；当前版本的通知频道移除迁移会清理旧通知设备、历史、投递与回执，较早版本也可能包含其他破坏性迁移。APNs/FCM 默认未启用，iOS 远程推送需要另行配置自己的 APNs 凭证。

## 授权与致谢

EasyLink 基于开源项目 [SyncClipboard](https://github.com/Jeric-X/SyncClipboard) 二次开发。客户端中可查看开源依赖与授权说明；发布文件的版本及平台以各 Release 描述为准。
