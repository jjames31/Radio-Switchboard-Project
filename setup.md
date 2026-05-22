# Setup Guide

This document covers the base system preparation for the Raspberry Pi, the service template workflow, and the pieces that still need to be implemented for the SDR stack.

## Install Requirements

Update the system and install the core packages:

```text
sudo apt update
sudo apt full-upgrade -y

sudo apt install -y \
  git \
  curl \
  wget \
  vim \
  htop \
  tmux \
  python3 \
  python3-pip \
  python3-venv \
  ufw
```

## Enable SSH

Enable remote shell access so the Pi can be managed without needing a local display:

```text
sudo systemctl enable ssh
sudo systemctl start ssh
```

## Configure the Firewall

Allow SSH and the switchboard web interface through `ufw`:

```text
sudo ufw allow ssh
sudo ufw allow 8080/tcp
sudo ufw enable
```

## Service Template Setup

The file `Templates/example.service` is a starter `systemd` unit. Copy it, rename it for the SDR service you are deploying, and replace the placeholders with real values.

Open a new service file:

```text
sudo nano /etc/systemd/system/<service-name>.service
```

Replace the placeholders as follows:

- `<service description>`: A clear human-readable name for the service.
- `<working-directory>`: The directory `systemd` should switch into before starting the service.
- `<command to start the service>`: The full command used to launch the SDR backend or application.

Example:

```text
WorkingDirectory=/path/to/project/switchboard
ExecStart=/path/to/project/switchboard/venv/bin/uvicorn switchboard:app --host 0.0.0.0 --port 8080
```

After saving the unit file, reload `systemd` and enable the service:

```text
sudo systemctl daemon-reload
sudo systemctl enable <service-name>.service
```

If you want the service to start immediately as well:

```text
sudo systemctl start <service-name>.service
```

## Custom IQ Streamer Setup

`Templates/CustomIQStreamer.py` is the starting point for the Custom IQ streamer implementation. Once that script is adapted for the target workflow, create a dedicated `systemd` service for it using the same template process described above.

## Switchboard Setup

The switchboard service itself should also run under `systemd` so it starts reliably on boot and can be managed with standard service commands. A working example is available in `sdr-switchboard.service`.
