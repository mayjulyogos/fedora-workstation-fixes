## Purpose

Upgrade Fedora Workstation to a newer release using Fedora's official offline upgrade mechanism.

<br>

## When to Use

- Fedora 42 → Fedora 43
- Fedora 43 → Fedora 44
- Any supported Fedora major release upgrade

<br>

---

<br>

## Commands

```bash
sudo dnf upgrade --refresh
sudo dnf install dnf-plugin-system-upgrade

sudo dnf system-upgrade download --releasever=44 --allowerasing
sudo dnf system-upgrade reboot
```

<br>

---

<br>

## Post-Upgrade Cleanup (Optional)
- Remove orphaned or obsolete packages
```bash
sudo dnf system-upgrade clean
sudo dnf remove --duplicates
sudo dnf autoremove
```

<br>

- **Sync distribution packages** (optional, useful if any third-party repo lagged behind)
```bash
sudo dnf distro-sync
```

<br>

---

<br>

## Explanation

### Update Current System
 - Updates all installed packages before performing the major upgrade.
```bash
sudo dnf upgrade --refresh
```

<br>

### Install Upgrade Plugin
 - Provides Fedora's official release upgrade functionality.
```bash
sudo dnf install dnf-plugin-system-upgrade
```

<br>

### Download New Release Packages
 - Downloads all required packages for the target Fedora release.
```bash
sudo dnf system-upgrade download --releasever=44 --allowerasing
```

<br>

### Begin Upgrade
 - Reboots into the upgrade environment and installs the new release.
```bash
sudo dnf system-upgrade reboot
```

<br>

---

<br>

## Verification

```bash
cat /etc/fedora-release
```

Expected output:

```text
Fedora Linux 44
```
