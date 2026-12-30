```bash
#liu'm
bash <(curl -L -s check.unlock.media)
```

# 3x-ui 部署与 HTTPS 证书

本文记录当前服务器上已经完成的配置。服务器使用 CentOS Stream 8，文中的 `YOUR_SERVER_IP` 是公网 IP 占位符，使用时替换为自己的服务器地址。3x-ui 通过 Docker 运行，容器名为 `3x-ui`。项目目录位于 `/home/3x-ui`。

## 1. 当前 3x-ui 部署

服务器上的目录和挂载如下：

| 服务器路径 | 容器路径 | 用途 |
| --- | --- | --- |
| `/home/3x-ui/docker-compose.yml` | — | Docker Compose 配置 |
| `/home/3x-ui/db` | `/etc/x-ui` | 面板数据库 |
| `/home/3x-ui/cert` | `/root/cert` | 面板证书目录 |

> 这份记录开始时 3x-ui 已经安装运行，原始安装命令和 Compose 文件具体内容未记录。下列命令用于检查和管理现有部署。

```bash
cd /home/3x-ui
docker compose ps
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
docker inspect 3x-ui --format '{{range .Mounts}}{{println .Source " -> " .Destination}}{{end}}'
```

查看面板端口、路径和证书路径：

```bash
docker exec 3x-ui /app/x-ui setting -show true | grep -E '^(port|webBasePath):'
docker exec 3x-ui /app/x-ui setting -getCert true
```

目前面板端口为 `2053`，路径为 `/`。服务器还在使用 Xray 的 TCP 443 端口。检查监听端口可执行：

```bash
ss -lntp
ss -lnup
```

## 2. 公网 IP 证书

Let’s Encrypt 支持公网 IP 的 `shortlived` 证书，有效期约 6 天。这里通过 Certbot Docker 镜像的 standalone 模式验证公网 IP。签发及续期时，公网 TCP 80 必须能访问，并且本机 TCP 80 未被其他服务占用。

```bash
ss -lntp '( sport = :80 )'
```

先申请测试证书。按提示输入邮箱、同意服务条款：

```bash
mkdir -p /home/3x-ui/letsencrypt-test

docker run --rm -it \
  -p 80:80 \
  -v /home/3x-ui/letsencrypt-test:/etc/letsencrypt:Z \
  certbot/certbot:v5.12.1 \
  certonly --staging --standalone \
  --preferred-profile shortlived \
  --ip-address YOUR_SERVER_IP
```

测试通过后申请正式证书：

```bash
mkdir -p /home/3x-ui/letsencrypt

docker run --rm -it \
  -p 80:80 \
  -v /home/3x-ui/letsencrypt:/etc/letsencrypt:Z \
  certbot/certbot:v5.12.1 \
  certonly --standalone \
  --preferred-profile shortlived \
  --ip-address YOUR_SERVER_IP
```

正式证书在服务器的 `/home/3x-ui/letsencrypt/live/YOUR_SERVER_IP/`，其中 `fullchain.pem` 是证书链，`privkey.pem` 是私钥。测试证书和正式证书使用不同目录。续期时保留完整的 `letsencrypt` 目录，避免丢失账户和续期配置。

## 3. 配置 3x-ui 使用证书

将正式证书复制到面板已经挂载的目录：

```bash
install -d -m 0700 /home/3x-ui/cert/panel
install -m 0644 /home/3x-ui/letsencrypt/live/YOUR_SERVER_IP/fullchain.pem /home/3x-ui/cert/panel/fullchain.pem
install -m 0600 /home/3x-ui/letsencrypt/live/YOUR_SERVER_IP/privkey.pem /home/3x-ui/cert/panel/privkey.pem
```

检查证书的签发机构、有效期和 IP，确认包含 `IP Address:YOUR_SERVER_IP`：

```bash
openssl x509 -in /home/3x-ui/cert/panel/fullchain.pem -noout -issuer -dates -ext subjectAltName
```

确认容器可读取文件，写入证书路径并重启容器：

```bash
docker exec 3x-ui sh -c 'test -r /root/cert/panel/fullchain.pem && test -r /root/cert/panel/privkey.pem && echo "证书文件可读取"'

docker exec 3x-ui /app/x-ui cert \
  -webCert /root/cert/panel/fullchain.pem \
  -webCertKey /root/cert/panel/privkey.pem

docker restart 3x-ui
```

面板地址为 `https://YOUR_SERVER_IP:2053/`。重启期间面板和 Xray 连接可能短暂中断。

## 4. 模拟续期

```bash
docker run --rm \
  -p 80:80 \
  -v /home/3x-ui/letsencrypt:/etc/letsencrypt:Z \
  certbot/certbot:v5.12.1 \
  renew --cert-name YOUR_SERVER_IP --dry-run
```

此前测试输出 `all simulated renewals succeeded`。模拟续期使用测试环境，不会替换正式证书。

