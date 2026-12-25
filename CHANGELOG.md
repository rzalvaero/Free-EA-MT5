# 📜 Changelog & Riwayat Versi — FREE EA MT5 (`mt5.web.id` by ReyFX)

Dokumen ini mencatat riwayat perkembangan setiap Expert Advisor dari rilis awal hingga versi terbaru.  
Setiap rilis versi baru diarsipkan agar pengguna dapat memantau perubahan logika, perbaikan bug, serta hasil uji Strategy Tester antar-versi, sekaligus mengunduh arsip binary `.ex5` pada folder [`ea/archive/`](ea/archive/).

> **Catatan:** Arsip file `.ex5` per rilis juga ditandai menggunakan **Git Tag** (`v7.83`, dst.) sehingga versi lama tidak pernah terhapus dari riwayat repositori.


> **`Build v7.97` (26 Des 2026) — Dahlia2 v4.70, Bitcoin Akhir Pekan:**
>
> - 🌗 **`ReyFX-Dahlia2 v4.70`**: bagian Bitcoin Sabtu–Minggu memakai pengunci profit yang sama dengan `Saffron8 v1.20`. Bagian emas tidak berubah.
> - 🧪 Syarat rilis: profit **dan** win rate di atas `v4.60` di lima tahap uji. Lot `0.01`; `BT-4` memakai modal `$100` dan jeda acak, dirata-rata 6 kali uji.
>
> | Uji | `v4.60` | **`v4.70`** |
> | :--- | :---: | :---: |
> | `BT-1` 22 bulan | `+$4,710.23` • WR `86.14%` | **`+$4,869.25`** • WR **`87.30%`** |
> | `BT-2` real ticks 42 hari | `+$304.61` • WR `85.44%` | **`+$416.75`** • WR **`87.36%`** |
> | `BT-3` 1 menit OHLC | `+$4,912.29` • WR `86.63%` | **`+$5,050.91`** • WR **`87.62%`** |
> | `BT-4` modal $100 | `+$687.27` • WR `78.72%` | **`+$802.70`** • WR **`80.43%`** |
> | `BT-5` 3,5 bulan terakhir | `+$1,058.57` • WR `86.92%` | **`+$1,212.65`** • WR **`87.88%`** |
> | Real ticks tahun 2025 | `+$254.72` • WR `79.45%` | **`+$299.81`** • WR **`80.96%`** |
> | Real ticks tahun 2024 | `-$93.69` • WR `72.55%` | **`-$67.38`** • WR **`77.18%`** |
>
> - ✅ Magic number, input `F7`, dan lisensi tidak berubah. Enam EA lain tidak berubah.
> - ⚠️ **Unduh ulang `.ex5` lalu pasang ulang EA di chart.** Binary `v4.60` tersimpan di [`ea/archive/`](ea/archive/). Hasil backtest bukan jaminan hasil di akun asli.

---

> **`Build v7.96` (26 Des 2026) — Saffron8 v1.20, EA Bitcoin 24/7:**
>
> - ₿ **`ReyFX-Saffron8 v1.20`**: pengunci profit disetel ulang.
> - 🧪 Syarat rilis: profit **dan** win rate di atas `v1.10` di lima tahap uji. Lot `0.01`; `BT-4` memakai modal `$100` dan jeda acak, dirata-rata 6 kali uji.
>
> | Uji | `v1.10` | **`v1.20`** |
> | :--- | :---: | :---: |
> | `BT-1` 22 bulan | `+$3,301.88` • WR `87.76%` | **`+$3,528.00`** • WR **`90.18%`** |
> | `BT-2` real ticks 42 hari | `+$204.29` • WR `89.92%` | **`+$239.03`** • WR **`90.26%`** |
> | `BT-3` 1 menit OHLC | `+$3,632.26` • WR `88.25%` | **`+$3,791.57`** • WR **`90.71%`** |
> | `BT-4` modal $100 | `+$587.07` • WR `85.60%` | **`+$734.93`** • WR **`87.36%`** |
> | `BT-5` 3,5 bulan terakhir | `+$673.14` • WR `88.56%` | **`+$899.99`** • WR **`90.31%`** |
> | Real ticks tahun 2025 | `+$354.55` • WR `82.21%` | **`+$501.89`** • WR **`85.10%`** |
> | Real ticks tahun 2024 | `+$19.14` • WR `72.56%` | **`+$146.14`** • WR **`76.36%`** |
>
> - ✅ Magic number, input `F7`, dan lisensi tidak berubah. Enam EA lain tidak berubah.
> - ⚠️ **Unduh ulang `.ex5` lalu pasang ulang EA di chart.** Binary `v1.10` tersimpan di [`ea/archive/`](ea/archive/). Hasil backtest bukan jaminan hasil di akun asli.

