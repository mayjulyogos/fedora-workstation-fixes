## Symptoms

- Brightness keys do nothing
    
- Brightness slider moves but screen brightness does not change
    
- Screen remains at maximum brightness
    
<br>

---

<br>

## Cause

> Some NVIDIA Optimus laptops expose multiple backlight interfaces. Fedora may select the wrong interface, causing brightness controls to stop working.

<br>

---

<br>

## Solution
- Modify grub file
```bash
sudo nano /etc/default/grub
```

<br>

- Replace grub file with these following lines
```text
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="rhgb quiet rd.driver.blacklist=nouveau,nova_core modprobe.blacklist=nouveau,nova_core nvidia-drm.modeset=1 nvidia-drm.fbdev=1 acpi_backlight=native"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true
```

<br>

- Rebuild grub
```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

<br>

- Restart to apply changes
```bash
systemctl reboot -i
```

<br>

---

<br>

## Explanation
> The kernel parameter:
> ```text
> acpi_backlight=native
> ```
> This forces Linux to use the native laptop backlight interface instead of alternative ACPI implementations.

<br>

---

<br>

## Verification
> After reboot:
> - Use brightness keys
> - Move the GNOME brightness slider
> - Confirm screen brightness changes

<br>

---

<br>

## Notes
> This fix is primarily intended for NVIDIA Optimus laptops.
