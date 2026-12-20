# TryHackMe Lab 01: OpenVPN Setup & Verification (Kali Linux)

- **Date:** December 20, 2026
- **Platform:** TryHackMe (`Tutorial` room)
- **Attacker Machine:** Kali Linux VM (VirtualBox) over OpenVPN (`tun0`)
- **Target IP:** `10.130.163.45`

## Objective
Configure a local OpenVPN connection from Kali Linux to the TryHackMe lab network instead of using the browser-based AttackBox, add quick CLI aliases for daily lab workflow, and verify end-to-end connectivity against a live target machine.

## 1. OpenVPN Setup & Zsh Aliases
Connected using the downloaded EU configuration file (`eu-thm.ovpn`) with `--disable-dco` for stability, then added background connect/disconnect aliases to `~/.zshrc`:

```bash
# TryHackMe OpenVPN aliases
alias thm-on='sudo openvpn --config /home/kali/Downloads/eu-thm.ovpn --disable-dco --daemon && for i in {1..10}; do ip -br a show tun0 2>/dev/null && break; sleep 1; done'
alias thm-off='sudo killall openvpn && echo "TryHackMe VPN disconnected"'
```

Verified the tunnel interface was active with `ip -br a show tun0` (assigned `192.168.170.244/18`) and monitored it directly inside `fastfetch`.

## 2. Target Enumeration (`nmap`)
Scanned the active lab machine over `tun0`:

```bash
nmap -sC -sV 10.130.163.45
```

### Results
| Port | State | Service | Version |
| :--- | :--- | :--- | :--- |
| `22/tcp` | open | ssh | OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 |
| `80/tcp` | open | http | Apache httpd 2.4.41 ((Ubuntu)) |

- **Latency:** ~0.099s
- **OS Info:** Linux

## 3. Web Verification
Navigated to `http://10.130.163.45` in Firefox inside Kali Linux and confirmed the TryHackMe connection page loaded:

- **Flag:** `flag{connection_verified}`

## Cleanup
- Terminated the TryHackMe lab machine.
- Disconnected `tun0` using `thm-off`.
