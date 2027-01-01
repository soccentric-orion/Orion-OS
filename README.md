# Orion-OS

Yocto build system for the Orion Linux image on ST STM32MP1.

Orion-OS uses [kas](https://kas.readthedocs.io) in a Docker container to build flashable images and cross-compilation SDKs for the STM32MP157F-DK2 Discovery kit. Your host needs Docker and Make, not a Yocto setup.

## Features

- Production and validation images from one command
- A/B system slots with OTA updates through SWUpdate
- SDK and extensible SDK (eSDK), as installers or Docker images

## Status

The build configuration is complete, but no build, boot or update result on real hardware is recorded in this repository. Treat images as development builds.

Known gaps:

- **Instrumentation is not in the image.** Its recipe does not list this board's machine (`stm32mp15-disco`) as compatible.
- **Builds are not reproducible yet.** All layers follow a branch (`scarthgap` or `master`) instead of a commit, so two builds can use different sources.
- **OTA packaging is untested.** `make swu` looks for a kernel file named `Image`; check that your build produces one.

## Supported boards

| Board | Yocto machine | Hardware |
|---|---|---|
| `orion` (default) | `stm32mp15-disco` | STM32MP157F-DK2 Discovery kit |

Building accepts ST's end-user licence for this machine (`ACCEPT_EULA_stm32mp15-disco` in `kas/common.yaml`).

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make, Git and curl
- `bmaptool` to flash the image (package `bmap-tools` on Ubuntu)
- Plenty of free disk space: a Yocto build can take 100 GB or more
- Network access; the first build downloads all sources and takes hours
- A card or disk of 32 GB or more

```bash
git clone https://github.com/soccentric-orion/Orion-OS.git
cd Orion-OS
make setup          # check Docker and add missing plugins
make build orion
```

Find the name of your card or disk with `lsblk`, then write the production image to it. **This erases the device.**

```bash
make flash orion DEVICE=/dev/sdX
```

Images are also copied to `deploy/images/orion_<timestamp>/`.

## Images

| Image | Use |
|---|---|
| `orion-image-production` | For products; no validation client |
| `orion-image-ivv` | Adds Orion-Client for verification and validation |

Both images include Orion-HAL, WebConfig and an SSH server. `make build` builds both. To build one, add `IMAGE_TARGET=orion-image-production`.

### Logging in

The `orion` account is locked and has no password. Add an SSH key to log in.

### Disk layout

| # | Label | Size | Purpose |
|---|---|---|---|
| 1 | `boot` | 512 MiB | Kernel, device tree and boot configuration |
| 2 | `rootfs-a` | 8 GiB | System slot A, active after flashing |
| 3 | `rootfs-b` | 8 GiB | System slot B, written by updates |
| 4 | `home` | 512 MiB | User data, kept by updates |

## OTA updates

`make swu` rebuilds the image and packs it as `deploy/swu/<board>_<timestamp>/<board>-<version>.swu`. Set the version with `SWU_VERSION=`; the default is a timestamp.

To sign updates, create a key pair after the first build has checked out the layer:

```bash
./scripts/generate-swu-keys.sh
```

This writes the private key to `meta/meta-orion/swupdate/keys/swupdate-private.pem` and the public key into the layer. Never commit the private key. Without it, `make swu` prints a warning and packs an unsigned update.

## Commands

| Command | Purpose |
|---|---|
| `make build orion` | Build and deploy the images (`make image` is the same) |
| `make rebuild-image orion` | Clean the image recipe and build again |
| `make shell orion` | Open a BitBake shell in the build container |
| `make sdk orion` | Build the SDK installer into `deploy/sdk/` |
| `make esdk orion` | Build the eSDK installer into `deploy/esdk/` |
| `make sdk-image orion` | Build the SDK and a Docker image that contains it |
| `make clean` | Remove `build/` |
| `make clean-all` | Remove `build/` and the download and build caches |
| `make help` | List every target |

The board name is optional and defaults to `orion`. `make completion` adds tab completion to Bash.

## Testing

There is no automated test suite here; `make test` and `make lint` only print a notice. `make test-wiring` is expected to fail until the Instrumentation recipe supports this board.

## Repository layout

| Path | Contents |
|---|---|
| `kas/` | Board file, shared configuration and layer sources |
| `docker/` | Build, SDK and eSDK containers |
| `scripts/` | Update signing |
| `feature/` | Feature and layout notes |

`build/`, `deploy/`, `cache/` and the checked-out layers are created by the build and are not committed.

## How it fits

![How Orion-OS fits in](docs/diagrams/system.drawio.svg)

The kas configuration pulls in [meta-orion](https://github.com/soccentric-orion/meta-orion) for the Orion image and applications, ST's [meta-st-stm32mp](https://github.com/STMicroelectronics/meta-st-stm32mp) for board support, and the Yocto layer from [Orion-Instrumentation](https://github.com/soccentric-orion/Orion-Instrumentation).

## Documentation

- [Getting started](docs/getting-started.md)
- [Project summary and feature status](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
