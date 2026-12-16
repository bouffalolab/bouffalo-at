# Changelog

## v2.0.1 — 2026-12-16

- No non-merge commits in this release.

### Changes from the previous release outside this SDK snapshot

- refactor(at): convert WiFi6 sniffer channels through WiFi manager
- fix(at): apply BLE scan settings and order A2DP disconnect replies

## v2.0.0.0 — 2026-12-16

- fix: use standard zephyr gcc toolchain
- fix: reduce BL602 lwIP heap for Wi-Fi shared RAM
- feat: Split AT core into selectable versions
- feat(at): update at base control for v2.0
- feat(at): add v2.0 base commands and factory configuration
- fix: simplify GPIO wakeup configuration
- feat(sysinit): SDK initialization switches to the SYSINIT framework
- chore: CONFIG_MACSW_SELECT from string to bool
- feat: freertos config support Kconfig
- feat: feat: Add AT_wifi_2.0
- feat(at): update at TCP/IP control for v2.0
- feat(sysinit): remove deprecated APIs from the app
- feat: add http,mqtt,websocket 2.0
- fix(at): remove redundant Wi-Fi P2P option
- feat(wifi): Select the Wi-Fi and FS stack and dependencies in Kconfig
- feat(at): add BLE support to AT v2.0
- feat(at): add classic Bluetooth and SPP commands
- feat(at): add classic Bluetooth security commands
- feat: add BLE HID support
- refactor(at): use Wi-Fi manager APIs for FHOST
- feat(at): extend BL616 AT v2 command support
- fix(at): honor TCP connection timeouts
- fix(at): keep HTTP requests alive during DNS.
- fix(at): Fix the compilation issue in 602 caused by insufficient WRAM.
- feat(at): add Classic Bluetooth A2DP commands
- fix(at): fix Bluetooth connection and GATT handling
- fix: move factory country setup to Wi-Fi init
- fix(at): stabilize Bluetooth AT command handling
- fix(at): isolate A2DP HTTP client headers
- fix(at): allocate BLE GATT tables before host startup
- fix(wl80211): pass build when enable wl80211
- refactor(at): convert WiFi6 sniffer channels through WiFi manager
- fix(at): apply BLE scan settings and order A2DP disconnect replies
- fix release script

## v1.0.1 — 2026-10-21

> Draft: confirm this list against the previous public release before publishing.
> The v1.0.0 release tag is not available in the current checkout.

### Build and examples

- Move the UART, SPI, and USB Wi-Fi examples into the AT module repository and add a root Makefile for selecting and building an example.
- Reuse an existing SDK checkout or download the SDK and its submodules using the tag in BOUFFALO_SDK_VERSION (currently v2.3.36). Support an internal SDK mirror through SDK_REPOSITORY and an existing offline checkout through BL_SDK_BASE.
- Apply examples/sdk.patch when the selected SDK lacks external ATMODULE_PATH support, allowing standalone examples to use that SDK. SDKs already providing this support do not need the patch.
- Remove an overridden mbedTLS configuration setting and correct the SPI and USB example build instructions.

### Documentation

- Include English and Chinese AT command references with Sphinx HTML and optional PDF build instructions.
- Add docs/build_all.sh to build both English and Chinese HTML documentation in one command.

## v1.0.0 — 2026-10-19

> Draft: confirm this list against the previous public release before publishing.
> The v1.0.0 release tag is not available in the current checkout.

### Build and examples

- Move the UART, SPI, and USB Wi-Fi examples into the AT module repository and add a root Makefile for selecting and building an example.
- Reuse an existing SDK checkout or download the SDK and its submodules using the tag in BOUFFALO_SDK_VERSION (currently v2.3.36). Support an internal SDK mirror through SDK_REPOSITORY and an existing offline checkout through BL_SDK_BASE.
- Apply examples/sdk.patch when the selected SDK lacks external ATMODULE_PATH support, allowing standalone examples to use that SDK. SDKs already providing this support do not need the patch.
- Remove an overridden mbedTLS configuration setting and correct the SPI and USB example build instructions.

### Documentation

- Include English and Chinese AT command references with Sphinx HTML and optional PDF build instructions.
- Add docs/build_all.sh to build both English and Chinese HTML documentation in one command.
