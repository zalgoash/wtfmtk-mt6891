# MT6891 - Silicon Locks, PLL Clamps & EFUSEC

Field notes from probing and attempting to bypass the hardware locks on **MT6891** (paired with **MT6359P** + **MT6315**).

MediaTek uses the same silicon family (`mt6885`/`mt6891`/`mt6893`) across SKUs, clamping clocks and voltages in hardware to separate tiers and locking the rest behind crypto and fuses.

Every clock, voltage, and address below was measured on live retail hardware or extracted directly from dumped preloader, `atf.bin`, and `mcupm` binaries. No sysfs placebo values.

---

## 1. Hard Locks vs. What Moved

| Block | Stock | Real HW / FW Limit | Verdict |
| :--- | :--- | :--- | :--- |
| **`ARMPLL_BL0` (Prime) & `BL1-3`** | `2600 MHz` | **`2606 MHz`** (`PCW[21:12] <= 0x190`) | Hardware comparator clips `CON1` & `FHCTL1`, side muxes gated at `26 MHz`. Dead end. |
| **`ARMPLL_LL` (Little)** | `2000 MHz` | **`2006 MHz`** (`PCW[21:12] <= 0x134`) | Same hard clamp in `APMIXED`. |
| **`MFGPLL` (GPU)** | `836 MHz` | **`850-853.1 MHz`** (`PCW[21:12] <= 0x20c` on `div4/8`, `<= 0x105..0x106` on `div2`) | `posdiv`-aware comparator inside the PLL wrapper. `886 MHz` OPP is placebo. |
| **`CCIPLL` (CCI/DSU/L3)** | `1700 MHz` | **Unclamped** (`2100 MHz` clean @ `1.000V`, panics `2125-2150 MHz`) | Only clock on the chip without a fuse clamp. Runs **`2000 MHz @ 1.000V`** (`38.1 GB/s`, `2100` hits `39.5 GB/s`). |
| **`VSRAM2` (`MCUPM`)** | `1.000V` | **`1.000V` hard cap** | Unmasked `MCUPM` via `DEVAPC` in `atf.bin`; main RTOS `id=0x63` is hardware-encrypted at rest. |
| **`EFUSEC` (`FuseJockey`)** | Locked (`BPKEY=0`) | `VGPU11` **`525.00 mV`** clean / **`518.75 mV`** brownout | Unlocked `0x250`, `0x430`, `0x230` post-lock, dropped `VCORE` to `6.25 mV` above brownout, **0 bits flipped**. |

---

## 2. PLL Bypass Attempts

MediaTek PLL formula (`posdiv = bits[26:24]`, `PCW = bits[21:0]`):

$$\text{VCO (MHz)} = \frac{\text{PCW}}{2^{14}} \times 26, \qquad \text{Output} = \frac{\text{VCO}}{2^{\text{posdiv}}}$$

Software bypass attempts tested against `ARMPLL_BL0` (`0x1000c21c`) and `MFGPLL` (`0x1000c26c`):

* **Direct `CON1` writes (EL1 + Secure Preloader):** `0x19113b` (`2607 MHz`) on `BL0` and `855+ MHz` on `MFGPLL` are silently dropped. Bit 31 (`PCW_CHG`) clears itself and the PLL stays unchanged.
* **`FHCTL` up-spread (`UPDNLMT[15:0]`):** `FHCTL` can be tricked into sweeping `FH_MON` past the limit (`FH1_MON = 0x19f627` for `2700 MHz` on `BL0`, `FH6_MON = 0x288b3b` / `0x3078bb` for `1035-1235 MHz` on `MFG`). Do not trust `FH_MON`. `CON2` (`+0x220` / `+0x270`) is the post-comparator readback inside `APMIXEDSYS`, and **`MFGPLL_CON2` clipped flat at `0x20cf3b` (`853.05 MHz`)** while `ABIST` + a `50M`-iteration busy loop on `BL0` stayed locked at **`2599989 KHz`**.
* **`posdiv` tricks (`posdiv=1` & `posdiv`-flip):** Switching `MFGPLL` to `posdiv=1` (`/2`) with `PCW` well below `0x20c` (`gpu_div2_iso.ko`, parked on `CLOCK_SUB`) caused the comparator to halve the `PCW` limit to `<= 0x105..0x106`. Flipping `posdiv` `3 -> 2` with `PCW_CHG=0` while `FH6` was driving `MON=0x22131b` updated `CON1` `posdiv`, while `CON2` locked straight to **`0x20bc62` (`851.13 MHz`)**.
* **Side-PLL muxes (`CKDIV1`):** Switching `CKDIV1_L_CFG_4[10:9]` (`0x0c53a2b0`) to `MAINPLL` (`sel=2`) or `UNIVPLL` (`sel=3`) gates `CPU 7` down to **`~25,999 KHz`**.
* **Firmware overrides:** Dumped `atf.bin` and `preloader`. Zero hidden PLL-unlock flags found.
* **`fmeter` traps:**
  * Preloader's `BL0` `fmeter` (`2870/2887 MHz`) outputs garbage.
  * `AD_CCIPLL_CK (11)` only reads accurately (`freq / 2`) between `1700-1810 MHz`. Outside that window it returns bogus numbers (`3367504`, etc.) and corrupts the next `abist(6)` call (`~3.4 GHz` fake readouts). Verify `CCI` using L3 read bandwidth instead.