---

> **`Build v7.95` (26 Des 2026) — 5 EA Emas Naik Versi & Semua Angka Backtest Diukur Ulang:**
>
> - 📈 **`QueenLily`, `Jasmine8`, `Gardenia8`, `Peony5`, `Dahlia2`** (bagian emas): pengunci profit disetel ulang, dan EA berhenti memasang order baru saat emas hampir tidak bergerak. Panel menampilkan `CALM MARKET` selama jeda ini.
> - 🔁 Perintah ke broker diantrekan: satu perintah per posisi dalam satu waktu, supaya tidak saling mendahului saat koneksi lambat.
> - 🏷️ `Jasmine8`, `Gardenia8`, `Peony5`, `Dahlia2`: nama engine di panel chart sekarang sama dengan nama di web (sebelumnya masih nama lama).
> - 🧪 Syarat rilis: profit **dan** win rate harus di atas versi sebelumnya di lima tahap uji (`BT-1` s/d `BT-5`). Lot `0.01`, modal `$1,000`; `BT-4` memakai modal `$100` dan jeda eksekusi acak, jadi nilainya rata-rata beberapa kali uji.
>
> | EA | Versi | 22 bulan | Win rate | Real ticks 42 hari | Win rate | Tahun 2024 |
> | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
> | **`QueenLily`** | `v3.30` → **`v3.40`** | `+$5,891.93` → **`+$6,227.52`** | `84.13%` → **`88.22%`** | `+$364.37` → **`+$368.82`** | `85.37%` → **`87.11%`** | `+$8.02` |
> | **`Jasmine8`** | `v1.00` → **`v1.10`** | `+$5,036.70` → **`+$5,321.13`** | `84.95%` → **`87.55%`** | `+$364.80` → **`+$406.92`** | `86.70%` → **`87.61%`** | `-$13.02` |
> | **`Gardenia8`** | `v2.30` → **`v2.40`** | `+$4,490.26` → **`+$4,683.35`** | `83.11%` → **`85.92%`** | `+$336.45` → **`+$359.88`** | `78.92%` → **`83.24%`** | `-$29.10` |
> | **`Peony5`** | `v3.20` → **`v3.30`** | `+$4,416.15` → **`+$4,526.98`** | `81.98%` → **`85.47%`** | `+$227.14` → **`+$236.67`** | `80.48%` → **`81.43%`** | `+$30.48` |
> | **`Dahlia2`** | `v4.50` → **`v4.60`** | `+$3,752.23` → **`+$4,710.23`** | `81.46%` → **`86.14%`** | `+$241.13` → **`+$304.61`** | `84.71%` → **`85.44%`** | `-$93.69` |
>
> - 🔎 **Angka lama dikoreksi:** angka backtest yang dulu tertulis berasal dari versi uji yang lebih lama. Sekarang semua angka diukur ulang dari file `.ex5` yang benar-benar dibagikan. Angka `Saffron8` tetap sama setelah diukur ulang.
> - ✅ Level entry, SL/TP, lot, magic number, input `F7`, dan lisensi tidak berubah. `Orchid8` dan `Saffron8` tidak berubah.
> - ⚠️ **Unduh ulang `.ex5` lalu pasang ulang EA di chart.** Binary `Build v7.94` tersimpan di [`ea/archive/`](ea/archive/). Hasil backtest bukan jaminan hasil di akun asli.

---

