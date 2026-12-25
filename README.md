<div align="center">

<img src="logo.png" alt="FREE EA MT5 Logo" width="108" />

# FREE EA MT5 — `mt5.web.id` by ReyFX (`Build v7.94`)

**Free Institutional MetaTrader 5 Expert Advisors for Gold (`XAUUSD`) & Bitcoin (`BTCUSD`)**

[![Portal Resmi](https://img.shields.io/badge/Portal_Utama-mt5.web.id-285cff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mt5.web.id/)
[![Register Akun](https://img.shields.io/badge/Register_Akun-mt5.web.id%2Fregister-22c55e?style=for-the-badge&logo=checkmarx&logoColor=white)](https://mt5.web.id/register)
[![Landing Hub](https://img.shields.io/badge/Release_Hub-robot.mt5.web.id-0f172a?style=for-the-badge&logo=githubpages&logoColor=white)](https://robot.mt5.web.id/)
[![Telegram Bot](https://img.shields.io/badge/Bot_Aktivasi-%40mt5webidbot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/mt5webidbot)

<br />

<img src="og-preview.png" alt="FREE EA MT5 Build v7.94 Preview" width="840" />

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
├── 📦 ea/                          # UNDUH FILE ROBOT (.ex5) DI SINI (Build v7.94 Terbaru)
│   ├── ReyFX-QueenLily.ex5         #   • Flagship #1: 8-Engine Multi-Horizon Gold H1 (v3.30)
│   ├── ReyFX-Orchid8.ex5           #   • BARU: 8-Engine Early-Entry Gold H1 (v1.20)
│   ├── ReyFX-Jasmine8.ex5          #   • Flagship #2: 8-Engine Tactical Hybrid Gold H1 (v1.00)
│   ├── ReyFX-Gardenia8.ex5          #   • Flagship #3: 8-Engine Breakout Gold H1 (v2.30)
│   ├── ReyFX-Peony5.ex5          #   • Flagship #4: 5-Engine Precision Gold H1 (v3.20)
│   ├── ReyFX-Dahlia2.ex5            #   • Flagship #5: 5-Engine Gold H1 + 8-Engine Weekend BTC (v4.50)
│   ├── ReyFX-Saffron8.ex5          #   • Crypto 24/7: 8-Engine Multi-Macro Bitcoin H1 (v1.10)
│   └── archive/                    #   • Arsip transparan versi lama (build7.83, build7.84, build7.85, build7.88, build7.89, build7.93)
│
├── ⚙️ presets/                     # OPSIONAL: PRESET (.set) BANTUAN (EA SUDAH PLUG & PLAY TANPA .SET!)
│   ├── *_STANDARD_001.set          #   • Opsional pengunci Fixed Lot 0.01 (Non-Compounding)
│   └── *_CENT_RISK2P5.set          #   • Opsional Dynamic Risk 2.50% + News Filter ON
│
├── 📊 backtest/                    # BUKTI GRAFIK & LAPORAN 5-SKENARIO STRATEGY TESTER (Build v7.94)
│   ├── README.md                   #   • Perbandingan antar-versi & vs kompetitor
│   ├── backtest_metrics_v794.json  #   • Data metrik Strategy Tester 7 EA (BT-1 & Real Ticks)
│   └── charts/                     #   • Grafik PNG kurva ekuitas, MFE/MAE, & distribusi trade
│
├── 📖 docs/                        # PANDUAN PEMASANGAN & AKTIVASI PEMULA (3 MENIT)
│   └── PANDUAN_INSTALASI_DAN_AKTIVASI.md
│
└── 📜 CHANGELOG.md                 # RIWAYAT LENGKAP PEMBARUAN DARI VERSI AWAL HINGGA v7.94
```

---

## 📦 Katalog Binary Resmi `Build v7.94` (`.ex5`)

> **Apa yang Baru di `Build v7.94`?** EA emas baru **`ReyFX-Orchid8 v1.20`** (8-Engine Early-Entry `M1-Vanda..M8-Vanilla`, Magic `990901..990908`): order dipasang sebelum level breakout dan EA berhenti memasang order saat pasar sepi. Real ticks 42 hari `+$424.90` (`WR 92.99%`), 22 bulan `+$4,809.34` (`WR 87.51%`); di uji real ticks 2024 saat emas lebih tenang hasilnya `-$29.15`, jadi mulai dari akun demo. Enam EA lain mendapat **perbaikan batas rugi harian** tanpa perubahan strategi — unduh ulang `.ex5` lalu pasang ulang EA di chart.

<p align="center">
  <img src="hud-bento-v791.png" alt="Obsidian Bento Quant HUD v3.0 di MetaTrader 5" width="840" />
</p>

| Expert Advisor | Pair & Timeframe | Arsitektur Engine & Proteksi (Plug & Play Default Tanpa `.set`) | Download & Changelog |
| :--- | :---: | :--- | :---: |
| [**ReyFX-QueenLily v3.30**](https://mt5.web.id/ea/queenlily) | `XAUUSD / GOLD` **H1** | 8-Engine Multi-Horizon (`M1-Furnia..M8-Alya`) + Stage-0 BEP + Auto-Session | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-QueenLily.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=queenlily) |
| [**ReyFX-Orchid8 v1.20**](https://mt5.web.id/ea/orchid8) 🆕 | `XAUUSD / GOLD` **H1** | 8-Engine Early-Entry (`M1-Vanda..M8-Vanilla`) + filter pasar sepi + SL `$1.50–$3.50` | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Orchid8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=orchid8) |
| [**ReyFX-Jasmine8 v1.00**](https://mt5.web.id/ea/jasmine8) | `XAUUSD / GOLD` **H1** | 8-Engine Tactical Hybrid (`PETAL..COROLLA` • `4×M30 + 4×H1/H4`) + Stage-0 BEP + Latency Rescue | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Jasmine8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=jasmine8) |
| [**ReyFX-Gardenia8 v2.30**](https://mt5.web.id/ea/gardenia8) | `XAUUSD / GOLD` **H1** | 8-Engine Breakout (`SPROUT..ZENITH`) + Stage-0 BEP + Auto-Session | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Gardenia8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=gardenia8) |
| [**ReyFX-Peony5 v3.20**](https://mt5.web.id/ea/peony5) | `XAUUSD / GOLD` **H1** | 5-Engine Precision (`MIST..AURORA`) + Loss-Zone Guard + Auto-Session | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Peony5.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=peony5) |
| [**ReyFX-Dahlia2 v4.50**](https://mt5.web.id/ea/dahlia2) | `XAUUSD` **H1** + `BTC` | 5-Engine Gold (`ROOT..SEED`) + 8-Engine Weekend BTC (`WR 91.82%`, `PF 4.58`) | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Dahlia2.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=dahlia2) |
| [**ReyFX-Saffron8 v1.10**](https://mt5.web.id/ea/saffron8) | `BTCUSD` **H1** (24/7) | 8-Engine 24/7 Multi-Macro Bitcoin (`M1-CROCUS..M8-HARVEST`, `WR 87.76%–90.19%`) | [`.ex5`](https://github.com/rzalvaero/Free-EA-MT5/raw/main/ea/ReyFX-Saffron8.ex5) · [`Changelog`](https://mt5.web.id/changelog?ea=saffron8) |

---

## 📊 Bukti Backtest Terbaru `Build v7.94` (`156M+` Ticks Gold & `178M+` Ticks Bitcoin)

Detail lengkap 5 skenario (`BT-1` s/d `BT-5`) dan perbandingan terhadap rilis lama (`v7.82`, `v7.84`, `v7.85`) maupun EA kompetitor dapat dilihat di **[`backtest/README.md`](backtest/README.md)** serta simulator interaktif **[mt5.web.id/backtest](https://mt5.web.id/backtest)**. Hasil pengujian historis bervariasi menurut spread, likuiditas, dan eksekusi tiap broker.

### 1. `BT-1`: Out-of-Sample 22 Bulan (`2025.01.01 – 2026.10.31`, `Model=0` Every Tick, Deposit `$1,000`, Fixed `0.01` Lot, Delay `250ms`)
| EA (`Build v7.94`) | Net Profit (ROI `0.01` Lot) | Highlight Rilis | Win Rate | Profit Factor | Max Equity DD | Recovery Factor | SHA256 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **[ReyFX-QueenLily v3.30](https://mt5.web.id/ea/queenlily)** | **`+$7,390.20`** (`+739.02%`) | `+$39.84` ↑ | **`84.19%`** | **`6.96`** | **`$35.34 (0.44%)`** ↓ | **`209.12`** ↑ | `87F6ECBC` |
| **[ReyFX-Jasmine8 v1.00](https://mt5.web.id/ea/jasmine8)** | **`+$6,286.12`** (`+628.61%`) | **`NEW v7.92`** | **`85.47%`** | **`8.26`** | **`$43.50 (0.63%)`** | **`144.51`** | `266D33D6` |
| **[ReyFX-Gardenia8 v2.30](https://mt5.web.id/ea/gardenia8)** | **`+$5,601.00`** (`+560.10%`) | `+$156.99` ↑ | **`83.01%`** | **`6.32`** ↑ | `$35.47 (2.72%)` | `157.91` | `3B4AA73D` |
| **[ReyFX-Dahlia2 v4.50](https://mt5.web.id/ea/dahlia2)** | **`+$5,514.59`** (`+551.46%`) | **`+$384.76` ↑** *(vs v4.40)* | **`83.48%`** ↑ | **`4.82`** | **`$43.92 (2.91%)`** ↓ *(XAU: `0.36%`)* | `125.56` *(XAU: `237.02`)* | `A3594ADF` |
| **[ReyFX-Orchid8 v1.20](https://mt5.web.id/ea/orchid8)** | **`+$4,809.34`** (`+480.93%`) | **`NEW v7.94`** | **`87.51%`** | **`7.98`** | **`$39.21 (0.98%)`** | **`122.66`** | `99EDF376` |
| **[ReyFX-Peony5 v3.20](https://mt5.web.id/ea/peony5)** | **`+$5,461.35`** (`+546.14%`) | `+$110.72` ↑ | **`81.51%`** ↑ | **`6.02`** ↑ | **`$26.54 (0.42%)`** ↓↓ | **`205.78`** ↑↑ | `527560A1` |
| **[ReyFX-Saffron8 v1.10](https://mt5.web.id/ea/saffron8)** | **`+$3,302.05`** (`+330.21%`) *(Stress $100: `+$906.87`)* | **`+117.0%` ↑** *(vs v1.00)* | **`87.76%`** *(M4: `90.19%`)* | **`2.91`** *(M4: `4.65`)* | **`$75.97 (5.58%)`** ↓↓ | **`43.47`** ↑↑ | `4738279A` |

### 2. `BT-2`: Real Ticks Asli Broker Exness — 42 Hari (`2026.11.01 – 2026.12.13`, `Model=4`)
| EA (`Build v7.94`) | Net Profit (ROI) | Highlight | Win Rate | Profit Factor | Max Equity DD | Recovery Factor |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ReyFX-Jasmine8 v1.00** | **`+$437.93`** (`+43.79%`) | **`#1 Real Ticks (Sharpe 200.5)`** | **`87.23%`** | **`7.85`** | `$39.42 (3.57%)` *(BalDD `1.35%`)* | **`11.11`** |
| **ReyFX-Orchid8 v1.20** | **`+$424.90`** (`+42.49%`) | **`NEW v7.94`** | **`92.99%`** | **`13.21`** | `$23.71 (1.70%)` | **`17.92`** |
| **ReyFX-Gardenia8 v2.30** | **`+$414.54`** (`+41.45%`) | **`+40.0%` ↑** | `79.22%` | **`6.40`** | `$28.89 (2.08%)` | **`14.35`** |
| **ReyFX-QueenLily v3.30** | **`+$400.27`** (`+40.03%`) | **`+40.7%` ↑** | **`82.32%`** | **`4.41`** | `$34.80 (3.33%)` | **`11.50`** |
| **ReyFX-Dahlia2 v4.50** | **`+$344.79`** (`+34.48%`) | **`+52.6%` ↑** *(vs v7.84)* | **`84.11%`** | **`5.13`** | **`$14.18 (1.09%)`** ↓↓ | **`24.32`** ↑↑ |
| **ReyFX-Peony5 v3.20** | **`+$277.70`** (`+27.77%`) | **`+35.3%` ↑** | **`79.34%`** | `3.60` | `$23.19 (2.31%)` | **`11.97`** |
| **ReyFX-Saffron8 v1.10** *(BTC Real Ticks)* | **`+$204.96`** (`+20.50%`) | **`+149.5%` ↑ (`Sharpe 147.8`)** | **`90.19%`** ↑ | **`4.65`** ↑↑ | **`$27.44 (2.29%)`** | **`7.47`** ↑ |

### 3. Kurva Ekuitas 22 Bulan (`Model=0` Every Tick — `Build v7.94`)
<p align="center">
  <img src="backtest/charts/QueenLily_V33_M0.png" alt="ReyFX-QueenLily v3.30 Equity Curve" width="415" />
  <img src="backtest/charts/Jasmine8_V10_M0.png" alt="ReyFX-Jasmine8 v1.00 Equity Curve" width="415" />
  <br />
  <img src="backtest/charts/Gardenia8_V23_M0.png" alt="ReyFX-Gardenia8 v2.30 Equity Curve" width="415" />
  <img src="backtest/charts/Peony5_V32_M0.png" alt="ReyFX-Peony5 v3.20 Equity Curve" width="415" />
  <br />
  <img src="backtest/charts/Dahlia2_V45_M0.png" alt="ReyFX-Dahlia2 v4.50 Equity Curve" width="415" />
  <img src="backtest/charts/Saffron8_V11_M0.png" alt="ReyFX-Saffron8 v1.10 Equity Curve" width="415" />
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
