<div align="center">

<img src="logo.png" alt="FREE EA MT5 Logo" width="108" />

# FREE EA MT5 — `mt5.web.id` by ReyFX (`Build v7.97`)

**Free Institutional MetaTrader 5 Expert Advisors for Gold (`XAUUSD`) & Bitcoin (`BTCUSD`)**

[![Portal Resmi](https://img.shields.io/badge/Portal_Utama-mt5.web.id-285cff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mt5.web.id/)
[![Register Akun](https://img.shields.io/badge/Register_Akun-mt5.web.id%2Fregister-22c55e?style=for-the-badge&logo=checkmarx&logoColor=white)](https://mt5.web.id/register)
[![Landing Hub](https://img.shields.io/badge/Release_Hub-robot.mt5.web.id-0f172a?style=for-the-badge&logo=githubpages&logoColor=white)](https://robot.mt5.web.id/)
[![Telegram Bot](https://img.shields.io/badge/Bot_Aktivasi-%40mt5webidbot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/mt5webidbot)

<br />

<img src="og-preview.png" alt="FREE EA MT5 Build v7.97 Preview" width="840" />

</div>

---

> [!TIP]
> **100% Gratis untuk Strategy Tester (Backtest), Akun Demo & Akun Live Partner IB!**  
> Unduh langsung binary `.ex5` di folder **[`ea/`](ea/)** atau di **[mt5.web.id/download](https://mt5.web.id/download)** tanpa registrasi untuk Backtest & Demo. Untuk **Akun Real (Cent maupun Standard)**, daftarkan nomor Login MT5 Anda di **[mt5.web.id/register](https://mt5.web.id/register)** dan cek status lisensi real-time di **[mt5.web.id/aktivasi](https://mt5.web.id/aktivasi)** (`0ms OnTick overhead`).

---

## 🗂️ Peta Struktur Folder Repositori (Mudah Dipahami)

Agar Anda tidak bingung mencari file, repositori ini disusun ke dalam **4 folder utama** yang jelas fungsinya:

```text
Free-EA-MT5/
├── 📦 ea/                          # UNDUH FILE ROBOT (.ex5) DI SINI (Build v7.97 Terbaru)
│   ├── ReyFX-QueenLily.ex5         #   • Flagship #1: 8-Engine Multi-Horizon Gold H1 (v3.40)
│   ├── ReyFX-Orchid8.ex5           #   • 8-Engine Early-Entry Gold H1 (v1.20)
│   ├── ReyFX-Jasmine8.ex5          #   • Flagship #2: 8-Engine Tactical Hybrid Gold H1 (v1.10)
│   ├── ReyFX-Gardenia8.ex5          #   • Flagship #3: 8-Engine Breakout Gold H1 (v2.40)
│   ├── ReyFX-Peony5.ex5          #   • Flagship #4: 5-Engine Precision Gold H1 (v3.30)
│   ├── ReyFX-Dahlia2.ex5            #   • Flagship #5: 5-Engine Gold H1 + 8-Engine Weekend BTC (v4.70)
│   ├── ReyFX-Saffron8.ex5          #   • Crypto 24/7: 8-Engine Multi-Macro Bitcoin H1 (v1.20)
│   └── archive/                    #   • Arsip transparan versi lama (build7.83, build7.84, build7.85, build7.88, build7.89, build7.93, build7.94, build7.95, build7.96)
│
├── ⚙️ presets/                     # OPSIONAL: PRESET (.set) BANTUAN (EA SUDAH PLUG & PLAY TANPA .SET!)
│   ├── *_STANDARD_001.set          #   • Opsional pengunci Fixed Lot 0.01 (Non-Compounding)
│   └── *_CENT_RISK2P5.set          #   • Opsional Dynamic Risk 2.50% + News Filter ON
│
├── 📊 backtest/                    # BUKTI GRAFIK & LAPORAN 5-SKENARIO STRATEGY TESTER (Build v7.97)
│   ├── README.md                   #   • Perbandingan antar-versi & vs kompetitor
│   ├── backtest_metrics_v797.json  #   • Data metrik Strategy Tester 7 EA (BT-1 & Real Ticks)
│   └── charts/                     #   • Grafik PNG kurva ekuitas, MFE/MAE, & distribusi trade
│
├── 📖 docs/                        # PANDUAN PEMASANGAN & AKTIVASI PEMULA (3 MENIT)
│   └── PANDUAN_INSTALASI_DAN_AKTIVASI.md
│
└── 📜 CHANGELOG.md                 # RIWAYAT LENGKAP PEMBARUAN DARI VERSI AWAL HINGGA v7.97
```

---

## 📦 Katalog Binary Resmi `Build v7.97` (`.ex5`)

> **Apa yang Baru di `Build v7.97`?** **`Dahlia2 v4.70`**: bagian Bitcoin akhir pekan memakai pengunci profit yang sama dengan Saffron8 v1.20, 22 bulan `+$4,869.25` (`WR 87.30%`), real ticks 42 hari `+$416.75` (`WR 87.36%`). Sebelumnya di `Build v7.96`: **`Saffron8 v1.20`** (Bitcoin 24/7) mendapat pengunci profit baru dan mengungguli v1.10 di lima tahap uji resmi: 22 bulan `+$3,528.00` (`WR 90.18%`), real ticks 42 hari `+$239.03` (`WR 90.26%`). Sebelumnya di `Build v7.95`, lima EA emas naik versi: **`QueenLily v3.40`**, **`Jasmine8 v1.10`**, **`Gardenia8 v2.40`**, **`Peony5 v3.30`**, dan **`Dahlia2`**. Pengunci profit disetel ulang, dan EA berhenti memasang order baru saat pasar emas terlalu sepi. Kelimanya mengungguli versi sebelumnya di lima tahap uji resmi, baik profit maupun win rate. Semua angka backtest di halaman ini juga **diukur ulang dari file `.ex5` yang sekarang dibagikan**, jadi beberapa angka lebih rendah dari yang dulu tertulis. Unduh ulang `.ex5` lalu pasang ulang EA di chart.

<p align="center">
  <img src="hud-bento-v791.png" alt="Obsidian Bento Quant HUD v3.0 di MetaTrader 5" width="840" />
</p>

| Expert Advisor | Pair & Timeframe | Arsitektur Engine & Proteksi (Plug & Play Default Tanpa `.set`) | Download & Changelog |
| :--- | :---: | :--- | :---: |
| [**ReyFX-QueenLily v3.40**](https://mt5.web.id/ea/queenlily) | `XAUUSD / GOLD` **H1** | 8-Engine Multi-Horizon (`M1-Furnia..M8-Alya`) + pengunci profit bertahap + jeda pasar sepi | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-QueenLily.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=queenlily) |
| [**ReyFX-Orchid8 v1.20**](https://mt5.web.id/ea/orchid8) | `XAUUSD / GOLD` **H1** | 8-Engine Early-Entry (`M1-Vanda..M8-Vanilla`) + jeda pasar sepi | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Orchid8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=orchid8) |
| [**ReyFX-Jasmine8 v1.10**](https://mt5.web.id/ea/jasmine8) | `XAUUSD / GOLD` **H1** | 8-Engine Tactical Hybrid (`PETAL..COROLLA` • `4×M30 + 4×H1/H4`) + pengunci profit bertahap + jeda pasar sepi | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Jasmine8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=jasmine8) |
| [**ReyFX-Gardenia8 v2.40**](https://mt5.web.id/ea/gardenia8) | `XAUUSD / GOLD` **H1** | 8-Engine Breakout (`SPROUT..ZENITH`) + pengunci profit bertahap + jeda pasar sepi | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Gardenia8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=gardenia8) |
| [**ReyFX-Peony5 v3.30**](https://mt5.web.id/ea/peony5) | `XAUUSD / GOLD` **H1** | 5-Engine Precision (`MIST..AURORA`) + pengunci profit bertahap + jeda pasar sepi | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Peony5.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=peony5) |
| [**ReyFX-Dahlia2 v4.70**](https://mt5.web.id/ea/dahlia2) | `XAUUSD` **H1** + `BTC` | 5-Engine Gold (`ROOT..SEED`) + 8-Engine Weekend BTC + jeda pasar sepi (emas) | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Dahlia2.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=dahlia2) |
| [**ReyFX-Saffron8 v1.20**](https://mt5.web.id/ea/saffron8) | `BTCUSD` **H1** (24/7) | 8-Engine 24/7 Multi-Macro Bitcoin (`M1-CROCUS..M8-HARVEST`, `WR 90.18%`) | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Saffron8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=saffron8) |

---

## 📊 Bukti Backtest Terbaru `Build v7.97` (`156M+` Ticks Gold & `178M+` Ticks Bitcoin)

Detail lengkap 5 skenario (`BT-1` s/d `BT-5`) dan uji tahun 2024–2025 dapat dilihat di **[`backtest/README.md`](backtest/README.md)** serta simulator interaktif **[mt5.web.id/backtest](https://mt5.web.id/backtest)**. Hasil pengujian historis bervariasi menurut spread, likuiditas, dan eksekusi tiap broker.

### 1. `BT-1`: Out-of-Sample 22 Bulan (`2025.01.01 – 2026.10.31`, `Model=0` Every Tick, Deposit `$1,000`, Fixed `0.01` Lot, Delay `250ms`)
| EA (`Build v7.97`) | Net Profit (ROI `0.01` Lot) | Win Rate | Profit Factor | Max Equity DD | Recovery Factor | SHA256 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **[ReyFX-QueenLily v3.40](https://mt5.web.id/ea/queenlily)** | **`+$6,227.52`** (`+622.8%`) | **`88.22%`** | `9.82` | `$40.06 (1.02%)` | `155.45` | `74A1D8D8` |
| **[ReyFX-Jasmine8 v1.10](https://mt5.web.id/ea/jasmine8)** | **`+$5,321.13`** (`+532.1%`) | **`87.55%`** | `10.50` | `$44.80 (2.86%)` | `118.78` | `BEE73CE0` |
| **[ReyFX-Dahlia2 v4.70](https://mt5.web.id/ea/dahlia2)** | **`+$4,869.25`** (`+486.9%`) | **`87.30%`** | `6.06` | `$45.51 (3.26%)` | `106.99` | `C27662EA` |
| **[ReyFX-Orchid8 v1.20](https://mt5.web.id/ea/orchid8)** | **`+$4,809.34`** (`+480.9%`) | **`87.51%`** | `7.98` | `$39.21 (0.98%)` | `122.66` | `99EDF376` |
| **[ReyFX-Gardenia8 v2.40](https://mt5.web.id/ea/gardenia8)** | **`+$4,683.35`** (`+468.3%`) | **`85.92%`** | `8.28` | `$28.63 (2.18%)` | `163.58` | `01DC52B4` |
| **[ReyFX-Peony5 v3.30](https://mt5.web.id/ea/peony5)** | **`+$4,526.98`** (`+452.7%`) | **`85.47%`** | `7.89` | `$26.95 (1.81%)` | `167.98` | `B2173C50` |
| **[ReyFX-Saffron8 v1.20](https://mt5.web.id/ea/saffron8)** | **`+$3,528.00`** (`+352.8%`) | **`90.18%`** | `3.49` | `$66.16 (3.47%)` | `53.33` | `AFD03183` |

### 2. `BT-2`: Real Ticks Asli Broker Exness — 42 Hari (`2026.11.01 – 2026.12.13`, `Model=4`)
| EA (`Build v7.97`) | Net Profit (ROI) | Win Rate | Profit Factor | Max Equity DD | Recovery Factor |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ReyFX-Orchid8 v1.20** | **`+$424.90`** (`+42.5%`) | **`92.99%`** | `13.21` | `$23.71 (1.70%)` | `17.92` |
| **ReyFX-Dahlia2 v4.70** | **`+$416.75`** (`+41.7%`) | **`87.36%`** | `8.19` | `$15.50 (1.14%)` | `26.89` |
| **ReyFX-Jasmine8 v1.10** | **`+$406.92`** (`+40.7%`) | **`87.61%`** | `9.26` | `$29.60 (2.70%)` | `13.75` |
| **ReyFX-QueenLily v3.40** | **`+$368.82`** (`+36.9%`) | **`87.11%`** | `7.13` | `$15.78 (1.39%)` | `23.37` |
| **ReyFX-Gardenia8 v2.40** | **`+$359.88`** (`+36.0%`) | **`83.24%`** | `6.87` | `$22.84 (1.82%)` | `15.76` |
| **ReyFX-Saffron8 v1.20** | **`+$239.03`** (`+23.9%`) | **`90.26%`** | `5.17` | `$27.48 (2.23%)` | `8.70` |
| **ReyFX-Peony5 v3.30** | **`+$236.67`** (`+23.7%`) | **`81.43%`** | `4.10` | `$13.83 (1.19%)` | `17.11` |

### 3. Kurva Ekuitas 22 Bulan (`Model=0` Every Tick — `Build v7.97`)
<p align="center">
  <img src="backtest/charts/QueenLily_V34_M0.png" alt="ReyFX-QueenLily v3.40 Equity Curve" width="415" />
  <img src="backtest/charts/Jasmine8_V11_M0.png" alt="ReyFX-Jasmine8 v1.10 Equity Curve" width="415" />
  <br />
  <img src="backtest/charts/Gardenia8_V24_M0.png" alt="ReyFX-Gardenia8 v2.40 Equity Curve" width="415" />
  <img src="backtest/charts/Peony5_V33_M0.png" alt="ReyFX-Peony5 v3.30 Equity Curve" width="415" />
  <br />
  <img src="backtest/charts/Dahlia2_V47_M0.png" alt="ReyFX-Dahlia2 v4.70 Equity Curve" width="415" />
  <img src="backtest/charts/Saffron8_V12_M0.png" alt="ReyFX-Saffron8 v1.20 Equity Curve" width="415" />
  <br />
  <img src="backtest/charts/Orchid8_V12_M0.png" alt="ReyFX-Orchid8 v1.20 Equity Curve" width="415" />
</p>

---

## 🚀 Panduan Cepat Registrasi & Aktivasi Akun Live (1 Tahun)

Panduan lengkap langkah-demi-langkah tersedia di **[`docs/PANDUAN_INSTALASI_DAN_AKTIVASI.md`](docs/PANDUAN_INSTALASI_DAN_AKTIVASI.md)** atau **[mt5.web.id/panduan](https://mt5.web.id/panduan)**:
1. **Buka Akun Broker Partner IB (Akun Standard maupun Akun Cent mulai `$100 USD`, atau Pilih [Paket Sewa Non-IB](https://mt5.web.id/plans)):**
   - ⭐ **JustMarkets Partner IB (Partner Utama):** https://one.justmarkets.link/a/tsany60an1/ *(Kode IB: `tsany60an1`)*
   - 🔵 **Versus Trade Partner IB:** https://one.versustrade.link/links/go/101875?pid=229458 *(Kode IB / Partner ID: `229458`)*
   - 🟢 **Exness Partner IB:** https://one.exnessonelink.com/a/px5bl8qtc6 *(Kode IB: `px5bl8qtc6`)*
   - 🔄 **Sudah Punya Akun Broker? (Cara Pindah IB Tanpa KTP Baru):** Lihat panduan langkah demi langkah resmi untuk JustMarkets, Versus Trade, dan Exness di **[mt5.web.id/register#panduan-pindah-ib](https://mt5.web.id/register#panduan-pindah-ib)**.
2. **Register Nomor Login MT5:** Daftarkan di **[mt5.web.id/register](https://mt5.web.id/register)** atau via Bot Telegram **[@mt5webidbot](https://t.me/mt5webidbot)**.
3. **Tambahkan `https://mt5.web.id` di Allow WebRequest MT5** (*Tools → Options → Expert Advisors*), lalu tarik EA pilihan Anda ke chart Gold Timeframe **`H1`**.

---

## 🔗 Navigasi Ekosistem Resmi
- **Beranda Portal:** [https://mt5.web.id/](https://mt5.web.id/) · **Release Hub:** [https://robot.mt5.web.id/](https://robot.mt5.web.id/)
- **Download Binary `.ex5`:** [https://mt5.web.id/download](https://mt5.web.id/download) · **Backtest & Simulator:** [https://mt5.web.id/backtest](https://mt5.web.id/backtest) · **Changelog EA:** [https://mt5.web.id/changelog](https://mt5.web.id/changelog)
- **Register Akun:** [https://mt5.web.id/register](https://mt5.web.id/register) · **Cek Aktivasi:** [https://mt5.web.id/aktivasi](https://mt5.web.id/aktivasi)
- **Channel Telegram:** [`@eafreemt5`](https://t.me/eafreemt5) · **Bot Aktivasi:** [`@mt5webidbot`](https://t.me/mt5webidbot) · **Admin:** [`@xrey26`](https://t.me/xrey26)

---

## ⚠️ Disclaimer
Trading CFD emas, forex, dan kripto memiliki risiko tinggi. Hasil pengujian historis tidak menjamin kinerja di masa depan. Gunakan manajemen risiko konservatif (`Akun Cent $100+` atau `Risk 2.5%` / fallback `Lot 0.02`).
