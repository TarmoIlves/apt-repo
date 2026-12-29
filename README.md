# TarmoIlves APT Repository

GPG-signed APT repository hosted via GitHub Pages for Debian, Ubuntu, and Linux Mint packages (`Architecture: all`), offering separate **`stable`** and **`dev`** channels.

**Hosted URL:** `https://tarmoilves.github.io/apt-repo`  
**GPG Fingerprint:** `5BA1 9A10 48A6 C7EA 1780 5486 0288 94DC 8A16 B053`

## Quick Install — Stable Channel (Recommended)

1. Add the signing key and `stable` repository (one-time setup):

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

2. Install packages (and receive automatic stable updates via `sudo apt upgrade`):

```bash
sudo apt install boinc-mon
```

## Opt-in Dev / Pre-release Testing Channel (`Suites: dev`)

The `dev` suite tracks the newest pre-release test builds (`X.Y.1+`) as well as new stable releases (`X.Y.0`), keeping `Suites: stable` users completely isolated from test builds.

After importing the signing key above, configure `Suites: dev` instead of `Suites: stable`:

```bash
sudo tee /etc/apt/sources.list.d/tarmoilves.sources >/dev/null <<'EOF'
Types: deb
URIs: https://tarmoilves.github.io/apt-repo
Suites: dev
Components: main
Signed-By: /etc/apt/keyrings/tarmoilves-apt.gpg
EOF
sudo apt update
sudo apt install boinc-mon gridcoin-mon
```

To return to stable releases later, change `Suites: dev` back to `Suites: stable` and run `sudo apt update` (you will automatically rejoin the next stable `X.Y.0` release, or downgrade immediately with `sudo apt install --allow-downgrades boinc-mon`).

## Available Packages

- **`boinc-mon`** — GTK 4 desktop and interactive terminal monitor for local and remote BOINC clients ([TarmoIlves/boinc_mon](https://github.com/TarmoIlves/boinc_mon)).
- **`gridcoin-mon`** — GTK 4 desktop and interactive terminal monitor & controller for local and remote Gridcoin (`gridcoinresearchd`) daemons ([TarmoIlves/gridcoin_mon](https://github.com/TarmoIlves/gridcoin_mon)).

## Removal

```bash
sudo apt remove boinc-mon gridcoin-mon
sudo rm -f /etc/apt/sources.list.d/tarmoilves.sources /etc/apt/keyrings/tarmoilves-apt.gpg
sudo apt update
```
