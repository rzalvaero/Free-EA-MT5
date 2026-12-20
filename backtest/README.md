# 📊 Laporan Resmi Backtest 5-Skenario — FREE EA MT5 (`Build v7.93`)

Seluruh pengujian dijalankan secara **Apple-to-Apple** pada MetaTrader 5 Strategy Tester (`Exness-MT5Real24`, simbol `XAUUSDm` & `BTCUSDm`, Timeframe `H1`, Leverage `1:3000`, tanpa rekayasa parameter dan tanpa menyembunyikan biaya komisi/swap).

> 🔒 **Keamanan Kekayaan Intelektual:** Untuk mencegah pencurian parameter & urutan sinyal EA, repositori ini menyediakan **seluruh grafik PNG asli Strategy Tester** (Kurva Ekuitas, MFE/MAE, Distribusi Jam/Hari, & Durasi Tahan) beserta rekapitulasi metrik JSON di [`backtest_metrics_v792.json`](backtest_metrics_v792.json) tanpa mengekspos file log `.htm` mentah.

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
| **#1** | **ReyFX-QueenLily v3.30** | **`Build v7.93`** | **`+$7,390.20`** | **`84.19%`** | **`6.96`** | **`$35.34 (0.44%)`** | **`209.12`** | `3,864` |
| *(ref)* | *ReyFX-QueenLily v3.30* | *Build v7.84* | *`+$7,350.36`* | *`84.25%`* | *`7.07`* | *`$42.53 (0.53%)`* | *`172.83`* | *`3,879`* |
| **#2** | **ReyFX-Jasmine8 v1.00** *(Hybrid 4×M30 + 4×H1/H4)* | **`Build v7.93`** | **`+$6,286.12`** | **`85.47%`** | **`8.26`** | **`$43.50 (0.63%)`** | **`144.51`** | `2,939` |
| **#3** | **ReyFX-Gardenia8 v2.30** | **`Build v7.93`** | **`+$5,601.00`** | **`83.01%`** | **`6.32`** | **`$35.47 (2.72%)`** | **`157.91`** | `3,138` |
| *(ref)* | *ReyFX-Gardenia8 v2.30* | *Build v7.84* | *`+$5,444.01`* | *`83.27%`* | *`6.23`* | *`$31.70 (0.52%)`* | *`171.74`* | *`3,139`* |
| *(ref)* | *ReyFX-Gardenia8 v2.20* | *Build v7.82* | *`+$4,692.03`* | *`70.47%`* | *`3.67`* | *`$57.46 (3.46%)`* | *`81.66`* | *`2,902`* |
| **#4** | **ReyFX-Dahlia2 v4.50** *(Dual XAU + 8-Eng BTC)* | **`Build v7.93`** | **`+$5,514.59`** | **`83.48%`** | **`4.82`** | **`$43.92 (2.91%)`** | **`125.56`** | `4,098` |
| *(ref)* | *ReyFX-Dahlia2 v4.40 (Dual XAU + BTC)* | *Build v7.89* | *`+$5,129.83`* | *`82.92%`* | *`5.64`* | *`$36.84 (3.67%)`* | *`139.25`* | *`2,997`* |
| **#5** | **ReyFX-Peony5 v3.20** | **`Build v7.93`** | **`+$5,461.35`** | **`81.51%`** | **`6.02`** | **`$26.54 (0.42%)`** | **`205.78`** | `2,893` |
| *(ref)* | *ReyFX-Peony5 v3.20* | *Build v7.84* | *`+$5,350.63`* | *`81.40%`* | *`5.75`* | *`$54.04 (4.42%)`* | *`99.01`* | *`2,904`* |
| *(ref)* | *ReyFX-Peony5 v3.10* | *Build v7.82* | *`+$3,261.33`* | *`69.99%`* | *`3.80`* | *`$43.58 (2.96%)`* | *`74.84`* | *`1,893`* |
| *(komp)* | *EA Kompetitor Berbayar A (8-Engine)* | *Paid Competitor* | *`+$5,138.89`* | *`74.48%`* | *`5.22`* | *`$84.90 (4.94%)`* | *`60.53`* | *`2,233`* |
| **#6** | **ReyFX-Saffron8 v1.10** *(8-Eng 24/7 BTC-Only)* | **`Build v7.93`** | **`+$3,302.05`** | **`87.76%`** | **`2.91`** | **`$75.97 (5.58%)`** | **`43.47`** | `6,006` |
| *(ref)* | *ReyFX-Dahlia2 v4.30 (XAU-Only)* | *Build v7.85* | *`+$4,707.24`* | *`81.31%`* | *`5.84`* | *`$19.86 (0.36%)`* | *`237.02`* | *`2,563`* |
| *(ref)* | *ReyFX-Dahlia2 v4.30* | *Build v7.84* | *`+$4,643.46`* | *`81.07%`* | *`5.69`* | *`$20.56 (0.36%)`* | *`225.85`* | *`2,573`* |
| *(ref)* | *ReyFX-Dahlia2 v4.20* | *Build v7.82* | *`+$3,071.87`* | *`69.82%`* | *`3.52`* | *`$46.65 (4.66%)`* | *`65.85`* | *`1,968`* |
| *(komp)* | *EA Kompetitor Berbayar B (5-Engine)* | *Paid Competitor* | *`+$3,216.69`* | *`69.75%`* | *`3.32`* | *`$51.21 (3.11%)`* | *`62.81`* | *`2,208`* |
| *(komp)* | *EA Kompetitor Berbayar C (Dual-Engine)* | *Paid Competitor* | *`+$3,174.71`* | *`69.66%`* | *`3.31`* | *`$53.17 (3.58%)`* | *`59.71`* | *`2,185`* |

