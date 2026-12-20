# Command-line usage

## Synopsis

```text
babyblasterxml <tx_config>
babyblasterxml --list-interfaces
babyblasterxml --help
```

## Options

- `<tx_config>` — path to an XML transmit configuration.
- `--list-interfaces` — list interfaces discovered through
  `pcap_iface_mgr::discover_interfaces()`, including the interface name and,
  when available, MAC and IPv4 addresses.
- `-h`, `--help` — print a short usage summary.
- `man babyblasterxml` — read the complete installed manual page.

## Build and print a packet

```bash
./build/babyblasterxml examples/tx_udp.xml
```

The output includes the configuration name, period, thread count, packet
length, and a hex dump. A successful run exits `0`.

Example:

```text
Name:         tx_udp
Period (us):  1000000
Thread count: 1
Packet length (B): 78
Packet:

01 00 5e 00 00 01 ...
```

## List interfaces

```bash
./build/babyblasterxml --list-interfaces
```

Example output:

```text
wlo1 mac=9c:97:1b:b4:0e:e7 ipv4=192.168.1.147
lo ipv4=127.0.0.1
any
```

Some pcap pseudo-devices are expected to have no MAC or IPv4 address.

## Exit status

- `0` — the packet was built and printed, or the requested listing/help was
  produced.
- `1` — the configuration was missing, unreadable, invalid, or too large; or
  interface discovery failed.

## Privileges

Building and printing packet definitions does not require special privileges.
Opening live interfaces, capturing, and injecting raw frames require
`CAP_NET_RAW`/`CAP_NET_ADMIN` or root.

## Installed usage

After installing the package:

```bash
babyblasterxml /usr/share/babyblasterxml/examples/tx_udp.xml
man babyblasterxml
```
