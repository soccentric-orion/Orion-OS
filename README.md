# Orion-OS

## Overview

Orion-OS is the containerised Yocto build system for Orion on the ST STM32MP1 family. It uses `kas` inside Docker; the default board is the STM32MP157F-DK2.

## How it fits

![How Orion-OS fits in](docs/diagrams/system.drawio.svg)

Its kas configuration includes the meta-orion layer and the Yocto layer from Orion-Instrumentation.

## Getting started

See [Getting started](docs/getting-started.md).

Background: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
