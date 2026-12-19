## Symptoms

- Laptop runs hot
- Fans are too loud
- No custom fan curve available
- CoolerControl cannot detect hardware

<br>

---

<br>

## Solution
```bash
sudo dnf install lm_sensors -y
sudo sensors-detect
sensors

sudo pwmconfig

sudo dnf install dnf-plugins-core -y
sudo dnf copr enable codifryed/CoolerControl -y
sudo dnf install coolercontrol -y

sudo systemctl enable --now coolercontrold

sudo systemctl status coolercontrold
```

<br>

---

<br>

## Explanation

### Detect Hardware Sensors
- Scans for motherboard temperature and fan monitoring chips.
```bash
sudo sensors-detect
```

<br>

### Verify Detection
- Displays detected temperatures, voltages and fan speeds.
```bash
sensors
```

<br>

### Configure PWM Fan Control
- Creates a custom fan control profile.
```bash
sudo pwmconfig
```

<br>

### Install CoolerControl

> Provides a graphical interface for:
> - Temperature monitoring
> - Fan curves
> - Performance profiles

<br>

---

<br>

## Verification
```bash
systemctl status coolercontrold
```

Expected:
```text
Active: active (running)
```

<br>

---

<br>

## Notes
> Some laptop manufacturers lock fan control through firmware.
> In those cases CoolerControl may only provide monitoring.
