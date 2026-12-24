# Droidspaces kernel for the OnePlus Nord (avicii)

The /e/OS kernel for the OnePlus Nord AC2001, with the options that [Droidspaces](https://github.com/ravindu644/Droidspaces-OSS) needs to run Linux containers such as Debian on the phone. Unofficial: not from /e/, LineageOS, OnePlus or the Droidspaces project.

| | |
|---|---|
| Device | OnePlus Nord, `avicii`, SM7250. Tried on an AC2001 only |
| System | **/e/OS 4.4.1, Android 16, build `4.4.1-a16-20261021695349-official-avicii`** |
| Linux | 4.19.325 |
| Based on | [/e/'s kernel](https://gitlab.e.foundation/e/devices/android_kernel_oneplus_sm7250), branch `a16`, commit `4840f9f23483` |

`droidspaces check` (v7.6.0) finds all required features.

## Download
Under **Releases**:
- `boot-avicii-eos-4.4.1-a16-droidspaces.img`: complete boot image, without root
- `Image`: the kernel alone, for people who build their own boot image
- `SHA256SUMS`

## Install
**At your own risk. Use the boot image only with the /e/OS build named above.** On another build or ROM the phone may not start. You need an unlocked bootloader, a backup, and the boot image of your installed system to go back.

1. Droidspaces needs root: copy the image to the phone, patch it in the Magisk app, and copy the patched file to the computer.
2. Start it once without installing it: `fastboot boot patched.img`. If the phone does not start, restart it and the old kernel is back.
3. When everything works: `fastboot flash boot_a patched.img` if `fastboot getvar current-slot` says `a`.

To go back, flash the old boot image the same way. A system update replaces this kernel; do not put it on a newer system.

## Options added
All in [`arch/arm64/configs/vendor/container.config`](../arch/arm64/configs/vendor/container.config).

| Option | For |
|---|---|
| `CONFIG_PID_NS` | **Required.** Own process list |
| `CONFIG_IPC_NS` | **Required.** Own message queues and shared memory |
| `CONFIG_POSIX_MQUEUE` | POSIX message queues; `IPC_NS` needs this or `SYSVIPC` |
| `CONFIG_USER_NS` | Unprivileged containers, sandboxes |
| `CONFIG_CGROUP_PIDS` | Limit on processes |
| `CONFIG_CFS_BANDWIDTH` | CPU limit |
| `CONFIG_SYSVIPC` | PostgreSQL, `fakeroot` |
| `CONFIG_DEVTMPFS` | Hardware Access mode |
| `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE` | NAT networking |
| `CONFIG_NETFILTER_XT_MATCH_RECENT` | Rate limits in UFW and Fail2Ban |
| `CONFIG_IP6_NF_NAT`, `CONFIG_IP6_NF_TARGET_MASQUERADE` | IPv6 in NAT mode |
| `CONFIG_USB_ACM`, `CONFIG_USB_SERIAL` with `CH341`, `CP210X`, `FTDI_SIO` | Arduino, ESP32, serial adapters |

There is also one fix in the GPU driver (`kgsl_device.h`): memory statistics looked up the wrong process for programs in a container.

**Left out on purpose:** `NF_TABLES`, `BRIDGE_NETFILTER` (Docker setups that need them will not work), `MACVLAN`, `CGROUP_DEVICE`, `CGROUP_NET_PRIO`.
**Not possible on 4.19:** the new mount API and owner-mapped bind mounts. Use a distribution with systemd 257 or older, such as Debian 13.

## Security
`USER_NS` makes more kernel code reachable for attackers. `SYSVIPC` and `IP6_NF_NAT` go against Android's requirements for this kernel version. SELinux stays enforcing.

## State
- **Seen working on the phone, with the same code and options:** start, Wi-Fi, mobile network, `droidspaces check`, GPU compute with Qualcomm's driver and with Mesa Turnip.
- **Seen in QEMU:** Debian 13 with systemd in privileged and unprivileged containers.
- **Not tested:** calls, camera pictures, sound, USB serial, container networking, battery life. The release files are built from this repository and were started in QEMU, not on a phone.

## Build
/e/ uses Android's clang 20 (`r547379`) and the binutils of GCC 4.9. With them in `PATH`:
```sh
M="make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=aarch64-linux-android- CROSS_COMPILE_ARM32=arm-linux-androidkernel- \
  CROSS_COMPILE_COMPAT=arm-linux-androidkernel- BRAND_SHOW_FLAG=oneplus"
$M vendor/lito-perf_defconfig
scripts/kconfig/merge_config.sh -m -O out out/.config \
  arch/arm64/configs/vendor/debugfs.config arch/arm64/configs/vendor/container.config
$M olddefconfig
$M -j"$(nproc)" Image
```

## Licence
GPL-2.0, as Linux itself; see [`COPYING`](../COPYING). The source of each release is the commit its tag points to.
