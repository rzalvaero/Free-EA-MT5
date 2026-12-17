# 📜 Changelog & Riwayat Versi — FREE EA MT5 (`mt5.web.id` by ReyFX)

Dokumen ini mencatat riwayat perkembangan setiap Expert Advisor dari rilis awal hingga versi terbaru.  
Setiap rilis versi baru diarsipkan agar pengguna dapat memantau perubahan logika, perbaikan bug, serta hasil uji Strategy Tester antar-versi, sekaligus mengunduh arsip binary `.ex5` pada folder [`ea/archive/`](ea/archive/).

> **Catatan:** Arsip file `.ex5` per rilis juga ditandai menggunakan **Git Tag** (`v7.83`, dst.) sehingga versi lama tidak pernah terhapus dari riwayat repositori.

---

## 🧭 Ringkasan Versi Aktif Saat Ini (Build `v7.84`)

| Expert Advisor | Versi Aktif | Arsip Binary (`ea/archive/`) | Status |
| :--- | :---: | :--- | :---: |
| **ReyFX-QianNuyou** | `v3.30` | [`ReyFX-QianNuyou_v3.30_build7.84.ex5`](ea/archive/ReyFX-QianNuyou_v3.30_build7.84.ex5) | ✅ Aktif (NEW) |
| **ReyFX-Griffin8** | `v2.30` | [`ReyFX-Griffin8_v2.30_build7.84.ex5`](ea/archive/ReyFX-Griffin8_v2.30_build7.84.ex5) *(+ arsip `v2.20` `build7.83`)* | ✅ Aktif |
| **ReyFX-Phantom5** | `v3.20` | [`ReyFX-Phantom5_v3.20_build7.84.ex5`](ea/archive/ReyFX-Phantom5_v3.20_build7.84.ex5) *(+ arsip `v3.10` `build7.83`)* | ✅ Aktif |
| **ReyFX-Delta2** | `v4.30` | [`ReyFX-Delta2_v4.30_build7.84.ex5`](ea/archive/ReyFX-Delta2_v4.30_build7.84.ex5) *(+ arsip `v4.20` `build7.83`)* | ✅ Aktif |
| **ReyFX-BTC-v5** | `v5.03` | — *(tersedia via Admin `@xrey26`)* | ✅ Aktif |

---

## 👑 ReyFX-QianNuyou (`XAUUSD` • `H1`)

- **`v3.30` (Build `v7.84` — 18 Des 2026):**
  - Rilis resmi flagship tertinggi 8-Engine Multi-Horizon (`M1-Furnia`, `M2-Ayu`, `M3-Indri`, `M4-Nandiasta`, `M5-Annisa`, `M6-Ajeng`, `M7-Ghea`, `M8-Alya`) dengan Stage-0 Instant Physical BEP Shield, Commission-Aware 3-Tier Virtual Lock, F7 Minimalist Inputs, serta auto-detect multi-broker (`USD`, `USC`, `IDC`).
  - Hasil OOS 22 bulan (`Model=0` Every Tick, `$1,000`, `0.01` lot, `250ms`): **`+$7,350.36`**, PF **`7.07`**, WR **`84.25%`**, Max EqDD **`$42.53 (0.53%)`**, RF **`172.83`** (`3,879` trades).

---

## 🦅 ReyFX-Griffin8 (`XAUUSD` • `H1`)

- **`v2.30` (Build `v7.84` — 18 Des 2026):**
  - Rebranding penuh 8 engine (`TALON`, `WING`, `CREST`, `AETHER`, `SOLAR`, `STORM`, `VORTEX`, `CROWN`), Stage-0 Instant BEP Shield, Rollover Shield, normalisasi multi-currency (`USD`/`USC`/`IDC`), dan F7 Minimalist Anti-Clone Inputs.
  - Hasil OOS 22 bulan (`Model=0`): **`+$5,444.01`**, PF **`6.23`**, WR **`83.27%`**, Max EqDD **`$31.70 (0.52%)`**, RF **`171.74`** (`3,139` trades).

