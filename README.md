# home-remote-dev-env

**日本語** | [English](README.en.md) | [中文](README.zh-CN.md)

海外からでも日本の自宅 PC を起動して開発できるようにした、**遠隔起動・リモート開発・リモートデスクトップ環境**の構築記録。VPN が使えないときの予備経路も用意している。

## 構成

```mermaid
flowchart LR
    Mac["MacBook Air"] -->|"SSH (Tailscale)"| Pi
    Mac -->|"SSH（予備：frp）"| frps
    Pi["Raspberry Pi 5<br/>frpc / WoL"] -->|"外向き接続"| frps["クラウド：frps"]
    Pi -->|"Magic Packet"| PC["Windows PC"]
    Mac -->|"VS Code Remote-SSH (Tailscale)"| PC
    Mac -->|"リモートデスクトップ"| rd["クラウド：RustDesk 中継"]
    PC --> rd
```

| 役割 | 主経路 | 予備経路 |
|---|---|---|
| 遠隔起動 | Tailscale → Raspberry Pi → WoL | 自前サーバーの frp → Raspberry Pi → WoL |
| リモート開発 | VS Code Remote-SSH（Tailscale 経由） | リモートデスクトップ上の VS Code |
| リモートデスクトップ | RustDesk（自前の中継サーバー） | — |

Mac からは `wakepc` / `pcstatus` / `shutpc` などのコマンドで操作する（[`mac/aliases.zsh`](mac/aliases.zsh)）。

## ポイント

- WoL は LAN 内のブロードキャストなので、常時稼働の Raspberry Pi 経由で送る
- frpc は外向きに接続するため、自宅ルーターのポート開放は不要
- SSH は公開鍵認証のみ、frp はトークン認証、RDP は外部に公開しない
- RustDesk は画質設定の調整で 29 → 58 fps（遅延 11 ms）

## 技術

Wake-on-LAN、Tailscale（WireGuard）、frp、RustDesk、Docker、systemd、OpenSSH、Python / PowerShell / zsh

構築手順：[docs/setup.md](docs/setup.md)　トラブル対応：[docs/troubleshooting.md](docs/troubleshooting.md)

## ライセンス

[MIT](LICENSE)
