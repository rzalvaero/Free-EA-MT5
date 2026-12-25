# 📊 Laporan Backtest — FREE EA MT5 (`Build v7.96`)

Semua angka di halaman ini **diukur ulang pada 26 Des 2026 dari file `.ex5` yang sekarang dibagikan** di folder [`ea/`](../ea/). Pengujian memakai MetaTrader 5 Strategy Tester dengan data Exness (`XAUUSDm` dan `BTCUSDm`, chart `H1`, leverage `1:3000`).

> ⚠️ Backtest menunjukkan masa lalu, bukan janji hasil. Spread, slippage, dan koneksi broker Anda bisa berbeda. Mulai dari akun demo atau akun cent.

## 1. Lima tahap uji (lot `0.01`)

| Tahap | Periode | Cara uji | Modal |
| :--- | :--- | :--- | :---: |
| `BT-1` | Januari 2025 – Oktober 2026 (22 bulan) | Every Tick, jeda eksekusi 250 ms | `$1,000` |
| `BT-2` | 1 November – 13 Desember 2026 (42 hari) | Real Ticks broker, jeda 250 ms | `$1,000` |
| `BT-3` | Sama dengan `BT-1` | 1 Minute OHLC, jeda 250 ms | `$1,000` |
| `BT-4` | September – November 2026 | Every Tick, **jeda acak**, rata-rata 3 sampai 6 kali uji | `$100` |
| `BT-5` | 1 September – 13 Desember 2026 | Every Tick, jeda 250 ms | `$1,000` |

| EA | `BT-1` | `BT-2` | `BT-3` | `BT-4` | `BT-5` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **QueenLily v3.40** | `+$6,227.52` • WR `88.2%` | `+$368.82` • WR `87.1%` | `+$5,983.27` • WR `88.6%` | `+$846` • WR `73.5%` | `+$1,390.44` • WR `89.8%` |
| **Orchid8 v1.20** | `+$4,809.34` • WR `87.5%` | `+$424.90` • WR `93.0%` | `+$4,974.57` • WR `88.0%` | `+$903` • WR `83.7%` | `+$1,298.43` • WR `91.7%` |
| **Jasmine8 v1.10** | `+$5,321.13` • WR `87.5%` | `+$406.92` • WR `87.6%` | `+$5,190.33` • WR `87.9%` | `+$882` • WR `72.6%` | `+$1,380.70` • WR `92.5%` |
| **Gardenia8 v2.40** | `+$4,683.35` • WR `85.9%` | `+$359.88` • WR `83.2%` | `+$4,851.72` • WR `86.4%` | `+$850` • WR `75.5%` | `+$1,301.33` • WR `87.8%` |
| **Peony5 v3.30** | `+$4,526.98` • WR `85.5%` | `+$236.67` • WR `81.4%` | `+$4,433.51` • WR `85.9%` | `+$614` • WR `74.9%` | `+$1,022.80` • WR `86.4%` |
| **Dahlia2 v4.60** | `+$4,710.23` • WR `86.1%` | `+$304.61` • WR `85.4%` | `+$4,912.29` • WR `86.6%` | `+$687` • WR `78.7%` | `+$1,058.57` • WR `86.9%` |
| **Saffron8 v1.20** | `+$3,528.00` • WR `90.2%` | `+$239.03` • WR `90.3%` | `+$3,791.57` • WR `90.7%` | `+$735` • WR `87.4%` | `+$899.99` • WR `90.3%` |

## 2. Rincian `BT-1` (22 bulan)

| EA | Net Profit | Win Rate | Profit Factor | Max Equity DD | Recovery Factor | Transaksi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **QueenLily v3.40** | `+$6,227.52` | `88.22%` | `9.82` | `$40.06 (1.02%)` | `155.45` | `2,955` |
| **Orchid8 v1.20** | `+$4,809.34` | `87.51%` | `7.98` | `$39.21 (0.98%)` | `122.66` | `2,194` |
| **Jasmine8 v1.10** | `+$5,321.13` | `87.55%` | `10.50` | `$44.80 (2.86%)` | `118.78` | `2,216` |
| **Gardenia8 v2.40** | `+$4,683.35` | `85.92%` | `8.28` | `$28.63 (2.18%)` | `163.58` | `2,273` |
| **Peony5 v3.30** | `+$4,526.98` | `85.47%` | `7.89` | `$26.95 (1.81%)` | `167.98` | `2,236` |
| **Dahlia2 v4.60** | `+$4,710.23` | `86.14%` | `5.52` | `$49.32 (3.36%)` | `95.50` | `3,464` |
| **Saffron8 v1.20** | `+$3,528.00` | `90.18%` | `3.49` | `$66.16 (3.47%)` | `53.33` | `6,051` |

## 3. Uji tahun lain dengan Real Ticks (lot `0.01`, modal `$1,000`)

