# RTL-SDR Remote Access Setup for Raspberry Pi 4

This Ansible playbook configures your Raspberry Pi 4 running Ubuntu 25.10 with RTL-SDR remote access capability.

## Prerequisites

1. Ansible installed on your control machine:
   ```bash
   pip install ansible
   # or
   sudo apt install ansible
   ```

2. SSH access to your Pi configured (password or key-based)

3. Your NooElec NESDR dongle plugged into the Pi

## Configuration

Edit `inventory.ini` if needed:
- Change `ansible_host=pi4` to the Pi's IP address if hostname doesn't resolve
- Change `ansible_user=ubuntu` if you're using a different user

## Running the Playbook

### Option 1: With password authentication
```bash
ansible-playbook -i inventory.ini rtl-sdr-setup.yml --ask-become-pass
```

### Option 2: With SSH key authentication
```bash
ansible-playbook -i inventory.ini rtl-sdr-setup.yml
```

### Option 3: With both SSH password and sudo password
```bash
ansible-playbook -i inventory.ini rtl-sdr-setup.yml --ask-pass --ask-become-pass
```

## What the Playbook Does

1. Updates apt cache
2. Installs `rtl-sdr` and `librtlsdr-dev` packages
3. Creates udev rules for non-root access to the SDR
4. Creates a systemd service that auto-starts rtl_tcp on boot
5. Enables and starts the rtl_tcp service
6. Opens port 1234 in the firewall (if ufw is active)

## Customization

You can override variables when running the playbook:

```bash
ansible-playbook -i inventory.ini rtl-sdr-setup.yml \
  -e "rtl_tcp_port=5555" \
  -e "rtl_tcp_sample_rate=2400000"
```

Available variables:
- `rtl_tcp_port`: Port for rtl_tcp server (default: 1234)
- `rtl_tcp_sample_rate`: Sample rate in Hz (default: 2048000)
- `rtl_tcp_user`: User to run the service as (default: ansible_user)

## Connecting from Remote Computers

After running the playbook, connect from your SDR software:

- **SDR#**: Set source to "RTL-SDR / TCP", enter `pi4:1234` (or Pi's IP)
- **GQRX**: Device string: `rtl_tcp=pi4:1234`
- **CubicSDR**: Add "RTL-TCP" device with `pi4` and port `1234`

## Troubleshooting

Check service status:
```bash
ssh ubuntu@pi4
sudo systemctl status rtl-tcp
```

View logs:
```bash
sudo journalctl -u rtl-tcp -f
```

Test the dongle locally:
```bash
rtl_test
```

Restart the service:
```bash
sudo systemctl restart rtl-tcp
```

## Manual Service Control

Stop the service:
```bash
sudo systemctl stop rtl-tcp
```

Disable auto-start:
```bash
sudo systemctl disable rtl-tcp
```

Re-enable:
```bash
sudo systemctl enable rtl-tcp
sudo systemctl start rtl-tcp
```