- **`v2.20` (Build `v7.83` — 17 Des 2026):**
  - Integrasi modul lisensi **Hybrid 1 Tahun** (`OnInit()` 1× check ke `https://mt5.web.id/api/verify-license` + fallback offline `InpLicenseKey`).
  - Strategy Tester & Akun Demo tetap **100% gratis** tanpa perlu aktivasi (`0ms` overhead saat `OnTick()`).
- **`v2.20` BS100 (Build `v7.82` — 16 Des 2026):**
  - Upgrade ke profil **8-Module Pinwheel + Adaptive 3-Tier Virtual Peak Lock (`BS $1.00`)**.
  - Hasil OOS 22 bulan (`Model=0`, `$1,000`, `0.01` lot, `250ms`): **`+$4,692.03`**, PF `3.67`, WR `70.47%`, Max EqDD `$57.46 (3.46%)`, RF `81.66` (`2,902` trades).
  - Hasil 42 hari (`Model=4` Real Ticks): **`+$360.33`**, PF `6.66`, WR `84.27%`, EqDD `2.53%`.
- **`v2.10` (Build `v7.81` — 16 Des 2026):**
  - Kalibrasi **Unbroken Recent P8 (`168` bars)**; 42 hari Real Ticks: `+$352.28`, PF `6.60`, WR `82.39%`, EqDD `2.30%`.
- **`v2.01` (Build `v7.74–v7.80` — 15–16 Des 2026):**
  - Perbaikan bug anti-stacking (`InpMinSpacingUSD = 2.5`), `InpMaxOpenPositions` `10 → 6`, kalibrasi `SL 2000`, serta BEP/Trail presisi (`0.80 / 0.20`, `LockStart 1.80`).
- **`v1.00` (Build `v7.72–v7.73` — 14 Des 2026):**
  - Rilis perdana hasil rebranding resmi dari prototipe awal (`ReyFX-Galaxius v1.00`) menjadi **ReyFX-Griffin8**.

---

## 🛡️ ReyFX-Phantom5 (`XAUUSD` • `H1`)

- **`v3.20` (Build `v7.84` — 18 Des 2026):**
  - Rebranding 5 engine (`WRAITH`, `SHADOW`, `SPECTRE`, `ECLIPSE`, `MIRAGE`), arsitektur Multi-Horizon (`2×H1 + 2×M30 + 1×M15`), Stage-0 Instant BEP Shield, dan F7 Minimalist Anti-Clone Inputs.
  - Hasil OOS 22 bulan (`Model=0`): **`+$5,350.63`** (+64% vs `v3.10`), PF **`5.75`**, WR **`81.40%`**, Max EqDD **`$54.04 (4.42%)`**, RF **`99.01`** (`2,904` trades).

- **`v3.10` (Build `v7.83` — 17 Des 2026):**
  - Integrasi modul lisensi **Hybrid 1 Tahun** (`OnInit()` 1× check + fallback `InpLicenseKey`), bebas di Strategy Tester & Akun Demo.
- **`v3.10` (Build `v7.81–v7.82` — 16 Des 2026):**
  - Profil **5-Module Conservative (`MaxOpenPositions = 4`, `VLock BS $1.80 / Cap $0.90`)** dipertahankan sebagai juara resmi setelah varian eksperimen `BS100` di-rollback karena EqDD lebih tinggi.
  - Hasil OOS 22 bulan (`Model=0`): **`+$3,261.33`**, **PF `3.80`**, WR `69.99%`, **Max EqDD `$43.58 (2.96%)`**, RF `74.84` (`1,893` trades).
  - Hasil 42 hari (`Model=4` Real Ticks): **`+$230.37`**, PF `5.78`, WR `83.06%`, EqDD `1.57%`.
- **`v2.21` (Build `v7.73–v7.78` — 14–16 Des 2026):**
  - Rebranding resmi dari seri **Pandawa**, penerapan 5 bugfixes inti (guard spread, daily reset, trailing tighten-only), serta proteksi Margin/Spacing.

---

## ⚡ ReyFX-Delta2 (`XAUUSD` H1 + `BTCUSD` Weekend)

