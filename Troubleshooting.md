# Troubleshooting

## Configure fails because `pcap_iface_mgr` is missing

Initialize the submodule:

```bash
git submodule update --init --recursive
```

The `third_party/pcap_iface_mgr` directory must contain the submodule contents,
not be an empty directory.

## `libpcap` or `pcap.h` is missing

Install the development package:

```bash
sudo apt-get install libpcap-dev
```

Then rerun CMake from a clean build directory.

## CMake reports an old version

CMake 3.16 or newer is required. Check with:

```bash
cmake --version
```

## `--list-interfaces` shows no useful interfaces

Some pcap pseudo-devices (`any`, `nflog`, `nfqueue`, `dbus-*`, and Bluetooth
devices) do not have a MAC or IPv4 address. Physical interfaces should show
them. If none appear, verify libpcap is installed and that the process can
enumerate interfaces.

## Packet capture or injection fails with permissions

Building and printing frames does not need privileges. Live capture/injection
needs `CAP_NET_RAW` and `CAP_NET_ADMIN` or root. The installed package applies:

```bash
sudo setcap cap_net_raw,cap_net_admin=eip /usr/sbin/babyblasterxml
```

Check with:

```bash
getcap /usr/sbin/babyblasterxml
```

## Configuration is rejected

Common causes:

- Missing `<transmit>` or `name` attribute.
- More than one `<transmit>` element, an extra top-level element, or otherwise
  malformed XML. The `<transmit>` element must be the document's only root.
- Unknown field `type` or `format`.
- A field with no `value` that is not one of the automatic fields.
- Zero-length field.
- Integer wider than 32 bits.
- MAC, IPv4, or IPv6 field with the wrong width.
- MAC/IP/byte-array field at a non-byte-aligned offset.
- Byte-array value shorter or longer than the declared length.
- Total packet not a multiple of 8 bits.
- Total packet larger than 2000 bytes.

Read the error message; it names the failing field.

## IPv4 total length or checksum looks wrong

The automatic IPv4 fields depend on field names:

- `ipv4.version` records the IPv4 header start.
- `ipv4.ihl` supplies the header length; the default is 5 (20 bytes).
- `ipv4.total-length` and `ipv4.header-checksum` are filled at the end.

If you rename those fields, provide explicit values or update the builder.
For IPv4 options, set `ipv4.ihl` correctly (6 for a 24-byte header, etc.).

## ICMP checksum fails

The builder does not calculate ICMP checksums. The example checksum
(`0xf4c9`) is valid only for its exact identifier, sequence, type, code, and
payload. Recompute the checksum after changing any ICMP bytes.

## ARP frame is shorter than 60 bytes

The ARP examples include 18 zero padding bytes after the 42-byte ARP frame.
Ethernet frames need at least 60 bytes excluding FCS. If you create a smaller
ARP frame, add padding explicitly.

## Raw L2 length field does not match the payload

For 802.3-style frames, the two-byte field after the source MAC is a length,
not an EtherType. Set it to the number of payload bytes. `tx_eth_raw.xml` uses
`0x002e` for 46 payload bytes.

## Tests fail

Run from the repository root and use `-DBUILD_TESTING=ON`. The packet-builder
test expects the `examples/` directory to remain in the source tree. If you
renamed or removed examples, update `tests/babyblasterxml_tests.cpp` as well.

For CI-only failures, compare your local compiler and CMake version with the
workflow logs. Release builds treat project warnings as errors.
