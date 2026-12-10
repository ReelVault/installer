<div align="center">

<img src=".github/assets/banner.png" alt="ReelVault Installer" width="1200">

# ReelVault Installer

**Up and running in one command.**

[![Docs](https://img.shields.io/badge/docs-reelvault.org-00E676?style=for-the-badge)](https://reelvault.org/guide/getting-started)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20Docker-00E676?style=for-the-badge)](#install)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)

[Docs](https://reelvault.org/guide/getting-started) · [Windows](#windows) · [Linux](#linux) · [Docker](#docker) · [For maintainers](#for-maintainers)

</div>

Pick your platform and run one command. The installer downloads the latest server and web app, checks their SHA-256 checksums and sets everything up. Prefer not to install anything on the host? Use the Docker Compose file instead.

## What the installer does

- Downloads the latest server and web app releases — no version numbers to look up.
- Verifies both archives against their published SHA-256 checksums.
- Installs the files and adds a Start Menu shortcut (Windows) or a background service (Linux).
- Keeps your data when you upgrade, and uninstalls cleanly if you change your mind.

## Pick your install method

| 🪟 [Windows](#windows) | 🐧 [Linux](#linux) | 🐳 [Docker](#docker) |
|---|---|---|
| One line in PowerShell, plus a Start Menu shortcut | One line in a terminal, with an optional background service | One Compose file and a named volume for your data |

## Install

### Windows

Open PowerShell and run:

```powershell
irm https://raw.githubusercontent.com/ReelVault/installer/main/install/install.ps1 | iex
```

That's it — ReelVault is installed with a Start Menu shortcut. Open the shortcut, or visit http://localhost:3030.

Need a different port, or want other devices to connect? Download the script first, then run it with flags:

```powershell
irm https://raw.githubusercontent.com/ReelVault/installer/main/install/install.ps1 -OutFile install.ps1
.\install.ps1 -Remote        # reachable from other devices on your network
.\install.ps1 -Port 8080     # use another port
.\install.ps1 -Upgrade       # update and keep your data
```

Prefer a double-click? Download [`install/install.bat`](install/install.bat) and run it.

### Linux

In a terminal, run:

```bash
curl -fsSL https://raw.githubusercontent.com/ReelVault/installer/main/install/install.sh | bash
```

Want to change the defaults? Download the script first:

```bash
curl -fsSL -o install.sh https://raw.githubusercontent.com/ReelVault/installer/main/install/install.sh
bash install.sh --remote     # reachable from other devices on your network
bash install.sh --port 8080  # use another port
bash install.sh --upgrade    # update and keep your data
bash install.sh --uninstall  # remove ReelVault (add --purge to delete data too)
```

### Options

<details>
<summary>Show all installer options</summary>

| Option | Windows | Linux | What it does |
|---|---|---|---|
| Listen on the network | `-Remote` | `--remote` | Accept connections from other devices |
| Port | `-Port 8080` | `--port 8080` | HTTP port (default 3030) |
| Install folder | `-Dir` | `--dir` | Where to install |
| Server version | `-Version` | `--version` | Pin a server release (default: latest) |
| Web app version | `-WebVersion` | `--web-version` | Pin a web app release (default: latest) |
| Bundle ffmpeg | `-Full` | `--full` | Include a static ffmpeg and ffprobe |
| Offline server file | `-ServerFile` | `--server-file` | Install from a downloaded server archive |
| Offline web file | `-WebFile` | `--web-file` | Install from a downloaded web archive |
| Start at login | `-Autostart` | | Start ReelVault when you sign in |
| Skip the service | | `--no-service` | Do not register a background service |
| Update | `-Upgrade` | `--upgrade` | Replace the app and keep your data |
| Remove | `-Uninstall` (`-Purge`) | `--uninstall` (`--purge`) | Remove ReelVault, and optionally its data |

</details>

### Docker

```bash
mkdir reelvault && cd reelvault
curl -fsSLO https://raw.githubusercontent.com/ReelVault/installer/main/docker-compose.yml
docker compose up -d
```

Then open http://localhost:3030 and create your admin account. Your data goes into the `reelvault-data` volume, so it survives container restarts.

To let the server scan your movies, uncomment the media mount in `docker-compose.yml` and point it at your folder:

```yaml
    volumes:
      - reelvault-data:/data
      - /srv/media:/media:ro
```

Want nginx instead of the built-in web server? Use the `web` profile. It expects a built site in `../website/dist`:

```bash
docker compose --profile web up -d
```

## Offline installs

Installing on a machine without internet? Download the release archives yourself and pass them with `--server-file` and `--web-file` (or `-ServerFile` and `-WebFile`). The installer will use those files and skip the download.

## For maintainers

This section is about building and publishing releases, not about using the installers.

<details>
<summary>Release model</summary>

| Repository | Artifact | Used by |
|---|---|---|
| `reelvault` | `ReelVault-Server-<version>-<platform>.tar.gz` (or `.zip` on Windows), with `SHA256SUMS.txt` | Server updates from the admin panel, installers |
| `website` | `reelvault-web-<version>.zip`, with `release.json` and `SHA256SUMS.txt` | Web updates from the admin panel, installers |
| `installer` | Bundles: `ReelVault-<serverVersion>-web<webVersion>-<platform>[-full]` | Fresh installs from one file |
| `installer` | Image `ghcr.io/reelvault/server:<serverVersion>-web<webVersion>` and `:latest` | Docker deployments |

- Installers don't need updating themselves. They always fetch the **latest** server and web release when you run them.
- The server and web app are released separately, and you can update each from the admin panel whenever you like.
- Bundles are optional: they pack the same archives into a single offline file. `--full` (`-Full`) also includes a pinned, static ffmpeg and ffprobe. Component releases don't include ffmpeg — only bundles do.
- Pushing a `v*` tag in a component repository builds and publishes its release. In this repository, pushing a `v*` tag builds the bundles and attaches them to the release, together with `Dockerfile`, `docker-compose.yml` and the nginx config.
- The same tag also runs **Docker image**, which builds the server image from the latest releases and pushes it to GitHub Container Registry. The first push creates a private package. Make it public in the package settings, otherwise `docker compose up` won't be able to pull it.

```bash
# Server release: push a tag that matches package.json
git tag v1.3.0 && git push origin v1.3.0

# Web release: push a tag that matches package.json
git tag v1.3.0 && git push origin v1.3.0

# Bundle, locally
./scripts/assemble.sh 1.3.0 1.3.0 --full     # writes dist/bundles/ and SHA256SUMS.txt
```

You can also run **Actions → Release server** or **Release web** by hand, with an optional version. CI checks that the tag matches `package.json` before it publishes.

</details>

<details>
<summary>Build the Docker image locally</summary>

The published image runs the released builds, not a source build. To build your own copy instead of pulling it:

```bash
./scripts/build-docker.sh 1.3.0 1.3.0 --tag reelvault/server:local
```

</details>

Contributions are welcome — see [CONTRIBUTING.md](https://github.com/ReelVault/.github/blob/main/CONTRIBUTING.md).

## License

GPL-3.0-only. See [LICENSE](LICENSE).