### Tabel Khusus Bitcoin 24/7 (`0.01` Lot Apple-to-Apple + Stress `$100`, `178.801.262` Ticks)
| Skenario Uji | **ReyFX-Saffron8 v1.10 (`Build v7.90`)** | *ReyFX-Saffron8 v1.00 (`v7.89`)* | *EA Kompetitor Berbayar C (Crypto Engine)* |
| :--- | :---: | :---: | :---: |
| **`BTC-BT1` (`Model=0` 22 Bln Every Tick)** | **`+$3,302.05` (`WR 87.76%`, `PF 2.91`, `RF 43.47`)** | *`+$1,521.57` (`WR 90.49%`, `RF 13.11`)* | *`+$1,336.47` (`WR 89.46%`, `PF 2.23`)* |
| **`BTC-BT2` (`Model=4` 42 Hari Real Ticks)** | **`+$204.96` (`WR 90.19%`, `PF 4.65`, `Sharpe 147.8`)** | *`+$82.15` (`WR 89.23%`, `PF 2.46`)* | *`+$80.17` (`WR 95.83%`, `PF 3.49`)* |
| **`BTC-BT3` (`Model=1` 22m / 23.5m `1m-OHLC`)** | **`+$3,632.43` *(22m)* / `+$4,002.11` *(23.5m)*** | *`+$1,867.45` (`WR 90.62%`, `PF 2.97`)* | *`+$1,757.51` (`WR 90.24%`, `PF 2.63`)* |
| **`BTC-BT4` (`Model=0` Stress `$100` Random Delay)** | **`+$906.87` (`+906.9%` Risk 2.5%, `EqDD 11.53%`) • `+$578.48` (0.01)** | *`+$290.55` (`+290.55% ROI`, `EqDD 16.74%`)* | *`+$226.73` (`+226.73% ROI`)* |
| **`BTC-BT5` (`Model=0` 3.5 Bulan Terbaru)** | **`+$673.14` (`WR 88.56%`, `PF 4.17`, `EqDD 3.20%`)** | *`+$377.11` (`WR 95.25%`, `EqDD 3.74%`)* | *`+$338.02` (`WR 93.76%`, `PF 3.80`)* |
| **Weekend BTC Sat–Sun (`Dahlia2 v4.40`, 23.5 Bln)** | **`+$744.68` (`636` tr, `WR 91.82%`, `PF 4.58`)** | *`+$336.98` (`376` tr, `WR 91.49%`, `PF 3.63`)* | *`+$13.58` *(v4.30: `WR 80.41%`, `PF 1.21`)* |

