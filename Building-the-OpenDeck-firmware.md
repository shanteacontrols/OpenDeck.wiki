This page describes the current OpenDeck firmware build flow.

- [Prerequisites](#prerequisites)
- [Cloning the Repository](#cloning-the-repository)
- [Starting the Development Environment](#starting-the-development-environment)
- [Selecting a Target](#selecting-a-target)
- [Building the Firmware](#building-the-firmware)
- [Build Outputs](#build-outputs)

## Prerequisites

The officially supported host environments are Ubuntu 22.04 and 24.04 with:

* `docker-ce`
* [Visual Studio Code](https://code.visualstudio.com/docs/setup/linux)
* the [Remote Development extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)

Also ensure that your user account is in the `docker` group so that Docker commands can run without `sudo`.

## Cloning the Repository

Clone the repository:

```sh
git clone https://github.com/shanteacontrols/OpenDeck.git
cd OpenDeck
```

## Starting the Development Environment

From the repository root, run:

```sh
code .
```

VSCode will offer to reopen the repository in the devcontainer. Choose `Reopen in Container`.

The devcontainer is the supported build environment and contains the Zephyr toolchain plus the extra tools used by this repository.

## Selecting a Target

OpenDeck firmware is built for an OpenDeck `TARGET`.

Targets are defined under:

```text
app/boards/opendeck/
```

Examples of current targets include:

* `pico`
* `pico2`
* `discovery_f407g`
* `blackpill411`
* `nrf52840dk`
* `nrf5340dk`
* `opendeck31`
* `lilygo_t_eth_elite`

Each target selects:

* the OpenDeck hardware topology from `app/boards/opendeck/<target>/`
* the underlying Zephyr board layer declared by that target's `firmware.overlay`

More details on this split are documented in [app/boards/README.md](https://github.com/shanteacontrols/OpenDeck/blob/main/app/boards/README.md).

## Building the Firmware

From the repository root inside the devcontainer, run:

```sh
make TARGET=<target>
```

Example:

```sh
make TARGET=pico
```

This build uses Zephyr sysbuild and produces:

* the main OpenDeck application image
* the OpenDeck bootloader image
* a signed application image
* merged `hex` and `bin` release artifacts
* merged `uf2` artifacts on UF2-capable targets
* a wrapped `dfu.bin` application payload for bootloader-based firmware updates

If the build succeeds, the resulting files are placed under the target-specific build directory described below.

## Build Outputs

Build artifacts are generated under:

```text
build/app/<preset>/<build-type>/<target>/
```

For normal release builds this is usually:

```text
build/app/default/release/<target>/
```

`default` is the build preset and `release` is the default build type. If you
explicitly switch either one, the corresponding path component changes.

OpenDeck first builds the raw Zephyr application, then lets MCUboot signing
produce the application image used for updates. MCUboot remains responsible for
validating the signed image before it is started. The OpenDeck `dfu.bin` wrapper
adds a small OpenDeck DFU header and footer around that signed payload so the
application and bootloader can reject packages for the wrong target or malformed
transfers before writing them.

Important outputs are:

* `merged.hex`
  * merged bootloader + signed application image
* `merged.bin`
  * binary form of the merged bootloader + signed application image
* `merged.uf2`
  * merged bootloader + signed application image in UF2 form, generated on UF2-capable targets
* `app/zephyr/zephyr.signed.bin`
  * signed application binary used as the DFU payload
* `app/dfu.bin`
  * contains a DFU header, `app/zephyr/zephyr.signed.bin`, and a DFU footer

Raw Zephyr outputs inside nested image directories are intermediate artifacts.
For example, `app/zephyr/zephyr.bin` is the raw application image without the
MCUboot signature used by the update flow.

If you want to collect release artifacts from multiple targets into one directory, use:

```sh
./scripts/copy_release_binaries.sh
```

That helper copies the available merged outputs and `dfu.bin` payloads into a
flat `release/` directory:

* `<target>.hex`
* `<target>.bin`
* `<target>.uf2`, when a merged UF2 image exists
* `<target>.dfu.bin`

UF2 release files are copied only from `merged.uf2`; raw Zephyr UF2 outputs are
not copied because they do not represent the full OpenDeck release image.

For instructions on flashing the generated firmware to a board, see the relevant flashing page in the wiki.