> **`Build v7.94` (25 Des 2026) — EA Emas Baru `ReyFX-Orchid8 v1.20` & Perbaikan Batas Rugi Harian:**
>
> - 🆕 **`ReyFX-Orchid8 v1.20`** (Magic `990901..990908`): 8-Engine Early-Entry Gold H1. Order dipasang sedikit sebelum level breakout, tidak ada order baru saat emas hampir tidak bergerak, SL dan TP di setiap posisi, risiko bawaan `1%` per engine. Backtest `0.01` lot: 22 bulan `+$4,809.34` (`WR 87.51%`, `PF 7.98`), real ticks 42 hari `+$424.90` (`WR 92.99%`), real ticks 2025 `+$467.39`. **Kelemahan:** real ticks 2024 `-$29.15`. Coba di akun demo dulu.
> - 🛠️ **`QueenLily`, `Jasmine8`, `Gardenia8`, `Peony5`:** modal yang sesaat terbaca `0` (misalnya koneksi putus) dan penarikan dana `≥25%` tidak lagi dianggap rugi harian. Dulu kejadian ini bisa menutup semua posisi dan menghentikan EA seharian. `Jasmine8` juga melanjutkan batas rugi hari itu setelah dimuat ulang.
> - 🛠️ **`Dahlia2`, `Saffron8`:** order pending tidak lagi terhapus dan rugi hari itu tetap terhitung bila EA menyala sebelum MT5 terhubung.
> - ✅ Strategi, SL/TP, lot, magic number, dan nomor versi 6 EA tersebut **tidak berubah**: 17 backtest pembanding menghasilkan angka yang sama persis dengan `Build v7.93`.
> - ⚠️ **Unduh ulang `.ex5` lalu pasang ulang EA di chart**, karena EA yang sudah menempel masih memakai versi lama. Binary `Build v7.93` tersimpan di [`ea/archive/`](ea/archive/).

---

> **`Build v7.93` (21 Des 2026) — Botanical Rebrand:** ke-6 EA berganti nama ke tema Botanical / Floral dengan **nama sub-engine HUD bertema bunga** dan banner baru (HUD Obsidian Bento tetap). **Logika trading, magic number, SL/TP, BEP, trailing & filter sesi TIDAK berubah** — uji paritas Strategy Tester `MT5_Akun5` (1–15 Okt 2026, Model 1) menghasilkan angka identik dengan `Build v7.92`. License Key & lisensi lama tetap berlaku (alias dua arah di server `mt5.web.id` dan di `ReyFXLicense.mqh`).
>
> | Nama Lama | Nama Baru | Magic (tetap) |
> | :--- | :--- | :--- |
> | `ReyFX-QianNuyou` | **`ReyFX-QueenLily`** | `990601..990608` |
> | `ReyFX-Javelin8` | **`ReyFX-Jasmine8`** | `990801..990808` (engine Petal..Corolla) |
> | `ReyFX-Griffin8` | **`ReyFX-Gardenia8`** | `990201..990208` (engine Sprout..Zenith) |
> | `ReyFX-Phantom5` | **`ReyFX-Peony5`** | `990101..990105` (engine Mist..Aurora) |
> | `ReyFX-Delta2` | **`ReyFX-Dahlia2`** | `211201..211205` + `111201..111208` (engine Root..Seed + BTC-8Core) |
> | `ReyFX-Satoshi8` | **`ReyFX-Saffron8`** | `778901..778908` (engine Crocus..Harvest) |


---

## 🧭 Ringkasan Versi Aktif Saat Ini (Build `v7.97`)

| Expert Advisor | Versi Aktif | Binary Aktif (`ea/`) & SHA256 (`Build v7.97`) | Status |
| :--- | :---: | :--- | :---: |
| **ReyFX-QueenLily** | `v3.40` | [`ea/ReyFX-QueenLily.ex5`](ea/ReyFX-QueenLily.ex5) (`74A1D8D8`) | ✅ Aktif |
| **ReyFX-Orchid8** | `v1.20` | [`ea/ReyFX-Orchid8.ex5`](ea/ReyFX-Orchid8.ex5) (`99EDF376`) | ✅ Aktif |
| **ReyFX-Jasmine8** | `v1.10` | [`ea/ReyFX-Jasmine8.ex5`](ea/ReyFX-Jasmine8.ex5) (`BEE73CE0`) | ✅ Aktif |
| **ReyFX-Gardenia8** | `v2.40` | [`ea/ReyFX-Gardenia8.ex5`](ea/ReyFX-Gardenia8.ex5) (`01DC52B4`) | ✅ Aktif |
| **ReyFX-Peony5** | `v3.30` | [`ea/ReyFX-Peony5.ex5`](ea/ReyFX-Peony5.ex5) (`B2173C50`) | ✅ Aktif |
| **ReyFX-Dahlia2** | `v4.70` | [`ea/ReyFX-Dahlia2.ex5`](ea/ReyFX-Dahlia2.ex5) (`C27662EA`) | 📈 Naik versi |
| **ReyFX-Saffron8** | `v1.20` | [`ea/ReyFX-Saffron8.ex5`](ea/ReyFX-Saffron8.ex5) (`AFD03183`) | ✅ Aktif |

