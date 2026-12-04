# home-remote-dev-env

[日本語](README.md) | [English](README.en.md) | **中文**

为了在海外期间也能继续用日本家里的电脑开发，搭建的**远程开机・远程开发・远程桌面环境**的设计与搭建记录。

组合了 Raspberry Pi 的 Wake-on-LAN、Tailscale（基于 WireGuard 的 VPN），以及在云服务器上自建的 frp 和 RustDesk 中继服务器，**即使 VPN 不可用，也能通过另一条路径开机和连接**。

> 这是一个组合现有开源软件的**基础设施搭建项目**，也记录了各组件的选型理由，以及搭建过程中遇到的问题是如何排查的。

---

## 目录

- [背景与目的](#背景与目的)
- [系统结构](#系统结构)
- [能做什么](#能做什么)
- [设计上的取舍](#设计上的取舍)
- [安全措施](#安全措施)
- [验证结果](#验证结果)
- [使用技术](#使用技术)
- [目录结构](#目录结构)
- [后续课题](#后续课题)

---

## 背景与目的

临时回国期间（约 3 周），我想继续用日本家里的 Windows 台式机做开发。

需求有以下 4 点：

1. **远程开机**：平时关机，需要时才从外部开机
2. **远程开发**：从 VS Code 通过 SSH 连接，代码的运行和构建都在家里的电脑上进行
3. **远程桌面**：也能操作 GUI 应用
4. **冗余**：即使某个服务（比如 VPN）在海外用不了，也能通过另一条路径开机和连接

---

## 系统结构

```mermaid
flowchart LR
    subgraph Remote["外出・海外"]
        Mac["MacBook Air"]
    end

    subgraph Cloud["云服务器（东京区域）"]
        frps["frps<br/>(Docker)"]
        rd["RustDesk 中继服务器<br/>hbbs / hbbr (Docker)"]
    end

    subgraph Home["家庭局域网"]
        Pi["Raspberry Pi 5<br/>frpc (systemd)<br/>WoL 发送脚本"]
        PC["Windows 台式机<br/>OpenSSH Server<br/>RustDesk / Tailscale"]
    end

    Mac -->|"① SSH (Tailscale)"| Pi
    Mac -->|"② SSH :6022（备用路径）"| frps
    Pi -->|"frpc 向外连接 :7000"| frps
    Pi -->|"Magic Packet<br/>UDP 广播"| PC
    Mac -->|"VS Code Remote-SSH<br/>(Tailscale)"| PC
    Mac -->|"远程桌面"| rd
    PC -->|"常驻连接"| rd
```

| 用途 | 主路径 | 备用路径 |
|---|---|---|
| 远程开机 | Tailscale → Raspberry Pi → WoL | 自建服务器的 frp → Raspberry Pi → WoL |
| 远程开发 | VS Code Remote-SSH（经 Tailscale） | 远程桌面里的 VS Code |
| 远程桌面 | RustDesk（经自建中继服务器） | — |
| 关机・睡眠 | 通过 SSH 执行命令 | 在远程桌面里操作 |

---

## 能做什么

在 Mac 终端里，只用以下命令就能操作（定义在 [`mac/aliases.zsh`](mac/aliases.zsh)）。

```bash
wakepc     # 远程开机（经 Tailscale）
wakepc2    # 远程开机（经 frp，备用）
pcstatus   # 确认电脑是否在线
shutpc     # 关机
sleeppc    # 睡眠
```

开机后用 VS Code 的 Remote-SSH 连接 `winpc` 开发，需要 GUI 时用 RustDesk 连接。

![远程开机流程](docs/images/wake-flow.png)

---

## 设计上的取舍

### 为什么通过 Raspberry Pi 开机

Wake-on-LAN 的 Magic Packet 以 **L2 广播**发送，无法直接穿过互联网送达。所以先通过 SSH 连到家庭局域网里常开的 Raspberry Pi，再从局域网内部发送数据包。

### 为什么准备备用路径（frp）

Tailscale 不需要自己的服务器就能搭建穿透 NAT 的 VPN，但登录和密钥分发依赖 Tailscale 公司的控制平面。海外网络环境下连接可能不稳定，所以用 frp 增加了一条**只依赖自己管理的云服务器**的路径。

frpc 从 Raspberry Pi **向外**建立连接，因此不需要在家里的路由器上开放端口。

![frpc 启动日志](docs/images/frpc-log.png)

### 为什么自建 RustDesk 中继服务器

| 候选 | 判断 |
|---|---|
| Windows 自带的远程桌面（RDP） | 文字清晰、带宽低，但 RDP 端口不能暴露到互联网，必须依赖 VPN；VPN 不可用时还需要别的连接手段 |
| Chrome 远程桌面 | 依赖 Google 服务，在部分海外网络环境下无法使用 |
| 使用公共中继服务器的远程桌面服务 | 免费版在画质和功能上有限制 |
| **RustDesk + 自建中继服务器** | 通信路径由自己管理，画质上限只取决于服务器带宽 |

把中继服务器放在和家里同一个东京区域，压低了家里这一段的延迟。

### 为什么用 systemd 而不是 Docker 运行 frpc

frpc 是**备用路径的关键**，希望尽量减少故障点。曾经在卸载 Docker 时导致它停止工作，所以改为把单个二进制文件注册成 systemd 服务，随系统启动自动运行。

### Windows 刚启动时的连通性

- Tailscale 以 **unattended 模式**运行，用户登录之前就能连接
- Tailscale 服务设为**延迟自动启动**，等网络初始化完成后再连接
- RustDesk 也**以服务形式**安装，在登录界面也能连接
- 关闭了接通电源时的**自动睡眠**，避免远程开发时 SSH 断开；用完后用 `shutpc` 明确关机

---

## 安全措施

对外开放的端口增多，因此采取了以下措施：

- **SSH 只允许公钥认证**：通过 frp 对外开放的 Raspberry Pi SSH 禁用了密码认证
- **frp 令牌认证**：不知道令牌的客户端无法连接 frps
- **尽量少开端口**：云服务器防火墙关闭了不需要的端口，删除了没在用的 RDP（3389）放行规则
- **RDP 不对外开放**：Windows 的 RDP 端口不公开，只经 VPN 或 SSH 使用
- **仓库里不放机密信息**：IP 地址、令牌、密钥等都换成 `*.example` 占位符，真实的配置文件用 `.gitignore` 排除

---

## 验证结果

在日本国内（与家里不同的网络）连接测量。

### 远程桌面（RustDesk，经自建中继服务器）

| 项目 | 初始设置 | 调整后 |
|---|---|---|
| 帧率 | 29 fps | **58 fps** |
| 延迟 | 9 ms | **11 ms** |
| 实际码率 | 约 2.1 Mbps | 约 7.6 Mbps |
| 编码 | H.265（GPU 硬件编码） | 同左 |

提高画质设置中的码率上限后，在延迟几乎不变的情况下，帧率提高到约 2 倍。也从中继服务器的日志确认了通信是经自建服务器中继的。

![RustDesk 画质监视器](docs/images/rustdesk-quality.png)

### 资源占用

| 主机 | 进程 | 内存 | CPU |
|---|---|---|---|
| Raspberry Pi 5 | frpc | 约 15.5 MB | 几乎 0% |
| 云服务器 | frps | 约 9.5 MB | 0% |
| 云服务器 | RustDesk hbbs + hbbr | 约 2.2 MB | 几乎 0% |

常驻运行对现有服务几乎没有影响。

云服务器的监控画面（搭建和验证期间）中，CPU 使用率平均 1.4%，内存使用率约 22%。带宽峰值来自在远程桌面里播放视频、验证画质的时候。

![云服务器监控画面](docs/images/server-monitor.png)

![资源占用](docs/images/resource-usage.png)

---

## 使用技术

| 分类 | 技术 |
|---|---|
| 网络 | Wake-on-LAN、Tailscale（WireGuard）、frp（反向隧道）、RustDesk |
| 服务器 | Ubuntu 22.04（云）、Raspberry Pi OS（Debian） |
| 容器・服务管理 | Docker、Docker Compose、systemd |
| 远程连接 | OpenSSH（Windows / Linux）、VS Code Remote-SSH |
| 脚本 | Python 3、PowerShell、zsh |

---

## 目录结构

```
.
├── README.md
├── docs/
│   ├── setup.md              # 搭建步骤
│   ├── troubleshooting.md    # 搭建中遇到的问题与处理
│   └── images/               # 截图
├── windows/
│   ├── setup-wol.ps1         # 网卡的 Wake-on-LAN 设置
│   ├── setup-openssh.ps1     # 安装 OpenSSH Server 并登记公钥
│   └── install-rustdesk.ps1  # 通过 SSH 静默安装 RustDesk
├── raspberry-pi/
│   ├── wakepc.py             # 发送 Magic Packet 的脚本
│   ├── test_wakepc.py        # 上述脚本的单元测试
│   ├── frpc.toml.example
│   ├── frpc.service          # systemd 单元
│   └── sshd-no-password.conf
├── server/
│   ├── frp/frps.toml.example
│   └── rustdesk/compose.yml
└── mac/
    ├── ssh_config.example
    └── aliases.zsh
```

搭建步骤见 [docs/setup.md](docs/setup.md)，搭建中遇到的问题见 [docs/troubleshooting.md](docs/troubleshooting.md)（均为日文）。

---

## 后续课题

- **开机的单点故障**：Raspberry Pi 不在家庭局域网时无法远程开机。正在考虑用智能插座加 BIOS「通电自动开机」组成第三条开机路径
- **无显示器运行**：关掉显示器后 GPU 可能停止输出，远程桌面会黑屏。计划用 HDMI 假负载插头解决
- **存活监控**：检查电脑、Raspberry Pi 和中继服务器的状态，异常时通知
- **自建 VPN**：在云服务器上搭建 Tailscale 的 DERP 中继或 Headscale，进一步减少对外部服务的依赖

---

## 许可证

[MIT](LICENSE)