---

## 3. Validasi `BT-2` — `Model=4` Real Ticks Asli Broker Exness (`12.415.171` Real Ticks)
**Parameter Uji Identik:** `2026.11.01 – 2026.12.13` (`42 Hari`), Fixed `0.01` Lot, Delay `250ms`, **100% Real Recorded Broker Spread & Tick Stream**.

| Expert Advisor | Net Profit `v7.84` | **Net Profit `Build v7.93`** | Highlight | Win Rate | Profit Factor | Max Equity DD | Recovery Factor |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ReyFX-Jasmine8 v1.00** | *NEW* | **`+$437.93`** | **`#1 Real Ticks`** | **`87.23%`** | **`7.85`** | `$39.42 (3.57%)` *(BalDD `1.35%`)* | **`11.11`** |
| **ReyFX-Gardenia8 v2.30** | `+$296.19` | **`+$414.54`** | **`+40.0%`** | `79.22%` | **`6.40`** | `$28.89 (2.08%)` | **`14.35`** |
| **ReyFX-QueenLily v3.30** | `+$284.48` | **`+$400.27`** | **`+40.7%`** | **`82.32%`** | **`4.41`** | `$34.80 (3.33%)` | **`11.50`** |
| **ReyFX-Dahlia2 v4.50** | `+$319.17` *(v7.89)* / `+$225.87` | **`+$344.79`** | **`+52.6%`** | **`84.11%`** | **`5.13`** | **`$14.18 (1.09%)`** | **`24.32`** |
| **ReyFX-Peony5 v3.20** | `+$205.22` | **`+$277.70`** | **`+35.3%`** | **`79.34%`** | `3.60` | `$23.19 (2.31%)` | **`11.97`** |
| *(EA Kompetitor Berbayar A — 8-Engine)* | — | *`+$349.27`* | — | *`76.63%`* | *`4.57`* | *`$39.84 (2.87%)`* | *`8.77`* |
| *(EA Kompetitor Berbayar B — 5-Engine)* | — | *`+$208.59`* | — | *`74.14%`* | *`3.99`* | *`$17.89 (1.46%)`* | *`11.66`* |
| *(EA Kompetitor Berbayar C — Dual-Engine)* | — | *`+$169.95`* | — | *`75.00%`* | *`3.68`* | *`$30.89 (2.99%)`* | *`5.50`* |

---

## 4. Ringkasan Skenario Ketahanan (`BT-3`, `BT-4` Uji Modal `$100 USD`, & `BT-5` 3,5 Bulan Terbaru)

| Expert Advisor (`Build v7.93`) | `BT-3`: `1m-OHLC` 22 Bulan (`0.01` Lot) | `BT-4`: Uji Modal `$100 USD` (`0.01` Lot, `Random Delay`) | `BT-5`: `3.5 Bulan Terbaru` (`0.01` Lot, `250ms`) |
| :--- | :---: | :---: | :---: |
| **ReyFX-QueenLily v3.30** | **`+$6,175.91`** (`WR 84.64%`, `PF 6.20`) | **`+$878.38`** (`+878% ROI`, `WR 71.54%`) | **`+$1,502.94`** (`WR 85.55%`, `PF 6.94`) |
| **ReyFX-Jasmine8 v1.00** | **`+$5,234.18`** (`WR 85.78%`, `PF 7.26`) | **`+$953.63`** (`+954% ROI`, `PF 3.95`) | **`+$1,428.87`** (`WR 89.31%`, **`PF 11.03`**) |
| **ReyFX-Gardenia8 v2.30** | **`+$4,707.10`** (`WR 84.14%`, `PF 5.73`) | **`+$974.27`** (`+974% ROI`, `PF 4.51`) | **`+$1,450.11`** (`WR 85.43%`, **`PF 9.36`**) |
| **ReyFX-Peony5 v3.20** | **`+$4,469.48`** (`WR 81.84%`, `PF 5.25`) | **`+$676.33`** (`+676% ROI`, `EqDD 16.36%`) | **`+$1,165.00`** (`WR 83.18%`, `PF 6.16`) |
| **ReyFX-Dahlia2 v4.50** | **`+$4,726.36`** (`WR 83.89%`, `PF 4.41`) | **`+$2,532.52`** (`+2,533% ROI`, `PF 7.35`, `EqDD 13.36%`) | **`+$1,202.74`** (`WR 84.09%`, `PF 6.04`) |
| **ReyFX-Saffron8 v1.10** *(BTC 24/7)* | **`+$3,632.43`** *(22m)* / **`+$4,002.11`** *(23.5m)* | **`+$906.87`** (`+907% ROI`, `WR 85.78%`, `EqDD 11.53%`) | **`+$673.14`** (`WR 88.56%`, `PF 4.17`) |

