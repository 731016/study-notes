---
title: VPN搭建
createTime: 2026/12/28 17:08:07
permalink: /notes/知识库/vpn-搭建/
---
```bash
#liu'm
bash <(curl -L -s check.unlock.media)
```

# 3x-ui 部署与 HTTPS 证书

本文记录当前服务器上已经完成的配置。服务器使用 CentOS Stream 8，文中的 `YOUR_SERVER_IP` 是公网 IP 占位符，使用时替换为自己的服务器地址。3x-ui 通过 Docker 运行，容器名为 `3x-ui`。项目目录位于 `/home/3x-ui`。

## 1. 安装与管理 3x-ui

### 1.1 安装 Docker 和 Compose

本次服务器是 CentOS Stream 8、x86_64，已使用 root 登录。以下记录本次采用的 Docker 仓库安装方式；如果 Docker 已经安装，可以跳到版本检查。CentOS Stream 8 已结束维护，仓库和软件包的后续可用性需按实际环境确认；Docker 的 RHEL 安装说明不能视为对 CentOS Stream 8 的长期支持承诺。

先检查依赖是否可以解析。`--assumeno` 仅预览，不会安装：

```bash
dnf --assumeno \
  --repofrompath=wg-docker,https://download.docker.com/linux/rhel/8/x86_64/stable \
  install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

确认没有包冲突且软件包来源可信后，执行安装，按提示检查并接受 Docker 软件源的 GPG 密钥：

```bash
dnf --repofrompath=wg-docker,https://download.docker.com/linux/rhel/8/x86_64/stable \
  install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

该命令通过临时仓库安装，不会自动配置后续更新所需的永久仓库。存在旧 Docker 或 Podman 包时，先检查冲突，不要直接删除已有容器和数据。启动 Docker 并检查：

```bash
systemctl enable --now docker
systemctl is-active docker
docker version --format '{{.Server.Version}}'
docker compose version
```

### 1.2 创建 3x-ui Compose 配置

> 下面是根据官方 Docker 用法整理的**新服务器安装示例**，并非已运行服务器原始 Compose 文件的逐字记录。当前服务器已有 `/home/3x-ui/docker-compose.yml` 和数据，不要覆盖或对现有数据库执行重装。安装前先检查端口占用以及云平台和主机防火墙。

```bash
mkdir -p /home/3x-ui/db /home/3x-ui/cert
cd /home/3x-ui
```

确认没有已有配置，再创建 `docker-compose.yml`。以下命令启用防覆盖，文件已存在时会报错并保留原文件：

```bash
(
  set -o noclobber
  cat > /home/3x-ui/docker-compose.yml <<'EOF'
services:
  3x-ui:
    image: ghcr.io/mhsanaei/3x-ui:latest
    container_name: 3x-ui
    network_mode: host
    restart: unless-stopped
    environment:
      XRAY_VMESS_AEAD_FORCED: "false"
      XUI_ENABLE_FAIL2BAN: "false"
      XUI_PORT: "2053"
    volumes:
      - ./db:/etc/x-ui:Z
      - ./cert:/root/cert:Z
EOF
)
```

`network_mode: host` 让容器直接使用宿主机网络，面板、订阅和入站所监听的端口可能对公网可达；需要用防火墙限制访问。`:Z` 用于 SELinux 私有标记，适合此示例中的独立挂载目录。示例关闭容器内 Fail2ban；若需要使用其 IP 限制，需按官方说明配置必要权限。`latest` 是浮动标签，更新可能改变版本，生产环境可选择经过验证的固定版本。

检查配置并启动：

```bash
cd /home/3x-ui
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

容器启动后可在服务器本机查看日志，确认监听地址及初始化信息：

```bash
docker logs --tail 100 3x-ui
```

初始化方式可能随版本变化，以实际页面、日志及官方说明为准；日志可能包含敏感信息，不要直接公开。首次配置 HTTPS 前，建议限制公网对面板端口的访问，在自己电脑上通过 SSH 隧道访问。Windows PowerShell 或命令提示符执行：

```powershell
ssh -N -L 127.0.0.1:12053:127.0.0.1:2053 root@YOUR_SERVER_IP
```

保持该窗口运行，在同一台电脑打开 `http://127.0.0.1:12053/`。按实际提示完成初始化，设置独立强密码；证书配置见第 2、3 节。`YOUR_SERVER_IP` 换成实际公网 IP，SSH 用户名或端口不同则相应调整。不要将尚未配置 HTTPS 的管理面板直接暴露给公网。