---

## 👑 ReyFX-QianNuyou (`XAUUSD` • `H1`)

- **`v3.30` (Build `v7.85` — 18 Des 2026):**
  - Integrasi **`Auto-Detect Multi-Broker Rollover & US-DST Session` (`ReyFXSession.mqh`)** yang menyesuaikan jendela proteksi rollover harian & akhir pekan secara otomatis di Exness (`UTC+0`), JustMarkets (`GMT+2/+3`), dan broker lainnya.
  - Hasil OOS 22 bulan (`Model=0` Every Tick, `156M` ticks): **`+$7,390.20`** (naik dari `+$7,350.36`), WR **`84.19%`**, PF **`6.96`**, Max EqDD turun ke **`$35.34 (0.44%)`**, RF melonjak ke **`209.12`**; Real Ticks 42 hari (`Model=4`): **`+$400.27` (+40.7%)**, WR **`82.32%`**, PF **`4.41`**.

- **`v3.30` (Build `v7.84` — 18 Des 2026):**
  - Rilis resmi flagship tertinggi 8-Engine Multi-Horizon (`M1-Furnia`, `M2-Ayu`, `M3-Indri`, `M4-Nandiasta`, `M5-Annisa`, `M6-Ajeng`, `M7-Ghea`, `M8-Alya`) dengan Stage-0 Instant Physical BEP Shield, Commission-Aware 3-Tier Virtual Lock, F7 Minimalist Inputs, serta auto-detect multi-broker (`USD`, `USC`, `IDC`).
  - Hasil OOS 22 bulan (`Model=0` Every Tick, `$1,000`, `0.01` lot, `250ms`): **`+$7,350.36`**, PF **`7.07`**, WR **`84.25%`**, Max EqDD **`$42.53 (0.53%)`**, RF **`172.83`** (`3,879` trades).

---

## 🎯 ReyFX-Javelin8 (`XAUUSD` • `H1`)

- **`v1.00` (Build `v7.92` — 19 Des 2026):**
  - Rilis perdana arsitektur **8-Engine Tactical Hybrid Gold Breakout** yang menggabungkan klaster cepat `4×M30` (`SEEKER`, `LANCE`, `STRIKER`, `FALCON`) dan klaster makro `4×H1/H4` (`BALLISTA`, `BASTION`, `FORTRESS`, `SOVEREIGN`) pada satu chart `H1` (`Magic 990801..990808`).
  - Dilengkapi **Stage-0 Positive Physical BEP (`$0.45 -> +$0.18`)**, **Latency-Aware Virtual Rescue**, **Parallel Async 3-Tier U-Shape Breather Lock** (`74%/58%/82%` + Per-Module Stagger), **2-Level Adverse Slippage Guard**, `Auto-Detect Multi-Broker Rollover & Virtual GTC Expiry`, serta **Obsidian Bento Quant HUD v3.0** (`Embedded HD 24-bit Hero Artwork`).
  - Hasil 5-Skenario Strategy Tester (`Exness-MT5Real24`, `0.01` lot, `250ms`): `BT-1` OOS 22 bulan (`Model=0`, `156M` ticks) **`+$6,286.12`** (`WR 85.47%`, `PF 8.26`, `Max EqDD $43.50 / 0.63%`, `RF 144.51`), `BT-2` Real Ticks 42 hari (`Model=4`) **Rank #1 `+$437.93`** (`WR 87.23%`, `PF 7.85`, `Sharpe 200.48`), `BT-3` 1-Min OHLC **`+$5,234.18`**, `BT-4` Stress `$100` **`+$953.63` (`+953.6% ROI`)**, dan `BT-5` 3.5 bulan terbaru **`+$1,428.87`** (`WR 89.31%`, `PF 11.03`).

