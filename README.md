# ReyFX Quant Suite — Automated MT5 Expert Advisors

> **Landing Page EA:** [https://robot.mt5.web.id/](https://robot.mt5.web.id/)  
> **Portal Aktivasi Lisensi Live:** [https://mt5.web.id/](https://mt5.web.id/)
> **Platform:** MetaTrader 5 (MT5) — Multi-Broker Auto-Detect (`XAU` / `GOLD` & `BTC`)  
> **Status Rilis:** Pre-Launch (File `.ex5` akan dibuka setelah sistem aktivasi database & referral selesai)

---

## 1. Suite Overview

| EA Binary | Target Pair & TF | Architecture | Magic Range | Default Risk |
|---|---|---|---|---|
| **ReyFX-Griffin8** (`v1.00`) | `XAUUSD` / `GOLD` **H1** | 8-Engine Independent Breakout (`PINWHEEL..MAGELLANIC`, M15–H4) | `990201..990208` | `2.5%` |
| **ReyFX-Delta2** (`v3.1`) | `XAUUSD` **H1** (+ optional `BTC`) | Dual-Engine Pivot Front-Run + ZoneGuard + Tighten-Only Refresh | `211201..211205`, `111202` | `2.5%` |
| **ReyFX-Phantom5** (`v3.1`) | `XAUUSD` **H1** | 5-Module Pivot Front-Run + ZoneGuard + Tighten-Only Refresh | `990101..990105` | `2.5%` |
| **ReyFX-BTC-v5** (`v5.03`) | `BTCUSD` **M15** | Sniper Trend Pullback (`H1 EMA20` + `H4/D1` Align) + Anti-Slippage | `778900` | `0.02` Fixed |

---

## 2. Verified Strategy Tester Benchmarks

**XAUUSD / XAUUSDm H1 (`2026.01.01 – 2026.12.01`, Deposit `$100,000 USD`, `Risk 5%`, `MaxLot 200`, `Model=1`):**

| EA | Net Profit | Trades | Win Rate | Profit Factor | Bal DD Max | Eq DD Max | Sharpe |
|---|---:|---:|---:|---:|---:|---:|---:|
| **ReyFX-Griffin8 v1.00** | **`+$1,550,868.20`** | `3,457` | `92.13%` | `15.25` | `0.20%` | `15.19%` | `25.16` |
| **ReyFX-Phantom5 v3.1** | **`+$792,106.80`** | `1,589` | `92.76%` | `18.22` | `0.22%` | `9.68%` | `27.88` |
| **ReyFX-Delta2 v3.1** | **`+$790,260.40`** | `1,560` | `92.88%` | `18.80` | `0.22%` | `9.69%` | `28.04` |

**BTCUSD / BTCUSDm M15 (`1Y Real Ticks`, `Lot 0.02 Fixed`):**
- **ReyFX-BTC-v5 v5.03:** `+105.10%` (`+4.73M IDC`) | `PF 3.26` | `EqDD 21.08%`.

---

## 3. Cara Aktivasi & Penggunaan

1. **Daftar Akun Broker via Referral Resmi (Pilih Salah Satu):**
   - **Exness:** https://one.exnessonelink.com/a/px5bl8qtc6
   - **JustMarkets:** https://one.justmarkets.link/a/tsany60an1/
2. **Download & Uji Backtest:** File `.ex5` & preset `.set` akan segera tersedia setelah sistem aktivasi online aktif. Strategy Tester dapat langsung dijalankan tanpa aktivasi.
3. **Aktivasi Lisensi Akun Live (1 Tahun):** Daftarkan ID Login MT5 Anda melalui portal **[https://mt5.web.id/#activate](https://mt5.web.id/#activate)** atau Bot Telegram **[@mt5webidbot](https://t.me/mt5webidbot)** (`/daftar <ID_MT5> <Nama> all`). Setelah di-approve Admin **[@xrey26](https://t.me/xrey26)**, Anda akan menerima `License Key` (`RFX-...`) yang bisa langsung ditempel ke `InpLicenseKey` di MT5 (atau aktifkan `Allow WebRequest` ke `https://mt5.web.id`). *(Strategy Tester & Akun Demo bebas tanpa aktivasi.)*
4. **Tarik ke Chart:**
   - `ReyFX-Griffin8`, `ReyFX-Delta2`, `ReyFX-Phantom5` → Chart **H1** (`XAUUSD` / `GOLD`)
   - `ReyFX-BTC-v5` → Chart **M15** (`BTCUSD`) + load `ReyFX-BTC-v5_BEST.set`

---

## Disclaimer
Trading forex, emas, dan kripto memiliki risiko tinggi. Hasil backtest historis tidak menjamin profit masa depan. Gunakan manajemen risiko yang bijak (`Risk 2.5%` atau `Lot 0.02` saat menjalankan beberapa EA sekaligus).
