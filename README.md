<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/sovr_kernel_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/sovr_kernel_light.png">
    <img alt="SOVR Kernel" src="assets/sovr_kernel_light.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-3.4.y"><img src="https://img.shields.io/badge/Linux-3.4.113--SOVR-1f2328.svg?logo=linux" alt="Linux Kernel"></a>
  <a href="https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi/releases"><img src="https://img.shields.io/badge/Release-SOVR_v4.3.1-0969da.svg?logo=github" alt="Release"></a>
  <a href="https://ark.intel.com"><img src="https://img.shields.io/badge/SoC-Intel_Atom_Z2560_(Saltwell)-1f2328.svg" alt="Target SoC"></a>
  <img src="https://img.shields.io/badge/ROMs-TW_4.4.2_%7C_CM11_4.4.4_%7C_LOS_14.1_7.1.2-0969da.svg" alt="Supported ROMs">
  <img src="https://img.shields.io/badge/Compiler-GCC_5.5.0_(Atom_%2B_SSP--Strong)-1f2328.svg" alt="Compiler">
  <img src="https://img.shields.io/badge/Audio-SOVR_WM1811_Engine-1f2328.svg" alt="Audio">
  <img src="https://img.shields.io/badge/Net-fq__codel_%2B_TCP_Westwood-1f2328.svg" alt="Networking">
  <img src="https://img.shields.io/badge/SELinux-Enforcing-0969da.svg" alt="SELinux Enforcing">
  <a href="https://github.com/sponsors/ruuiii-tk"><img src="https://img.shields.io/badge/Sponsor-GitHub_Sponsors-ea4aaa.svg?logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

---