---

## 🦅 ReyFX-Griffin8 (`XAUUSD` • `H1`)

- **`v2.30` (Build `v7.85` — 18 Des 2026):**
  - Integrasi `Auto-Detect Multi-Broker Rollover & US-DST Session` (`ReyFXSession.mqh`).
  - Hasil OOS 22 bulan (`Model=0`): **`+$5,601.00`** (naik `+$156.99`), PF **`6.32`**, WR **`83.01%`**; Real Ticks 42 hari (`Model=4`): **`+$414.54` (+40.0%)**, PF **`6.40`**, EqDD **`2.08%`**; Stress `$100` Random Delay: **`+$974.27` (+42.4%)**.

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
  - Rilis perdana arsitektur 8-Engine Breakout Gold H1 **ReyFX-Griffin8**.

---

## 🛡️ ReyFX-Phantom5 (`XAUUSD` • `H1`)

- **`v3.20` (Build `v7.85` — 18 Des 2026):**
  - Integrasi `Auto-Detect Multi-Broker Rollover & US-DST Session` (`ReyFXSession.mqh`).
  - Hasil OOS 22 bulan (`Model=0`): **`+$5,461.35`** (naik `+$110.72`), WR **`81.51%`**, PF **`6.02`**, Max EqDD terpangkas separuh ke **`$26.54 (0.42%)`**, RF melonjak ke **`205.78`**; Real Ticks 42 hari (`Model=4`): **`+$277.70` (+35.3%)**, WR **`79.34%`**.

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
  - Rilis generasi kedua **ReyFX-Phantom5**, penerapan 5 bugfixes inti (guard spread, daily reset, trailing tighten-only), serta proteksi Margin/Spacing.

---

## ⚡ ReyFX-Delta2 (`XAUUSD` H1 + `BTCUSD` Weekend)

- **`v4.50` (Build `v7.90` — 18 Des 2026):**
  - Upgrade mesin Weekend BTC generasi kedua (Recent Unbroken Pivots `H4/H2/H1` pada ke-8 modul + **Tighten-Only Pending Refresh** `$42` + Dynamic Price-Scaled Reference `$90k` + Hard SL `$230` + **3-Tier U-Shape Breather Trail** `$140` + Adaptive Weekend Risk Scaling) tanpa menyentuh ke-5 engine Gold.
  - Hasil resmi `Build v7.90`: `BT-1` Every Tick 22 bulan naik ke **`+$5,514.59`** (`WR 83.48%`, `EqDD` turun ke `2.91%`, `BalDD 0.64%`), `BT-2` Real Ticks naik ke **`+$344.79`** (`WR 84.11%`, `PF 5.13`, `EqDD` turun separuh ke `1.09%`, `RF 24.32`), `BT-3` naik ke **`+$4,726.36`**, `BT-4` Stress `$100` mencetak rekor **`+$2,532.52` (+2,532.5% ROI, `PF 7.35`)**, dan `BT-5` naik ke **`+$1,202.74`**.

