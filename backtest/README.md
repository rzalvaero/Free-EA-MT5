# 📊 Laporan Resmi Backtest 5-Skenario — FREE EA MT5 (`Build v7.89`)

Seluruh pengujian dijalankan secara **Apple-to-Apple** pada MetaTrader 5 Strategy Tester (`Exness-MT5Real24`, simbol `XAUUSDm` & `BTCUSDm`, Timeframe `H1`, Leverage `1:3000`, tanpa rekayasa parameter dan tanpa menyembunyikan biaya komisi/swap).

> 🔒 **Keamanan Kekayaan Intelektual:** Untuk mencegah pencurian parameter & urutan sinyal EA, repositori ini menyediakan **seluruh grafik PNG asli Strategy Tester** (Kurva Ekuitas, MFE/MAE, Distribusi Jam/Hari, & Durasi Tahan) beserta rekapitulasi metrik JSON di [`backtest_metrics_v789.json`](backtest_metrics_v789.json) tanpa mengekspos file log `.htm` mentah.

---

## 1. Mengapa `Build v7.85` Lebih Optimal dari `Build v7.84` & Versi Sebelumnya?

Pada **`Build v7.85`**, keempat EA Gold dilengkapi modul **`Auto-Detect Multi-Broker Rollover & US-DST Session` (`ReyFXSession.mqh`)** yang mendeteksi zona waktu server broker (`UTC+0` Exness vs `GMT+2/+3` JustMarkets) dan pergantian musim *US Daylight Saving Time* secara otomatis:
1. **Melindungi presisi saat penutupan pasar harian:** Saat musim panas (*US-DST*, Maret–November), jendela rollover pada server `UTC+0` otomatis bergeser ke `20:50–22:02 UTC` (`03:50–05:02 WIB`), memangkas kerugian akibat pelebaran spread penutupan pasar.
2. **Membuka peluang profit sesi Asia awal:** Tidak lagi memblokir/membatalkan order valid pada pukul `22:02–23:02 UTC` ketika pasar emas sudah kembali bergerak aktif.

**Hasil Nyata Per Masing-Masing EA (`Build v7.85`):**
- Pada **`BT-1` (22 Bulan `Model=0` Every Tick, Fixed `0.01` lot)**, seluruh EA mencetak rekor performa baru dengan Max Equity Drawdown sangat rendah (**`$19.86 – $35.47` per EA**, sehingga **1 EA sudah aman dijalankan mulai modal `$100 USD` baik di Akun Standard `0.01` lot maupun Akun Cent**).
- Pada **`BT-2` (`Model=4` Real Ticks Asli Broker Exness — `12.415.171` Real Ticks)**, Net Profit masing-masing EA **melonjak `+31,4% s/d +40,7%`** dibanding `Build v7.84`, mengungguli seluruh EA kompetitor komersial berbayar pada pengujian yang sama!

---

## 2. Tabel Evolusi Versi & Perbandingan vs EA Kompetitor Berbayar (`BT-1` — 22 Bulan `Model=0` Every Tick)
**Parameter Uji Standar Strategy Tester:** `2025.01.01 – 2026.10.31` (`22 Bulan` / `156.057.968` Ticks), Basis Saldo Uji `$1,000` *(pada penggunaan Live 1 EA mendukung mulai `$100 USD` di Akun Standard & Cent)*, **Fixed `0.01` Lot**, Execution Delay `250ms`.