### 1.3 当前部署和日常管理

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

重启 Docker 或 3x-ui：

```bash
systemctl restart docker
docker restart 3x-ui
```

重启 Docker 会影响该服务器上的其他 Docker 容器；只需重启面板时使用第二条。原有容器是否跟随 Docker 启动取决于实际重启策略，可用 `docker inspect 3x-ui --format '{{.HostConfig.RestartPolicy.Name}}'` 检查。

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

## 9. 配置 Clash / Mihomo 单节点分流

[下载完整规则 3x-ui-single-node.yaml](/3x-ui-single-node.yaml)（仓库路径 `docs/.vuepress/public/3x-ui-single-node.yaml`）。文件包含 **1 个策略组、6,756 条规则**，只提供 `proxy-groups` 和 `rules`。节点由 3x-ui 按客户端生成，当前订阅只下发一个美国节点。文件不含节点凭据、订阅链接、DNS 或监听端口配置。

### 9.1 导入完整规则

1. 用文本编辑器打开 YAML，复制从 `proxy-groups:` 到最后一行 `- MATCH,节点选择` 的全部内容。
2. 在 3x-ui v3.13.0 的 **面板设置 → 订阅设置 → Clash / Mihomo** 中打开**启用路由**。先备份原有规则，再替换**全局路由规则**的全部内容。「订阅格式」页用于配置订阅地址和客户端识别。
3. 保存并重启面板，已有连接可能短暂中断。在 Clash Verge 中更新原订阅，选择**规则**模式，确认「节点选择」下只有预期的美国节点。无需将规则文件另行导入为订阅。

`include-all: true` 会把订阅下发的所有节点加入「节点选择」。如果以后新增节点，组内数量可能变化。`DIRECT` 是内置直连出口。

### 9.2 验证分流

规则按顺序匹配，先命中的规则生效。打开 Clash Verge 的**连接**或**日志**，访问以下站点并核对目标域名和出口。

| 测试对象 | 典型域名 | 预期出口 |
| --- | --- | --- |
| X 页面、图片和视频 | `x.com`、`pbs.twimg.com`、`video.twimg.com` | 节点选择 → 美国 |
| ChatGPT、Codex | `chatgpt.com`、`openai.com`、`oaistatic.com`、`oaiusercontent.com` | 节点选择 → 美国 |
| Netflix 页面和视频 | `netflix.com`、`nflxvideo.net`、`nflximg.net` | 节点选择 → 美国 |
| Apple、哔哩哔哩、Steam 商店 | `apple.com`、`bilibili.com`、`steampowered.com` | DIRECT |

文件末尾依次用 `DOMAIN-SUFFIX,cn,DIRECT`、`GEOSITE,cn,DIRECT` 和 `GEOIP,CN,DIRECT` 处理此前未命中的国内流量，最后用 `MATCH,节点选择` 兜底。`GEOSITE` 和 `GEOIP` 依赖客户端的地理数据。已移除本机、局域网地址和路由器管理域名的专用直连规则，访问内网时需留意客户端的代理绕过设置。

## 10. Clash Verge 三种模式和后续扩展

- **规则**：客户端按订阅下发的规则分流，命中 `DIRECT` 的流量直连，其他流量按规则选择节点。
- **全局**：进入 Clash 的流量走全局策略中选定的出口；需检查全局策略实际选中了哪个节点。
- **直连**：进入 Clash 的流量直接访问，不经过服务器。

模式由客户端切换，无需为三种模式创建三个服务器入站。是否所有应用流量都进入 Clash，还取决于系统代理、TUN 和应用自身的网络设置。修改订阅规则只影响获取并应用了更新配置的客户端。

以后新增日本服务器时，可在对应服务器配置节点，再将该节点加入当前客户端使用的同一份订阅；仅创建服务器不会自动加入订阅。更新 Clash Verge 订阅后，“节点选择”即可手动切换美国、日本节点。当前只有一个美国节点，无需为自动选择或故障转移额外创建策略组。

## 11. 本次代理配置验证

- 订阅服务的 HTTPS 证书在服务器本机验证包含公网 IP；客户端浏览器已能打开订阅信息页。
- Clash Verge 已导入自建订阅，“节点选择”中显示美国服务器节点，节点测速有响应；3x-ui 客户端页面显示在线并出现流量。
- Clash 日志确认 X 视频和 Netflix 测速流量均经过同一美国节点。若分流正确但视频仍缓冲，按第 14 节对比吞吐量并检查 TCP 拥塞控制。