- **`v4.40` (Build `v7.89` — 18 Des 2026):**
  - Upgrade sub-engine Bitcoin Sabtu–Minggu menjadi **8-Engine Multi-Macro Structural Confluence (`BTC_VECTOR..BTC_CROWN` lintas `H1–H4`, Magic `111201..111208`)** dengan Stage-0 Physical BEP (`$44 -> +$22/BTC`), 3-Tier Server-Side Progressive Trailing (`54%/68%/82%`), dan Cross-Module Loss-Zone Cooldown (`90m / $280`) — **0% regresi pada 5 engine Gold (`VECTOR..NEXUS`)**.
  - Performa Weekend BTC (`23.5` bulan): **`636` transaksi**, Win Rate **`91.82%`**, Net Profit **`+$744.68`**, Profit Factor **`4.58`**.
  - Hasil gabungan `BT-1` OOS 22 bulan (`Model=0` Every Tick, `0.01` lot): **`+$5,129.83`** (naik `+$422.59`), WR **`82.92%`** (naik `+1.61%`), PF **`5.64`**; Real Ticks 42 hari (`Model=4`): **`+$319.17`**, WR **`83.47%`**; Stress Test Modal `$100` (`BT-4`): **`+$1,644.12` (+1,644% ROI, Juara #1 Suite)**, EqDD turun ke **`12.41%`**.

- **`v4.30` (Build `v7.85` — 18 Des 2026):**
  - Integrasi `Auto-Detect Multi-Broker Rollover & US-DST Session` (`ReyFXSession.mqh`).
  - Hasil OOS 22 bulan (`Model=0`): **`+$4,707.24`**, WR **`81.31%`**, PF **`5.84`**, Max EqDD rekor terendah **`$19.86 (0.36%)`**, RF **`237.02`**; Real Ticks 42 hari (`Model=4`): **`+$296.84` (+31.4%)**, WR **`84.11%`**, PF **`5.91`**, EqDD **`1.11%`**.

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
  - Rilis arsitektur Dual-Asset **ReyFX-Delta2**, perbaikan Slippage Guard, serta penambahan mode **BTCUSD Weekend-Only (Sabtu–Minggu, Fixed 0.01)**.

---

## ₿ ReyFX-Satoshi8 (`BTCUSD` • `H1` 24/7 — Evolusi `ReyFX-BTC-v5`)

- **`v1.10` (Build `v7.90` — 18 Des 2026):**
  - Mengaktifkan Recent Unbroken Structural Pivots pada seluruh 8 modul `H4/H2/H1` (`M1-SATOSHI..M8-GENESIS`), **Tighten-Only Pending Refresh** (`$42` scaled) setiap pergantian bar, Dynamic Price-Scaled Reference (`$90,000`), Hard SL `$230/BTC`, Stage-0 Physical BEP (`$36 -> +$19`), **3-Tier U-Shape Breather Trail** (`$140 -> Keep 70%/58%/82%` + Per-Module Stagger), dan **Cluster-Normalized Dynamic Risk `2.50%`** (Plug & Play tanpa `.set`).
  - Lulus mutlak di 5 skenario resmi: `BT-1` Every Tick 22 bulan (`178.8M` ticks) melonjak **`+117.0%` ke `+$3,302.05`** (`0.01` lot, `WR 87.76%`, `PF 2.91`, `EqDD` turun ke `5.58%`, `RF` naik `3.3×` ke `43.47`), `BT-2` Real Ticks naik **`2.50×` ke `+$204.96`** (`WR 90.19%`, `PF 4.65`, `Sharpe 147.78`), `BT-3` naik ke **`+$3,632.43`** (`22m`) / **`+$4,002.11`** (`23.5m`), `BT-4` Stress `$100` melonjak ke **`+$906.87` (+906.9% ROI, `EqDD 11.53%`)**, dan `BT-5` naik **`+78.5%` ke `+$673.14`** (`EqDD 3.20%`).

- **`v1.00` (Build `v7.89` — 18 Des 2026):**
  - Rilis publik perdana binary `.ex5` **8-Engine 24/7 Multi-Macro Bitcoin Champion (`M1-SATOSHI`, `M2-HALVING`, `M3-CIPHER`, `M4-LIGHTNING`, `M5-HASHRATE`, `M6-TAPROOT`, `M7-MEMPOOL`, `M8-GENESIS`, Magic `778901..778908`)** dengan integrasi `ReyFXLicense.mqh` (`OnInit()` 1× `0ms` overhead) dan input F7 Minimalist Plug & Play (default konservatif `Lot 0.02`).
  - Hasil `BTC-BT1` 22 bulan (`Model=0` Every Tick, `178.8M` ticks, `0.01` lot): **`+$1,521.57`** (`+152.16%` ROI / **`+$3,734.95`** pada default `0.02` lot), Win Rate **`90.49%`**, PF **`2.67`**; `BTC-BT2` Real Ticks (`Model=4`): **`+$82.15`**, WR **`89.23%`**; `BTC-BT4` Stress Test `$100`: **`+$290.55` (`+290.55%` ROI)**, WR **`93.52%`**, PF **`4.44`**; `BTC-BT5` 3.5 bulan terbaru: **`+$377.11`**, WR **`95.25%`**, PF **`6.52`**.

- **`v5.03` (Build `v7.83` — Des 2026):**
  - Engine khusus pasar kripto 24/7 (`BTCUSD / BTCUSDm` M15) dengan filter volatilitas ATR, adaptive trailing profit, dan proteksi spread.

---

## 📌 Riwayat Build Suite

| Build | Tanggal | Ringkasan Perubahan |
| :---: | :---: | :--- |
| **`v7.92`** | 19 Des 2026 | Rilis resmi EA Inti Ke-6 `ReyFX-Javelin8 v1.00` (8-Engine Tactical Hybrid Gold `SEEKER..SOVEREIGN`, Rank #1 Real Ticks `+$437.93` `WR 87.23%`, OOS 22m `+$6,286.12` `PF 8.26`) + Preset `.set` & Grafik Tester |
| **`v7.91`** | 19 Des 2026 | Upgrade `Obsidian Bento Quant HUD v3.0` (`Embedded HD 24-bit Hero Artwork` `#resource` + 2-Column Per-Engine Bento Matrix + Real Fill Slippage & VPS Ping + `0ms` Strategy Tester Exit) |
| **`v7.90`** | 18 Des 2026 | Upgrade `ReyFX-Satoshi8 v1.10` (`+117%` BTC ROI `+$3,302.05`, Real Ticks `WR 90.19%` `PF 4.65`) & `ReyFX-Delta2 v4.50` (`+$5,514.59`, Stress `$100` #1 `+$2,532.52`) |
| **`v7.89`** | 18 Des 2026 | Rilis publik `ReyFX-Satoshi8 v1.00` (8-Engine 24/7 Multi-Macro BTC, WR `90.49%–95.25%`) & upgrade `ReyFX-Delta2 v4.40` (8-Engine Weekend BTC WR `91.82%`, Net gabungan `+$5,129.83`, Stress `$100` #1 `+$1,644.12`) |
| **`v7.85`** | 18 Des 2026 | Upgrade `Auto-Detect Multi-Broker Rollover & US-DST Session` (`ReyFXSession.mqh`), restrukturisasi GitHub (`ea/`, `presets/`, `backtest/`, `docs/`), & validasi 20-Backtest Suite (`+$23,159.79` M0, `+37.3%` M4 Real Ticks) |
| **`v7.84`** | 18 Des 2026 | Rilis `ReyFX-QianNuyou v3.30`, upgrade `Griffin8 v2.30`, `Phantom5 v3.20`, `Delta2 v4.30`, Stage-0 BEP Shield, Rebranding Engine, F7 Minimalist Anti-Clone & Multi-Broker Parity |
| **`v7.83`** | 17 Des 2026 | Integrasi Lisensi Hybrid 1 Tahun (`mt5.web.id` + `InpLicenseKey`), publikasi multi-page portal & dokumentasi lengkap |
| **`v7.82`** | 16 Des 2026 | Sync Trio Juara `Model=0` Every Tick 22 Bulan (`Griffin8 BS100`, `Phantom5 v3.10`, `Delta2 BS100`) |
| **`v7.81`** | 16 Des 2026 | Validasi `Model=4` Real Ticks 42 Hari Exness (`Delay 250ms`) |
| **`v7.80`** | 16 Des 2026 | Kalibrasi `Lock80` & pengujian Virtual Peak Lock pada stress test 3 bulan |
| **`v7.79`** | 16 Des 2026 | Optimasi anti-stacking `Griffin8` (`Spacing 2.5`, `SL 2000`, `BEP 0.80/0.20`) |
| **`v7.74–v7.78`** | 15–16 Des 2026 | Patch bug eksekusi live, BEP/Trail tighten-only, dan mode `BTC` weekend-only |
| **`v7.72–v7.73`** | 14 Des 2026 | Rebranding resmi suite menjadi `ReyFX-Griffin8`, `ReyFX-Phantom5`, dan `ReyFX-Delta2` |