Tahun 2024 emas jauh lebih tenang daripada 2025–2026. Uji ini menunjukkan sisi lemah EA breakout: hasilnya jauh lebih kecil atau rugi saat pasar sepi.

| EA | Tahun 2025 | Tahun 2024 |
| :--- | :---: | :---: |
| **QueenLily v3.40** | `+$352.49` • WR `83.0%` • DD `2.4%` | `+$8.02` • WR `74.5%` • DD `4.1%` |
| **Orchid8 v1.20** | `+$467.39` • WR `80.5%` • DD `4.2%` | `-$29.15` • WR `75.9%` • DD `10.6%` |
| **Jasmine8 v1.10** | `+$373.74` • WR `82.4%` • DD `3.2%` | `-$13.02` • WR `72.9%` • DD `11.8%` |
| **Gardenia8 v2.40** | `+$217.24` • WR `79.8%` • DD `5.6%` | `-$29.10` • WR `77.8%` • DD `5.7%` |
| **Peony5 v3.30** | `+$188.51` • WR `80.5%` • DD `2.3%` | `+$30.48` • WR `81.2%` • DD `2.4%` |
| **Dahlia2 v4.60** | `+$254.72` • WR `79.5%` • DD `10.1%` | `-$93.69` • WR `72.5%` • DD `12.3%` |
| **Saffron8 v1.20** (Bitcoin) | `+$501.89` • WR `85.1%` • DD `20.2%` | `+$146.14` • WR `76.4%` • DD `12.6%` |

## 4. Grafik Strategy Tester (`BT-1`)

### QueenLily v3.40
<p align="center">
  <img src="charts/QueenLily_V34_M0.png" alt="Kurva balance QueenLily v3.40" width="820" />
  <br />
  <img src="charts/QueenLily_V34_M0-mfemae.png" alt="MFE MAE QueenLily" width="405" />
  <img src="charts/QueenLily_V34_M0-hst.png" alt="Distribusi QueenLily" width="405" />
</p>

### Orchid8 v1.20
<p align="center">
  <img src="charts/Orchid8_V12_M0.png" alt="Kurva balance Orchid8 v1.20" width="820" />
  <br />
  <img src="charts/Orchid8_V12_M0-mfemae.png" alt="MFE MAE Orchid8" width="405" />
  <img src="charts/Orchid8_V12_M0-hst.png" alt="Distribusi Orchid8" width="405" />
</p>

### Jasmine8 v1.10
<p align="center">
  <img src="charts/Jasmine8_V11_M0.png" alt="Kurva balance Jasmine8 v1.10" width="820" />
  <br />
  <img src="charts/Jasmine8_V11_M0-mfemae.png" alt="MFE MAE Jasmine8" width="405" />
  <img src="charts/Jasmine8_V11_M0-hst.png" alt="Distribusi Jasmine8" width="405" />
</p>

### Gardenia8 v2.40
<p align="center">
  <img src="charts/Gardenia8_V24_M0.png" alt="Kurva balance Gardenia8 v2.40" width="820" />
  <br />
  <img src="charts/Gardenia8_V24_M0-mfemae.png" alt="MFE MAE Gardenia8" width="405" />
  <img src="charts/Gardenia8_V24_M0-hst.png" alt="Distribusi Gardenia8" width="405" />
</p>

### Peony5 v3.30
<p align="center">
  <img src="charts/Peony5_V33_M0.png" alt="Kurva balance Peony5 v3.30" width="820" />
  <br />
  <img src="charts/Peony5_V33_M0-mfemae.png" alt="MFE MAE Peony5" width="405" />
  <img src="charts/Peony5_V33_M0-hst.png" alt="Distribusi Peony5" width="405" />
</p>

### Dahlia2 v4.60
<p align="center">
  <img src="charts/Dahlia2_V46_M0.png" alt="Kurva balance Dahlia2 v4.60" width="820" />
  <br />
  <img src="charts/Dahlia2_V46_M0-mfemae.png" alt="MFE MAE Dahlia2" width="405" />
  <img src="charts/Dahlia2_V46_M0-hst.png" alt="Distribusi Dahlia2" width="405" />
</p>

### Saffron8 v1.20
<p align="center">
  <img src="charts/Saffron8_V12_M0.png" alt="Kurva balance Saffron8 v1.20" width="820" />
  <br />
  <img src="charts/Saffron8_V12_M0-mfemae.png" alt="MFE MAE Saffron8" width="405" />
  <img src="charts/Saffron8_V12_M0-hst.png" alt="Distribusi Saffron8" width="405" />
</p>

Data mentah: [`backtest_metrics_v796.json`](backtest_metrics_v796.json). Simulator risiko: [mt5.web.id/backtest](https://mt5.web.id/backtest).
