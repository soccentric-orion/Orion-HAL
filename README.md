# Orion-HAL

## Overview

Orion-HAL is the C++17 hardware-abstraction and validation library for the STM32MP157F and its Cortex-M4 companion. It also defines the Protobuf/gRPC contracts and includes a standalone HAL gRPC server.

## How it fits

![How Orion-HAL fits in](docs/diagrams/system.drawio.svg)

Orion-Client builds against these sources, and Orion-Server and Orion-PySDK generate code from its `protos/`. meta-orion builds it into the Orion image.

## Getting started

See [Getting started](docs/getting-started.md).

Background: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