## 5. 自动续期脚本

脚本位于 `/home/3x-ui/renew-panel-cert.sh`。Certbot 检查是否需要续期。如果证书或私钥变化，脚本复制新文件并重启 3x-ui。`.restart-pending` 用于在部署失败后让下次执行重试。

```bash
cat > /home/3x-ui/renew-panel-cert.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LE_DIR=/home/3x-ui/letsencrypt
PANEL_DIR=/home/3x-ui/cert/panel
LIVE_DIR="$LE_DIR/live/YOUR_SERVER_IP"
PENDING="$PANEL_DIR/.restart-pending"

exec 9>/run/lock/3x-ui-cert-renew.lock
flock -n 9 || exit 0

echo "$(date '+%F %T') 开始检查证书续期"

docker run --rm \
  -p 80:80 \
  -v "$LE_DIR:/etc/letsencrypt:Z" \
  certbot/certbot:v5.12.1 \
  renew --cert-name YOUR_SERVER_IP

test -r "$LIVE_DIR/fullchain.pem"
test -r "$LIVE_DIR/privkey.pem"

if cmp -s "$LIVE_DIR/fullchain.pem" "$PANEL_DIR/fullchain.pem" \
  && cmp -s "$LIVE_DIR/privkey.pem" "$PANEL_DIR/privkey.pem" \
  && [ ! -e "$PENDING" ]; then
  echo "面板证书已是最新，无需重启"
  exit 0
fi

touch "$PENDING"
install -m 0644 "$LIVE_DIR/fullchain.pem" "$PANEL_DIR/fullchain.pem"
install -m 0600 "$LIVE_DIR/privkey.pem" "$PANEL_DIR/privkey.pem"

docker restart 3x-ui
rm -f "$PENDING"
echo "面板证书已更新，3x-ui 已重启"
EOF

chmod 700 /home/3x-ui/renew-panel-cert.sh
```

手动执行检查：

```bash
/bin/bash /home/3x-ui/renew-panel-cert.sh
```

## 6. systemd 定时器

每天服务器时间 00:00 和 12:00 检查一次。服务器关机错过计划时，`Persistent=true` 会在定时器再次启动后补执行。

```bash
cat > /etc/systemd/system/3x-ui-cert-renew.service <<'EOF'
[Unit]
Description=Renew certificate for 3x-ui panel
After=docker.service network-online.target
Wants=network-online.target
Requires=docker.service

[Service]
Type=oneshot
ExecStart=/bin/bash /home/3x-ui/renew-panel-cert.sh
EOF
```

```bash
cat > /etc/systemd/system/3x-ui-cert-renew.timer <<'EOF'
[Unit]
Description=Check 3x-ui certificate renewal twice daily

[Timer]
OnCalendar=*-*-* 00,12:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now 3x-ui-cert-renew.timer
systemctl start 3x-ui-cert-renew.service
```

检查定时器、服务状态和日志：

```bash
systemctl status 3x-ui-cert-renew.timer --no-pager
systemctl status 3x-ui-cert-renew.service --no-pager
journalctl -u 3x-ui-cert-renew.service -n 30 --no-pager
```

定时器显示 `active (waiting)` 表示已启用。一次性服务执行完显示 `inactive (dead)` 且退出码为 `0/SUCCESS` 属正常。最初直接执行脚本时曾出现 `203/EXEC`，使用上述 `ExecStart=/bin/bash ...` 后执行成功。

## 7. 本次验证结果

- 正式证书的签发机构显示为 Let’s Encrypt，证书包含 `YOUR_SERVER_IP`，面板 HTTPS 登录页已正常打开。
- Certbot 模拟续期通过。systemd 定时器已启用，手动触发服务成功，日志显示当前面板证书无需更新。
- 实际正式续期后的复制和重启还需在首次续期时观察日志及面板证书有效期。
- 脚本每次运行都会通过 Docker 绑定 TCP 80，若其他程序占用该端口，检查和续期会失败。

