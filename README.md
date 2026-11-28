<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/sovr_kernel_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/sovr_kernel_light.png">
    <img alt="SOVR Kernel" src="assets/sovr_kernel_light.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-3.4.y"><img src="https://img.shields.io/badge/Linux-3.4.113--SOVR-1f2328.svg?logo=linux" alt="Linux Kernel"></a>
  <a href="https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi/releases"><img src="https://img.shields.io/badge/Release-SOVR_v4.3-0969da.svg?logo=github" alt="Release"></a>
  <a href="https://ark.intel.com"><img src="https://img.shields.io/badge/SoC-Intel_Atom_Z2560_(Saltwell)-1f2328.svg" alt="Target SoC"></a>
  <img src="https://img.shields.io/badge/ROMs-TouchWiz_4.4.2_%7C_CM11_4.4.4-0969da.svg" alt="Supported ROMs">
  <img src="https://img.shields.io/badge/Compiler-GCC_5.5.0_(Atom_%2B_SSP--Strong)-1f2328.svg" alt="Compiler">
  <img src="https://img.shields.io/badge/Audio-SOVR_WM1811_Engine-1f2328.svg" alt="Audio">
  <img src="https://img.shields.io/badge/Net-fq__codel_%2B_TCP_Westwood-1f2328.svg" alt="Networking">
  <img src="https://img.shields.io/badge/SELinux-Enforcing-0969da.svg" alt="SELinux Enforcing">
  <a href="https://github.com/sponsors/ruuiii-tk"><img src="https://img.shields.io/badge/Sponsor-GitHub_Sponsors-ea4aaa.svg?logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

---

