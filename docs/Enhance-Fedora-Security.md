## Purpose

Apply basic hardening to SSH and GRUB.

<br>

---

<br>

## Commands

```bash
sudo nano /etc/ssh/sshd_config
Port 2222
PermitRootLogin no
PasswordAuthentication no


sudo sshd -t
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo firewall-cmd --add-port=2222/tcp --permanent
sudo firewall-cmd --reload
sudo systemctl restart sshd
sudo systemctl status sshd


sudo grub2-setpassword #password: @#fedora linux#
```

<br>

---

<br>

## Explanation

### Change SSH Port
- Reduces automated SSH scanning.
```text
Port 2222
```

<br>

### Disable Root Login
- Prevents direct root access through SSH.
```text
PermitRootLogin no
```

<br>

### Disable Password Authentication
- Forces key-based authentication.
```text
PasswordAuthentication no
```

<br>

### Protect GRUB
- Adds password protection to GRUB configuration changes.
```bash
sudo grub2-setpassword
```
