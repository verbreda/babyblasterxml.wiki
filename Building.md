# Building and installing

## Requirements

- Linux
- CMake 3.16 or newer
- A C++20 compiler (`g++`)
- `libpcap` development files (`libpcap-dev`)

Raw capture and frame injection require `CAP_NET_RAW` and `CAP_NET_ADMIN` or
root privileges.

## Clone the repository

The `pcap_iface_mgr` dependency is a git submodule. Use:

```bash
git clone --recurse-submodules https://github.com/verbreda/babyblasterxml.git
cd babyblasterxml
```

For an existing checkout:

```bash
git submodule update --init --recursive
```

Do not build from a checkout with an empty `third_party/pcap_iface_mgr`
directory; configure will fail because the submodule is required.

## Configure and build

Release:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

Debug:

```bash
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug --parallel
```

The executable is `build/babyblasterxml` or `build/debug/babyblasterxml`.

## Run the tests

```bash
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
cmake --build build/debug --parallel
cd build/debug
ctest --output-on-failure
```

CTest runs the packet-builder regression tests, the CLI help smoke test, and an
example-packet smoke test. The packet-builder test covers the bundled examples,
address parsing, checksums, IPv6 fields, and rejected configurations.

## Configure a package version

The project version defaults to `1.0`. Override it for local or release builds:

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DBABYBLARTHOR_VERSION=1.2.3
```

The version controls generated package filenames.

## Install

```bash
sudo cmake --install build --config Release
```

Installed files:

- `/usr/sbin/babyblasterxml`
- `/usr/share/man/man1/babyblasterxml.1`
- `/usr/share/babyblasterxml/examples/*.xml`

The install step applies `cap_net_raw` and `cap_net_admin` to the executable
through `scripts/postinst`.

## Build the Debian package

```bash
cd build
cmake --build . --target package
```

The `.deb` is written to the build directory. Its package version follows the
CMake project version, for example `babyblasterxml-1.2.3-Linux.deb`.

## CI

GitHub Actions builds Debug and Release variants, runs CTest and cppcheck, and
publishes tagged releases. See [Development, testing, and releases](Development).
