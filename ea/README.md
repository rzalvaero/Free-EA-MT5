# 📦 Direktori Binary EA Resmi (`ea/`) — Build `v7.89`

Folder ini menyimpan file binary **`.ex5` MetaTrader 5** siap pakai untuk rilis terbaru (**Build `v7.89`** — dilengkapi *Auto-Detect Multi-Broker Rollover & US-DST Session*, *Stage-0 Instant Physical BEP Shield*, *3-Tier Virtual/Server-Side Peak Lock*, dan *Multi-Currency Normalization* `USD / USC / IDC`).

---

## 1. File Utama (Versi Aktif Terbaru — Unduh Ini!)

| File Binary (`.ex5`) | Versi | Simbol & TF | Arsitektur Mesin | Ukuran | SHA256 Prefix |
| :--- | :---: | :---: | :--- | :---: | :---: |
| [`ReyFX-QianNuyou.ex5`](ReyFX-QianNuyou.ex5) | `v3.30` | `XAUUSD` **H1** | 8-Engine Multi-Horizon (`M1-Furnia .. M8-Alya`) | `111,766 B` | `6ED1F270` |
| [`ReyFX-Griffin8.ex5`](ReyFX-Griffin8.ex5) | `v2.30` | `XAUUSD` **H1** | 8-Engine Breakout (`TALON .. CROWN`) | `109,590 B` | `8DDC8049` |
| [`ReyFX-Phantom5.ex5`](ReyFX-Phantom5.ex5) | `v3.20` | `XAUUSD` **H1** | 5-Engine Precision (`WRAITH .. MIRAGE`) | `106,610 B` | `7F3345EC` |
| [`ReyFX-Delta2.ex5`](ReyFX-Delta2.ex5) | `v4.40` | `XAUUSD` **H1** (+ `BTC`) | 5-Engine Gold (`VECTOR .. NEXUS`) + 8-Engine Weekend BTC | `122,310 B` | `6D813969` |
| [`ReyFX-Satoshi8.ex5`](ReyFX-Satoshi8.ex5) | `v5.10` | `BTCUSD` **H1** (24/7) | 8-Engine 24/7 Multi-Macro (`M1-SATOSHI .. M8-GENESIS`) | `83,896 B` | `5CC21C79` |

> **Cara Pasang:** Salin file `.ex5` di atas ke folder MetaTrader 5 Anda: `File → Open Data Folder → MQL5 → Experts`, lalu klik kanan `Navigator → Refresh` di MT5 dan tarik EA ke chart **`XAUUSD` (`H1`)** untuk EA Gold atau **`BTCUSD` (`H1`)** untuk `ReyFX-BTC-v5`.

---

## 2. Sub-Folder [`archive/`](archive/) (Riwayat Rilis Versi Sebelumnya)

Sesuai kebijakan transparansi rilis kami, setiap pembaruan versi **tidak pernah menghapus versi lama**. Salinan binary dari build terdahulu (`build7.83`, `build7.84`, `build7.85`, hingga `build7.88`) diarsipkan lengkap di [`ea/archive/`](archive/) agar pengguna dapat membandingkan progres peningkatan performa dari waktu ke waktu.

- Preset rekomendasi (`.set`) untuk **Akun Standard (mulai `$100+` Fixed `0.01` lot)** dan **Akun Cent (`$100+` Dynamic Risk `2.50%`)** tersedia di folder **[`../presets/`](../presets/)**.
- Grafik hasil Strategy Tester terbaru (`Build v7.89`) tersedia di folder **[`../backtest/`](../backtest/)**.