参考资料：[Let’s Encrypt IP 证书](https://letsencrypt.org/2026/03/11/shorter-certs-certbot)、[3x-ui 证书配置](https://github.com/MHSanaei/3x-ui/blob/main/docs/content/docs/en/config/ssl-certificates.mdx)、[systemd 定时器](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)。

## 8. 配置代理节点和 Clash 订阅

当前 3x-ui 已有一个 VLESS + TCP + REALITY 入站，使用 TCP 443，并配置了一个客户端。美国服务器对应一个节点；客户端名称可以用于区分节点，例如 `🇺🇸 美国 01 | 自建`。不要仅凭节点名称判断实际出口地区。一个服务器上的多个入站通常仍使用同一个公网出口 IP。

### 8.1 启用订阅服务

在 3x-ui 的 **面板设置 → 订阅设置**中：

1. 打开**启用订阅服务**和 **Clash / Mihomo 订阅**。
2. 监听端口使用 `2096`。监听 IP 留空表示监听所有 IP；需确保 TCP 2096 在服务器及云平台防火墙中可访问。
3. 在订阅设置的**证书**标签中填写容器内路径：
   - 公钥路径：`/root/cert/panel/fullchain.pem`
   - 私钥路径：`/root/cert/panel/privkey.pem`
4. 保存后点击**重启面板**。面板和已有代理连接可能短暂中断。

订阅服务和面板共用第 3 节配置的证书文件。第 5 节的续期脚本在证书变化时复制文件并重启容器，因此订阅服务也会重新加载证书；首次正式续期仍需检查实际结果。

在服务器上检查订阅端口提供的证书：

```bash
openssl s_client -connect 127.0.0.1:2096 \
  </dev/null 2>/dev/null |
  openssl x509 -noout -issuer -dates -ext subjectAltName
```

此前输出显示 Let's Encrypt 签发且 SAN 包含服务器公网 IP。还需从客户端网络访问订阅地址，以确认公网连通。浏览器访问可能显示订阅信息页，Clash 客户端访问则获取配置。

### 8.2 获取订阅并导入 Clash Verge

1. 在 3x-ui **客户端**页面，点击对应客户端的**信息**图标。
2. 在“订阅信息”中复制 **CLASH / Clash / Mihomo** 订阅链接。链接应使用 HTTPS，端口为 `2096`。
3. 在 Clash Verge 的**订阅**页面粘贴链接并导入，选择该订阅；以后在面板更改配置后，在 Clash Verge 更新订阅。
4. 在**代理组 → 节点选择**中选中美国服务器节点，测试节点并确认有响应。

订阅链接、订阅 ID、二维码、UUID、节点配置和证书私钥属于敏感信息，不要公开或放进笔记。此前排查截图曾展示订阅链接和 UUID；建议在方便重新导入客户端时重新生成订阅 ID 和 UUID，并使用新的订阅链接。更换后旧链接或旧节点凭据会失效，已有设备需要更新配置。

如果订阅返回 404，先确认订阅服务和 Clash / Mihomo 订阅已启用，设置已保存且面板已重启，再从客户端信息页重新复制链接。不要把完整链接发给他人排查。

## 9. 配置一个规则分流策略组

在 **面板设置 → 订阅设置 → Clash / Mihomo** 中打开**启用路由**，在“全局路由规则”中填写：

```yaml
proxy-groups:
  - name: 节点选择
    type: select
    include-all: true

rules:
  - DOMAIN-SUFFIX,local,DIRECT
  - DOMAIN-SUFFIX,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,节点选择
```

保存并重启面板，然后在 Clash Verge 更新订阅。`include-all: true` 将这份订阅中包含的节点加入“节点选择”；如果节点名称变更或更新后选择发生变化，需要重新确认选中的节点。内置 `DIRECT` 表示直连，不需要创建一个单独的直连节点或策略组。

规则由上到下匹配：`.local` 和 `.cn` 域名直连；GeoIP 识别为中国大陆的 IP 直连；其他流量交给“节点选择”中的节点。`GEOIP` 依赖客户端地理 IP 数据，域名解析和数据准确性会影响结果：不是所有国内网站都是 `.cn`，也不能保证所有国内流量都被准确识别。

目前是基础规则，之前其他订阅中的 514 条规则**尚未迁移**。可先在 Clash Verge 的连接记录中检查常用网站的命中规则和出口；若有误判，再添加针对性规则。旧规则含有特定域名和 IP 的例外，不宜未经检查直接复制。

## 10. Clash Verge 三种模式和后续扩展

- **规则**：客户端按订阅下发的规则分流，命中 `DIRECT` 的流量直连，其他流量按规则选择节点。
- **全局**：进入 Clash 的流量走全局策略中选定的出口；需检查全局策略实际选中了哪个节点。
- **直连**：进入 Clash 的流量直接访问，不经过服务器。

模式由客户端切换，无需为三种模式创建三个服务器入站。是否所有应用流量都进入 Clash，还取决于系统代理、TUN 和应用自身的网络设置。修改订阅规则只影响获取并应用了更新配置的客户端。

以后新增日本服务器时，可在对应服务器配置节点，再将该节点加入当前客户端使用的同一份订阅；仅创建服务器不会自动加入订阅。更新 Clash Verge 订阅后，“节点选择”即可手动切换美国、日本节点。当前只有一个美国节点，无需为自动选择或故障转移额外创建策略组。

## 11. 本次代理配置验证

- 订阅服务的 HTTPS 证书在服务器本机验证包含公网 IP；客户端浏览器已能打开订阅信息页。
- Clash Verge 已导入自建订阅，“节点选择”中显示美国服务器节点，节点测速有响应；3x-ui 客户端页面显示在线并出现流量。
- 截图不能证明所有网站的分流均符合预期；需要在连接记录中分别检查国内和海外网站，并在规则、全局、直连模式下按需测试。