## 12. 将 3x-ui 备份到 Windows

在旧服务器的 3x-ui 面板打开 **系统状态 → 备份／恢复**，下载 SQLite 数据库备份，保存到 Windows 的 `E:\3x-ui-backup`。保留下载时的带日期文件名，方便区分不同批次。数据库备份包含入站、客户端、面板设置和订阅规则。记下旧面板显示的 3x-ui 版本，便于在新服务器上使用相同版本恢复。

在 Windows 打开**命令提示符（CMD）**，逐条执行以下命令。将第一行的旧服务器 IP 占位符替换为实际地址。示例使用 root 和 SSH 默认端口 22，若服务器使用其他端口，在每条 `scp` 命令中加上 `-P 实际端口`。

```cmd
set "OLD_SERVER_IP=替换为旧服务器公网IP"
set "BACKUP_DIR=E:\3x-ui-backup"
if not exist "%BACKUP_DIR%" mkdir "%BACKUP_DIR%"

scp root@%OLD_SERVER_IP%:/home/3x-ui/docker-compose.yml "%BACKUP_DIR%"
scp root@%OLD_SERVER_IP%:/home/3x-ui/renew-panel-cert.sh "%BACKUP_DIR%"
scp root@%OLD_SERVER_IP%:/etc/systemd/system/3x-ui-cert-renew.service "%BACKUP_DIR%"
scp root@%OLD_SERVER_IP%:/etc/systemd/system/3x-ui-cert-renew.timer "%BACKUP_DIR%"

dir "%BACKUP_DIR%"
```

目录中应有一个从面板下载的 `.db` 文件，以及上面复制的四个部署文件。Windows 装有 Python 时，可在 CMD 中运行以下命令，以只读方式检查数据库。将文件名替换为实际下载的名称，正常输出为 `ok`。

```cmd
set "DB_FILE=替换为实际备份文件名.db"
python -c "import pathlib,sqlite3,sys; db=pathlib.Path(sys.argv[1]).resolve(); print(sqlite3.connect(db.as_uri()+'?mode=ro&immutable=1',uri=True).execute('PRAGMA integrity_check').fetchone()[0])" "%BACKUP_DIR%\%DB_FILE%"
```

本次已确认五个文件都已保存到 Windows，数据库约 480 KB，SQLite 完整性检查通过。数据库含客户端凭据和 REALITY 私钥，应保存在私人目录。旧服务器到期前如有配置变更，再下载一份最新数据库。

## 13. 换服务器后恢复 3x-ui

### 13.1 上传部署文件并启动新面板

在新服务器安装 Docker 和 Compose，参考第 1 节。再在 Windows CMD 中将四个部署文件上传到新服务器的 `/root/`。将第一行改为**新服务器公网 IP**。

```cmd
set "NEW_SERVER_IP=替换为新服务器公网IP"
set "BACKUP_DIR=E:\3x-ui-backup"

scp "%BACKUP_DIR%\docker-compose.yml" root@%NEW_SERVER_IP%:/root/
scp "%BACKUP_DIR%\renew-panel-cert.sh" root@%NEW_SERVER_IP%:/root/
scp "%BACKUP_DIR%\3x-ui-cert-renew.service" root@%NEW_SERVER_IP%:/root/
scp "%BACKUP_DIR%\3x-ui-cert-renew.timer" root@%NEW_SERVER_IP%:/root/
```

在**新服务器的 SSH 终端**执行以下命令。此示例用于全新部署。若目标已有 Compose 配置或面板数据，先备份目标并核对配置再导入。

```bash
mkdir -p /home/3x-ui/db /home/3x-ui/cert
cp -i /root/docker-compose.yml /home/3x-ui/docker-compose.yml
cd /home/3x-ui
```

查看 Compose 中的镜像标签。如果原来用的是 `:latest`，恢复时优先改为旧面板对应的固定镜像版本，再检查配置并启动。

```bash
docker compose config --quiet && docker compose up -d
docker compose ps
```

首次登录可按第 1 节使用 SSH 隧道，将 SSH 地址换成新服务器 IP。新面板启动后，在 **系统状态 → 备份／恢复** 选择本地的 `.db` 文件并导入。如果有 **保留本机设置** 选项，保持勾选，以保留新机器的面板地址和证书等主机设置。导入会替换新面板的数据库。若需要重新登录，使用备份时的面板账号。登录后检查原有入站、客户端及 Clash / Mihomo 路由规则。

### 13.2 恢复新 IP 的 HTTPS 和自动续期

