# Development, testing, and releases

## Source layout

- `src/` — packet-building core and CLI entry point.
- `tests/` — CTest regression tests.
- `examples/` — XML packet definitions.
- `man/` — installed manual page.
- `third_party/pcap_iface_mgr/` — vendored interface/capture/transmit library.
- `.github/workflows/` — GitHub Actions CI and release workflows.

`babyblasterxml_core` is a static library containing all sources except
`main.cpp`; the CLI and tests link the same core code.

## Local test workflow

```bash
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
cmake --build build/debug --parallel
cd build/debug
ctest --output-on-failure
```

Release builds use `-Werror` for warnings in project code. Run both build types
before submitting a change.

## Static analysis

```bash
./scripts/run_cppcheck.sh
```

The script requires `cppcheck` and uses the project suppression file.

## CI

GitHub Actions provides:

- `CI` — Debug and Release builds, CTest, CLI smoke checks, and cppcheck on
  pushes and pull requests.
- `Release` — tag-driven build/test/package/publish workflow.

The `main` branch is protected: pull requests are required, the CI checks must
pass, and force pushes/deletions are blocked. Administrators can bypass the
protection when necessary.

## Actions security

Actions are pinned to full commit SHAs and the repository enforces SHA pinning.
Dependabot is configured to propose weekly GitHub Actions updates.

## Release process

1. Update the project version if needed. The release workflow passes the tag
   version into CMake automatically.
2. Create an annotated tag:

   ```bash
   git tag -a v1.2.3 -m "v1.2.3"
   ```

3. Push the tag:

   ```bash
   git push github v1.2.3
   ```

4. The `release` environment requires reviewer approval.
5. After approval, the workflow:
   - builds and tests in Release mode;
   - creates the Debian package;
   - writes `SHA256SUMS`;
   - uploads workflow artifacts;
   - publishes a GitHub Release with the binary, `.deb`, and checksums.

For a dry run, use **Actions → Release → Run workflow**, provide a valid tag
such as `v1.2.3`, and leave `publish` disabled. The build and artifacts are
created without publishing a release.

Release tags matching `v*` are protected from deletion and force updates.

## Submodule maintenance

`pcap_iface_mgr` is a normal git submodule. To update it:

```bash
cd third_party/pcap_iface_mgr
git fetch
git checkout <new-commit>
cd ../..
git add third_party/pcap_iface_mgr
git commit -m "Update pcap_iface_mgr"
```

Run the full test suite after submodule changes.

## Contribution checklist

- Build Debug and Release.
- Run CTest.
- Run cppcheck.
- Add or update examples when behavior changes.
- Update this wiki, README, and the man page for user-visible changes.
- Keep CI workflow action pins current.
