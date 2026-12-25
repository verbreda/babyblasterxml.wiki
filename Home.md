# babyblasterxml

[![CI](https://github.com/verbreda/babyblasterxml/actions/workflows/ci.yml/badge.svg)](https://github.com/verbreda/babyblasterxml/actions/workflows/ci.yml)

`babyblasterxml` builds raw Ethernet test packets from XML definitions and prints
the resulting frame as a hex dump. It is designed for packet-generation and
protocol work on Linux systems where a full graphical capture tool is not
practical.

## Quick start

```bash
git clone --recurse-submodules https://github.com/verbreda/babyblasterxml.git
cd babyblasterxml

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel

./build/babyblasterxml examples/tx_udp.xml
```

Useful commands:

```bash
./build/babyblasterxml --help
./build/babyblasterxml --list-interfaces
man babyblasterxml
```

## Features

- XML packet definitions with bit-level field placement.
- Signed/unsigned integer, MAC, IPv4, IPv6, and hex byte-array field types.
- Automatic IPv4 total length, IPv4 header checksum, UDP length, and IPv4 UDP
  checksum fields.
- Strict validation of field widths, addresses, packet alignment, and packet
  size.
- A 2000-byte packet-buffer limit; oversized or malformed configurations are
  rejected.
- `pcap_iface_mgr` is vendored as a git submodule and linked for interface
  discovery, capture, raw-frame transmit, and packet statistics.
- Installed example configurations, a man page, and Debian packaging.

## Documentation

- [Building and installing](Building)
- [Command-line usage](Usage)
- [Packet configuration reference](Packet-Configuration)
- [Bundled examples](Examples)
- [Development, testing, and releases](Development)
- [Troubleshooting](Troubleshooting)

## License

MIT. See the repository `LICENSE` file.