1. 按第 2、3 节为新公网 IP 签发并安装证书，将其中的 IP 占位符替换为新 IP。原服务器的 IP 证书仅适用于原 IP。面板 `2053` 和订阅 `2096` 可共用新证书，订阅服务的证书配置见第 8 节。
2. 在新服务器编辑上传到 `/root/renew-panel-cert.sh` 的脚本，把 `LIVE_DIR` 和 `--cert-name` 中的旧值替换为本次签发的证书名称。默认使用新公网 IP，可用第 2 节签发结果中的路径确认。
3. 按第 4 节为新证书执行模拟续期，成功后安装续期脚本及定时器。

```bash
install -m 0700 /root/renew-panel-cert.sh /home/3x-ui/renew-panel-cert.sh
install -m 0644 /root/3x-ui-cert-renew.service /etc/systemd/system/3x-ui-cert-renew.service
install -m 0644 /root/3x-ui-cert-renew.timer /etc/systemd/system/3x-ui-cert-renew.timer
systemctl daemon-reload
systemctl start 3x-ui-cert-renew.service
journalctl -u 3x-ui-cert-renew.service -n 30 --no-pager
```

确认手动检查成功后，启用定时任务。

```bash
systemctl enable --now 3x-ui-cert-renew.timer
systemctl list-timers 3x-ui-cert-renew.timer
```

### 13.3 验证订阅和节点后切换

1. 检查新服务器和云平台防火墙，确认客户端能访问订阅端口 `2096/TCP` 和代理入站 `443/TCP`。面板 `2053/TCP` 按实际管理方式开放。
2. 从新面板的客户端信息复制 **CLASH** 订阅链接，确认链接和生成的节点地址都指向新服务器。若仍显示旧 IP，检查订阅设置的监听域名、反向代理 URI，以及入站绑定地址和“主机”页面是否有固定地址。修改后保存并重启面板。
3. 将新链接导入 Clash Verge 做一次测试，确认节点可测速、能连接，且规则模式下的直连和代理出口符合预期。验证成功后，再替换其他设备上的旧订阅地址。旧服务器仍可用时，保留到新节点验证完成再停用。

本次已验证 Windows 备份和数据库完整性。换服务器后的恢复和切换需要在新服务器上验证。

