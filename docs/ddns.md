[English](ddns.md) | [中文](ddns-zh.md)

# Domain name, dynamic DNS and server migration

When client configs use a domain name, you can change the server's IP or move to another server without touching the clients. With dynamic DNS enabled, the server checks its public IPv4 address every 5 minutes and updates the DNS record when it changes. OpenVPN clients look up the domain again each time they reconnect.

Use the `openvpn-install.sh` from this repository. The `get.vpnsetup.net` download in the README is the upstream script and lacks these options. Installs without a domain work as before.

## What you need

- A domain or subdomain, for example `vpn.example.com`.
- Credentials for one supported DNS provider:

| Provider | `--ddns` value | Credentials |
| --- | --- | --- |
| Cloudflare | `cloudflare` | API token with **Zone:Read** and **DNS:Edit** for the zone. The A record is created if missing and set to DNS only (no proxy), TTL 60. |
| DuckDNS | `duckdns` | Token from duckdns.org and a `*.duckdns.org` domain. |
| No-IP, Dynu and other dyndns2 services | `dyndns2` | `--ddnsuser USER`. Defaults to No-IP; pass `--ddnsurl https://api.dynu.com/nic/update` for others. |
| Any HTTPS update URL | `custom` | `--ddnsurl 'https://host/update?ip={ip}&host={domain}&key={token}'`. Any 2xx reply counts as success. |

The script asks for the token in a hidden prompt. For automation, set `OVPN_DDNS_TOKEN` (with sudo, use `sudo --preserve-env=OVPN_DDNS_TOKEN bash ...`). The token is stored in `/etc/openvpn/server/ddns.conf`, readable only by root.

## Set up

New server:

```bash
sudo bash openvpn-install.sh --auto --serveraddr vpn.example.com --ddns cloudflare
```

Existing server that uses an IP:

```bash
sudo bash openvpn-install.sh --setserveraddr vpn.example.com --ddns cloudflare
```

This re-exports every client config. Import the new `.ovpn` files on your devices once.

Existing server that already uses the domain: `sudo bash openvpn-install.sh --ddns cloudflare`.

The same actions are in option 7 of the interactive menu. Other commands: `--ddnsupdate`, `--ddnsdisable`. Logs: `journalctl -u openvpn-ddns`.

## Move to another server

1. On the old server, create a backup: `sudo bash openvpn-install.sh --backup`.
2. Copy the `openvpn-backup-*.tar.gz` file and `openvpn-install.sh` to the new server over a secure channel, such as `scp`. The backup holds private keys and the DNS token.
3. Stop dynamic DNS on the old server so it cannot take the domain back: `sudo bash openvpn-install.sh --ddnsdisable`, or shut the server down.
4. On the new server, open the same port in any cloud firewall and run: `sudo bash openvpn-install.sh --restore openvpn-backup-XXXX.tar.gz`.
5. The restore reuses the certificates and points the domain at the new IP. Reconnect a client to check, then delete the backup copies.

Without dynamic DNS, update the A record at your DNS provider yourself after step 4.

## Notes

- Only IPv4 (A records) is updated. Remove any stale AAAA record for the domain.
- With a domain, OpenVPN listens on all local addresses so it survives an IP change. An explicit `--listenaddr` is kept.
- Connected clients notice a lost server after about 2 minutes and then reconnect.
