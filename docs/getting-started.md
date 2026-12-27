# Getting started

## Prerequisites

Docker, access to the layer repositories, ample disk space and, for flashing, the target hardware.

```bash
make setup
```

## Build

```bash
make image orion
make sdk orion
make swu
```

## Run

Flash the built image to an SD card, replacing `/dev/sdX` with the correct device (this overwrites it):

```bash
make flash orion DEVICE=/dev/sdX
```

## Test

There is no unit test directory. This bitbakes the Instrumentation recipe as a wiring check:

```bash
make test-wiring
```

## Troubleshooting

The Orion-Instrumentation recipe does not list `stm32mp15-disco` as compatible (see `kas/repos/orion-instrumentation.yaml`), so building it for this board, including `make test-wiring`, is expected to fail.