---

## 3. `MCUPM` & `DEVAPC` (`Vsram2 = 1.000V` Wall)

`CCIPLL` has no clamp in `APMIXED`, so L3 scaled cleanly from `1700 -> 2100 MHz` (`32.2 -> 39.5 GB/s`, `err=0`). It panics at `2125-2150 MHz` because `MCUPM` caps `Vsram2` at **`1.000V`**.

Inspection of `MCUPM`:
* Used `bromject` (`kamakiri2` volatile pre-boot RAM patcher, `Cmd 0xC8 blocked=False`) to patch `atf.bin` in DRAM.
* Flipped `PERI_AO2_SYS0[10..11]` (`D0: 3 -> 0`) to open `MCUPM_APB_S-1/2`. `MTK_SIP_KERNEL_DAPC_PERM_GET` confirmed `st=2 D0(AP)` changed `0x00f004d2 -> 0x000004d2` with zero `DEVAPC` faults.
* Dumped live `MCUPM` (`0x10300000..0x1031ffff`) and `0x7ed00000` DRAM:
  * `0x7ed00000+` (`id=0`): plaintext PMIC tables.
  * `0x10301000..0x10308fff` (`id=1`): plaintext `32 KB` boot stub.
  * **`id=0x63` (RTOS)**: enforces `Vsram2 = 1.000V`. Stays **hardware-encrypted** in DRAM. Dead end without decryption keys.

---

## 4. `EFUSEC` Testing (`FuseJockey` Phases 1 & 2)

With `APMIXED` comparators hardwired in silicon, the remaining test was whether `EFUSEC` (`0x11c10000`) shadow latches could be disturbed during volatile `efuse_reinit()` in Preloader by undervolting `VCORE`, maxing read-margin, and disabling ECC.

Result: pushed `VCORE` down to `6.25 mV` above brownout and flipped **0 bits**. Notes below so others can skip re-testing the same path.

