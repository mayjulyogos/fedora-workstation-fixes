## Symptoms

- NVIDIA driver not loading
- Black screen after installing NVIDIA drivers
- Secure Boot blocks kernel modules

<br>

---

<br>

## Commands

### Install required packages (if not already installed)
```bash
sudo dnf install -y kmodtool akmods mokutil openssl
```

<br>

### Remove all enrolled MOK keys
```bash
sudo mokutil --reset
```

<br>

### Reboot and confirm the reset in MOK Manager
```bash
systemctl reboot -i
```

<br>

### Remove old akmods keys from disk
```bash
sudo rm -f /etc/pki/akmods/certs/*.der
sudo rm -f /etc/pki/akmods/private/*.priv
```

<br>

### Generate a new key pair
```bash
sudo kmodgenca -a -f
```

<br>

### Import the new key
```bash
sudo mokutil --import /etc/pki/akmods/certs/public_key.der
```

<br>

### Reboot and enroll the new key in MOK Manager
```bash
systemctl reboot -i
```

<br>

### Rebuild and sign NVIDIA modules
```bash
sudo akmods --force --rebuild
```

<br>

### Regenerate initramfs
```bash
sudo dracut --force
```

<br>

### Reboot
```
systemctl reboot -i
```

<br>

### Verify
```bash
mokutil --sb-state
modinfo nvidia | grep signer
nvidia-smi
```

<br>

### Reset Existing MOK Keys
- Removes existing enrolled Machine Owner Keys.
```bash
sudo mokutil --reset
```

<br>

### Generate New Signing Keys
- Creates a new key pair for signing NVIDIA kernel modules.
```bash
sudo kmodgenca -a -f
```

<br>

### Import Key
- Registers the new key with Secure Boot.
```bash
sudo mokutil --import /etc/pki/akmods/certs/public_key.der
```

<br>

### Rebuild NVIDIA Modules
- Rebuilds NVIDIA kernel modules and signs them.
```bash
sudo akmods --force --rebuild
```

<br>

---

<br>

## Verification
```bash
mokutil --sb-state
modinfo nvidia | grep signer
nvidia-smi
```

> Expected:
> - Secure Boot enabled
> - NVIDIA module signed
> - GPU detected
