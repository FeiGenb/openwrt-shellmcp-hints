# openwrt-shellmcp-hints

Shared hints (semantic descriptions) for [openwrt-shellmcp](https://github.com/FeiGenb/openwrt-shellmcp).

Layout (mirrors `/usr/share/mcp/hints` on the device):

- `core/` — default hint files, installed by the `mcp-hints-core` package via
  git submodule.
- Additional hint libraries can be synced onto devices under
  `/usr/share/mcp/hints/auto/<library>/` with `mcp-sync` (see the main repo).

A hint file is a JSON object with `ubus_object` plus `summary` / `methods`.
Hints only shape what the AI understands; they never grant permission (ACL
files alone decide what is allowed).

## Package-aware sync

The root `requires.conf` maps file patterns to software packages:

    <path-glob> <package> [package ...]

When `mcp-sync` downloads this repository, a file matching a line is kept only
if **all** listed packages are installed on the device (detected from the apk
or opkg database). Files not listed in `requires.conf` are generic and always
synced. `requires.conf` itself is not installed into `/usr/share/mcp`.

Currently `core/airoha-npu.json` requires `luci-app-airoha-npu`.