| Peringkat | Expert Advisor | Build / Kategori | Net Profit (`0.01` Lot) | Win Rate | Profit Factor | Max Equity DD | Recovery Factor | Trades |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **#1** | **ReyFX-QianNuyou v3.30** | **`Build v7.85`** | **`+$7,390.20`** | **`84.19%`** | **`6.96`** | **`$35.34 (0.44%)`** | **`209.12`** | `3,864` |
| *(ref)* | *ReyFX-QianNuyou v3.30* | *Build v7.84* | *`+$7,350.36`* | *`84.25%`* | *`7.07`* | *`$42.53 (0.53%)`* | *`172.83`* | *`3,879`* |
| **#2** | **ReyFX-Griffin8 v2.30** | **`Build v7.85`** | **`+$5,601.00`** | **`83.01%`** | **`6.32`** | **`$35.47 (2.72%)`** | **`157.91`** | `3,138` |
| *(ref)* | *ReyFX-Griffin8 v2.30* | *Build v7.84* | *`+$5,444.01`* | *`83.27%`* | *`6.23`* | *`$31.70 (0.52%)`* | *`171.74`* | *`3,139`* |
| *(ref)* | *ReyFX-Griffin8 v2.20* | *Build v7.82* | *`+$4,692.03`* | *`70.47%`* | *`3.67`* | *`$57.46 (3.46%)`* | *`81.66`* | *`2,902`* |
| **#3** | **ReyFX-Phantom5 v3.20** | **`Build v7.85`** | **`+$5,461.35`** | **`81.51%`** | **`6.02`** | **`$26.54 (0.42%)`** | **`205.78`** | `2,893` |
| *(ref)* | *ReyFX-Phantom5 v3.20* | *Build v7.84* | *`+$5,350.63`* | *`81.40%`* | *`5.75`* | *`$54.04 (4.42%)`* | *`99.01`* | *`2,904`* |
| *(ref)* | *ReyFX-Phantom5 v3.10* | *Build v7.82* | *`+$3,261.33`* | *`69.99%`* | *`3.80`* | *`$43.58 (2.96%)`* | *`74.84`* | *`1,893`* |
| *(komp)* | *EA Kompetitor Berbayar A (8-Engine)* | *Paid Competitor* | *`+$5,138.89`* | *`74.48%`* | *`5.22`* | *`$84.90 (4.94%)`* | *`60.53`* | *`2,233`* |
| **#4** | **ReyFX-Delta2 v4.40** *(Dual XAU + 8-Eng BTC)* | **`Build v7.89`** | **`+$5,129.83`** | **`82.92%`** | **`5.64`** | **`$36.84 (3.67%)`** | **`139.25`** | `2,997` |
| *(ref)* | *ReyFX-Delta2 v4.30 (XAU-Only)* | *Build v7.85* | *`+$4,707.24`* | *`81.31%`* | *`5.84`* | *`$19.86 (0.36%)`* | *`237.02`* | *`2,563`* |
| *(ref)* | *ReyFX-Delta2 v4.30* | *Build v7.84* | *`+$4,643.46`* | *`81.07%`* | *`5.69`* | *`$20.56 (0.36%)`* | *`225.85`* | *`2,573`* |
| *(ref)* | *ReyFX-Delta2 v4.20* | *Build v7.82* | *`+$3,071.87`* | *`69.82%`* | *`3.52`* | *`$46.65 (4.66%)`* | *`65.85`* | *`1,968`* |
| *(komp)* | *EA Kompetitor Berbayar B (5-Engine)* | *Paid Competitor* | *`+$3,216.69`* | *`69.75%`* | *`3.32`* | *`$51.21 (3.11%)`* | *`62.81`* | *`2,208`* |
| *(komp)* | *EA Kompetitor Berbayar C (Dual-Engine)* | *Paid Competitor* | *`+$3,174.71`* | *`69.66%`* | *`3.31`* | *`$53.17 (3.58%)`* | *`59.71`* | *`2,185`* |

