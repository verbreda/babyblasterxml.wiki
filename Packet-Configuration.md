# Packet configuration reference

`babyblasterxml` reads one `<transmit>` element containing one or more `<field>`
elements. Fields are appended in document order, so field order defines packet
layout. There is no implicit Ethernet padding; add padding explicitly when
required.

## Transmit element

```xml
<transmit name="tx_udp" period="1000000" threads="1">
    ...
</transmit>
```

- `name` — required, non-empty configuration name.
- `period` — optional pacing interval in microseconds. Defaults to `1000000`;
  `0` is rejected.
- `threads` — optional worker count. Defaults to `1`; accepted range is
  `1..32`.

The `<transmit>` element must be the only root element in the document. Extra
top-level elements and malformed XML are rejected: any XML or field-value parse
error is reported and the application exits with a non-zero status.

## Field element

```xml
<field name="eth.dst-mac"
       type="mac-address"
       lengthBytes="6"
       value="01:00:5e:00:00:01" />
```

- `name` — required label. Certain names trigger automatic fields; see below.
- `type` — required field type.
- `lengthBits` or `lengthBytes` — field width. A byte array may derive its
  width from the value.
- `value` — field value. Hexadecimal values may use an `0x` prefix when the
  parser accepts base-prefixed integers.
- `format` — optional display/parser hint: `dec`, `hex`, `mac-address`,
  `ipv4-address`, `ipv6-address`, `mpls-label`, `hidden`, or `default`.

## Field types

| Type | Width | Value syntax |
| --- | --- | --- |
| `integer` | 1–32 bits | Base-prefixed signed integer (`10`, `0x10`, `-1`) |
| `unsigned` | 1–32 bits | Base-prefixed unsigned integer |
| `mac-address` | exactly 48 bits | `aa:bb:cc:dd:ee:ff`, `aa-bb-cc-dd-ee-ff`, or 12 hex digits |
| `ipv4-address` | exactly 32 bits | `192.0.2.1` |
| `ipv6-address` | exactly 128 bits | Expanded or compressed IPv6 |
| `bytearray` | byte-aligned | Whitespace-separated or contiguous hex pairs |

Values are validated. Trailing junk, out-of-range addresses, values that do not
fit the declared integer width, and byte arrays whose value length does not
match `lengthBits`/`lengthBytes` are rejected.

## Automatic fields

If these fields are present with no `value`, the builder computes them:

- `ipv4.total-length` — packet bytes from the start of the IPv4 header.
- `ipv4.header-checksum` — checksum over the IPv4 header. The header length is
  taken from `ipv4.ihl`, so options are supported.
- `udp.length` — bytes from the start of the UDP header to the end of the
  packet.
- `udp.checksum` — checksum over the IPv4 pseudo-header plus the UDP datagram.
  A supplied value is used as-is; a computed checksum of zero is written as
  `0xFFFF`. IPv6 is not supported.

The IPv4 header start is recorded from the `ipv4.version` field, and the UDP
header start from `udp.src-port`. Keep those field names if you rely on the
automatic fields.

The builder does not automatically compute ICMP checksums.

## Limits and alignment

- Total packet size must be a non-zero multiple of 8 bits and no larger than
  `ETH_MAX_PKT_LEN_B` (2000 bytes).
- MAC, IPv4, IPv6, and byte-array fields must start at byte-aligned offsets.
- Integer fields may begin at any bit offset.
- Integer field widths greater than 32 bits are rejected.

## Minimal Ethernet/IPv4/UDP example

```xml
<transmit name="tx_udp" period="1000000" threads="1">
    <field name="eth.dst-mac" type="mac-address" lengthBytes="6"
           value="01:00:5e:00:00:01"/>
    <field name="eth.src-mac" type="mac-address" lengthBytes="6"
           value="00:11:22:33:44:55"/>
    <field name="eth.typelen" type="unsigned" format="hex" lengthBytes="2"
           value="0x0800"/>

    <field name="ipv4.version" type="unsigned" lengthBits="4" value="4"/>
    <field name="ipv4.ihl" type="unsigned" lengthBits="4" value="5"/>
    <field name="ipv4.dscp" type="unsigned" lengthBits="6" value="0"/>
    <field name="ipv4.ecn" type="unsigned" lengthBits="2" value="0"/>
    <field name="ipv4.total-length" type="unsigned" lengthBits="16"/>
    <field name="ipv4.identification" type="unsigned" lengthBits="16" value="1"/>
    <field name="ipv4.flags" type="unsigned" lengthBits="3" value="0"/>
    <field name="ipv4.fragment-offset" type="unsigned" lengthBits="13" value="0"/>
    <field name="ipv4.ttl" type="unsigned" lengthBits="8" value="64"/>
    <field name="ipv4.protocol" type="unsigned" lengthBits="8" value="17"/>
    <field name="ipv4.header-checksum" type="unsigned" lengthBits="16"/>
    <field name="ipv4.src-address" type="ipv4-address" lengthBytes="4"
           value="192.168.1.10"/>
    <field name="ipv4.dst-address" type="ipv4-address" lengthBytes="4"
           value="192.168.1.1"/>

    <field name="udp.src-port" type="unsigned" lengthBytes="2" value="1234"/>
    <field name="udp.dst-port" type="unsigned" lengthBytes="2" value="1234"/>
    <field name="udp.length" type="unsigned" lengthBytes="2"/>
    <field name="udp.checksum" type="unsigned" lengthBytes="2"/>
    <field name="udp.payload" type="bytearray" format="hex">
        00 01 02 03 04 05 06 07
    </field>
</transmit>
```

See [Bundled examples](Examples) for complete working files.