参考资料：[3x-ui 备份与恢复](https://docs.sanaei.dev/en/docs/operations/backup-restore/)、[3x-ui 服务器迁移](https://docs.sanaei.dev/docs/help/migration/)。

## 14. 视频缓冲时检查 TCP 并试用 BBR

节点延迟测试有响应，仍可能出现 X 视频缓冲、Netflix 加载慢或 Codex 重连。先按第 9 节确认分流，再对比服务器下载和客户端经节点下载的速度。BBR 是服务器内核的 TCP 拥塞控制算法，适用于本例的 VLESS + TCP + REALITY 入站。它不会改变订阅规则或直接加速 UDP。

### 14.1 记录原值和测速基线

以下 Linux 命令在服务器宿主机上以 root 执行。先检查 3x-ui 容器网络模式。本文按第 1 节的 `host` 模式操作，其他模式需在 Xray 所在网络命名空间确认参数和连接。

```bash
docker inspect -f '{{.HostConfig.NetworkMode}}' 3x-ui
uname -r
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
sysctl net.ipv4.tcp_available_congestion_control
grep CONFIG_TCP_CONG_BBR /boot/config-$(uname -r)
modinfo -F filename tcp_bbr
```

本机内核为 `4.18.0-553.6.1.el8.x86_64`，原算法为 `cubic`，队列规则为 `fq_codel`。`CONFIG_TCP_CONG_BBR=m` 且 `modinfo` 能找到模块时，即使当前列表只显示 `reno cubic`，也可以尝试加载。若为 `y`，则 BBR 已编入内核，可以跳过 `modprobe`。若列表没有 `bbr` 且模块也不可用，先检查当前内核对应的模块包。

在服务器上下载 20 MB 测试文件，记录服务器从 Cloudflare 接收数据的速度。

```bash
curl -fsSL --max-time 20 -o /dev/null -w 'HTTP=%{http_code} bytes=%{size_download} time=%{time_total}s speed=%{speed_download} B/s\n' 'https://speed.cloudflare.com/__down?bytes=20000000'
```

在 Windows PowerShell 用同一地址测试完整代理路径。将 `7897` 换成 Clash Verge 实际的混合端口。

```powershell
curl.exe -fsSL --max-time 20 --proxy http://127.0.0.1:7897 -o NUL -w 'HTTP=%{http_code} bytes=%{size_download} time=%{time_total}s speed=%{speed_download} B/s\n' 'https://speed.cloudflare.com/__down?bytes=20000000'
```

`B/s × 8 ÷ 1,000,000` 得到 Mbps。20 秒超时时记录已收字节数和平均速度。再单独打开 [Fast.com](https://fast.com/) 等待最终读数。检查 Clash 日志中的 `speed.cloudflare.com` 和 `nflxvideo.net` 是否走相同节点。各项测试依次进行，避免互相占用带宽。

### 14.2 临时启用并检查实际连接

```bash
modprobe tcp_bbr
sysctl net.ipv4.tcp_available_congestion_control
```

确认列表中有 `bbr` 后执行以下命令。保持 `fq_codel` 不变，只切换 TCP 拥塞控制算法。此操作会影响同一网络命名空间内使用默认算法的新 TCP 连接。

```bash
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl net.ipv4.tcp_congestion_control
lsmod | grep tcp_bbr
```

在客户端重新连接节点并开始下载，同时在服务器执行以下命令。端口按实际 TCP 入站修改。

```bash
ss -tin state established '( sport = :443 )' | head -30
```

找到本次客户端对应的连接，观察算法名、`rtt`、`retrans` 和 `delivery_rate`。`sysctl` 显示 `bbr` 只说明系统默认值已改变。已有连接可能仍使用 `cubic`，新入站连接也可能继承监听套接字的算法。若新连接仍显示 `cubic`，在允许短暂断线时通过 3x-ui 首页重启 Xray，再连接、下载并检查。

### 14.3 同一节点复测

按 14.1 重复测试。以本次自建美国节点为例，服务器直接下载约 269 Mbps，仅反映服务器从测速站接收数据的能力。下表均为客户端经代理的实测值。

| 测试项目 | 切换前 | 切换默认算法后 |
| --- | --- | --- |
| Cloudflare 单连接 20 MB | 0.276 Mbps，20 秒收到约 696 KB | 两次均下载完成，分别为 9.41 和 13.48 Mbps |
| Netflix Fast.com | 0.34 Mbps | 45 Mbps |
| X 同一份约 379 KB 的视频样本 | 12.2 秒仅收到约 160 KB | 两次均下载完成，分别用时 2.53 和 2.93 秒 |

本次确认了默认算法和代理出口，未保留当时 443 连接的 `ss` 输出。线路负载也会影响结果，建议在晚高峰复测，结合实际播放体验决定是否持久化。

### 14.4 持久化和回滚

适用于本例的模块化 BBR。下面两个文件仅用于本次配置。先检查已有设置，避免重复；若目标文件已存在，先核对其内容。括号内的 `noclobber` 会阻止覆盖已有文件。

```bash
grep -HnE '^[[:space:]]*net\.ipv4\.tcp_congestion_control[[:space:]]*=' /etc/sysctl.conf /etc/sysctl.d/*.conf 2>/dev/null
(
  set -eC
  printf '%s\n' tcp_bbr > /etc/modules-load.d/90-vpn-bbr.conf
  printf '%s\n' 'net.ipv4.tcp_congestion_control=bbr' > /etc/sysctl.d/90-vpn-bbr.conf
  sysctl -p /etc/sysctl.d/90-vpn-bbr.conf
)
```

下次正常重启后，重新执行 `sysctl net.ipv4.tcp_congestion_control` 和 14.2 的 `ss` 检查。迁移服务器时需在新宿主机重新检查，3x-ui 数据库备份不包含这些系统设置。

如需回滚，先恢复 14.1 记录的原算法。本例为 `cubic`。若只做过临时测试，执行第一行即可。后两行仅用于移除上一步由自己新建的文件。

```bash
sysctl -w net.ipv4.tcp_congestion_control=cubic
rm -i -- /etc/modules-load.d/90-vpn-bbr.conf
rm -i -- /etc/sysctl.d/90-vpn-bbr.conf
```

回滚后重新建立连接并用 `ss` 核对，必要时在可中断服务的时段重启 Xray。无需强制卸载正在使用的模块。

参考资料：[Linux TCP 参数](https://docs.kernel.org/networking/ip-sysctl.html#tcp-variables)、[systemd 启动时加载内核参数](https://www.freedesktop.org/software/systemd/man/latest/sysctl.d.html)、[Mihomo 路由规则](https://wiki.metacubex.one/config/rules/)。
