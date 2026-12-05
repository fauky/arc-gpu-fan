# Intel Arc GPU Fan Wake (`arc-gpu-fan`)

A lightweight Bash daemon that works around stale Intel Arc GPU temperature readings after GPU workloads (such as vLLM inference) finish. Stale high readings can cause temperature-controlled system fans to continue running at high speed even after the GPUs have cooled.

The script periodically invokes `vulkaninfo` to wake idle GPUs and encourage the driver to refresh its temperature readings. It does not directly control fan speeds, change thermal limits, or modify driver settings.

## Features

- Supports Intel GPUs using both `xe` and `i915`, including mixed-driver systems.
- Discovers GPUs by PCI address through sysfs on every polling cycle.
- Reads temperatures directly from kernel hwmon sensors.
- Uses `nvtop` and `jq` to check GPU utilization without relying on GPU array ordering.
- Runs at most one Vulkan wake-up command per polling cycle.
- Skips wake-ups when any monitored Intel GPU is busy or utilization is unavailable.
- Supports systemd, configurable global and per-GPU thresholds, and single-cycle testing.

## How it works

1. Discover Intel PCI devices bound to `xe` or `i915`.
2. Read their hwmon temperatures (`temp2_input` for `xe`, `temp1_input` for `i915`).
3. If no readable temperature exceeds its effective temperature threshold, wait until the next poll.
4. Otherwise, sample utilization using `nvtop -s -d 10`.
5. If all discovered Intel GPUs have valid utilization readings at or below the utilization threshold, run `vulkaninfo --summary` once.
6. Sleep for the configured polling interval and repeat.

The wake-up is repeated as needed until temperatures fall below or reach the threshold. Other vendors' GPUs are excluded from the Intel utilization check, although Vulkan enumeration may also initialize them.

## Requirements

- Linux with Bash, sysfs and Intel `xe` and/or `i915` kernel drivers.
- Working Intel Vulkan driver (Mesa ANV or another compatible implementation).
- `nvtop 3.4.0` or newer with working Intel utilization reporting in JSON snapshot mode.
- `jq`, `vulkaninfo`, and GNU `timeout` (coreutils).
- systemd for optional service management.

On Debian / Proxmox VE, run as root:

```sh
apt update
apt install nvtop jq vulkan-tools mesa-vulkan-drivers coreutils pciutils
```

## Installation

Download the latest `arc-gpu-fan` script:

```sh
curl -fsSL https://raw.githubusercontent.com/fauky/arc-gpu-fan/main/arc-gpu-fan -o arc-gpu-fan
```

Alternatively, using `wget`:

```sh
wget https://raw.githubusercontent.com/fauky/arc-gpu-fan/main/arc-gpu-fan -O arc-gpu-fan
```

Install the script with executable permissions:

```sh
sudo install -m 0755 arc-gpu-fan /usr/local/bin/arc-gpu-fan
```

Remove the downloaded copy:

```sh
rm arc-gpu-fan
```

Test one polling cycle before enabling the systemd service:

```sh
usr/local/bin/arc-gpu-fan --once -l DEBUG
```


## Systemd Service

To run `arc-gpu-fan` automatically in the background and start it at boot, create a systemd service.

### Create the service unit

```sh
sudo tee /etc/systemd/system/arc-gpu-fan.service > /dev/null <<'EOF'
[Unit]
Description=Intel Arc GPU Fan Wake (workaround for frozen temp sensor)

[Service]
Type=simple
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/usr/local/bin/arc-gpu-fan
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
EOF
```

