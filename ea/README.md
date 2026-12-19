# 📦 Direktori Binary EA Resmi (`ea/`) — Build `v7.92`

Folder ini menyimpan file binary **`.ex5` MetaTrader 5** siap pakai untuk rilis terbaru (**Build `v7.92`** — dilengkapi *Obsidian Bento Quant HUD v3.0* dengan *Embedded HD 24-bit Hero Artwork*, *Auto-Detect Multi-Broker Rollover & US-DST Session*, *Virtual GTC Expiry*, *Stage-0 Instant Physical BEP Shield*, *3-Tier Virtual/Server-Side Peak Lock*, dan *Multi-Currency Normalization* `USD / USC / IDC`).

---

## 1. File Utama (Versi Aktif Terbaru — Unduh Ini!)

| File Binary (`.ex5`) | Versi | Simbol & TF | Arsitektur Mesin | Ukuran | SHA256 Prefix |
| :--- | :---: | :---: | :--- | :---: | :---: |
| [`ReyFX-QianNuyou.ex5`](ReyFX-QianNuyou.ex5) | `v3.30` | `XAUUSD` **H1** | 8-Engine Multi-Horizon (`M1-Furnia .. M8-Alya`) | `259,024 B` | `1297D656` |
| [`ReyFX-Javelin8.ex5`](ReyFX-Javelin8.ex5) | `v1.00` | `XAUUSD` **H1** | 8-Engine Tactical Hybrid (`SEEKER .. SOVEREIGN` • `4×M30 + 4×H1/H4`) | `179,584 B` | `DBB28CD1` |
| [`ReyFX-Griffin8.ex5`](ReyFX-Griffin8.ex5) | `v2.30` | `XAUUSD` **H1** | 8-Engine Breakout (`TALON .. CROWN`) | `254,978 B` | `E08605F7` |
| [`ReyFX-Phantom5.ex5`](ReyFX-Phantom5.ex5) | `v3.20` | `XAUUSD` **H1** | 5-Engine Precision (`WRAITH .. MIRAGE`) | `238,516 B` | `7B8AA698` |
| [`ReyFX-Delta2.ex5`](ReyFX-Delta2.ex5) | `v4.50` | `XAUUSD` **H1** (+ `BTC`) | 5-Engine Gold (`VECTOR .. NEXUS`) + 8-Engine Weekend BTC | `274,564 B` | `A31C8C4E` |
| [`ReyFX-Satoshi8.ex5`](ReyFX-Satoshi8.ex5) | `v1.10` | `BTCUSD` **H1** (24/7) | 8-Engine 24/7 Multi-Macro (`M1-SATOSHI .. M8-GENESIS`) | `233,800 B` | `29ED254A` |

> **Cara Pasang:** Salin file `.ex5` di atas ke folder MetaTrader 5 Anda: `File → Open Data Folder → MQL5 → Experts`, lalu klik kanan `Navigator → Refresh` di MT5 dan tarik EA ke chart **`XAUUSD` (`H1`)** untuk EA Gold atau **`BTCUSD` (`H1`)** untuk `ReyFX-Satoshi8`.

---

## 2. Sub-Folder [`archive/`](archive/) (Riwayat Rilis Versi Sebelumnya)

Sesuai kebijakan transparansi rilis kami, setiap pembaruan versi menyimpan arsip versi sebelumnya di [`ea/archive/`](archive/) (`build7.83`, `build7.84`, `build7.85`, `build7.88`, hingga `build7.89`) agar pengguna dapat membandingkan progres peningkatan performa dari waktu ke waktu.

- Preset rekomendasi (`.set`) untuk **Akun Standard (mulai `$100+` Fixed `0.01` lot)** dan **Akun Cent (`$100+` Dynamic Risk `2.50%`)** tersedia di folder **[`../presets/`](../presets/)**.
- Grafik hasil Strategy Tester terbaru (`Build v7.92`) tersedia di folder **[`../backtest/`](../backtest/)**.
