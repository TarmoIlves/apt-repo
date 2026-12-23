# TarmoIlves APT Repository

GPG-signed APT repository hosted via GitHub Pages for Debian, Ubuntu, and Linux Mint packages (`Architecture: all`).

**Hosted URL:** `https://tarmoilves.github.io/apt-repo`  
**GPG Fingerprint:** `5BA1 9A10 48A6 C7EA 1780 5486 0288 94DC 8A16 B053`

## Quick Install (Debian 12/13, Ubuntu 22.04/24.04+, Linux Mint 21/22+)

1. Add the signing key and repository (one-time setup):

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://tarmoilves.github.io/apt-repo/public.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/tarmoilves-apt.gpg
sudo tee /etc/apt/sources.list.d/tarmoilves.sources >/dev/null <<'EOF'
Types: deb
URIs: https://tarmoilves.github.io/apt-repo
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/tarmoilves-apt.gpg
EOF
sudo apt update
```

2. Install packages (and receive automatic updates via `sudo apt upgrade`):

```bash
sudo apt install boinc-mon
```

## Available Packages

- **`boinc-mon`** — GTK 4 desktop and interactive terminal monitor for local and remote BOINC clients ([TarmoIlves/boinc_mon](https://github.com/TarmoIlves/boinc_mon)).

## Removal

```bash
sudo apt remove boinc-mon
sudo rm -f /etc/apt/sources.list.d/tarmoilves.sources /etc/apt/keyrings/tarmoilves-apt.gpg
sudo apt update
```