> [!IMPORTANT]
> ### Hardware Validation (`v4.3.1`)
> * **Samsung TouchWiz 4.4.2 (`P5210XXUBPF1` — branch `sovr-3.4-kk`):** Physically verified on real **Galaxy Tab 3 10.1 Wi-Fi (`GT-P5210` / `santos10wifi`)** under strict **SELinux Enforcing**, **24 s** cold boot, all 9 TouchWiz `.ko` modules loaded, **SuperSU v2.82 SR5** active (`daemonsu` running), `/proc/config.gz` active, and clean `SOVR-v4.3.1-3.4.113` device-info string.
> * **CyanogenMod 11 / LineageOS 11 (`4.4.4` — branch `sovr-3.4-kk`):** Boot-tested on real `GT-P5210` hardware with `sdcardfs` storage, `wlan0` Wi-Fi (`fq_codel` active), PowerVR SGX544MP2 (`pnwdisp` + `pvrsgx`), all 9 ROM `.ko` modules loaded, `KSM` (`deferred_timer=1`), `ROW` I/O, and `/proc/config.gz`.
> * **LineageOS 14.1 (`7.1.2` Nougat — branch `sovr-3.4-n`):** Cold-boot verified on real `GT-P5210` hardware under strict **SELinux Enforcing** (`policyvers=30`, `AVTAB_XPERMS`), zero `Netd` errors (`UID routing`, `StrictController` / `NFLOG` / `NFQUEUE` / `TPROXY`, `RPFILTER`, `dummy0`), monolithic built-in drivers (`# CONFIG_MODULES is not set`: `pnwdisp`, `pvrsgx`, `bcmdhd`, `atomisp`, `hdmi_audio`), Nougat `sdcardfs` + `configfs`, `SECCOMP_FILTER` + `TSYNC`, `SOCK_DESTROY`, `UID_CPUTIME`, `LMK rbtree`, `PM_AUTOSLEEP`, `KSM`, `LZ4 ZRAM`, `fq_codel`, `panel.physicalWidthmm=216` / `panel.physicalHeightmm=135` ramdisk `default.prop` fix, and **`addonsu-14.1-x86`** (`u:r:sudaemon:s0`).
> * Feedback, bug reports, or logs (`dmesg` / `last_kmsg` / `logcat`) are welcome on [GitHub Issues](https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi/issues). Support development via [GitHub Sponsors](https://github.com/sponsors/ruuiii-tk).

---

## Overview

**SOVR Kernel** is a hardened, zero-bloat Linux kernel engineered for the **Samsung Galaxy Tab 3 10.1 Wi-Fi** (`GT-P5210`, `santos10wifi`, Intel Clover Trail+ Atom Z2560 x86 32-bit). Starting from Samsung Open Source `3.4.34`, the entire kernel has been brought up to **`Linux 3.4.113`** upstream, rebuilt with **GCC 5.5.0** Saltwell Atom tuning and `-fstack-protector-strong`, extended with 40+ backported security fixes, and equipped with modern memory, filesystem, networking, Android 7.1.2 (Nougat) subsystem support, and Wolfson WM1811 hardware audio controls.

---

## Key Features (`v4.3.1`)

### ✨ What's New in `v4.3.1`
* **All ROM Targets (TouchWiz `4.4.2`, CM11 `4.4.4`, LineageOS `14.1`):**
  * **SOVR Sound 2.0 (`wm8994`):** Added `drc_mode` (`0` = Off, `1` = Stock, `2` = Gentle), `hp_balance` (`-10..+10` dB hardware L/R headphone balance), and expanded live `status` readout.
  * **200 Hz PWM Touchkey LED Fade (`board-santos10-input`):** `hrtimer`-driven quadratic-gamma (`duty = level² / 1000`) software PWM smooth fade on capacitive touchkeys, configurable via `/sys/class/sec/sec_touchkey/fade_ms` (`0..1500` ms, default `300`, `0` = instant).
  * **Async `bcmdhd` Wi-Fi Wake:** Offloaded `late_resume` Wi-Fi wake into `late_resume_work` so screen-on resume is no longer blocked waiting on Broadcom SDIO wake.
  * **`sec_irled` Suspend Guard:** Added suspend/resume guard around IR LED driver paths to prevent spurious wake/resume errors.
  * **ZRAM `mem_limit` Sysfs Backport:** Backported `mem_limit` control to `zram` (`zram_drv.c` / `zram_sysfs.c`).
* **LineageOS `14.1` (`sovr-3.4-n`):**
  * **`cpuset_allow_attach` (`CAP_SYS_NICE`):** Allows Android `system_server` to migrate tasks cleanly across `cpuset` cgroups without permission denials.
  * **`atmel_mxt1188s` `enabled_store` Synchronization:** Fixed mutex/IRQ race in touchscreen sysfs `enabled_store`.
  * **Pinch-to-Zoom Physical DPI Ramdisk Fix:** Injected `panel.physicalWidthmm=216` and `panel.physicalHeightmm=135` into the LOS `14.1` ramdisk `default.prop` (TouchWiz & CM11 ramdisks already declare physical panel dimensions).

### 🛡️ Security & Hardening
* **Core Hardening (`Enforcing`):** `CC_STACKPROTECTOR` upgraded to **`-fstack-protector-strong`** via GCC 5.5.0, hardware PAE NX bit (`HIGHMEM64G` + `X86_PAE`), strict **RO/NX** kernel memory (`DEBUG_RODATA` / `DEBUG_SET_MODULE_RONX`), compile-time usercopy validation (`DEBUG_STRICT_USER_COPY_CHECKS=y`), 16-bit mmap ASLR (`randomize_va_space=2`), Stack Clash guard gap, `SECCOMP`, `kptr_restrict=2`, `dmesg_restrict=1`, protected symlinks/hardlinks, legacy `SYSCTL_SYSCALL` removed, `getrandom(2)` backported (x86_32 `#355`), and `kernel.perf_event_paranoid = 3` (`perf_paranoid_any()`).
* **40+ Security Backports Closed:**
  * *Android / Privilege Escalation:* **Bad Binder** (`CVE-2019-2215`), **Dirty COW** (`CVE-2016-5195`), **WrongZone** (`CVE-2018-9568`), **`x_tables` offset validation** (`CVE-2016-4997` on `sovr-3.4-n`), `mremap` TLB flush race (`CVE-2018-18281`), `mq_notify` UAF (`CVE-2017-11176`), `timerfd` (`CVE-2017-10661`), `futex_requeue` (`CVE-2018-6927`), `add_key` / `reqkey` (`CVE-2017-7472`, `CVE-2017-17807`), `crypto/hmac` unkeyed check (`CVE-2017-17806`), `fork ->exe_file` UAF, `ashmem_mutex` races, `fsnotify` (`CVE-2017-7533`), `exec` stack limit (`CVE-2017-1000365`), and read-only user `/proc/<pid>/oom_score_adj` (`0400`).
  * *Networking & Bluetooth:* **BlueBorne** (`CVE-2017-1000251`) + L2CAP heap info leaks (`CVE-2019-3459` / `3460`) + BNEP/RFCOMM fixes, **SACK Panic / Slowness / MSS** (`CVE-2019-11477` / `11478` / `11479`), **SegmentSmack** & **FragmentSmack** (`CVE-2018-5390` / `5391`), `TCP Challenge ACK` randomization (`CVE-2016-5696`), `AF_PACKET` (`CVE-2017-7308`, `CVE-2017-15649`, `CVE-2017-1000111`, `CVE-2020-14386`), `inet_csk` / `tcp_v6` `mc_list` (`CVE-2017-8890`, `CVE-2017-9076` / `9077`), IPv6 `np->opt` RCU protection, UDP UFO / `MSG_PEEK` (`CVE-2017-1000112`, `CVE-2016-10229`), `SO_SNDBUFFORCE` (`CVE-2016-9793`), `xfrm_user` (`CVE-2017-7184`, `CVE-2017-16939`), `raw_sendmsg` (`CVE-2017-17712`), `xt_TCPMSS` (`CVE-2017-18017`), and framebuffer info leak (`CVE-2016-8405`).
  * *Hardened Network Defaults:* `rp_filter=1`, IPv4/IPv6 `accept_redirects=0`, `send_redirects=0`, `accept_source_route=0`, `tcp_syncookies=1`, and `tcp_rfc1337=1` built-in by default.

### 📱 Android 7.1.2 (Nougat) Specifics (`sovr-3.4-n`)
* **SELinux Policy v30 (`AVTAB_XPERMS`) + `Enforcing`:** Full extended permissions (`ioctl` whitelisting), Android M+ compatibility, Binder SELinux security hooks, and `SOCK_DESTROY` netlink table support — cold-boots directly in strict **SELinux Enforcing** (`CONFIG_CMDLINE="androidboot.hardware=santos10"`).
* **Full Nougat `Netd` Stack:** **`UID-based routing`** (`FRA_UID_START`/`END`), `fwmark_reflect`, `tcp_fwmark_accept`, per-interface IPv6 `accept_ra_rt_table`, `use_optimistic`, **`SOCK_DESTROY`** (`CONFIG_INET_DIAG_DESTROY=y`), `xt_IDLETIMER` UID notifications, IPv4/IPv6 **`rpfilter`**, **`NFLOG` / `NFQUEUE` / `TPROXY`**, IPsec IPv6 tunnels, `tc` HTB/U32, and **`CONFIG_DUMMY=y`** (`dummy0`).
* **Syscalls, Storage & Runtime:** **`SECCOMP_FILTER`** BPF + `seccomp(2)` (`#354`) + `TSYNC`, Nougat **`sdcardfs`** + `configfs`, **`UID_CPUTIME`**, **LMK `rbtree`** (`signal->adj_node`), **`PM_AUTOSLEEP`** + `SUSPEND_TIME` + `USB_OTG_WAKELOCK`, `atmel_mxt1188s` touchkey/touchscreen sysfs nodes, **SSSE3 / SSE4.1** invalid-opcode emulation, `sync.c` + DRM TTM `HIGHMEM` fixes, `vmscan` compaction fixes, and all hardware drivers compiled **built-in (`# CONFIG_MODULES is not set`)**.

### 🧠 Memory, Compression & Storage
* **ZRAM + Mainline LZ4:** Backported mainline `lib/lz4` (`Linux 3.11`) as the default **ZRAM** compressor, backported `mem_limit` sysfs control, balanced `vm` tuning (`swappiness=80`, `vfs_cache_pressure=60`), and LMK guards.
* **KSM with `deferred_timer` Backport:** Tuned `KSM` (`pages_to_scan=256`, `sleep_millisecs=250`, `deferred_timer=1`) using deferrable timers so `ksmd` merges pages faster when active without waking idle CPUs from deep `C6`/`S0i3` sleep.
* **Filesystems & I/O:** Backported **F2FS** (`linux-3.4.y` + dead-loop / NULL-tree fixes on `sovr-3.4-n`), Read-Write **NTFS**, **CIFS**, **ISO9660/UDF** + **DriveDroid** USB CD-ROM sysfs support, `sdcardfs`, and the **ROW** (*Read Over Write*) I/O scheduler tuned for eMMC (`read_ahead_kb=256`, `add_random=0`, `MMC_CLKGATE`).

### ⚡ Atom Z2560 CPU, GPU & Power Efficiency
* **Compiler & Architecture Tuning:** Built with **GCC 5.5.0** targeting Intel **Saltwell** (`-march=atom -mtune=atom -O2 -fomit-frame-pointer`), **x86-accelerated crypto** (`AES_586`, `SHA256`, `SERPENT_SSE2`, `TWOFISH_586`, `SALSA20_586`, `CRC32_SLICEBY8`, plus `GCM`/`CTR`/`SEQIV`/`SHA512`), `HZ_250`, **`CONFIG_RCU_FAST_NO_HZ=y`**, and **`WQ_POWER_EFFICIENT_DEFAULT=y`**.
* **Performance & Power Controls:** `interactive` governor with `1.33 GHz` touchboost (`1600/1333/933/800 MHz`), Intel PowerVR **SGX544MP2** `GPU_BURST` (`400/533 MHz`), MAX77693 USB fast-charge + CDP charger tuning, async `bcmdhd` Wi-Fi wake + RX wakelock reduction, 200 Hz PWM touchkey LED fade (`/sys/class/sec/sec_touchkey/fade_ms`), and stripped `SEC_DEBUG` / `ISDN` / `TIMER_STATS` / `SYSCTL_SYSCALL` bloat.

### 🎵 SOVR Wolfson WM1811 Sound Engine (`/sys/kernel/sovr_sound/`)
Hardware-level DAC, headphone amp, speaker boost, FLL, EQ, and ADC controls for the Samsung **WM1811 (`wm8994`)**:

| Sysfs Control | Function |
| :--- | :--- |
| `dac_osr128` / `adc_osr128` | 128x oversampling rate on DAC & ADC (`OSR=0x0003`) |
| `dac_direct` | Bypass digital audio mixer (`DAC Direct` path) |
| `fll_tuning` | Enhanced FLL1 loop gain & jitter reduction |
| `dac_drc_disable` / `noise_gate_disable` | Clean headroom without dynamic compression / pumping |
| `drc_mode` | Hardware DRC preset (`0`: Off / clean headroom, `1`: Stock, `2`: Gentle; synced with `dac_drc_disable`) |
| `headphone_gain_db` | Hardware analog headphone gain (`0..6` dB steps) |
| `hp_balance` | Hardware L/R analog headphone balance (`-10..+10` dB) |
| `eq_enable` / `eq_gains` | 5-band hardware WM1811 equalizer |
| `stereo_3d_enable` / `stereo_3d_gain` | Hardware 3D stereo expansion (`FLT2`) |
| `speaker_boost` / `mono_downmix` | Class-D speaker boost (`CLASSD`) & mono downmix |
| `adc_hpf_enable` / `status` | Microphone ADC high-pass filter & live register dump |

### 🌐 Networking & Extras
* **fq_codel + TCP Westwood:** Backported **`sch_fq_codel`** from Linux 3.5 as the default root qdisc paired with **TCP Westwood**, `tcp_slow_start_after_idle=0`, `tcp_tw_reuse=1`, and `IP_NF_TARGET_TTL`.
* **Runtime Introspection & Virtualization:** Live gzipped config at **`/proc/config.gz`** (`IKCONFIG_PROC=y`), plus built out-of-tree **`kvm.ko` & `kvm-intel.ko`** modules (`ATOM` vermagic, included inside `kvm/` in the `sovr-3.4-kk` ZIPs).

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Linux Baseline** | Samsung OSRC `3.4.34` → Upstream `3.4.113` + post-3.4 CVE backports |
| **Target Device** | Samsung Galaxy Tab 3 10.1 Wi-Fi (`GT-P5210`, `santos10wifi`) |
| **ROM Variants & Branches** | **TouchWiz `4.4.2`** (`sovr-3.4-kk`: `sovr_santos10wifi_tw_defconfig`) · **CM11 / LOS 11 `4.4.4`** (`sovr-3.4-kk`: `sovr_santos10wifi_cm11_defconfig`) · **LineageOS 14.1 `7.1.2`** (`sovr-3.4-n`: `sovr_santos10wifi_los14_defconfig`) |
| **SoC / CPU** | Intel Atom Z2560 (Saltwell, Dual-Core 4-Thread x86 @ `1.60 GHz`, NX + PAE) |
| **GPU / Audio** | PowerVR SGX544MP2 (`400/533 MHz` burst) · Wolfson WM1811 (`/sys/kernel/sovr_sound/`) |
| **Toolchain & Flags** | `gcc 5.5.0` (`-m32 -march=atom -mtune=atom -O2 -fomit-frame-pointer -fstack-protector-strong -std=gnu89`) |
| **CPU Governor / I/O** | `interactive` (`1.33 GHz` touchboost) · **ROW** (`read_ahead_kb=256`, `add_random=0`) |
| **Memory & Swap** | **KSM** (`deferred_timer=1`, `256` pages / `250 ms`) · **LZ4 ZRAM** (`mem_limit` sysfs) |
| **Networking** | `fq_codel` + `westwood` · `rp_filter=1`, `rfc1337=1`, `tw_reuse=1` · Nougat UID routing / `RPFILTER` / `SOCK_DESTROY` (`sovr-3.4-n`) |
| **SELinux & Root** | Strict **Enforcing** (`TW 4.4.2` & `LOS 14.1`) · Tested with **SuperSU v2.82 SR5** (TW) and **`addonsu-14.1-x86`** (`LOS 14.1`) |

---

## Downloads & Checksums (`v4.3.1`)

Grab the flashable TWRP ZIPs or raw boot images from [GitHub Releases](https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi/releases):

| Target ROM | Artifact | MD5 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **TouchWiz `4.4.2`** | `SOVR-Kernel-v4.3.1-TW442-santos10wifi.zip` *(TWRP ZIP)* | `498bb96026668f7d9eab6548dafceb4a` | `c385a9035f01575c2709f5ba4824708d36c667e1df7575d70196aac39cc4dfce` |
| **TouchWiz `4.4.2`** | `boot-sovr-3.4.113-v4.3.1-tw-santos10wifi.img` *(Raw Boot)* | `203c6512785e48082da70821c154cbcb` | `46ccf9f7892f8fa3db7f7fbd8a98b7589f60c3191272ad17acf8873f35dc1b64` |
| **CM11 / LOS 11 `4.4.4`** | `SOVR-Kernel-v4.3.1-CM11-santos10wifi.zip` *(TWRP ZIP)* | `d79d0b771f02e59fd01f2edd3e272780` | `f9da6674727f18b231ac30622cf91f4d4f4efd567d109ee5a349d817827f8e7b` |
| **CM11 / LOS 11 `4.4.4`** | `boot-sovr-3.4.113-v4.3.1-cm11-santos10wifi.img` *(Raw Boot)* | `840e57e66c80dcf974296ba58caf90df` | `902e550cb930987f52cd17fca9fe815030bfc1d69096ca11745b893afe92ae22` |
| **LineageOS 14.1 `7.1.2`** | `SOVR-Kernel-v4.3.1-LOS14-santos10wifi.zip` *(TWRP ZIP)* | `798b1b4e63df1ef8c69c740ebbc95ba3` | `90a6f8a66a2bf0e603852e701625f5d52849a538fd5deba758c96d87b67c7aa3` |
| **LineageOS 14.1 `7.1.2`** | `boot-sovr-3.4.113-v4.3.1-los14-santos10wifi.img` *(Raw Boot)* | `8c303bf8de1cf90d872713e1e96694d0` | `49698cdb24375be327d7704d6e3d664ab1b5a0935e160ad8bcf3cb7c52f270cf` |
| **Root (Optional, TW)** | [`SR5-SuperSU-v2.82-SR5-20171001224502.zip`](https://download.chainfire.eu/1220/SuperSU/SR5-SuperSU-v2.82-SR5-20171001224502.zip?retrieve_file=1) | — | `b53beee2e2ca7b74f5a91f957525a660afd180c6e2ceca9017697d0686a5d49f` |

> [!TIP]
> * **TouchWiz `4.4.2` Root:** Flash official `SR5-SuperSU-v2.82-SR5-20171001224502.zip` in TWRP. On KitKat x86 it installs cleanly in **System mode** without modifying `boot.img` and preserves **SELinux Enforcing**.
> * **LineageOS 14.1 `7.1.2` Root:** Compatible natively with LineageOS **`addonsu-14.1-x86`** under **SELinux Enforcing** (`u:r:sudaemon:s0`).

---

## Installation

### Option A — TWRP Flashable ZIP (Recommended)
Each TWRP ZIP automatically verifies `boot.img` via `SHA-256` before flashing `/dev/block/mmcblk0p10`. On CM11 it also updates `/system/lib/modules/*.ko` alongside matching ramdisk modules; on LOS 14.1 all hardware drivers are built-in inside `bzImage`.

```bash
# 1. Verify download integrity locally (example for LineageOS 14.1)
sha256sum -c SOVR-Kernel-v4.3.1-LOS14-santos10wifi.zip.sha256

# 2. Reboot into TWRP recovery and push ZIP to internal storage (avoid /tmp on 1 GB RAM)
adb reboot recovery
adb push SOVR-Kernel-v4.3.1-LOS14-santos10wifi.zip /data/media/0/

# 3. Install the matching kernel ZIP in TWRP
adb shell 'twrp install /data/media/0/SOVR-Kernel-v4.3.1-LOS14-santos10wifi.zip'
adb reboot
```

*(Substitute `SOVR-Kernel-v4.3.1-TW442-santos10wifi.zip` for TouchWiz `4.4.2`, or `SOVR-Kernel-v4.3.1-CM11-santos10wifi.zip` for CM11 / LOS 11 `4.4.4`.)*

### Option B — Raw `boot.img` Flash
```bash
adb reboot recovery
adb push boot-sovr-3.4.113-v4.3.1-los14-santos10wifi.img /data/media/0/boot_sovr.img
adb shell 'dd if=/data/media/0/boot_sovr.img of=/dev/block/mmcblk0p10 bs=2048 conv=fsync && rm -f /data/media/0/boot_sovr.img'
adb reboot
```

*(Note: For CM11 `4.4.4`, use the TWRP ZIP so `/system/lib/modules/*.ko` stay synced with the ramdisk `vermagic`.)*

---

## Building from Source

```bash
# Clone KitKat (sovr-3.4-kk / main) OR Nougat (sovr-3.4-n)
git clone -b sovr-3.4-n https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi.git
cd SOVR-Kernel-santos10wifi

# Requires 32-bit x86 multilib GCC 5.5.0 (e.g. Ubuntu 14.04 gcc-5-multilib)
export OUT=../out_sovr
export CC=gcc-5

# Variant defconfigs:
# - sovr-3.4-kk: sovr_santos10wifi_tw_defconfig | sovr_santos10wifi_cm11_defconfig
# - sovr-3.4-n : sovr_santos10wifi_los14_defconfig
make O="$OUT" ARCH=i386 CROSS_COMPILE="" CC="$CC" HOSTCC=gcc \
  KBUILD_BUILD_USER=rui KBUILD_BUILD_HOST=sovr-tech LOCALVERSION="" \
  sovr_santos10wifi_los14_defconfig

# Compile monolithic bzImage (sovr-3.4-n) OR bzImage + modules (sovr-3.4-kk)
make O="$OUT" ARCH=i386 CROSS_COMPILE="" CC="$CC" HOSTCC=gcc \
  KBUILD_BUILD_USER=rui KBUILD_BUILD_HOST=sovr-tech LOCALVERSION="" \
  -j$(nproc) bzImage
```

> [!NOTE]
> * On **`sovr-3.4-kk`** (`TouchWiz` & `CM11`), compile with `bzImage modules` and repack `dhd.ko`, `atomisp.ko`, `pvrsgx.ko`, `pnwdisp.ko`, `hdmi_audio.ko`, `db8131m.ko`, `s5k5ccgx.ko`, `videobuf-core.ko`, `videobuf-vmalloc.ko`, and `scsi_wait_scan.ko` so `modversions` and `vermagic` (`3.4.113-SOVR SMP preempt mod_unload modversions ATOM`) match strictly.
> * On **`sovr-3.4-n`** (`LineageOS 14.1`), all hardware drivers are compiled **monolithically (`# CONFIG_MODULES is not set`)** so only `bzImage` needs to be repacked alongside the LineageOS 14.1 LZMA ramdisk.

---

## Credits & License

* **Linux Kernel (`3.4.y` LTS)** · **Samsung Open Source Release Center (OSRC)** (`P5210` / `santos10`)
* **Benoît Laniel (`nels83` / `santos10-dev`)** (`LineageOS 14.1` `santos10` bringup & Nougat kernel references)
* **Jaegeuk Kim** (`f2fs-stable`) · **Yann Collet** (`LZ4`) · **Chainfire** (`SuperSU` / `supolicy`)
* **SOVR Technologies** (`SOVR-Kernel-A50`, `SOVR-Kernel-S10-Series`) · Support development: [GitHub Sponsors](https://github.com/sponsors/ruuiii-tk)

Licensed under the **GNU General Public License v2.0 (GPL-2.0)**. See [COPYING](COPYING).
