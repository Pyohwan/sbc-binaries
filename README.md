# sbc-binaries

Pre-built binaries for SBC (Single Board Computer) devices running Linux.

Binaries are distributed via [GitHub Releases](https://github.com/Pyohwan/sbc-binaries/releases).

## Supported Devices

| Device | OS | Architecture |
|--------|----|--------------|
| TOPST D3-G | Ubuntu 22.04 | aarch64 |

## Installation

Each release includes an `install.sh` script. Download the tarball and run:

```bash
tar xf <package>.tar.gz
sudo bash install.sh
```

## Releases

Tags follow the format: `<device>/<package>-<version>`

Example: `topst-d3g/ptyxis-50.1`

## License

Each package retains its original license. See individual release notes for details.