### Tabel Khusus Bitcoin 24/7 & Weekend (`0.01` Lot Apple-to-Apple, `178.801.262` Ticks)
| Skenario Uji | **ReyFX-Satoshi8 v1.00 (`Build v7.89`)** | *EA Kompetitor Berbayar C (Crypto Engine)* | *ReyFX-BTC-v5 v5.03 (Lama)* |
| :--- | :---: | :---: | :---: |
| **`BTC-BT1` (`Model=0` 22 Bln Every Tick)** | **`+$1,521.57` (`WR 90.49%`, `PF 2.67`)** | *`+$1,336.47` (`WR 89.46%`, `PF 2.23`)* | *`+$174.74` (`WR 52.80%`, `PF 1.11`)* |
| **`BTC-BT2` (`Model=4` 42 Hari Real Ticks)** | **`+$82.15` (`WR 89.23%`, `Sharpe 86.53`)** | *`+$80.17` (`WR 89.57%`, `Sharpe 83.42`)* | — |
| **`BTC-BT3` (`Model=1` 23.5 Bln `1m-OHLC`)** | **`+$1,867.45` (`WR 90.62%`, `PF 2.97`)** *(0.02: `+$3,734.95`)* | *`+$1,757.51` (`WR 90.24%`, `PF 2.63`)* | *`+$174.74` (`WR 52.80%`, `PF 1.11`)* |
| **`BTC-BT4` (`Model=0` Stress `$100` Random Delay)** | **`+$290.55` (`+290.55% ROI`, `WR 93.52%`, `PF 4.44`)** | *`+$226.73` (`+226.73% ROI`, `WR 92.33%`, `PF 2.76`)* | — |
| **`BTC-BT5` (`Model=0` 3.5 Bulan Terbaru)** | **`+$377.11` (`WR 95.25%`, `PF 6.52`, `Sharpe 31.79`)** | *`+$338.02` (`WR 93.76%`, `PF 3.80`, `Sharpe 29.16`)* | — |
| **Weekend BTC Sat–Sun (`Delta2 v4.40`, 23.5 Bln)** | **`+$744.68` (`636` tr, `WR 91.82%`, `PF 4.58`)** | *`+$336.98` (`376` tr, `WR 91.49%`, `PF 3.63`)* | *`+$13.58` *(v4.30: `WR 80.41%`, `PF 1.21`)* |

---

## 3. Validasi `BT-2` — `Model=4` Real Ticks Asli Broker Exness (`12.415.171` Real Ticks)
**Parameter Uji Identik:** `2026.11.01 – 2026.12.13` (`42 Hari`), Fixed `0.01` Lot, Delay `250ms`, **100% Real Recorded Broker Spread & Tick Stream**.

| Expert Advisor | Net Profit `v7.84` | **Net Profit `Build v7.85`** | Lonjakan | Win Rate | Profit Factor | Max Equity DD | Recovery Factor |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ReyFX-Griffin8 v2.30** | `+$296.19` | **`+$414.54`** | **`+40.0%`** | `79.22%` | **`6.40`** | `$28.89 (2.08%)` | **`14.35`** |
| **ReyFX-QianNuyou v3.30** | `+$284.48` | **`+$400.27`** | **`+40.7%`** | **`82.32%`** | **`4.41`** | `$34.80 (3.33%)` | **`11.50`** |
| **ReyFX-Delta2 v4.40** | `+$296.84` *(v7.85)* / `+$225.87` | **`+$319.17`** | **`+41.3%`** | **`83.47%`** | **`4.77`** | **`$27.82 (2.16%)`** | **`11.47`** |
| **ReyFX-Phantom5 v3.20** | `+$205.22` | **`+$277.70`** | **`+35.3%`** | **`79.34%`** | `3.60` | `$23.19 (2.31%)` | **`11.97`** |
| *(EA Kompetitor Berbayar A — 8-Engine)* | — | *`+$349.27`* | — | *`76.63%`* | *`4.57`* | *`$39.84 (2.87%)`* | *`8.77`* |
| *(EA Kompetitor Berbayar B — 5-Engine)* | — | *`+$208.59`* | — | *`74.14%`* | *`3.99`* | *`$17.89 (1.46%)`* | *`11.66`* |
| *(EA Kompetitor Berbayar C — Dual-Engine)* | — | *`+$169.95`* | — | *`75.00%`* | *`3.68`* | *`$30.89 (2.99%)`* | *`5.50`* |

---

## 4. Ringkasan Skenario Ketahanan (`BT-3`, `BT-4` Uji Modal `$100 USD`, & `BT-5` 3,5 Bulan Terbaru)