### Traps & Preloader Internals
* **Wrong `VCORE` rail trap:** `mt6359p-regulator.c` defines `buck_vcore` (`0x1500..0x1530`), which is unused on this silicon config. Real `VCORE` is **`buck_vgpu11`** (`0x15b4` `ELR0`, `400,000..1,193,750 uV`, `6,250 uV` step, `id=6` in Preloader's runtime table).
* **`DVFSRC` is off in Preloader:** In Preloader, `DVFSRC_BASIC_CONTROL` (`0x10012000`) is `0x8` (`sw=0/0/0/0`, `vr=0`, `lv=0`), so no DVFSRC clamps apply there.
* **The `718.75 mV` (`0x33`) mid-ramp bug:** On the initial run, `reg_get_volt()` executed immediately *after* `reg_set_volt()` before `busy_wait()`, catching the buck mid-fall (`750 -> 550 mV` ramp). Waiting `500000U` nops first lets `reg_get_volt()` track the exact target down to `400 mV` (verified `ops->set_voltage` has no SW clamp above `400 mV`).
* **`bromject` cave size limit:** Without `--expand-cave`, the default cave near Preloader EOF has limited space; larger payloads trigger `oob`.

### Writable Registers Post-`efuse_lock` (`BPKEY=0`, `c0=0x80000001`, `VEFUSE=OFF`)
Disassembled `efuse_verify`, `p_info`, and `p_ecc` and probed every control register live in Preloader:
* **`0x11c10430` (`p_ecc` 5-group ECC disable):** writable **`0 -> 0x7C`** (bits `2..6` for groups `0..4`).
* **`0x11c10250` (`sw_auto_ecc_dis`):** writable **`0 -> 1`**.
* **`0x11c10230` (`EFUSEC_CTL`):** writable **`0 -> 0x23FF`** (`BIT(13)=0x2000` Margin-Read + `[9:0]` timing/trim bits).
* **`0x11c10254` (`hw_auto_ecc_dis`) & `0x11c10480` (`DCM`):** locked RO (`0->0` and `7->7`).
* **Do not read `0x11c10030/038` or `0x11c10850..0x85c` post-lock:** these are security/SBC banks in `p_info`; reading them in Preloader triggers an immediate Data Abort (black screen).

### The `6.25 mV` Brownout Cliff (`VGPU11` + `vsram_core`)
Binary-searched `VGPU11` (`0x15b4`) while triggering `efuse_reinit()` across 176 readable `EFUSEC` words (`0x11c10040..0x1fc` & `0x11c10500..0x5fc`):

| `vcore` (`VGPU11`) | `vsram_core` (`id=16`) | `EFUSEC` Knobs | Result |
| :--- | :--- | :--- | :--- |
| `750.00 mV` | `750.00 mV` | `250=1`, `430=0x7C`, `230=0x2000..0x23FF` | stable, `r=0, e08=0, e0c=0, d=0` |
| `650 -> 550 mV` | `750.00 mV` | `430=0` & `430=0x7C` + `230=0x2000` | stable, `r=0, e08=0, e0c=0, d=0` |
| **`525.00 mV` (`0x14`)** | **`625.00 mV`** | **`250=1`, `430=0x7C`, `230=0x23FF`** | **stable. `r=0, c0=80000001, e08=0, e0c=0, d=0`** |
| **`518.75 mV` (`0x13`)** | `750.00 mV` | full test | **black screen** |
| **`518.75 mV` (`0x13`)** | `750.00 mV` | **zero `EFUSEC` touches** (control run) | **black screen** (rules out hidden fuse fault) |
| **`518.75 mV` (`0x13`)** | **`625.00 mV`** | full test (`106 mV` spread instead of `231 mV`) | **black screen** (rules out `VSRAM` spread limit) |
| `512.50 / 500 mV` | `750.00 mV` | `430=0x7C` + `230=0x2000` | **black screen** |

### Why Further `EFUSEC` Software Glitching Fails
1. **Sense amps run on `VIO18` (`1.80 V`):** `525 mV` with `sw_auto_ecc_dis=1`, `p_ecc=0x7C`, and `CTL=0x23FF` flipped zero bits out of 5,632 bits right next to logic brownout (`518.75 mV`). The `EFUSEC` analog read macro is powered by `VIO18` (`id=8`, `1800000 uV`), and dropping `VIO18` cuts UFS and the PMIC SPMI/PWRAP bus itself, preventing voltage restoration.
2. **Software PMIC voltage-glitching is physically blocked:** PMIC buck slew rate and board MLCC capacitance take tens of microseconds to discharge. A short pulse barely dips below `~700 mV` (like the `718.75 mV` readback), while waiting long enough to reach `518.75 mV` freezes the CPU/EMI before the restore write can execute.
3. **Avoid `BPKEY` (`0x6b32970a`) + `VEFUSE`:** That path triggers irreversible one-way OTP eFuse/antifuse programming (`0 -> 1`). A single wrong bit in `SBC`/`ARB` permanently hard-bricks the SoC, and `APMIXED` comparators ignore SW `devinfo` changes anyway.

---

## 5. `MT6891` / `MT6359P` Address Map

| What | Address / Offset | Notes |
| :--- | :--- | :--- |
| **`APMIXED`** | `0x1000c000` | `LL +0x20c`, `BL0 +0x21c` (`CON2 +0x220`), `CCI +0x25c` (`CON2 +0x260`), `MFG +0x26c` (`CON2 +0x270`), `bandgap +0x404` |
| **`FHCTL`** | `0x1000ce00` | `LL +0x3c`, `BL0 +0x50`, `CCI +0xa0`, `MFG +0xb4` (`UPDNLMT +0x04`, `MON +0x10`) |
| **`TOPCKGEN` (`ABIST`)** | `0x10000000` | `BL0=6`, `LL=10`, `CCI=11` (broken outside `1700-1810`), `MFG=26` |
| **`DVFSRC`** | `0x10012000` | Off in Preloader (`0x8`), active in Linux (`750 -> 575 mV`) |
| **`MCUPM`** | `0x10300000..1ffff` | `0x10301000..8fff` (`id=1`), `0x7ed00000+` DRAM (`id=0`, `id=0x63` encrypted) |
| **`EFUSEC`** | `0x11c10000` | `+0x000 CON0`, `+0x008 BPKEY`, `+0x050 seg`, `+0x1b4`, `+0x230 CTL`, `+0x250 sw_auto_ecc_dis`, `+0x254 hw_auto_ecc_dis`, `+0x408/40c`, `+0x430 p_ecc`, `+0x480 DCM` |
| **`PMIC` (`VGPU11`)** | `0x15b4` (`ELR0`) | `CON0=0x1588`, `CON1=0x158e`, `DBG0=0x15a6`, `ANA_CON8=0x199a`. `buck_vcore` (`0x1500..1530`) unused |

---

MediaTek, MT6891, MT6885, MT6893, Dimensity 1000, Dimensity 1100, Dimensity 1200, MT6359P, MT6315, APMIXED, FHCTL, TOPCKGEN, ABIST, DVFSRC, MCUPM, DEVAPC, EFUSEC, Preloader, ATF, bromject, kamakiri2, PLL, ARMPLL, MFGPLL, CCIPLL, VGPU11, VSRAM2, VIO18, overclock, undervolt, voltage glitching, fault injection, reverse engineering