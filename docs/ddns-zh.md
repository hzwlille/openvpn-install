[English](ddns.md) | [中文](ddns-zh.md)

# 域名连接、动态 DNS 与服务器迁移

客户端配置使用域名后，更换服务器 IP 或迁移到另一台服务器时都不用再改客户端。启用动态 DNS 后，服务器每 5 分钟检查一次公网 IPv4 地址，变化时自动更新 DNS 记录。OpenVPN 客户端每次重连都会重新解析域名。

请使用本仓库中的 `openvpn-install.sh`。README 里的 `get.vpnsetup.net` 下载的是上游脚本，没有这些选项。不配置域名时，安装行为与以前相同。

## 准备工作

- 一个域名或子域名，例如 `vpn.example.com`。
- 以下任一 DNS 服务商的凭据：

| 服务商 | `--ddns` 参数 | 凭据 |
| --- | --- | --- |
| Cloudflare | `cloudflare` | 具有该域名 **Zone:Read** 和 **DNS:Edit** 权限的 API 令牌。A 记录不存在时会自动创建，并设为仅 DNS（关闭代理），TTL 60。 |
| DuckDNS | `duckdns` | duckdns.org 的令牌和 `*.duckdns.org` 域名。 |
| No-IP、Dynu 等 dyndns2 服务 | `dyndns2` | `--ddnsuser 用户名`。默认为 No-IP，其他服务请加 `--ddnsurl https://api.dynu.com/nic/update`。 |
| 任意 HTTPS 更新链接 | `custom` | `--ddnsurl 'https://host/update?ip={ip}&host={domain}&key={token}'`。返回 2xx 即视为成功。 |

脚本会以隐藏输入的方式询问令牌。自动化部署可设置环境变量 `OVPN_DDNS_TOKEN`（使用 sudo 时运行 `sudo --preserve-env=OVPN_DDNS_TOKEN bash ...`）。令牌保存在仅 root 可读的 `/etc/openvpn/server/ddns.conf`。

## 配置方法

新服务器：

```bash
sudo bash openvpn-install.sh --auto --serveraddr vpn.example.com --ddns cloudflare
```

已在使用 IP 的服务器：

```bash
sudo bash openvpn-install.sh --setserveraddr vpn.example.com --ddns cloudflare
```

这会重新导出所有客户端配置，需要在各设备上重新导入一次新的 `.ovpn` 文件。

已经使用该域名的服务器：`sudo bash openvpn-install.sh --ddns cloudflare`。

交互菜单的第 7 项提供同样的功能。其他命令：`--ddnsupdate`、`--ddnsdisable`。查看日志：`journalctl -u openvpn-ddns`。

## 迁移到另一台服务器

1. 在旧服务器上创建备份：`sudo bash openvpn-install.sh --backup`。
2. 通过 `scp` 等安全方式把 `openvpn-backup-*.tar.gz` 和 `openvpn-install.sh` 复制到新服务器。备份包含私钥和 DNS 令牌。
3. 关闭旧服务器的动态 DNS，避免它把域名改回去：`sudo bash openvpn-install.sh --ddnsdisable`，或直接关机。
4. 在新服务器的云防火墙中放行相同端口，然后运行：`sudo bash openvpn-install.sh --restore openvpn-backup-XXXX.tar.gz`。
5. 恢复过程会沿用原有证书，并把域名指向新 IP。让一个客户端重连确认后，删除备份副本。

如果没有启用动态 DNS，请在第 4 步后到 DNS 服务商处手动修改 A 记录。

## 注意事项

- 只更新 IPv4（A 记录）。请删除该域名下过期的 AAAA 记录。
- 使用域名时，OpenVPN 监听所有本地地址，IP 变化后仍可工作。显式指定的 `--listenaddr` 会保留。
- 已连接的客户端大约 2 分钟后发现服务器失联并重新连接。
