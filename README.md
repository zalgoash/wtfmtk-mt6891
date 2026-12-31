# MT6891 - Silicon Locks, EL2/KVM, BL31, Baseband, Coprocessors

Notes from tearing down an **MT6891** (`MT6359P` + `MT6315` + `MT6360`, retail Poco X3 GT / `chopin`, Android 16 LineageOS over MIUI 14 base `1781761276`, slot `_b`, `Mali-G77 MC9`, 120 Hz IPS `dsi_k10a_36_02_0a_dsc_vdo`, Novatek `NT36672C` touch, `fpc1022` on `&spi1`, no 3.5 mm jack).

This started as a clock and voltage check on MediaTek's `mt6885`/`mt6891`/`mt6893` binning, and `ARMPLL`, `MFGPLL`, `MCUPM`, and `EFUSEC` all hit hard silicon or crypto walls. Moving to volatile DRAM patching over USB BROM opened up the rest of the chip instead, so five ISAs (`ARM64`, `nanoMIPS`, `RV32IMAFC`, `NDS32`, `Xtensa HiFi3`) plus `MDLA_1_5`/`VPU` now run custom code out of RAM. Everything below was measured on live hardware or pulled straight from firmware dumps, and all Preloader, BL31, Soter, LK, modem, CONNSYS, SCP, and ADSP patches live in RAM only with zero UFS writes so a cold reboot restores stock state.

```text
BROM (USB, 0 B written to UFS)
 `-- bromject (DRAM inject before ATF/LK handoff)
      |-- Preloader: 20-lk-dram-test + 40-el2-nogz (0x228fce: 1ad0 -> 00bf)
      |-- BL31 (tee_b): 60-tee-guard (179 SMCs mapped, 38 IDs denied in 38 DRAM records)
      |-- Soter (tee_b): 70-soter-guard (sboot64 0x70000188/0x700021a4, 7 denied TA UUIDs)
      |    `-- chopen 1.0.0 (Linux 4.14.357 at EL2, nVHE, /dev/kvm, Android 16)
      |         |-- Kernel:  reproducible AVB boot, slab/stack hardening, gen4m monitor/TX, BT/NFC fixes, FM removed
      |         |-- SCP:     rv33ctl.ko MMIO -> dual-core RV32IMAFC C + FPU
      |         |-- CONNSYS: tmpfs bind -> 4x N9 (NDS32): WLAN, WMMCU, BT MCU, BT Ctrl
      |         |-- ADSP:    adspctl.ko MMIO -> Core 1 bare-metal Xtensa HiFi3 + adsp_reset() restore
      |         |-- APUSYS:  chopin-apusys -> MDLA_1_5 (1.05 TOPS batched) + VPU + A78 SDOT (147.46 tok/s)
      |         `-- User:    NullState/NullACK (SUPL/MT-LR, Type-0, STK/BIP, CSFB)
      `-- LK (0x48200000): 50-md-guard (verified separately; func1/func2 + 56 B Thumb-2 loop)
           |-- md1dsp (0xfc800000): stock cert1/cert2 + SHA verified
           `-- md1rom (0xe0000000): 27 policies / 35-record nanoMIPS table patched in RAM