### Enable and start the service

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now arc-gpu-fan.service
```

### Configure custom temperature thresholds per GPU (optional)

Identify the PCI addresses of your Intel GPUs:

```sh
lspci -Dnn -d 8086: | grep -Ei 'VGA|Display|3D'
```

Create a systemd override:

```sh
sudo systemctl edit arc-gpu-fan.service
```

Add the following configuration:

```ini
[Service]
ExecStart=
ExecStart=/usr/local/bin/arc-gpu-fan --threshold 40 --gpu-threshold 0000:0b:00.0=55
```

Replace `0000:0b:00.0` with the actual PCI address of your GPU.

In this example, a temperature threshold of 40°C is used for all GPUs except the specified GPU, which has 55°C threshold.

Apply the changes:

```sh
sudo systemctl daemon-reload
sudo systemctl restart arc-gpu-fan.service
```

### Manage the service

Check service status:

```sh
sudo systemctl status arc-gpu-fan.service
```

View live logs:

```sh
sudo journalctl -u arc-gpu-fan.service -f
```

Restart the service:

```sh
sudo systemctl restart arc-gpu-fan.service
```

Stop the service:

```sh
sudo systemctl stop arc-gpu-fan.service
```

Disable automatic startup and stop the service:

```sh
sudo systemctl disable --now arc-gpu-fan.service
```

### Uninstall

To completely remove the service and executable:

```sh
sudo systemctl disable --now arc-gpu-fan.service
sudo rm -f /etc/systemd/system/arc-gpu-fan.service
sudo rm -rf /etc/systemd/system/arc-gpu-fan.service.d
sudo rm -f /usr/local/bin/arc-gpu-fan
sudo systemctl daemon-reload
```

## Configuration

```text
arc-gpu-fan [--threshold °C] [-i seconds] [-u percent] [-l ERROR|WARN|INFO|DEBUG] [--gpu-threshold PCI=°C] [--once]
```

| Option | Default | Description |
| --- | --- | --- |
| `--threshold` | `40` | Global temperature threshold in °C; wake only above this value. |
| `--gpu-threshold PCI=°C` | None | Override the threshold for a specific GPU by its full PCI address. Repeat for multiple GPUs. |
| `-i` | `30` | Seconds to sleep between polling cycles. |
| `-u` | `5` | Maximum GPU utilization (%) considered idle. |
| `-l`, `--log-level` | `WARN` | Logging verbosity. |
| `--once` | Disabled | Run one polling cycle and exit. |
| `-h`, `--help` | — | Show usage. |

Temperature, interval and utilization arguments must be integers. The temperature range is 0–150°C, the interval must be positive, and utilization must be 0–100%. `LOG_LEVEL` may also be set through the environment; the command-line option takes precedence.

Example:

```sh
/usr/local/bin/arc-gpu-fan --threshold 45 -i 30 -u 5 -l INFO
```

### Find GPU PCIe addresses

Install `pciutils` if `lspci` is unavailable. List Intel graphics devices with their full PCI addresses:

```sh
lspci -Dnn -d 8086: | grep -Ei 'VGA|Display|3D'
```

The first field of each line is the PCI address (domain:bus:device.function), for example `0000:0b:00.0`. Use the full address, including the domain and function. Identify the GPU by its model name. To list devices bound to either supported driver:

```bash
ls -d /sys/bus/pci/drivers/{xe,i915}/????:??:??.? 2>/dev/null
```

### Configure individual GPU thresholds

Different GPUs can have different normal idle temperatures. For example, an Arc A750 may idle at 48°C while Arc B580 cards idle at 34–36°C. A global threshold of 40°C would otherwise cause repeated wake-ups for the A750.

Assuming the A750 is at `0000:0b:00.0` (replace this example with your actual address):

```sh
/usr/local/bin/arc-gpu-fan --threshold 40 --gpu-threshold 0000:0b:00.0=55
```

| GPU | Example idle temperature | Effective threshold |
| --- | --- | --- |
| Arc A750 | 48°C | 55°C |
| Arc B580 #1 | 34°C | 40°C |
| Arc B580 #2 | 36°C | 40°C |

A temperature equal to its threshold does not trigger a wake-up. A temperature above its threshold triggers a wake-up only if all monitored Intel GPUs have valid idle utilization readings.

Repeat `--gpu-threshold` to configure multiple devices:

```sh
/usr/local/bin/arc-gpu-fan --threshold 40 \
    --gpu-threshold 0000:0b:00.0=55 \
    --gpu-threshold 0000:04:00.0=45
```

Test the effective thresholds before deploying:

```sh
/usr/local/bin/arc-gpu-fan --threshold 40 \
    --gpu-threshold 0000:0b:00.0=55 --once -l DEBUG
```

**Sample Output**

```sh
/usr/local/bin/arc-gpu-fan --threshold 40 \
  --gpu-threshold 0000:0b:00.0=55 --once -l DEBUG

