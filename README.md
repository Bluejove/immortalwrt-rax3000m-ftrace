# ImmortalWrt 25.12.2 for CMCC RAX3000M eMMC (FIT layout)

GitHub Actions build of ImmortalWrt 25.12.2 for the CMCC RAX3000M
eMMC variant, with the kernel options honk needs for fexit UDP tracing:

- `CONFIG_FUNCTION_TRACER=y`
- `CONFIG_DYNAMIC_FTRACE=y`
- `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS=y` (auto on arm64)
- `CONFIG_DEBUG_INFO_BTF=y`

The image also bundles the Vantage LuCI theme and the honk / luci-app-honk
APKs from the daeuniverse feed. A first-boot script installs those APKs, so
`/etc/honk` and `/etc/config/honk` survive a normal `sysupgrade`.

Additional packages embedded in the squashfs (rootfs enlarged to 96 MiB):

- Samba4 server + LuCI app (LAN sharing)
- `hd-idle` + LuCI app (A2)
- `smartmontools` (A8)
- `luci-app-wol` + `etherwake` (B1)
- ModemManager + LuCI protocol + usb-modeswitch/usbids (F3)
- USB modem kernel modules: usbnet, cdc-wdm, cdc-ether, cdc-ncm,
  cdc-mbim, qmi_wwan, rndis_host, huawei_cdc_ncm, usbserial,
  usb_wwan, option, cdc-acm
- Tailscale + LuCI app + 中文语言包 (`kmod-tun` already included)
- `exfat-fsck` for the USB exFAT disk

## Build

Run the **Build ImmortalWrt 25.12.2 RAX3000M eMMC (ftrace)** workflow.
The firmware, SHA-256 and both kernel configs are uploaded as a workflow
artifact.

## Flash

Use the produced `firmware.itb` as a normal `sysupgrade` image. Keep the
existing FIT partition layout; do not use the legacy 64 MiB / 600 MiB
layout images.

## Recovery

The known-good Kwrt image remains the fallback:

`kwrt-10.28.2026-mediatek-filogic-cmcc_rax3000m-emmc-squashfs-sysupgrade.bin`
