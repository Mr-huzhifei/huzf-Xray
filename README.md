# huzf-Xray

Independent Xray kernel channel for the [huzf panel](https://github.com/Mr-huzhifei/huzf-vpn).

The panel never pulls kernels from upstream release pages. It reads this repository's
`xray-version-list.json` and downloads only the binary for its platform.

## Layout

- `xray-version-list.json` — published kernel versions, platform asset URLs, and the `current` marker.
- `.github/workflows/release.yml` — builds the release assets from the pinned upstream tag.

## Release

1. Edit `xray-version-list.json`: bump `version` and asset URLs to the new tag, keep exactly one `current: true`.
2. Commit and push to `main`.
3. Push the matching tag, e.g. `git tag v1.0.0 && git push origin v1.0.0`.

The workflow repacks the pinned upstream binaries as `xray-linux-<arch>` and
`xray-windows-amd64.exe` and attaches them to the release. The panel then offers the new
kernel in its Xray update dialog. Panel and kernel versions are independent.

## Panel side

- Binary path: `/usr/local/huzf/bin/xray`
- Version marker: `/usr/local/huzf/bin/XRAY_VERSION`
- Update flow: stop Xray → download → replace → chmod → start
