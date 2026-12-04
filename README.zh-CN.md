# home-remote-dev-env

[日本語](README.md) | [English](README.en.md) | **中文**

在海外也能开启并使用日本家里电脑开发的**远程开机・远程开发・远程桌面环境**搭建记录，VPN 不可用时有备用路径。

## 结构

```mermaid
flowchart LR
    Mac["MacBook Air"] -->|"SSH (Tailscale)"| Pi
    Mac -->|"SSH（备用：frp）"| frps
    Pi["Raspberry Pi 5<br/>frpc / WoL"] -->|"向外连接"| frps["云：frps"]
    Pi -->|"Magic Packet"| PC["Windows 电脑"]
    Mac -->|"VS Code Remote-SSH (Tailscale)"| PC
    Mac -->|"远程桌面"| rd["云：RustDesk 中继"]
    PC --> rd
```

| 用途 | 主路径 | 备用路径 |
|---|---|---|
| 远程开机 | Tailscale → Raspberry Pi → WoL | 自建服务器的 frp → Raspberry Pi → WoL |
| 远程开发 | VS Code Remote-SSH（经 Tailscale） | 远程桌面里的 VS Code |
| 远程桌面 | RustDesk（自建中继） | — |

在 Mac 上用 `wakepc`、`pcstatus`、`shutpc` 等命令操作（[`mac/aliases.zsh`](mac/aliases.zsh)）。

## 要点

- WoL 是局域网广播，所以由常开的 Raspberry Pi 发送
- frpc 向外连接，家里路由器不用开端口
- SSH 只用公钥，frp 用令牌认证，RDP 不对外开放
- RustDesk 调整画质设置后从 29 提到 58 fps（延迟 11 ms）

## 技术

Wake-on-LAN、Tailscale（WireGuard）、frp、RustDesk、Docker、systemd、OpenSSH、Python / PowerShell / zsh

搭建步骤：[docs/setup.md](docs/setup.md)　故障处理：[docs/troubleshooting.md](docs/troubleshooting.md)（日文）

## 许可证

[MIT](LICENSE)
