# home-remote-dev-env

[日本語](README.md) | **English** | [中文](README.zh-CN.md)

A design and build log of a **remote wake-up, remote development and remote desktop setup** for continuing development on my home PC in Japan while staying abroad.

It combines Wake-on-LAN via a Raspberry Pi, Tailscale (a WireGuard-based VPN), and a self-hosted frp and RustDesk relay server on a cloud server, so the PC **can still be woken up and reached through another route when the VPN is unavailable**.

> This is an **infrastructure project** built by combining existing open-source software. It also records why each component was chosen and how problems that came up during the build were isolated.

---

## Contents

- [Background and goals](#background-and-goals)
- [System architecture](#system-architecture)
- [What it can do](#what-it-can-do)
- [Design decisions](#design-decisions)
- [Security measures](#security-measures)
- [Results](#results)
- [Technologies](#technologies)
- [Directory structure](#directory-structure)
- [Next steps](#next-steps)

---

## Background and goals

During a temporary stay back home (about 3 weeks), I wanted to keep developing on the Windows desktop at my home in Japan.

There were four requirements:

1. **Remote wake-up**: keep the PC off normally and start it from outside only when needed
2. **Remote development**: connect from VS Code over SSH, with code running and building on the home PC
3. **Remote desktop**: be able to use GUI apps as well
4. **Redundancy**: even if a particular service (such as the VPN) becomes unusable from abroad, wake up and connect through another route

---

## System architecture

```mermaid
flowchart LR
    subgraph Remote["Away / abroad"]
        Mac["MacBook Air"]
    end

    subgraph Cloud["Cloud server (Tokyo region)"]
        frps["frps<br/>(Docker)"]
        rd["RustDesk relay server<br/>hbbs / hbbr (Docker)"]
    end

    subgraph Home["Home LAN"]
        Pi["Raspberry Pi 5<br/>frpc (systemd)<br/>WoL script"]
        PC["Windows desktop<br/>OpenSSH Server<br/>RustDesk / Tailscale"]
    end

    Mac -->|"① SSH (Tailscale)"| Pi
    Mac -->|"② SSH :6022 (backup route)"| frps
    Pi -->|"frpc connects outbound :7000"| frps
    Pi -->|"Magic Packet<br/>UDP broadcast"| PC
    Mac -->|"VS Code Remote-SSH<br/>(Tailscale)"| PC
    Mac -->|"Remote desktop"| rd
    PC -->|"Always connected"| rd
```

| Role | Main route | Backup route |
|---|---|---|
| Remote wake-up | Tailscale → Raspberry Pi → WoL | frp on my own server → Raspberry Pi → WoL |
| Remote development | VS Code Remote-SSH (via Tailscale) | VS Code over remote desktop |
| Remote desktop | RustDesk (via my own relay server) | — |
| Shutdown / sleep | Command over SSH | From the remote desktop |

---

## What it can do

Everything works with these commands from the Mac terminal (defined in [`mac/aliases.zsh`](mac/aliases.zsh)).

```bash
wakepc     # wake up (via Tailscale)
wakepc2    # wake up (via frp, backup)
pcstatus   # check whether the PC is online
shutpc     # shut down
sleeppc    # sleep
```

Once it's up, I connect to `winpc` with VS Code Remote-SSH to develop, and use RustDesk when I need the GUI.

![Remote wake-up flow](docs/images/wake-flow.png)

---

## Design decisions

### Why wake up through a Raspberry Pi

Wake-on-LAN Magic Packets are sent as **L2 broadcasts**, so they can't be delivered directly over the internet. Instead, I SSH into a Raspberry Pi that is always on in the home LAN and send the packet from inside the LAN.

### Why add a backup route (frp)

Tailscale builds a NAT-traversing VPN without a server of my own, but login and key distribution depend on Tailscale's control plane. Connections may be unstable on networks abroad, so I added a route with frp that **runs entirely on a cloud server I manage myself**.

frpc on the Raspberry Pi connects **outbound**, so no ports need to be opened on the home router.

![frpc startup log](docs/images/frpc-log.png)

### Why self-host the RustDesk relay server

| Option | Decision |
|---|---|
| Windows Remote Desktop (RDP) | Sharp text and low bandwidth, but the RDP port can't be exposed to the internet, so it needs a VPN; another way to connect is needed when the VPN is unavailable |
| Chrome Remote Desktop | Depends on Google services, which may be unavailable on some networks abroad |
| Remote desktop services with public relay servers | Free plans limit quality and features |
| **RustDesk + my own relay server** | I control the connection path, and the quality ceiling is set only by the server's bandwidth |

Placing the relay server in the same Tokyo region as my home keeps latency low on the home side.

### Why run frpc with systemd instead of Docker

frpc is **the key to the backup route**, so I wanted as few points of failure as possible. After it stopped working when I uninstalled Docker, I registered the single binary as a systemd service that starts automatically at boot.

### Connectivity right after Windows starts

- Tailscale runs in **unattended mode**, so it connects before anyone logs in
- The Tailscale service uses **delayed automatic start**, so it connects after network initialization finishes
- RustDesk is installed **as a service**, so it can connect even at the login screen
- **Automatic sleep on AC power is disabled**, so SSH sessions don't drop during remote development; when I'm done I shut down explicitly with `shutpc`

---

## Security measures

Since more ports are exposed, I took the following measures:

- **SSH with public-key authentication only**: password authentication is disabled on the Raspberry Pi SSH exposed through frp
- **frp token authentication**: clients without the token can't connect to frps
- **Minimal open ports**: the cloud server's firewall closes everything except the needed ports; the unused RDP (3389) allow rule was removed
- **RDP is never exposed**: the Windows RDP port isn't public and is used only over the VPN or SSH
- **No secrets in the repository**: IP addresses, tokens and keys are replaced with `*.example` placeholders, and real config files are excluded via `.gitignore`

---

## Results

Measured while connecting from within Japan (a different network from home).

### Remote desktop (RustDesk via my own relay server)

| Item | Default settings | After tuning |
|---|---|---|
| Frame rate | 29 fps | **58 fps** |
| Latency | 9 ms | **11 ms** |
| Effective bitrate | about 2.1 Mbps | about 7.6 Mbps |
| Codec | H.265 (GPU hardware encoding) | same |

Raising the bitrate cap in the quality settings roughly doubled the frame rate with almost no change in latency. The relay server's logs also confirmed that traffic was relayed through my own server.

![RustDesk quality monitor](docs/images/rustdesk-quality.png)

### Resource usage

| Host | Process | Memory | CPU |
|---|---|---|---|
| Raspberry Pi 5 | frpc | about 15.5 MB | almost 0% |
| Cloud server | frps | about 9.5 MB | 0% |
| Cloud server | RustDesk hbbs + hbbr | about 2.2 MB | almost 0% |

Running them all the time has almost no impact on existing services.

On the cloud server's monitoring screen (during the build and testing), CPU usage averaged 1.4% and memory usage stayed around 22%. The bandwidth peak is from playing video over the remote desktop to test quality.

![Cloud server monitoring](docs/images/server-monitor.png)

![Resource usage](docs/images/resource-usage.png)

---

## Technologies

| Area | Technology |
|---|---|
| Networking | Wake-on-LAN, Tailscale (WireGuard), frp (reverse tunnel), RustDesk |
| Servers | Ubuntu 22.04 (cloud), Raspberry Pi OS (Debian) |
| Containers / service management | Docker, Docker Compose, systemd |
| Remote access | OpenSSH (Windows / Linux), VS Code Remote-SSH |
| Scripts | Python 3, PowerShell, zsh |

---

## Directory structure

```
.
├── README.md
├── docs/
│   ├── setup.md              # build steps
│   ├── troubleshooting.md    # problems during the build and fixes
│   └── images/               # screenshots
├── windows/
│   ├── setup-wol.ps1         # NIC Wake-on-LAN settings
│   ├── setup-openssh.ps1     # install OpenSSH Server and register public keys
│   └── install-rustdesk.ps1  # silent RustDesk install over SSH
├── raspberry-pi/
│   ├── wakepc.py             # Magic Packet sender
│   ├── test_wakepc.py        # unit tests for the above
│   ├── frpc.toml.example
│   ├── frpc.service          # systemd unit
│   └── sshd-no-password.conf
├── server/
│   ├── frp/frps.toml.example
│   └── rustdesk/compose.yml
└── mac/
    ├── ssh_config.example
    └── aliases.zsh
```

Build steps are in [docs/setup.md](docs/setup.md) and problems during the build in [docs/troubleshooting.md](docs/troubleshooting.md) (both in Japanese).

---

## Next steps

- **Single point of failure for wake-up**: if the Raspberry Pi isn't on the home LAN, remote wake-up is impossible. Considering a third route that combines a smart plug with the BIOS "power on after AC restore" setting
- **Headless operation**: turning off the monitor can stop GPU output so the remote desktop shows nothing. Planning to use an HDMI dummy plug
- **Health monitoring**: checking the PC, Raspberry Pi and relay server and notifying on failures
- **Self-hosting the VPN**: running a Tailscale DERP relay or Headscale on the cloud server to depend even less on external services

---

## License

[MIT](LICENSE)