```

BootROM, `MCUPM` (`id=0x63`), `SSPM` (`id=0x63`), and `md1dsp` stay closed or encrypted, and there are no hardware kill switches or custom-key relocked AVB. `soter.img` inside `tee_b` is unencrypted and hooked at `sboot64` after decompression, while its Fiasco.OC internals and RPMB/key/activation/proinfo paths are left untouched. Volatile BROM patches clear on cold reboot unless re-injected over USB.

---

## 1. Silicon and Firmware Summary

| Block | Stock | Result | Notes |
| :--- | :--- | :--- | :--- |
| **`ARMPLL_BL0` & `BL1-3`** | `2600 MHz` | **`2606 MHz`** (`PCW[21:12] <= 0x190`) | Hardware comparator clips `CON1` and `FHCTL1`, side muxes gate at `26 MHz` |
| **`ARMPLL_LL`** | `2000 MHz` | **`2006 MHz`** (`PCW[21:12] <= 0x134`) | Same fuse clamp in `APMIXED` |
| **`MFGPLL` (GPU)** | `836 MHz` | **`850-853.1 MHz`** (`<= 0x20c` div4/8, `<= 0x105..0x106` div2) | `posdiv`-aware comparator inside PLL wrapper, `886 MHz` OPP is placebo |
| **`CCIPLL` (L3/DSU)** | `1700 MHz` | **Unclamped** (`2100 MHz` @ `1.000V`, panics `2125-2150 MHz`) | Only unclamped PLL, runs `2000 MHz @ 1.000V` (`38.1 GB/s`, `+18%`, `2100` hits `39.5 GB/s`) |
| **`VSRAM2` (`MCUPM`/`SSPM`)** | `1.000V` | **`1.000V` cap** | Unmasked `MCUPM` via ATF `DEVAPC`, both `id=0x63` payloads are encrypted (`ent=8.00`) |
| **`EFUSEC` (`FuseJockey`)** | Locked (`BPKEY=0`) | `VGPU11` **`525.00 mV`** / **`518.75 mV`** brownout | Opened `0x250`/`0x430`/`0x230` post-lock, hit `6.25 mV` above brownout, **0 bits flipped** |
| **`EL2 / KVM` (`NoGZ`)** | Dropped to `EL1` | **2-byte RAM patch** (`0x228fce`: `1ad0 -> 00bf`) | Linux64 boots at `EL2` (`SPSR=0x3c9`), `/dev/kvm` passes VM/VCPU init, TEE and FPC stay up |
| **`BL31` (`60-tee-guard`)** | Stock `tee_b` | **179 SMCs mapped, 38 DRAM records** | Blocks JTAG/debug/HYP/DEVMPU/DEVAPC/M4U SMCs to `-1`, keeps `0x82000260..262` for LK |
| **`Soter` (`70-soter-guard`)** | Stock `tee_b` | **2 DRAM records (`sboot64` hook, `7` denied UUIDs)** | S-EL0 `verify_whitelist` live (`536 B` booted, `540 B` generated), zero OTP/RPMB/UFS writes |
| **`Modem` (`md1rom`)** | LK `all_sbc_en` | **LK DRAM hook** (`50-md-guard`, `27` policies / `35` records) | Unencrypted `nanoMIPS` (`0xe0000000`) patched in RAM, `md1dsp` stays stock verified |
| **`SCP` (`RV33`)** | Boot `cert1`/`cert2` | **Post-boot MMIO load** (`rv33ctl.ko`) | Dual-hart `RV32IMAFC` C + FPU (`misa=0x40901125`), uncached TCM `amoadd.w` traps |
| **`Wi-Fi 6` (`N9`)** | Vendor FW (`CRC-32`) | **Unencrypted `R0..R4` (`NDS32` BE)** | Tmpfs bind-mount, BootROM peek and sleep-safe RPC, stock `gen4m` monitor/TX passes `aircrack-ng` |
| **`BT / WMMCU` (`3x N9`)** | Vendor FW (no sig) | **Unencrypted `ALPS` (`NDS32`)** | All three cores hooked in RAM with cross-core peek and HCI `0xfce9` RPC over `/dev/bt_raw` |
| **`ADSP` (`2x HiFi3`)** | `audio_dsp_b` (`cert1`/`2`) | **Post-boot MMIO load** (`adspctl.ko` + `adsp_reset()`) | Core 1 runs bare-metal `Xtensa` (`selftest=PASS`, `19011` cycles) while Core 0 stays live |
| **`FM` (`MT6635_FM`)** | `/dev/fm` (`0660`) | **Unrouted PCB** (`CapArray=0x0000`, `-114 dBm`) | Exposed unauth `FM_IOCTL_RW_REG` (`12`) to `media`, driver removed from kernel |
| **`APUSYS` (`MDLA`/`VPU`)** | `Neuron 5.1.1`/`5.1.2` | **Working (`chopin-apusys`)** | `MDLA_1_5` hits `1.05 TOPS` (`INT8` batched), `A78 SDOT` hits `147.46 tok/s` (`SmolLM2-135M`) |

---

## 2. PLL Clamps and Bypass Tests

MediaTek PLL formula (`posdiv = bits[26:24]`, `PCW = bits[21:0]`):

$$\text{VCO (MHz)} = \frac{\text{PCW}}{2^{14}} \times 26, \qquad \text{Output} = \frac{\text{VCO}}{2^{\text{posdiv}}}$$

Everything tried against `ARMPLL_BL0` (`0x1000c21c`) and `MFGPLL` (`0x1000c26c`) hit hardware comparators:

* **Direct `CON1` writes (EL1 and Secure Preloader):** `0x19113b` (`2607 MHz`) on `BL0` and `855+ MHz` on `MFGPLL` are silently ignored and bit 31 (`PCW_CHG`) clears itself.
* **`FHCTL` up-spread (`UPDNLMT[15:0]`):** `FHCTL` can sweep `FH_MON` past the limit (`FH1_MON = 0x19f627` for `2700 MHz` on `BL0`, `FH6_MON = 0x288b3b` / `0x3078bb` for `1035-1235 MHz` on `MFG`), but `FH_MON` lies because `CON2` (`+0x220` / `+0x270`) is the post-comparator readback in `APMIXEDSYS`. `MFGPLL_CON2` clipped flat at `0x20cf3b` (`853.05 MHz`) and `ABIST` plus a 50M-iteration busy loop on `BL0` stayed locked at `2599989 KHz`.
* **`posdiv` tricks:** Switching `MFGPLL` to `posdiv=1` (`/2`) via `gpu_div2_iso.ko` on `CLOCK_SUB` made the comparator halve its `PCW` limit to `<= 0x105..0x106`, and flipping `posdiv` `3 -> 2` with `PCW_CHG=0` while `FH6` drove `MON=0x22131b` still locked `CON2` at `0x20bc62` (`851.13 MHz`).
* **Side-PLL muxes (`CKDIV1`):** Pointing `CKDIV1_L_CFG_4[10:9]` (`0x0c53a2b0`) at `MAINPLL` (`sel=2`) or `UNIVPLL` (`sel=3`) gates `CPU 7` down to `~25,999 KHz`.
* **Firmware and `fmeter` quirks:** Dumped ATF and Preloader have no PLL-unlock flags. Preloader's `BL0` `fmeter` (`2870/2887 MHz`) outputs garbage, and `AD_CCIPLL_CK (11)` only reads `freq / 2` reliably between `1700-1810 MHz` and corrupts the next `abist(6)` call outside that window (`~3.4 GHz` fake reads), so CCI clocks have to be verified with L3 read bandwidth.

---

## 3. `MCUPM`, `SSPM`, `spmfw` and `DEVAPC` (`Vsram2 = 1.000V`)

`CCIPLL` has no clamp in `APMIXED`, so L3 scaled from `1700` to `2100 MHz` (`32.2 -> 39.5 GB/s`, `err=0`) before panicking at `2125-2150 MHz` because `MCUPM` caps `Vsram2` at `1.000V`.

* **Live `DEVAPC` unmask:** Patching ATF in DRAM through `bromject` (`kamakiri2`, `Cmd 0xC8 blocked=False`) flipped `PERI_AO2_SYS0[10..11]` (`D0: 3 -> 0`) and opened `MCUPM_APB_S-1/2`, with `MTK_SIP_KERNEL_DAPC_PERM_GET` confirming `st=2 D0(AP)` changed `0x00f004d2 -> 0x000004d2` with zero `DEVAPC` faults.
* **Firmware partitions:** `mcupm_b.bin` and `sspm_b.bin` both wrap a 3-subimage `0x58901690` (`tinysys`) container inside `MKIMG` with `cert1`/`cert2`:
  * `mcupm_b.bin` (`0x100000`, `dataSize=0x56212`, `cert1@0x56428`, `cert2@0x56cd8`): `sub[0]` (`id=0`, DM, `0x218`, `0xb4c` B, `ent=2.69`) holds plaintext rails (`vproc1/2`, `vsram_proc1/2`), FHOP steps (`+20`, `60..340`), `APMIXEDSYS`/`MCUSYS` regs, 5 mailbox descriptors (`0xbce0..0xbf60`), and 4 voltage structs (`0x0990..0x09f8`: `500000`, `1193750`, `1293750 uV`, `6250 uV` step). `sub[1]` (`id=1`, PM, `0xd7c`, `0x808c` B, `ent=6.91`) is a plaintext big-endian `1e 00 xx xx` image from an unidentified ISA, and `sub[2]` (`id=0x63`, `.cpm`, `0x8e20`, `0x4d5c0` B, `ent=7.9993`, `chi2=314.37`, `unique16=19804/19804`) is non-ECB ciphertext.
  * `sspm_b.bin` (`0x100000`, `dataSize=0xb63ae`, `cert1@0xb65b8`, `cert2@0xb6e68`): `sub[0]` (`0x218`, `0x105e8` B, `ent=1.07`) covers `DMA`/`MBOX`/`PWRAP`/`PMIF`/`MT6315`/thermal/`SWPM`/`QOSI`/`Picachu`, `sub[1]` (`0x10818`, `0x11aec` B, `ent=6.98`) uses the same `1e 00 xx xx` format, and `sub[2]` (`id=0x63`, `0x2231c`, `0x94260` B, `ent=7.9997`, `chi2=277.22`, `unique16=37926/37926`) is non-ECB ciphertext.
  * `spmfw_b.bin` (`0x100000`, `dataSize=0x2513`, `cert1@0x2728`, `cert2@0x2fd8`): little-endian `SPM3` (`0x53504d33`) at `0x200` with `0x24d0` B payload (`pcm_suspend_v1.14_20200519`), verified by LK and loaded via SMC into BL31/SPM.
* **Preloader loaders (`preloader_dumped.bin`):** There is no AP-side software decryption (`aes_sbox=-1`), and Preloader verifies `cert1`/`cert2` in `~25 ms` each.
  * `SSPM` (`0x22cfcc..0x22d195`) copies `id=1` to `0x10400000`, leaves `id=0` in DRAM (`0x7feb0000`, `1M`) with 24 B `pt_info` pointing to `id=0x63`, writes `dram_base -> 0x10440020` and `0x23ce30() -> 0x10440024`, starts via `*(u32*)0x10440000 |= 1`, and locks EMI MPU region 4 (`0x00b6db68 | (sec ? 2 : 5)`).
  * `MCUPM` (`0x22d4c0..0x22d5f8`) holds reset (`0x10300000=0`), splits `id=1` across `0x10301000..0x10308fff` (`0x8000`) and `0x1031c000..0x1031c08b` (`0x8c`), leaves `id=0` in DRAM (`0x7ed00000`, `1M`) with 24 B `pt_info`, writes `dram_base -> 0x1031fc7c` and `0x23ce30() -> 0x1031fc80`, zeroes `0x1031fb40..0x1031fb73`, starts via `*(u32*)0x10300000=3`, and locks EMI MPU region 20 (`0x00a2db6d`).
* **Kernel IPI and live rails:** `MCUPM` exposes 5 IPI channels (`PLATFORM`, `CPU_DVFS`, `FHCTL`, `MCDI`, `SUSPEND`) and `SSPM` exposes 17 (`IPIS_C_*`/`IPIR_*`), and both report `Alive` under `/sys/class/misc/{mcupm,sspm}/`. The `mcupm`/`sspm` sysfs write handlers are fine, while `mtk_lp_sysfs_debugfs.c:118` and `mtk_lp_sysfs_procfs.c:112` miss `sizeof(BufFromUser) - 1` bounds on `copy_from_user`. Active regulators cover `reg.2=vgpu11`, `5=vcore`, `8=vproc2`, `9=vproc1`, `15=vsram_proc2`, `24=vsram_others`, `36=vsram_md`, `40=vsram_proc1`, `54=VFP`, `56=VMC`, and `57=VMCH` across `mt6315@{3,6,7}` (`mt-eint 24/23/189`) and `mt6359-pmic` (GICv3 `252`).
* There is no software path into `id=0x63` without keys, and replacing `id=1` waits on identifying the `1e 00 xx xx` ISA and testing `0x23ce30()` on a spare board.

---

## 4. `EFUSEC` Undervolt and Glitch Testing (`FuseJockey`)

With `APMIXED` comparators hardwired in silicon, the remaining question was whether undervolting `VCORE`, maxing read-margin, and disabling ECC could flip `EFUSEC` (`0x11c10000`) shadow latches during `efuse_reinit()` in Preloader. Pushing `VCORE` to `6.25 mV` above brownout flipped **0 out of 5,632 bits** across 176 readable words (`0x11c10040..0x1fc` and `0x11c10500..0x5fc`).

* **Preloader quirks:** `buck_vcore` (`0x1500..0x1530`) is unused on this board and real `VCORE` is `buck_vgpu11` (`0x15b4` `ELR0`, `400..1193.75 mV`, `6.25 mV` step, `id=6`). `DVFSRC_BASIC_CONTROL` (`0x10012000`) is off (`0x8`) in Preloader so no DVFSRC clamps apply, and calling `reg_get_volt()` immediately after `reg_set_volt()` caught the buck mid-fall at `718.75 mV` (`0x33`) until `500000U` nops were added before readback.
* **`bromject` cave:** On `preloader_dumped.bin` (`entry=0x201000`, `size=0x6ebcc`), trampoline cave space is `72352 B` (`trampoline@0x26f470`, `hook@0x22d62e->orig@0x22c9a8`). Active modules take `544 B` without `70-soter-guard` and `~1180 B` with it, and larger payloads need `--expand-cave`.
* **Writable post-`efuse_lock` (`BPKEY=0`, `c0=0x80000001`, `VEFUSE=OFF`):** `0x11c10430` (`p_ecc`, `0 -> 0x7C`), `0x11c10250` (`sw_auto_ecc_dis`, `0 -> 1`), and `0x11c10230` (`EFUSEC_CTL`, `0 -> 0x23FF` margin-read + timing/trim) stay writable, while `0x11c10254` (`hw_auto_ecc_dis`) and `0x11c10480` (`DCM`) stay RO. Reading `0x11c10030/038` or `0x11c10850..0x85c` post-lock triggers an immediate Data Abort.

| `vcore` (`VGPU11`) | `vsram_core` (`id=16`) | `EFUSEC` Knobs | Result |
| :--- | :--- | :--- | :--- |
| `750.00 mV` | `750.00 mV` | `250=1`, `430=0x7C`, `230=0x2000..0x23FF` | stable (`r=0, e08=0, e0c=0, d=0`) |
| `650 -> 550 mV` | `750.00 mV` | `430=0` & `0x7C` + `230=0x2000` | stable (`r=0, e08=0, e0c=0, d=0`) |
| **`525.00 mV` (`0x14`)** | **`625.00 mV`** | **`250=1`, `430=0x7C`, `230=0x23FF`** | **stable (`r=0, c0=80000001, e08=0, e0c=0, d=0`)** |
| **`518.75 mV` (`0x13`)** | `750.00 mV` | full test or zero `EFUSEC` touches | **black screen** (rules out fuse fault) |
| **`518.75 mV` (`0x13`)** | **`625.00 mV`** | full test (`106 mV` spread) | **black screen** (rules out `VSRAM` spread) |
| `512.50 / 500 mV` | `750.00 mV` | `430=0x7C` + `230=0x2000` | **black screen** |

Software glitching stops here because the sense amps run off `VIO18` (`1.80 V`, `id=8`) which also powers UFS and the PMIC SPMI/PWRAP bus, board capacitance makes PMIC slew far too slow for short undervolt pulses, and writing `BPKEY` (`0x6b32970a`) + `VEFUSE` is irreversible one-way OTP that risks bricking `SBC`/`ARB` while `APMIXED` ignores software `devinfo` anyway.

---

## 5. EL2 and `/dev/kvm` (`40-el2-nogz`)

`preloader_raw_b` (`4190208 B`) gates EL2 inside `is_booting_el2()` (`0x228f78`) / `gz_pre_init()` (`0x228f94`) via `NoGZ` (`0x4e6f475a -> GOT 0x0026f024`). Turning `1ad0` (`beq`) into `00bf` (`nop`) at `0x228fce` (`fileOffset=0x280be`) in DRAM makes BL31 boot Linux64 straight into EL2 (`SPSR=0x3c9`).

```toml
id = "40-el2-nogz"
name = "MT6891/chopin MIUI 14 EL2/KVM Enable (NoGZ)"
enabled = true

