# 📦 Direktori Binary EA Resmi (`ea/`) — Build `v7.97`

Folder ini menyimpan file binary **`.ex5` MetaTrader 5** siap pakai untuk rilis terbaru (**Build `v7.97`** — dilengkapi *Obsidian Bento Quant HUD v3.0* dengan *Embedded HD 24-bit Hero Artwork*, *Auto-Detect Multi-Broker Rollover & US-DST Session*, *Virtual GTC Expiry*, *Stage-0 Instant Physical BEP Shield*, *3-Tier Virtual/Server-Side Peak Lock*, dan *Multi-Currency Normalization* `USD / USC / IDC`).

---

## 1. File Utama (Versi Aktif Terbaru — Unduh Ini!)

| File Binary (`.ex5`) | Versi | Simbol & TF | Arsitektur Mesin | Ukuran | SHA256 Prefix |
| :--- | :---: | :---: | :--- | :---: | :---: |
| [`ReyFX-QueenLily.ex5`](ReyFX-QueenLily.ex5) | `v3.40` | `XAUUSD` **H1** | 8-Engine Multi-Horizon (`M1-Furnia .. M8-Alya`) | `178,276 B` | `74A1D8D8` |
| [`ReyFX-Orchid8.ex5`](ReyFX-Orchid8.ex5) | `v1.20` | `XAUUSD` **H1** | 8-Engine Early-Entry (`M1-Vanda .. M8-Vanilla`) | `178,716 B` | `99EDF376` |
| [`ReyFX-Jasmine8.ex5`](ReyFX-Jasmine8.ex5) | `v1.10` | `XAUUSD` **H1** | 8-Engine Tactical Hybrid (`PETAL .. COROLLA`) | `169,160 B` | `BEE73CE0` |
| [`ReyFX-Gardenia8.ex5`](ReyFX-Gardenia8.ex5) | `v2.40` | `XAUUSD` **H1** | 8-Engine Breakout (`SPROUT .. ZENITH`) | `173,122 B` | `01DC52B4` |
| [`ReyFX-Peony5.ex5`](ReyFX-Peony5.ex5) | `v3.30` | `XAUUSD` **H1** | 5-Engine Precision (`MIST .. AURORA`) | `166,010 B` | `B2173C50` |
| [`ReyFX-Dahlia2.ex5`](ReyFX-Dahlia2.ex5) | `v4.70` | `XAUUSD` **H1** (+ `BTC`) | 5-Engine Gold (`ROOT .. SEED`) + 8-Engine Weekend BTC | `189,118 B` | `C27662EA` |
| [`ReyFX-Saffron8.ex5`](ReyFX-Saffron8.ex5) | `v1.20` | `BTCUSD` **H1** (24/7) | 8-Engine 24/7 Multi-Macro (`M1-CROCUS .. M8-HARVEST`) | `145,768 B` | `AFD03183` |

> **Cara Pasang:** Salin file `.ex5` di atas ke folder MetaTrader 5 Anda: `File → Open Data Folder → MQL5 → Experts`, lalu klik kanan `Navigator → Refresh` di MT5 dan tarik EA ke chart **`XAUUSD` (`H1`)** untuk EA Gold atau **`BTCUSD` (`H1`)** untuk `ReyFX-Saffron8`.

---

## 2. Sub-Folder [`archive/`](archive/) (Riwayat Rilis Versi Sebelumnya)

Sesuai kebijakan transparansi rilis kami, setiap pembaruan versi menyimpan arsip versi sebelumnya di [`ea/archive/`](archive/) (`build7.83`, `build7.84`, `build7.85`, `build7.88`, `build7.89`, `build7.93`, `build7.94`, `build7.95`, hingga `build7.96`) agar pengguna dapat membandingkan progres peningkatan performa dari waktu ke waktu.

- Preset rekomendasi (`.set`) untuk **Akun Standard (mulai `$100+` Fixed `0.01` lot)** dan **Akun Cent (`$100+` Dynamic Risk `2.50%`)** tersedia di folder **[`../presets/`](../presets/)**.
- Grafik hasil Strategy Tester terbaru (`Build v7.97`) tersedia di folder **[`../backtest/`](../backtest/)**.