---

## 5. Galeri Grafik Resmi MT5 Strategy Tester (`Build v7.93`)

### A. ReyFX-QueenLily v3.30 (`+$7,390.20` • `WR 84.19%` • `EqDD 0.44%` • `RF 209.12`)
<p align="center">
  <img src="charts/QueenLily_V33_M0.png" alt="QueenLily v3.30 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/QueenLily_V33_M0-mfemae.png" alt="QueenLily MFE MAE" width="405" />
  <img src="charts/QueenLily_V33_M0-hst.png" alt="QueenLily Distribution" width="405" />
</p>

### B. ReyFX-Jasmine8 v1.00 (`+$6,286.12` M0 `PF 8.26` • `#1 Real Ticks +$437.93` `WR 87.23%` • `3.5m PF 11.03`)
<p align="center">
  <img src="charts/Jasmine8_V10_M0.png" alt="Jasmine8 v1.00 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Jasmine8_V10_M0-mfemae.png" alt="Jasmine8 MFE MAE" width="405" />
  <img src="charts/Jasmine8_V10_M0-hst.png" alt="Jasmine8 Distribution" width="405" />
</p>

### C. ReyFX-Gardenia8 v2.30 (`+$5,601.00` M0 • `+$414.54` Real Ticks `PF 6.40` • `WR 83.01%`)
<p align="center">
  <img src="charts/Gardenia8_V23_M0.png" alt="Gardenia8 v2.30 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Gardenia8_V23_M0-mfemae.png" alt="Gardenia8 MFE MAE" width="405" />
  <img src="charts/Gardenia8_V23_M0-hst.png" alt="Gardenia8 Distribution" width="405" />
</p>

### D. ReyFX-Peony5 v3.20 (`+$5,461.35` • `WR 81.51%` • `EqDD 0.42%` • `RF 205.78`)
<p align="center">
  <img src="charts/Peony5_V32_M0.png" alt="Peony5 v3.20 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Peony5_V32_M0-mfemae.png" alt="Peony5 MFE MAE" width="405" />
  <img src="charts/Peony5_V32_M0-hst.png" alt="Peony5 Distribution" width="405" />
</p>

### E. ReyFX-Dahlia2 v4.50 (`+$5,514.59` • `WR 83.48%` • `Weekend BTC WR 91.82%` • `XAU EqDD $19.86 / 0.36%`)
<p align="center">
  <img src="charts/Dahlia2_V45_M0.png" alt="Dahlia2 v4.50 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Dahlia2_V45_M0-mfemae.png" alt="Dahlia2 MFE MAE" width="405" />
  <img src="charts/Dahlia2_V45_M0-hst.png" alt="Dahlia2 Distribution" width="405" />
</p>

### F. ReyFX-Saffron8 v1.10 (`+$3,302.05` @ 0.01 • `WR 87.76%–90.19%` • `Real Ticks PF 4.65`)
<p align="center">
  <img src="charts/Saffron8_V11_M0.png" alt="Saffron8 v1.00 M0 Equity Curve" width="820" />
  <br />
  <img src="charts/Saffron8_V11_M0-mfemae.png" alt="BTC-v5 MFE MAE" width="405" />
  <img src="charts/Saffron8_V11_M0-hst.png" alt="BTC-v5 Distribution" width="405" />
</p>