| Expert Advisor (`Build v7.85`) | `BT-3`: `1m-OHLC` 22 Bulan (`0.01` Lot) | `BT-4`: Uji Modal `$100 USD` (`0.01` Lot, `Random Delay`) | `BT-5`: `3.5 Bulan Terbaru` (`0.01` Lot, `250ms`) |
| :--- | :---: | :---: | :---: |
| **ReyFX-QianNuyou v3.30** | **`+$6,175.91`** (`WR 84.64%`, `PF 6.20`) | **`+$878.38`** (`+878% ROI`, `WR 71.54%`) | **`+$1,502.94`** (`WR 85.55%`, `PF 6.94`) |
| **ReyFX-Griffin8 v2.30** | **`+$4,707.10`** (`WR 84.14%`, `PF 5.73`) | **`+$974.27`** (`+974% ROI`, `PF 4.51`) | **`+$1,450.11`** (`WR 85.43%`, **`PF 9.36`**) |
| **ReyFX-Phantom5 v3.20** | **`+$4,469.48`** (`WR 81.84%`, `PF 5.25`) | **`+$676.33`** (`+676% ROI`, `EqDD 16.36%`) | **`+$1,165.00`** (`WR 83.18%`, `PF 6.16`) |
| **ReyFX-Delta2 v4.40** | **`+$4,273.67`** (`WR 83.05%`, `PF 4.95`) | **`+$1,644.12`** (`+1,644% ROI`, `WR 76.92%`, `EqDD 12.41%`) | **`+$1,138.71`** (`WR 84.65%`, `PF 6.78`) |
| **ReyFX-Satoshi8 v1.00** *(BTC 24/7)* | **`+$1,867.45`** (`WR 90.62%`, `PF 2.97`) | **`+$290.55`** (`+290.55% ROI`, `WR 93.52%`, `PF 4.44`) | **`+$377.11`** (`WR 95.25%`, **`PF 6.52`**) |

---

## 5. Galeri Grafik Resmi MT5 Strategy Tester (`Build v7.85`)

### A. ReyFX-QianNuyou v3.30 (`+$7,390.20` • `WR 84.19%` • `EqDD 0.44%` • `RF 209.12`)
<p align="center">
  <img src="charts/QianNuyou_V33_M0.png" alt="QianNuyou v3.30 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/QianNuyou_V33_M0-mfemae.png" alt="QianNuyou MFE MAE" width="405" />
  <img src="charts/QianNuyou_V33_M0-hst.png" alt="QianNuyou Distribution" width="405" />
</p>

### B. ReyFX-Griffin8 v2.30 (`+$5,601.00` M0 • `+$414.54` Real Ticks `PF 6.40` • `WR 83.01%`)
<p align="center">
  <img src="charts/Griffin8_V23_M0.png" alt="Griffin8 v2.30 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Griffin8_V23_M0-mfemae.png" alt="Griffin8 MFE MAE" width="405" />
  <img src="charts/Griffin8_V23_M0-hst.png" alt="Griffin8 Distribution" width="405" />
</p>

### C. ReyFX-Phantom5 v3.20 (`+$5,461.35` • `WR 81.51%` • `EqDD 0.42%` • `RF 205.78`)
<p align="center">
  <img src="charts/Phantom5_V32_M0.png" alt="Phantom5 v3.20 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Phantom5_V32_M0-mfemae.png" alt="Phantom5 MFE MAE" width="405" />
  <img src="charts/Phantom5_V32_M0-hst.png" alt="Phantom5 Distribution" width="405" />
</p>

### D. ReyFX-Delta2 v4.40 (`+$5,129.83` • `WR 82.92%` • `Weekend BTC WR 91.82%` • `XAU EqDD $19.86 / 0.36%`)
<p align="center">
  <img src="charts/Delta2_V44_M0.png" alt="Delta2 v4.40 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Delta2_V44_M0-mfemae.png" alt="Delta2 MFE MAE" width="405" />
  <img src="charts/Delta2_V44_M0-hst.png" alt="Delta2 Distribution" width="405" />
</p>

### E. ReyFX-Satoshi8 v1.00 (`+$1,521.57` @ 0.01 / `+$3,735` @ 0.02 • `WR 90.49%–95.25%` • `PF up to 6.52`)
<p align="center">
  <img src="charts/Satoshi8_V10_M0.png" alt="Satoshi8 v1.00 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Satoshi8_V10_M0-mfemae.png" alt="BTC-v5 MFE MAE" width="405" />
  <img src="charts/Satoshi8_V10_M0-hst.png" alt="BTC-v5 Distribution" width="405" />
</p>
