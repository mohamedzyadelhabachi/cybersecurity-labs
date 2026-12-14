# Linux SSH & Host Firewall Hardening Baseline

A practical baseline checklist for reducing the remote attack surface on a fresh Linux server or lab host before exposing services to a network.

---

## 1. SSH Daemon Hardening (`/etc/ssh/sshd_config`)

Before modifying SSH settings, keep an active administrative session open and verify key-based login works in a second terminal so you do not lock yourself out.

### Recommended `/etc/ssh/sshd_config` Directives

```text
# Disable direct root login
PermitRootLogin no

# Enforce SSH key authentication and disable password brute-forcing
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no

# Limit authentication attempts and idle grace period
MaxAuthTries 3
LoginGraceTime 30

# Disable unused forwarding features unless explicitly required
X11Forwarding no
AllowTcpForwarding no
```

### Validate & Reload Safely

```bash
# Test configuration syntax before reloading the service
sudo sshd -t

# Reload SSH daemon without dropping active sessions
sudo systemctl reload ssh
```

---

## 2. Host Firewall Policy (`UFW`)

Enforce a default-deny inbound policy so only explicitly approved ports accept connections.

```bash
# 1. Set baseline policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. Rate-limit SSH to mitigate automated brute-force bursts
sudo ufw limit 22/tcp comment 'Rate-limited SSH access'

# 3. Enable the firewall and verify rules
sudo ufw enable
sudo ufw status verbose
```

---

## 3. Post-Hardening Verification

Run these checks after applying changes to confirm no unexpected services are listening on public interfaces:

| Check | Command | Expected Result |
| :--- | :--- | :--- |
| **Listening Sockets** | `sudo ss -tulpn` | Only intended services (e.g., `sshd` on port `22`) bind to `0.0.0.0` or `::` |
| **Firewall State** | `sudo ufw status numbered` | `Status: active` with default `deny (incoming)` |
| **SSH Effective Config** | `sudo sshd -T \| grep -E 'permitrootlogin\|passwordauthentication'` | Outputs `permitrootlogin no` and `passwordauthentication no` |
| **Recent Auth Logs** | `sudo journalctl -u ssh -n 20 --no-pager` | Clean service reload with zero syntax errors |