[[preloader]]
pattern = "00230ef022fab0f5007f02461ad0564857497844574c"
delta = 12
expect = "1ad0"
write = "00bf"
```

Linux comes up at EL2 under `nVHE` (`CONFIG_ARM64_VHE` is not enabled in `1.0.0`) with `MemTotal: 7685536 kB`, `/dev/kvm` (`10:232`), and `teei_daemon` + `fpc1022_irq` working normally. A raw C ioctl probe (`kvm_smoke_raw`) passes `KVM_GET_API_VERSION=12`, `KVM_CREATE_VM`, `KVM_ARM_PREFERRED_TARGET=5`, `KVM_CREATE_VCPU`, and `KVM_ARM_VCPU_INIT`, and BL31 routes SMCs using `((smc_fid >> 14) & 3)` instead of `SPSR_EL3` (`0x48c06780`) so normal `0x820002xx` kernel SMCs should stay intact under `VHE=y`. Full guest Linux boot has not been tested yet.

---

## 6. ATF BL31, SMC Guard and Soter (`60-tee-guard` / `70-soter-guard`)

Active TEE is `g_tee_type = 0x2` (`microtrust`) loaded from `tee_b.bin` (`0x500000`, `Part_WP` write-protected on UFS), while `mitee_b.bin` (`8M`) is unused.

* **Container layout and DRAM:**
  * `atf`: MKIMG at `0x0`, `EET KTM` header (`0x240`) at `0x200` (loaded at `0x48c00dc0`), code `0x440..0x3c000` (`VA = fileOff + 0x48c00bc0`, base `0x48c01000`), `cert1`/`cert2` at `0x3c000`/`0x3c8b0`.
  * `tee`: MKIMG at `0x3ce70` (`maddr=0x05400240`, split into `84M` `tee-reserved` and `0x240` hdr), `sboot64` at `0x3d2b0` (runtime `0x70000000`, relocates to `0x0fff000000`), `cert1`/`cert2` at `0x282e70`/`0x283720`.
  * `SOTER.RAW`: marker `c2885d8d` at `0x834b0`, unencrypted gzip stream (`soter.img`, `0x49f000` B unpacked) at `0x834c0..0x281ca1` with trailing X.509 cert. `sboot64` skips `SOTER.RAW` verification unconditionally (`0x40048..0x40050`). Unpacked `soter.img` has 82 ELFs (`64-bit Fiasco.OC` at `0x1000`, `32-bit` `sigma0`/`moe`/`Lua`, `uTMemory`, `uTSemaphore`, `uTcapmgr`, `uTSeckey`, `ree_agent`, `sst-server`, `uTSecManager`, `uTbtaLoader`).
  * Reserved DRAM: `gz` `0x7ee00000` (`16M`), `gz-log` `0x7ec00000`, `MCUPM` `0x7ed00000` (`1M`), `SSPM` `0x7feb0000` (`1M`), `tee-reserved` `0x70000000` (`84M`), `tee_ree_reserved` `0x7dc00000` (`12M`), `tee-secmem` `0x7e800000` (`4M`). `rkp` is disabled and freed at boot.
* **EL3/EL2 sysregs:** Boot init sets `SCR_EL3 = 0x238`, `MDCR_EL3 = 0x18000`, `CPTR_EL3 = 0x0`, SPE setup enables `MDCR_EL2`/`MDCR_EL3 |= 0x3000`, SVE helpers toggle `CPTR_EL3` `EZ`/`TFP` and `ZCR_EL3=0xf`, and `hcr_el2` is touched at `0x48c07c1c` (`MSR`) and `0x48c271d8` (`MRS`).
* **BL31 SMC exposure and `60-tee-guard`:**
  * Routers `0x48c0f8dc` and `0x48c06780` send `((smc_fid >> 14) & 3) == 2` to both HYP dispatchers (`0x48c06044` and `0x48c0e5e0`) with no post-LK lock check, leaving `sip_devmpu_rw_perm_set` (`0x82000800`/`0xc2000800` -> `0x48c1fa18`), `devapc_hyp_set_protect` (`0x82000804`/`0xc2000804` -> `0x48c0e440`, table `0x48c39450`), and `m4u_secure_handler` (`0x82000830`/`0xc2000830` -> `0x48c13440`) open after boot. `EMIMPU_WRITE`/`READ`/`SET` (`0x82000260..0x82000262`) sit in the LK-gated dispatcher (`0x48c0e780`) and must stay allowed so LK EMI MPU setup does not break modem/SIM boot. LK RPMB HMAC locks itself out on LK exit.
  * All `179` BL31 SMCs are mapped (`0` unresolved, `SMC_UNK` epilogue at `0x48c0f8a4` returns `-1`, unpatched `0x0214` stub at `0x48c0f8c4` returns `0`). `60-tee-guard` uses `38` DRAM records to deny UDI/JTAG (`0x03a0..03a3`), GIC/AEE/ATF/DFD/power debug (`0x0201`, `0x0203..0205`, `0x0214`), and HYP/DEVMPU/DEVAPC/M4U (`0x0800`, `0x0803..0804`, `0x0806..0807`, `0x0810..0813`, `0x0820`, `0x0830`) across both `0x8200xxxx` and `0xc200xxxx` (except `0xc2000811..812`).
* **Soter and `70-soter-guard`:**
  * `/vendor/thh/ta` contains 24 TAs (`KEYMASTER`, `GATEKEEPER`, `KM_KEY_MANAGER`, `FP_SERVICE`/`FPC1022`, `FP_DRIVE`/`spi_drv` in the core table at VA `0x284b4`). `uTSecManager` has no eFuse/OTP write imports, and RPMB/key/activation/proinfo paths (`sst-server`, `libuTrpmb.so`, `uTSeckey`, `sec_store_proinfo.cc`) are left alone.
  * `70-soter-guard` patches two sites in `sboot64` (`0x70000188` NOP cave `1656 B`, post-decompress hook `0x700021a4` `bl 0x03904`). It checks `\x7fELF` and 3 ARM32 opcodes before patching, sets `is_whitelist_enabled` (`0x19128`) = `1`, stubs `verify_blacklist` (`0x19ba0`), stores the UUID table (`0x19bb0`), installs `verify_whitelist` (`0x19cb0`) returning `7` for denied protocol-2 UUIDs (`0` for protocol != 2), and flushes D/I caches (`dc cvau`, `dsb ish`, `ic iallu`, `isb`).
  * Denied UUIDs (`7`): Alipay (`e5140b33`), FIDO (`14498ace`), eSE (`a985d3eb`), alt FP (`8888c03f`), `cmd_widevine_dump` (`86f623f6`), IFAA (`08010203`), and FACEID (`bd038be8`).
  * **Live test:** `smcprobe` gets `0x0` for `0x8200ff03` and `-1` (`0xffffffffffffffff`) for `0x82000214`/`0xc2000214`. A strict 13-UUID allowlist stalled at the boot logo (confirming `verify_whitelist` runs in S-EL0), while the `7`-UUID denylist (`536 B` booted, `540 B` dynamically generated) boots cleanly with `TEEI_BOOT_OK`, `rpmb.flag=ok`, `keymaster`/`gatekeeper`/`soter`/`fpc1022` running, `/sys/kernel/ccci/boot = md1:4`, both SIMs loaded, and zero `emimpu_violation_irq` faults. Direct REE calls against a denied UUID and kernel `teei_*` IOCTL auditing are still pending.
  * There is no dedicated TPM chip on this PCB, so the software path is `CONFIG_TCG_TPM` + `CONFIG_TCG_VTPM_PROXY` + `swtpm` sealed by Soter Keymaster/Gatekeeper/RPMB, with a discrete SPI/I2C TPM 2.0 (such as `SLB9670`) as a hardware option later.

---

## 7. Baseband: `nanoMIPS`, MPU and Volatile LK Patching (`50-md-guard`)

Image: `md1img_b.bin` (`MOLY.NR15.R3.TC8.PR2.SP.V3.P2 / MT6893_S00`, SHA-256 `e30fef2371af8796de13ed6045b89db1a77d545b84eee5cb5120209f9deaa69d`).

* **`md1rom` (`32.56 MiB`):** unencrypted `nanoMIPS` (`MIPS I7200`, Gen97, `file_offset = vaddr - 0x90000000`), loaded by LK at `0xe0000000` with `119,848` symbols in `md1_dbginfo` (`0x90004000..0x91812280`) and zero internal `.text` CRC or self-verification.
* **`md1dsp` (`8.10 MiB`):** `DSP!`/`USIP` (`EVS`/`AMR`/`GSM_HR`), loaded at `0xfc800000` behind EMI MPU region 11 and left stock-verified in LK (`DSP_DynamicDownload_Init` @ `0x902fa678` is `jrc ra`).
* **MPU layout:** `emimpu_init` (`0x902b09b8`) is a `jrc ra` stub, `MPU_Init` (`0x9146ac1a`) sets 32 per-core entries (`0x1fc100e0 + i*8`, ctrl `0x1fc100d0..dc`), `busmpu_init` (`0x902a50ec`) uses base `0xb0370018` (`8 B` stride) with `busmpu_enable_backdoor_for_NRL2` (`0x902a5262`) hitting slot 16 (`0xb0370098/9c`), and ATF configures `configure_devmpu`, `AP2MD1_PMS_CTRL_EN`, and `AMMS_CMD_MPU`. Do not peek or poke live `md_mem_usage` (`0xfa850000`), `ap_md_nc_smem` (`0x78000000`), or `ap_md_c_smem` (`0x6c000000`).
* **LK DRAM hook (`50-md-guard`, tested independently):** `bromject` patches LK (`0x48200000`) before ATF handoff (`func1` `0x48257f0e -> 0x48257f96` skips cert checks only for `"md1r"`, and `func2` `0x48258046 -> 0x482580c8`/`0x482580f8` runs a `56 B` Thumb-2 copy loop over `.rodata` `0x482a4c3c` for `27` policies / `35` records, logs via `dprintf`, flushes cache, and calls `emi_mpu_set_protection`). `/proc/pl_lk` confirmed `md1rom patched (35 records) @ 0xe0000000`, `md1dsp` cert (`10 ms`) + hash (`38 ms`), and `load_md_image = 0`.

### Baseband Ingress Patches (`md1rom`)
Patches clear capabilities before negotiation and return via built-in `longjmp` or error codes instead of tripping `ASSERT` dumps or uplink RF retries:

| Function / Surface | Address | Result |
| :--- | :--- | :--- |
| `csnMemAlloc` / `CsnDecodeAlloc` | `0x907ea438` / `0x907e9f62` | **Patched:** null-check before `memset`, cap `0 < size <= 0xffff`, wire `NULL` to `longjmp` (`0x907e9fba`) |
| `errc_asn1_decoder` / `..._lcel_paging_...` | `0x90576c22` / `0x90609c0e` | **Patched:** reject `byte_len > 0xffff` (fixes `byte_len << 3` overflow and `uint16_t` loop) |
| `nrrc_asn1_decode` | `0x91101964` | **Patched:** return error `1` on `byte_len > 0xffff` |
| 4G/5G Null Cipher & Integrity | `0x905e1c1e`, `0x905e1c46`, `0x90526f90`, `0x917a4bce/c44` | **Patched:** reject `EEA0`/`EIA0`/`NEA0`/`NIA0` (stock `errc` allowed `EEA0` when `integrity != EIA0`) |
| Root 2G/GSM Strip | `0x90b99294`, `0x91250a3a` | **Patched:** strip bit `0x01` in `l4c_rat_mode_validator` and mask `andi a0, s1, 2` in `nwsel` |
| `MDT` / `LPP` / `LPPe` / `OTDOA` / `E-CID` | `0x9067913e..`, `0x90ea5932`, `0x90cbe7e8`, `0x9065c884`, `0x9066b58e` | **Patched:** clear positioning/MDT caps pre-negotiation and reject incoming `E-CID`/`OTDOA` |
| `EVS` / `AMR` `PutSpeechFrame` | `0x900d9438`, `0x900d86ae` | **Bounded:** ROM mode tables (`0x9193e19c`, `0x9193e23c`, `<= 320 B`, `sync 7`) |
| `volte_sip_stack_base64_decode` / `smsal_decode_udh` | `0x90ad8aa8` / `0x90beaffa` | **Bounded:** explicit `bltuc` capacity check and `udhl <= 0x8c` guard |
| `smsal_pid_check` (Type-0) | `0x90be2a08` | **Stock:** `0x8f` `RP-ERROR` triggers RF retries, handled in Android telephony instead |
| `CEmmNMSrv::decodeIdentityRequest` / `PANI` | `0x904f1e96` / `0x90a98aa4` | **Stock:** kept for GUTI-less attach recovery and IMS emergency routing |

---

## 8. Coprocessors: `SCP` (`RV33`), `CONNSYS` (`4x N9`) and `ADSP` (`2x HiFi3`)

### `SCP` (`chopin-rv33`)
`rv33ctl.ko` loads bare-metal `RV32IMAFC` payloads via Linux MMIO post-boot, bypassing `cert1`/`cert2` with zero flash writes (`misa = 0x40901125`, `FS = 0x6000`). Dual-hart counters (`2393077` / `4787187`), ping (`0x12345678 -> 0xb7910c22`), IEEE CRC-32 (`0x4d1c0a62`), and FPU dot-product (`1000` iters -> `1005.001221`) all run cleanly. Concurrent `amoadd.w` from both harts on uncached `SCP_TCM` traps to `mtvec` (`0x108c -> 0x4`), and keeping SRAM awake (`halt`) before writing `"666 1 1"` to `/sys/class/misc/scp/scp_reset` restores stock FreeRTOS in `~3.5 s` without rebooting.

### `CONNSYS` Wi-Fi 6 (`chopin-n9`)
`WIFI_RAM_CODE_soc3_0_1a_1.bin` (`960552 B`) has 5 unencrypted `NDS32` BE regions (`R0..R4`) with LE data and a trailing IEEE CRC-32, swapped via a tmpfs single-file `mount -o bind` (dual-lowerdir overlayfs fails `-EINVAL` on `4.14`). The `1824 B` EMI gap between `R3` and `R4` (`0xf03c10e0..0xf03c1800`) holds `STUB_SIZE=0x700` RPC code (`mbox=0xf03c13e0`, `buf=0xf03c1400`, `cap=992 B`), while the `R0` boot hook (`0x0010406c`) writes magic to `CONN_INFRA_CFG` `DUMMY0`/`DUMMY1` (`0x7c001010/14`) without zeroing `mbox` on deep-sleep wake and `SET_SW_CTRL`/`GET_SW_CTRL` (`0xf0330a94`/`0xf0330c7e`) mux on `u2Id == 0x9e50`. `MFSR` reads `cpuVer=0x1a300017`, `icmCfg/dcmCfg=0xa6cb`, `mmuCfg=0x4908908d`, `mscCfg=0x51294465`, and BootROM (`0x0`) + ILM (`0x00104000`) peek work. Avoid `GET_DRV_MCR` (immediate AXI bus fault and panic) and `0x40000000` (`WF_UMAC_SYSRAM`, live packet RAM). Stock `gen4m` internal monitor mode and raw TX injection work with zero firmware patch on `2412 MHz` (`11n` MCS `11/12`) and `5180 MHz` (`11a`), passing `aircrack-ng`.

### `CONNSYS` WMMCU and Bluetooth (`chopin-bt`)
The other three `soc3_0` `N9` cores use unencrypted `48 B` `ALPS` headers with no signature check (`CUSTOMER_FW_UPDATE=0`) and a plain checksum at `hdr[0x2e]`:

* **`WMMCU` (`49868 B`, `base=0xf0230000`):** hooked `0xf0230180 -> 0xf023c1a0` (`256 B` cave), read back tag `WMMC` and CSRs (`cpuVer=0x1a300017`) at `0xf023c220` via `n9.py`.
* **`BT MCU` (`165376 B`, `base=0xf0000000`, `0x100000` ILM / `0x2005400` DLM):** hooked `0xf0002b08 -> 0xf000dc90`, read back cross-core tag `BTMC` and CSRs (`cpuVer=0x1a301017`) at `0xf000dd20`.
* **`BT Controller` (`672852 B`, `base=0xf0100011`, plus `16788 B` XZ `PICUS` log table at `0xa02c0`):** hooked boot `0xf0101370 -> 0xf01a4500`, HCI vendor switch `0xf011a9f6` (`OGF=0x3f`), Command Complete builder `0xf01052a2`, and raw HCI cmd buffer `0x0040c10c`. Synchronous `0xfce9` RPC runs over `/dev/bt_raw` through `btraw.c` (since `bt_raw_release()` purges `bt_raw_rx_q` on `close()`), confirming CSRs, CRC-32, BT BootROM peek (`0x0`), cross-core BT MCU readback (`0xf000dd20`), and stock restore (`hciVer=0x0d`, `mfr=0x0046`).

### `ADSP` Dual-Core `Xtensa HiFi3` (`chopin-adsp`)
`audio_dsp_b.bin` (`0x800000`, `18` `MKIMG` + `cert1`/`cert2`) holds unencrypted `hifi3_{a,b}_{dram,iram,sram}`: Core 0 (`adsp_0`) maps ITCM `0x4ffe0000->0x10840000`, DTCM `0x4ffb0000->0x10820000`, SYSRAM `0x56000000->0x76000000` (entry `0x560045c0`), and Core 1 (`adsp_1`) maps ITCM `0x10870000`, DTCM `0x10850000`, SYSRAM `0x56700000->0x76700000` (entry `0x56703ed0`), with `VECBASE=0x4ffe0400`, `CFG=0x10800000`, and `MBOX0..3=0x10806000..0x1080910c`.

`adspctl.ko` (`22840 B`, RAM-only) calls `_adsp_register_feature(1, 0, 0)` only (which implicitly wakes Core 0) and restores via `adsp_reset()` from the kernel cold-boot snapshot because restoring a runtime `dtcmBak` crashed Core 1 FreeRTOS at `pc=0x4ffe174a exccause=0x6`. A `295 B` bare-metal `hifi3.bin` payload (`call0` ABI, `PS.WOE=0`, raw SR opcodes `MEMCTL=97`, `CPENABLE=224`) ran on Core 1 (`selftest=PASS`, `cycles=19011`, `prid=1`, `cpenable=1`, `dot=0x3840`, `fnvHash=0xff274845`, `hb=162->326`) while Core 0 stayed alive (`aPc=0x4ffe1eb3`), and `rmmod` restored stock audio (`ADSP ipi send ret=0`).

Audio driver bugs found: `adsp_fs.c` has no OOB (just a missing mutex around `adsp_hal_feature_table` and a dead `fid >= 0` check on `uint32_t`), while `audio_ipi_driver.c` has unbounded `vmalloc(hal_data_size)` (`:245-246`) plus unchecked `audio_ipi_dma_alloc()` / unbounded `hal_wb_buf_size` (`:279-286`), and `audio_ipi_dma.c` sets `g_region_reg_flag[task]=true` before `gen_pool_alloc()` (`:639-677`, leaking `i=0` if `i=1` fails) and omits `gen_pool_free()` if `gen_pool_virt_to_phys()` fails (`:513-522`).

---

## 9. `APUSYS` (`MDLA_1_5` / `VPU`) and `A78 SDOT` (`chopin-apusys`)

`libneuron_adapter.so` (`5.1.1`) and `libneuron_runtime.5.so` (`5.1.2`) expose `mtk-gpu`, `mtk-dsp` (`VPU`), and `mtk-mdla` (`MDLA_1_5`, `1024 KB` L1/TCM), driven by freestanding ARM64 C11 (`apudrv.c`) linked only to `libc.so` and `libdl.so`.

* **Op split and quirks:** `mtk-mdla` handles `CONV_2D`, `DWCONV`, `FC`, `ADD`, `MUL`, `RELU`, `MAXPOOL`, `AVGPOOL`, and `LOGISTIC` in `FP16`/`INT8` (`SYMM_PER_CHANNEL`) while rejecting `SOFTMAX`, `TRANSPOSE`, `SUB`, `TANH`, `MEAN`, `RSQRT`, `L2_NORMALIZATION`, `QUANTIZE`, `DEQUANTIZE`, and `FP32`. `mtk-dsp` adds `SOFTMAX U8`, `DYN_FC`, and `TRANSPOSE`. `NeuronCompilation_storeCompiledNetwork` writes adapter container `0x00033ced` (must be reloaded via `NeuronModel_restoreFromCompiledNetwork`, not `NeuronRuntime_loadNetworkFromFile`), and `lm_head` segfaults inside `libneuron_adapter.so` above chunk `38000` so `V=151936` has to be chunked `<= 38000`. Multi-arch `CHOP0001` flags (`Qwen2.5`/`Qwen3`/`Gemma 2/3`/`Phi-3/4`) are implemented but not tested on-device yet.
* **Measured throughput:**
  * Chained `12 x [128,1024]x[1024,1024]`: `INT8` `3.066 ms` (**`1.05 TOPS`**), `FP16` `9.155 ms` (`351.87 GOPS`), `M=1 INT8` `1.432 ms` (`0.119 ms/layer`).
  * `Qwen2.5-0.5B` 24L SwiGLU FFN (`299 MB INT8`, 168 fused ops): `M=1` `16.01 ms` (`62.4 tok/s`, `18.2 GB/s`), `M=128` `94.79 ms` (`1350.4 tok/s`, `847.49 GOPS`).
  * `SmolLM2-135M-Instruct` (`30L`, `H=576`, `I=1536`, `V=49152`, `157.0 MiB INT8`): full `MDLA_1_5` (`92` subgraph calls/tok) plateaus at `8.73-10.32 tok/s` due to a `~0.85 ms` fixed per-call dispatch floor (unchanged by `boost=100` + `PRIORITY_HIGH`, needs `calibPct=100.0` to avoid `U8` saturation). Pure 2x-unrolled `A78 SDOT` + `NEON FP16 GQA` hits **`147.46 tok/s`** decode (`6.66 ms/tok`, `~19.6 GB/s` DRAM BW) on a 48-tok prompt and **`139.82 tok/s`** decode (`123.64 tok/s` prefill) on a 17-tok prompt.
* **Kernel bug:** `/dev/apusys` is `0666 system:camera`, and `mdw_usr_ucmd()` (`apusys/midware/1.1/mdw_usr.c:785`) has an integer wrap in `uc->size + uc->offset > km.iova_size`.

---

## 10. Board Hardware, Kernel (`chopen 1.0.0`) and Userspace

* **USB 3.0 (`mtu3_0`) and ConfigFS:** `11201000.mtu3_0` + `11e40000.usb3_phy` advertise `5Gbps` SuperSpeed BOS (`0e8d:201c`, no DP Alt Mode or `10G`), though `odm/usb_c_pinctrl` lacks `pinctrl-*`/`usb_switch-data` (`GPIO113` is `cs35l41_top` IRQ) so physical `SS_TX/SS_RX` PCB routing still needs a real USB 3.0 cable test. ConfigFS exposes `hid.gs0` (`/dev/hidg0` 63-byte boot keyboard), `rndis`, `ncm`, `ffs.adb`, and `mass_storage`.
* **Board interfaces (DT and firmware):**
  * `fpc1022`: `&spi1` (`11010000.spi1`, GICv3 `192`, `8 MHz`, `CSB=GPIO157`, `reset=GPIO14`, `irq=GPIO15`, `VFP=mt6360_ldo LDO1`). `fpc1022_tee.c` already runs `spi_sync` (`check_hwid`) from EL1, and checking `SPI1` in `DEVAPC` will show how isolated it is from TEE.
  * `MSDC1`: `msdc1@11240000` and `msdc1_top@11e10000` (`200 MHz`) with `mt6360_ldo` `ldo3=VMC` and `ldo5=VMCH` (`ldo5_otp_en=0`), test points still need probing on the PCB.
  * Charging and gauge: `mt6360_pmu` (`GPIO24`), `mt6360_typec` (`GPIO25`), `xmusb350@35`, `bq2597x@65/@66` (`sc8551` bypass/dual-standalone), and `ti,bq27z561@55` (`DISABLE_MTKBATTERY=1`, `5000 mAh`, `recharge=4380 mV`, `battery_cv=4460 mV`), so a direct-power battery bypass must keep or emulate `bq27z561@55`.
  * Display (`NT36672C`, `SPI0`, `fw_ver=11`, `PID=5950`): kept stock `DATA_RATE=834` after `132 Hz` stuttered and `DATA_RATE=932 + VFP=313 + 50 Hz` triggered `0xFD` WDT storms.
  * FM (`MT6635_FM`): antenna unrouted (`CapArray=0x0000`, `-114 dBm` floor) and `/dev/fm` (`0660 media:media`) exposed unauth `FM_IOCTL_RW_REG` (`12`), so `CONFIG_MTK_FMRADIO` was removed.
* **Kernel (`chopen 1.0.0`, `4.14.357-openela`, `BakaSU+SUSFS`):**
  * Reproducible AVB boot image (`CONFIG_MODULES=y`, `MODVERSIONS=y`, `KALLSYMS_ALL=y`) with `BBR`/`BBR2`/`WireGuard`/`MGLRU`/`EROFS`/`EXFAT`, slab and stack hardening (`SLAB_FREELIST_RANDOM`, `SLAB_FREELIST_HARDENED`, `FORTIFY_SOURCE`, `INIT_STACK_ALL_ZERO`, `INIT_ON_ALLOC_DEFAULT_ON`, `BUG_ON_DATA_CORRUPTION`, `SCHED_STACK_END_CHECK`, `YAMA`, `DMESG_RESTRICT`, `STACKPROTECTOR_STRONG`, `RANDOMIZE_BASE`), `rtmutex`/`bt_raw`/`st21nfc`/`st54spi` fixes, `gen4m` monitor/TX, and `KVM` (`nVHE`), with `DEVMEM`, `DYNAMIC_DEBUG`, `SCHED_DEBUG`, `MTK_FMRADIO`, and `BT_RFCOMM/BNEP/HIDP` disabled.
  * Remaining issues to fix in `1.0.1`: `btmtk_mt66xx.c:489-507` (`__download_patch_to_emi`) has its EMI bounds check commented out and dereferences `*remap_addr` before checking it for NULL, debug flags still on (`MTK_APUSYS_DEBUG`, `MTK_APUSYS_VPU_DEBUG`, `MTK_VPU_SUPPORT_DEBUG`, `FAULT_INJECTION`, `TOUCHSCREEN_NVT_DEBUG_FS`, `PM_DEBUG`), and loose device perms on `/dev/apusys` (`0666 system:camera`), `/dev/isee_tee0` (`0666 system:drmrpc`), and `/dev/kvm` (`0666 root:root`). Forced `10 s` power-button resets do not overwrite `/sys/fs/pstore/dmesg-ramoops-0`.
* **Android Telephony (`NullState/NullACK`):** blocks user-plane `SUPL` (`CarrierConfig`, `APN_TYPE_SUPL` drop, `GpsNetInitiatedHandler` MT-LR), catches `Type-0`/`USIM_OTA`/`WAP_PUSH` SMS, blocks `CatService` (`BIP`, `PROVIDE_LOCAL_INFORMATION`, `SEND_SMS`), `EAP-SIM/AKA`, and `RCS UCE`, and forces LTE-only `CSFB` bounce.

---

## 11. Address Map

| Block | Address / Offset | Notes |
| :--- | :--- | :--- |
| **`APMIXED`** | `0x1000c000` | `LL +0x20c`, `BL0 +0x21c` (`CON2 +0x220`), `CCI +0x25c` (`CON2 +0x260`), `MFG +0x26c` (`CON2 +0x270`), `bandgap +0x404` |
| **`FHCTL`** | `0x1000ce00` | `LL +0x3c`, `BL0 +0x50`, `CCI +0xa0`, `MFG +0xb4` (`UPDNLMT +0x04`, `MON +0x10`) |
| **`TOPCKGEN` (`ABIST`)** | `0x10000000` | `BL0=6`, `LL=10`, `CCI=11` (broken outside `1700-1810`), `MFG=26` |
| **`DVFSRC`** | `0x10012000` | Off in Preloader (`0x8`), active in Linux (`750 -> 575 mV`) |
| **`MCUPM` / `SSPM` / PMIC** | `0x10300000..1ffff`, `0x10400000..27fff` | `MCUPM` DRAM `0x7ed00000` (`1M`), `SSPM` DRAM `0x7feb0000` (`1M`), `pwrap 0x10026000`, `spmimst 0x10029000`, `emimpu 0x10225000..6fff`, `gz 0x7ee00000` (`16M`), `gz-log 0x7ec00000` |
| **`ADSP` (`HiFi3`)** | `0x10800000`, `0x1080b000` | `CFG` (`0x6000`), `CFG_SECURE`, `MBOX0..3 0x10806000..0x1080910c`, `c0` ITCM/DTCM/SYSRAM `0x10840000`/`0x10820000`/`0x76000000`, `c1` `0x10870000`/`0x10850000`/`0x76700000` |
| **`SPI1` (`fpc1022`)** | `0x11010000` | GICv3 `192`, `CSB=GPIO157`, `reset=GPIO14`, `irq=GPIO15`, `VFP=LDO1` |
| **`MTU3` / `USB3 PHY`** | `0x11201000`, `0x11e40000` | `mtu3_0`, `usb3_phy`/`usb0phy` (`5Gbps` BOS) |
| **`MSDC1`** | `0x11240000`, `0x11e10000` | `msdc1`, `msdc1_top` (`200 MHz`, `ldo3=VMC`, `ldo5=VMCH`) |
| **`EFUSEC`** | `0x11c10000` | `+0x000 CON0`, `+0x008 BPKEY`, `+0x050 seg`, `+0x1b4`, `+0x230 CTL`, `+0x250 sw_auto_ecc_dis`, `+0x254 hw_auto_ecc_dis`, `+0x408/40c`, `+0x430 p_ecc`, `+0x480 DCM` |
| **`PMIC` (`VGPU11`) / Chg** | `0x15b4` (`ELR0`) | `CON0=0x1588`, `CON1=0x158e`, `DBG0=0x15a6`, `ANA_CON8=0x199a`, I2C `xmusb350@35`, `bq2597x@65/@66`, `ti,bq27z561@55` |
| **`Preloader NoGZ`** | `0x228f78..228fce` | `is_booting_el2` / `gz_pre_init`, `NoGZ` `0x4e6f475a -> GOT 0x0026f024`, cave `0x26f470` (`72352 B`) |
| **`LK` (`MD` Loader)** | `0x48200000` | `func1 0x48257ec4`, `func2 0x48258000`, `.rodata 0x482a4c3c`, `emi_mpu_set_protection 0x4821c40c` |
| **`ATF BL31` & `Soter`** | `0x48c01000`, `0x70000000` | `BL31` routers `0x48c06780`/`0x48c0f8dc`, HYP `0x48c0e5e0`, `SMC_UNK 0x48c0f8a4`, `devapc_hyp_set_protect 0x48c0e440`, `m4u_secure_handler 0x48c13440`, `sip_devmpu_rw_perm_set 0x48c1fa18`, `sboot64` hook `0x70000188`/`0x700021a4`, DRAM `0x70000000` (`84M`), `0x7dc00000` (`12M`), `0x7e800000` (`4M`) |
| **`MD1` (`md1rom` / `MPU`)** | `0x90000000` -> `0xe0000000` | `MPU_Init` `0x1fc100d0..dc` + `0x1fc100e0`, `busmpu` `0xb0370018`, `NRL2` backdoor `0xb0370098/9c` |
| **`MD1` reserved (avoid)** | `0x6c000000`, `0x78000000`, `0xfa850000` | `ap_md_c_smem`, `ap_md_nc_smem`, `md_mem_usage` |
| **`CONNSYS` (`N9` / `WIFI`)** | `0x7c001010/14` | `CONN_INFRA_CFG DUMMY0/1`, `R0..R4` `0x00104000`/`0x00201c00`/`0x00404000`/`0xf031e000`/`0xf03c1800`, `stub 0xf03c10e0`, `mbox 0xf03c13e0` |
| **`CONNSYS` (`WMMCU`/`BT`)** | `0xf0230000`, `0xf0000000`, `0xf0100011` | `WMMCU` `0xf023c1a0` (tag `0xf023c220`), `BT MCU` `0xf000dc90` (tag `0xf000dd20`), `BT Ctrl` `0xf01a4500` (`buf 0xf01a4b00`, `cmd 0x0040c10c`) |

---

## 12. Repos and Open Work

| Repo / Tool | Role | Status |
| :--- | :--- | :--- |
| [`bromject`](https://github.com/zalgoash/bromject) + [`40-el2-nogz`](https://github.com/zalgoash/bromject-chopin-el2) | Volatile BROM/Preloader DRAM patcher + `NoGZ` EL2/KVM module | Published |
| [`chopin-rv33`](https://github.com/zalgoash/chopin-rv33) | `rv33ctl.ko` MMIO loader, freestanding C SDK, and RPC CLI for SCP | Published |
| [`chopin-n9`](https://github.com/zalgoash/chopin-n9) | Two-pass NDS32 assembler, Wi-Fi FW hooker, and sleep-safe N9 RPC | Published |
| [`chopin-bt`](https://github.com/zalgoash/chopin-bt) | NDS32 hooker for `BT`/`BT MCU` + freestanding `btraw.c` HCI `0xfce9` RPC | Published |
| [`chopin-md`](https://github.com/zalgoash/chopin-md) | Offline `nanoMIPS` modem auditor + LK patch-table generator (`50-md-guard`) | Published |
| [`chopin-apusys`](https://github.com/zalgoash/chopin-apusys) | Freestanding C11 + Python CLI for `MDLA_1_5`/`VPU` and `A78 SDOT` (`CHOP0001`) | Published |
| [`chopin-adsp`](https://github.com/zalgoash/chopin-adsp) | `adspctl.ko` MMIO loader, bare-metal `Xtensa HiFi3` selftest, `adsp_reset()` restore | Published |
| [`chopin-tee`](https://github.com/zalgoash/chopin-tee) (`60-tee-guard` + `70-soter-guard`) | BL31 SMC map (`179` SMCs, `38` DRAM records) + `sboot64` `7`-UUID denylist hook | Published |
| [`mod_em`](https://github.com/zalgoash/mod_em) | Vlang ATCI TUI (RF monitor, `ERFSCAN`, MIPI RFFE, BPI tuner, DHL/NL1 IQ) | Published |
| [`chopen 1.0.0` (`4.14.357-openela`)](https://github.com/zalgoash/kernel_mt6893/tree/extra) | Reproducible AVB boot release, `bt_raw`/`st21nfc` fixes, `gen4m` monitor/TX | Released |
| `chopin-mcupm` | `mcupm_b`/`sspm_b`/`spmfw_b` and Preloader loader auditor + live sysfs/IOMEM probe | Local |
| `chopin-hw` | Offline hardware/DT extractor (`fpc1022`, `MSDC1`, charging/gauge, PMIC rails) | WIP |

**Still to do:**
* **Kernel (`chopen 1.0.1`):** fix `audio_ipi_driver.c` / `audio_ipi_dma.c` bounds and leak paths, `adsp_fs.c` mutex, `mtk_lp_sysfs_{debugfs,procfs}.c` `copy_from_user` bounds, `mdw_usr.c:785` integer wrap, and `btmtk_mt66xx.c` bounds/NULL checks, audit `teei_*`/`tz_vfs`/`reviser_drv.c`/`edma` IOCTLs, tighten `/dev/apusys`, `/dev/isee_tee0`, and `/dev/kvm` (`0660 root:kvm`), disable leftover debug flags (`MTK_APUSYS_DEBUG`, `MTK_APUSYS_VPU_DEBUG`, `MTK_VPU_SUPPORT_DEBUG`, `FAULT_INJECTION`, `TOUCHSCREEN_NVT_DEBUG_FS`, `PM_DEBUG`), and test `CONFIG_ARM64_VHE=y` + `CONFIG_TCG_TPM=y` + `CONFIG_TCG_VTPM_PROXY=y`.
* **TEE and KVM:** verify direct REE denial (`err=7`) against a denied TA UUID, review remaining `0x820001xx`/`0x820004xx`/`0x820000xx` SMCs, boot a guest Linux VM under KVM (and check reclaiming the `16M` `gz` reservation), and wire `swtpm` / LUKS2 / PKCS#11 sealing through Soter Keymaster/Gatekeeper/RPMB.
* **Hardware and coprocessors:** test USB 3.0 `SS_TX/SS_RX` continuity on a real USB 3.0 cable and `/dev/hidg0` on a host, test `CHOP0001` multi-arch `APUSYS` flags on-device, check `HiFi3` `AE_*` TIE SIMD opcodes starting at `0x560045c0` plus BT audio offload (`LDAC 990k`/`SBC-XQ`), and explore UFS-less RAM boot, `fpc1022` `DEVAPC`/`SPI1` isolation, `MSDC1` PCB points, direct-power bypass around `bq27z561@55`, and discrete `SLB9670` TPM wiring.