# Sample Output
INFO: Monitoring xe/i915: threshold=40°C interval=30s utilization=5%
DEBUG: 0000:0f:00.0 (xe): 37.0°C (threshold=40°C)
DEBUG: 0000:13:00.0 (xe): 38.0°C (threshold=40°C)
DEBUG: 0000:0b:00.0 (i915): 49.0°C (threshold=55°C)
```


### Threshold precedence

The effective threshold for each GPU is selected in this order (highest priority first):

1. `--gpu-threshold PCI=°C`: individual GPU override.
2. `--threshold °C`: global command-line threshold for GPUs without an override.
3. `THRESHOLD=45`: built-in default in the script, used when no global command-line threshold is supplied.

## Run as a systemd service

Create `/etc/systemd/system/arc-gpu-fan.service` as root:

```sh
cat > /etc/systemd/system/arc-gpu-fan.service <<'UNIT'
[Unit]
Description=Intel Arc GPU Fan Wake (workaround for frozen temp sensor)

[Service]
Type=simple
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/usr/local/bin/arc-gpu-fan
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
UNIT
```

Reload systemd, enable startup at boot, and start the service:

```sh
systemctl daemon-reload
systemctl enable --now arc-gpu-fan.service
```

Check status and follow logs:

```sh
systemctl status arc-gpu-fan.service
journalctl -u arc-gpu-fan.service -f
```

To customize arguments, run `systemctl edit arc-gpu-fan.service` and add:

```ini
[Service]
ExecStart=
ExecStart=/usr/local/bin/arc-gpu-fan --threshold 40 --gpu-threshold 0000:0b:00.0=55 -i 60 -u 5 -l INFO
```

Replace the example PCI address with your actual GPU address. The empty `ExecStart=` clears the original command before setting its replacement.

Then apply the change:

```sh
systemctl daemon-reload
systemctl restart arc-gpu-fan.service
```

To stop the service and disable automatic startup:

```sh
systemctl disable --now arc-gpu-fan.service
```

## Troubleshooting

### Intel GPU utilization unavailable or GPU list incomplete

The script deliberately skips wake-ups when utilization is missing, invalid, or the detected Intel GPU list does not match the snapshot. Check `nvtop` version and JSON output as described above. If a newer binary is installed, verify that `/usr/local/bin/nvtop` works and that the service PATH prioritizes it.

### Verify nvtop compatibility

Older packaged versions of `nvtop` may report `gpu_util: null` for Intel GPUs. Version 3.4.0 is recommended for this setup.

```sh
nvtop --version
nvtop -s -d 10 | jq '.[] | {device_name, gpu_util, temp}'
```

**Build nvtop if installed version is lower than 3.4.0**

```sh
apt install git cmake build-essential libncurses-dev libdrm-dev libudev-dev

git clone --depth 1 --branch 3.4.0 https://github.com/Syllo/nvtop.git /tmp/nvtop

cmake -S /tmp/nvtop -B /tmp/nvtop/build \
    -DCMAKE_BUILD_TYPE=Release \
    -DNVIDIA_SUPPORT=OFF \
    -DAMDGPU_SUPPORT=ON \
    -DINTEL_SUPPORT=ON

cmake --build /tmp/nvtop/build -j"$(nproc)"
cmake --install /tmp/nvtop/build

rm -rf /tmp/nvtop

hash -r
```

### No wake-up while another GPU is busy

This is intentional. `vulkaninfo` can enumerate multiple GPUs, so the script waits until all monitored Intel GPUs are idle to minimize interference with inference workloads.

### No temperature available

Check that the driver is bound and exposes the expected hwmon sensor:

```sh
ls -l /sys/bus/pci/drivers/{xe,i915}/ 2>/dev/null
find -L /sys/class/hwmon -maxdepth 2 -name 'temp*_input' -print
```

### Vulkan initialization fails

Run `vulkaninfo --summary` manually on the host and check the installed Vulkan drivers and device permissions. Use DEBUG logging to diagnose the wake-up command.

### No messages in the journal

The default log level is WARN. Normal operation may produce no output. Use `-l INFO` or `-l DEBUG` to inspect monitoring activity.

## Limitations

- This is a workaround, not a fix for the underlying kernel or firmware issue.
- The temperature threshold is a wake-up trigger, not a fan curve or a thermal safety limit.
- A GPU idling above its effective threshold can produce unnecessary `vulkaninfo` calls. Use a per-GPU override above its normal idle temperature to avoid this.
- Utilization is sampled, so a workload can start after the idle check. The script cannot guarantee zero interference with inference.
- The wake-up may be delayed indefinitely if another Intel GPU remains busy or utilization cannot be read.
- Sensor availability and temperature refresh behavior depend on the installed kernel, hardware and Vulkan driver.
- Keep normal hardware thermal protection and fan control enabled.
