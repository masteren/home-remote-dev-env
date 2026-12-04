# home-remote-dev-env

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

A build log of a **remote wake-up, remote development and remote desktop setup** for using my home PC in Japan from abroad, with a backup route for when the VPN is unavailable.

## Architecture

```mermaid
flowchart LR
    Mac["MacBook Air"] -->|"SSH (Tailscale)"| Pi
    Mac -->|"SSH (backup: frp)"| frps
    Pi["Raspberry Pi 5<br/>frpc / WoL"] -->|"outbound"| frps["Cloud: frps"]
    Pi -->|"Magic Packet"| PC["Windows PC"]
    Mac -->|"VS Code Remote-SSH (Tailscale)"| PC
    Mac -->|"Remote desktop"| rd["Cloud: RustDesk relay"]
    PC --> rd
```

| Role | Main route | Backup route |
|---|---|---|
| Wake-up | Tailscale → Raspberry Pi → WoL | frp on my own server → Raspberry Pi → WoL |
| Remote development | VS Code Remote-SSH (via Tailscale) | VS Code over remote desktop |
| Remote desktop | RustDesk (own relay server) | — |

From the Mac, commands such as `wakepc`, `pcstatus` and `shutpc` do everything ([`mac/aliases.zsh`](mac/aliases.zsh)).

## Key points

- WoL is a LAN broadcast, so it's sent from an always-on Raspberry Pi
- frpc connects outbound, so no ports are opened on the home router
- SSH with public keys only, token auth for frp, RDP never exposed
- RustDesk tuned from 29 to 58 fps (11 ms latency)

## Tech

Wake-on-LAN, Tailscale (WireGuard), frp, RustDesk, Docker, systemd, OpenSSH, Python / PowerShell / zsh

Build steps: [docs/setup.md](docs/setup.md) · Troubleshooting: [docs/troubleshooting.md](docs/troubleshooting.md) (Japanese)

## License

[MIT](LICENSE)