> [!IMPORTANT]
> ### Hardware Validation (`v4.3`)
> * **Samsung TouchWiz 4.4.2 (`P5210XXUBPF1`):** Physically verified on real **Galaxy Tab 3 10.1 Wi-Fi (`GT-P5210` / `santos10wifi`)** under strict **SELinux Enforcing**, **24 s** cold boot, all 9 TouchWiz `.ko` modules loaded, **SuperSU v2.82 SR5** active (`daemonsu` running), `/proc/config.gz` active, and clean `SOVR-v4.3-3.4.113` device-info string.
> * **CyanogenMod 11 / LineageOS 11 (`4.4.4`):** Boot-tested on real `GT-P5210` hardware with `sdcardfs` storage, `wlan0` Wi-Fi (`fq_codel` active), PowerVR SGX544MP2 (`pnwdisp` + `pvrsgx`), all 9 ROM `.ko` modules loaded, `KSM` (`deferred_timer=1`), `ROW` I/O, and `/proc/config.gz`.
> * Feedback, bug reports, or logs (`dmesg` / `last_kmsg` / `logcat`) are welcome on [GitHub Issues](https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi/issues). Support development via [GitHub Sponsors](https://github.com/sponsors/ruuiii-tk).

---

## Overview

**SOVR Kernel** is a hardened, zero-bloat Linux kernel engineered for the **Samsung Galaxy Tab 3 10.1 Wi-Fi** (`GT-P5210`, `santos10wifi`, Intel Clover Trail+ Atom Z2560 x86 32-bit). Starting from Samsung Open Source `3.4.34`, the entire kernel has been brought up to **`Linux 3.4.113`** upstream, rebuilt with **GCC 5.5.0** Saltwell Atom tuning and `-fstack-protector-strong`, extended with 30+ backported security fixes, and equipped with modern memory, filesystem, networking, and Wolfson WM1811 hardware audio controls.

---

## Key Features (`v4.3`)

### 🛡️ Security & Hardening
* **Core Hardening (`Enforcing`):** `CC_STACKPROTECTOR` upgraded to **`-fstack-protector-strong`** via GCC 5.5.0, hardware PAE NX bit (`HIGHMEM64G` + `X86_PAE`), strict **RO/NX** kernel memory (`DEBUG_RODATA` / `DEBUG_SET_MODULE_RONX`), compile-time usercopy validation (`DEBUG_STRICT_USER_COPY_CHECKS=y`), 16-bit mmap ASLR (`randomize_va_space=2`), Stack Clash guard gap, `SECCOMP`, `kptr_restrict=2`, `dmesg_restrict=1`, protected symlinks/hardlinks, legacy `SYSCTL_SYSCALL` removed, `getrandom(2)` backported (x86_32 `#355`), and `kernel.perf_event_paranoid = 3` (`perf_paranoid_any()`).
* **30+ Security Backports Closed:**
  * *Android / Privilege Escalation:* **Bad Binder** (`CVE-2019-2215`), **Dirty COW** (`CVE-2016-5195`), **WrongZone** (`CVE-2018-9568`), `mremap` TLB flush race (`CVE-2018-18281`), `mq_notify` UAF (`CVE-2017-11176`), `timerfd` (`CVE-2017-10661`), `futex_requeue` (`CVE-2018-6927`), `add_key`/`reqkey` (`CVE-2017-7472`), `ashmem_mutex` races, `fsnotify` (`CVE-2017-7533`), `exec` stack limit (`CVE-2017-1000365`).
  * *Networking & Bluetooth:* **BlueBorne** (`CVE-2017-1000251`) + L2CAP heap info leaks (`CVE-2019-3459` / `3460`), **SACK Panic / Slowness / MSS** (`CVE-2019-11477` / `11478` / `11479`), **SegmentSmack** & **FragmentSmack** (`CVE-2018-5390` / `5391`), `AF_PACKET` (`CVE-2017-7308`, `CVE-2017-15649`, `CVE-2017-1000111`, `CVE-2020-14386`), `inet_csk` / `tcp_v6` `mc_list` (`CVE-2017-8890`, `CVE-2017-9076` / `9077`), UDP UFO / `MSG_PEEK` (`CVE-2017-1000112`, `CVE-2016-10229`), `SO_SNDBUFFORCE` (`CVE-2016-9793`), `xfrm_user` (`CVE-2017-7184`, `CVE-2017-16939`), `raw_sendmsg` (`CVE-2017-17712`), `xt_TCPMSS` (`CVE-2017-18017`), and framebuffer info leak (`CVE-2016-8405`).
  * *Hardened Network Defaults:* `rp_filter=1`, IPv4/IPv6 `accept_redirects=0`, `send_redirects=0`, `accept_source_route=0`, `tcp_syncookies=1`, and `tcp_rfc1337=1` built-in by default.

### 🧠 Memory, Compression & Storage
* **ZRAM + Mainline LZ4:** Backported mainline `lib/lz4` (`Linux 3.11`) as the default **ZRAM** compressor with multi-stream support, balanced `vm` tuning (`swappiness=80`, `vfs_cache_pressure=60`), and LMK guards.
* **KSM with `deferred_timer` Backport:** Tuned `KSM` (`pages_to_scan=256`, `sleep_millisecs=250`, `deferred_timer=1`) using deferrable timers so `ksmd` merges Dalvik pages faster when active without waking idle CPUs from deep `C6`/`S0i3` sleep.
* **Filesystems & I/O:** Backported **F2FS** (`linux-3.4.y`), Read-Write **NTFS**, **CIFS**, **ISO9660/UDF** + **DriveDroid** USB CD-ROM sysfs support, `sdcardfs` compatibility (`CM11` & `TouchWiz`), and the **ROW** (*Read Over Write*) I/O scheduler tuned for eMMC (`read_ahead_kb=256`, `add_random=0`, `MMC_CLKGATE`).

### ⚡ Atom Z2560 CPU, GPU & Power Efficiency
* **Compiler & Architecture Tuning:** Built with **GCC 5.5.0** targeting Intel **Saltwell** (`-march=atom -mtune=atom -O2 -fomit-frame-pointer`), **x86-accelerated crypto** (`AES_586`, `SHA256`, `SERPENT_SSE2`, `TWOFISH_586`, `SALSA20_586`, `CRC32_SLICEBY8`, plus `GCM`/`CTR`/`SEQIV`/`SHA512`), `HZ_250`, **`CONFIG_RCU_FAST_NO_HZ=y`**, and **`WQ_POWER_EFFICIENT_DEFAULT=y`**.
* **Performance & Power Controls:** `interactive` governor with `1.33 GHz` touchboost (`1600/1333/933/800 MHz`), Intel PowerVR **SGX544MP2** `GPU_BURST` (`400/533 MHz`), MAX77693 USB fast-charge tuning, `bcmdhd` Wi-Fi RX wakelock reduction, and stripped `SEC_DEBUG` / `ISDN` / `TIMER_STATS` / `SYSCTL_SYSCALL` bloat.

### 🎵 SOVR Wolfson WM1811 Sound Engine (`/sys/class/misc/sovr_sound/`)
Hardware-level DAC, headphone amp, speaker boost, FLL, EQ, and ADC controls for the Samsung **WM1811 (`wm8994`)**:

| Sysfs Control | Function |
| :--- | :--- |
| `dac_osr128` / `adc_osr128` | 128x oversampling rate on DAC & ADC (`OSR=0x0003`) |
| `dac_direct` | Bypass digital audio mixer (`DAC Direct` path) |
| `fll_tuning` | Enhanced FLL1 loop gain & jitter reduction |
| `dac_drc_disable` / `noise_gate_disable` | Clean headroom without dynamic compression / pumping |
| `headphone_gain_db` | Hardware analog headphone gain (`0..6` dB steps) |
| `eq_enable` / `eq_gains` | 5-band hardware WM1811 equalizer |
| `stereo_3d_enable` / `stereo_3d_gain` | Hardware 3D stereo expansion (`FLT2`) |
| `speaker_boost` / `mono_downmix` | Class-D speaker boost (`CLASSD`) & mono downmix |
| `adc_hpf_enable` / `status` | Microphone ADC high-pass filter & live register dump |

### 🌐 Networking & Extras
* **fq_codel + TCP Westwood:** Backported **`sch_fq_codel`** from Linux 3.5 as the default root qdisc paired with **TCP Westwood**, `tcp_slow_start_after_idle=0`, `tcp_tw_reuse=1`, and `IP_NF_TARGET_TTL`.
* **Runtime Introspection & Virtualization:** Live gzipped config at **`/proc/config.gz`** (`IKCONFIG_PROC=y`), plus built out-of-tree **`kvm.ko` & `kvm-intel.ko`** modules (`ATOM` vermagic, included inside `kvm/` in the flashable ZIPs).

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Linux Baseline** | Samsung OSRC `3.4.34` → Upstream `3.4.113` + post-3.4 CVE backports |
| **Target Device** | Samsung Galaxy Tab 3 10.1 Wi-Fi (`GT-P5210`, `santos10wifi`) |
| **ROM Variants** | `TouchWiz 4.4.2` (`sovr_santos10wifi_tw_defconfig`) · `CM11 / LOS 11 4.4.4` (`sovr_santos10wifi_cm11_defconfig`) |
| **SoC / CPU** | Intel Atom Z2560 (Saltwell, Dual-Core 4-Thread x86 @ `1.60 GHz`, NX + PAE) |
| **GPU / Audio** | PowerVR SGX544MP2 (`400/533 MHz` burst) · Wolfson WM1811 (`sovr_sound`) |
| **Toolchain & Flags** | `gcc 5.5.0` (`-m32 -march=atom -mtune=atom -O2 -fomit-frame-pointer -fstack-protector-strong -std=gnu89`) |
| **CPU Governor / I/O** | `interactive` (`1.33 GHz` touchboost) · **ROW** (`read_ahead_kb=256`, `add_random=0`) |
| **Memory & Swap** | **KSM** (`deferred_timer=1`, `256` pages / `250 ms`) · **LZ4 ZRAM** |
| **Networking** | `fq_codel` + `westwood` · `rp_filter=1`, `rfc1337=1`, `tw_reuse=1`, no redirects |
| **SELinux & Root** | Strict **Enforcing** (TouchWiz) · Tested with **SuperSU v2.82 SR5** (x86 System Mode) |

---

## Downloads & Checksums (`v4.3`)

Grab the flashable TWRP ZIPs or raw boot images from [GitHub Releases](https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi/releases):

| Target ROM | Artifact | SHA-256 |
| :--- | :--- | :--- |
| **TouchWiz 4.4.2** | `SOVR-Kernel-v4.3-TW442-santos10wifi.zip` *(TWRP ZIP)* | `12b7810f5373e8f18d18adcb49e428b82e60600b84537a04c17efb6386b1aa8b` |
| **TouchWiz 4.4.2** | `boot-sovr-3.4.113-v4.3-tw-santos10wifi.img` *(Raw Boot)* | `0a1c12d9771bc659997b71a764b5bd44068c54f316c8d9804c0ba8c9680c6e41` |
| **CM11 / LOS 11 (`4.4.4`)** | `SOVR-Kernel-v4.3-CM11-santos10wifi.zip` *(TWRP ZIP)* | `92f8d714a95bf325a180219c99ce081ddc3c583c1f7e475f14330a062c290ed0` |
| **CM11 / LOS 11 (`4.4.4`)** | `boot-sovr-3.4.113-v4.3-cm11-santos10wifi.img` *(Raw Boot)* | `f2baa27783e95d5e6d1218f05183bad93a99c949e32ee10a7f992b901eb67e74` |
| **Root (Optional, TW)** | [`SR5-SuperSU-v2.82-SR5-20171001224502.zip`](https://download.chainfire.eu/1220/SuperSU/SR5-SuperSU-v2.82-SR5-20171001224502.zip?retrieve_file=1) | `b53beee2e2ca7b74f5a91f957525a660afd180c6e2ceca9017697d0686a5d49f` |

> [!TIP]
> **TouchWiz Root:** Flash the official `SR5-SuperSU-v2.82-SR5-20171001224502.zip` in TWRP. On KitKat x86 it installs cleanly in **System mode** without modifying `boot.img` and preserves **SELinux Enforcing**.

---

## Installation

### Option A — TWRP Flashable ZIP (Recommended)
The TWRP ZIP automatically verifies `boot.img` via `SHA-256` before flashing `/dev/block/mmcblk0p10` and, on CM11, updates `/system/lib/modules/*.ko` alongside matching ramdisk modules.

```bash
# 1. Verify download integrity locally
sha256sum -c SOVR-Kernel-v4.3-TW442-santos10wifi.zip.sha256

# 2. Reboot into TWRP recovery and push ZIP to internal storage (avoid /tmp on 1 GB RAM)
adb reboot recovery
adb push SOVR-Kernel-v4.3-TW442-santos10wifi.zip /data/media/0/

# 3. Install kernel ZIP (and optionally SuperSU on TouchWiz) in TWRP
adb shell 'twrp install /data/media/0/SOVR-Kernel-v4.3-TW442-santos10wifi.zip'
adb reboot
```

*(For CyanogenMod 11 / LineageOS 11 `4.4.4`, substitute `SOVR-Kernel-v4.3-CM11-santos10wifi.zip`.)*

### Option B — Raw `boot.img` Flash (TouchWiz)
```bash
adb reboot recovery
adb push boot-sovr-3.4.113-v4.3-tw-santos10wifi.img /data/media/0/boot_v43.img
adb shell 'dd if=/data/media/0/boot_v43.img of=/dev/block/mmcblk0p10 bs=2048 && sync'
adb reboot
```

---

## Building from Source

```bash
git clone -b sovr-3.4-kk https://github.com/SOVR-Technologies/SOVR-Kernel-santos10wifi.git
cd SOVR-Kernel-santos10wifi

# Requires 32-bit x86 multilib GCC 5.5.0 (e.g. Ubuntu 14.04 gcc-5-multilib)
export OUT=../out_sovr
export CC=gcc-5

# Select variant: sovr_santos10wifi_tw_defconfig (TouchWiz) OR sovr_santos10wifi_cm11_defconfig (CM11)
make O="$OUT" ARCH=i386 CROSS_COMPILE="" CC="$CC" HOSTCC=gcc \
  KBUILD_BUILD_USER=rui KBUILD_BUILD_HOST=sovr-tech LOCALVERSION="" \
  sovr_santos10wifi_tw_defconfig

make O="$OUT" ARCH=i386 CROSS_COMPILE="" CC="$CC" HOSTCC=gcc \
  KBUILD_BUILD_USER=rui KBUILD_BUILD_HOST=sovr-tech LOCALVERSION="" \
  -j$(nproc) bzImage modules
```

> [!NOTE]
> Kernel modules (`dhd.ko`, `atomisp.ko`, `pvrsgx.ko`, `pnwdisp.ko`, `hdmi_audio.ko`, `db8131m.ko`, `s5k5ccgx.ko`, `videobuf-core.ko`, `videobuf-vmalloc.ko`, `scsi_wait_scan.ko`) must be repacked alongside `bzImage` (and mirrored in `/system/lib/modules/` on CM11) so `modversions` and `vermagic` (`3.4.113-SOVR SMP preempt mod_unload modversions ATOM`) match strictly.

---

## Credits & License

* **Linux Kernel (`3.4.y` LTS)** · **Samsung Open Source Release Center (OSRC)** (`P5210` / `santos10`)
* **Jaegeuk Kim** (`f2fs-stable`) · **Yann Collet** (`LZ4`) · **Chainfire** (`SuperSU` / `supolicy`)
* **SOVR Technologies** (`SOVR-Kernel-A50`, `SOVR-Kernel-S10-Series`) · Support development: [GitHub Sponsors](https://github.com/sponsors/ruuiii-tk)

Licensed under the **GNU General Public License v2.0 (GPL-2.0)**. See [COPYING](COPYING).
