# Getting started

## Prerequisites

Docker, usable without sudo.

```bash
make setup
```

## Build

```bash
make build   # Docker cross-build for ARM64
```

## Run

Deploy and run the module test applications on a target (set `IP_A`, `HAL_SSH_USER`, `HAL_SSH_PASS` as needed):

```bash
make run-a
```

## Test

```bash
make test   # CTest in Docker (ARM64 via QEMU)
```

## Troubleshooting

Most module tests need Linux device nodes or peripherals, so a passing build does not establish hardware behaviour.