- **`v4.30` (Build `v7.84` — 18 Des 2026):**
  - Rebranding 5 engine XAU (`VECTOR`, `PULSE`, `SURGE`, `FLUX`, `NEXUS`) + `CRYPTO` BTC Engine, Stage-0 Instant BEP Shield, auto-detect simbol `.c`/`.m`/`c`/`m`, dan F7 Minimalist Anti-Clone Inputs.
  - Hasil OOS 22 bulan (`Model=0`): **`+$4,643.46`**, PF **`5.69`**, WR **`81.07%`**, Max EqDD **`$20.56 (0.36%)`**, RF **`225.85`** (`2,573` trades); `Model=4` Real Ticks: **`+$225.87`**, WR **`84.06%`**, EqDD **`1.17%`**.

- **`v4.20` (Build `v7.83` — 17 Des 2026):**
  - Integrasi modul lisensi **Hybrid 1 Tahun** (`OnInit()` 1× check + fallback `InpLicenseKey`), bebas di Strategy Tester & Akun Demo.
- **`v4.10 / v4.20` BS100 (Build `v7.82` — 16 Des 2026):**
  - Penguncian `InpXauVLockBackupStartUSD = 1.00` pada arsitektur **5-Tier Breakout + ZoneGuard**.
  - Hasil OOS 22 bulan (`Model=0` XAUUSDm): **`+$3,071.87`**, PF `3.52`, WR `69.82%`, Max EqDD `$46.65 (4.66%)`, RF `65.85` (`1,968` trades).
  - Hasil 42 hari (`Model=4` Real Ticks): **`+$229.50`**, PF `5.95`, WR `82.64%`, EqDD `1.60%`, RF `12.82`.
- **`v4.00` (Build `v7.80–v7.81` — 16 Des 2026):**
  - Penerapan `Lock80` (`BEP 1.00/0.80`, `Trail Keep 80%`) dan `Flat82` yang memangkas EqDD stress test 3 bulan dari `16.32% → 11.34%`.
- **`v3.00 / v3.10` (Build `v7.73–v7.76` — 14–15 Des 2026):**
  - Rebranding resmi dari seri **Dualtron**, perbaikan bug Slippage Guard, serta penambahan mode **BTCUSD Weekend-Only (Sabtu–Minggu, Fixed 0.01)**.

---

## ₿ ReyFX-BTC-v5 (`BTCUSD` • `M15`)

- **`v5.03` (Build `v7.83` — Des 2026):**
  - Engine khusus pasar kripto 24/7 (`BTCUSD / BTCUSDm` M15) dengan filter volatilitas ATR, adaptive trailing profit, dan proteksi spread.

---

## 📌 Riwayat Build Suite

| Build | Tanggal | Ringkasan Perubahan |
| :---: | :---: | :--- |
| **`v7.84`** | 18 Des 2026 | Rilis `ReyFX-QianNuyou v3.30`, upgrade `Griffin8 v2.30`, `Phantom5 v3.20`, `Delta2 v4.30`, Stage-0 BEP Shield, Rebranding Engine, F7 Minimalist Anti-Clone & Multi-Broker Parity |
| **`v7.83`** | 17 Des 2026 | Integrasi Lisensi Hybrid 1 Tahun (`mt5.web.id` + `InpLicenseKey`), publikasi multi-page portal & dokumentasi lengkap |
| **`v7.82`** | 16 Des 2026 | Sync Trio Juara `Model=0` Every Tick 22 Bulan (`Griffin8 BS100`, `Phantom5 v3.10`, `Delta2 BS100`) |
| **`v7.81`** | 16 Des 2026 | Validasi `Model=4` Real Ticks 42 Hari Exness (`Delay 250ms`) |
| **`v7.80`** | 16 Des 2026 | Kalibrasi `Lock80` & pengujian Virtual Peak Lock pada stress test 3 bulan |
| **`v7.79`** | 16 Des 2026 | Optimasi anti-stacking `Griffin8` (`Spacing 2.5`, `SL 2000`, `BEP 0.80/0.20`) |
| **`v7.74–v7.78`** | 15–16 Des 2026 | Patch bug eksekusi live, BEP/Trail tighten-only, dan mode `BTC` weekend-only |
| **`v7.72–v7.73`** | 14 Des 2026 | Rebranding resmi suite menjadi `ReyFX-Griffin8`, `ReyFX-Phantom5`, dan `ReyFX-Delta2` |
