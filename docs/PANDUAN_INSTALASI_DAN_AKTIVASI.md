# 📖 Panduan Cepat Instalasi, Multi-Broker, Pindah IB & Aktivasi Lisensi (`Build v7.97`)

Panduan ini dirancang agar pengguna baru sekalipun dapat memasang dan menjalankan Expert Advisor **FREE EA MT5 (`mt5.web.id` by ReyFX)** di **Akun Standard maupun Akun Cent** dalam waktu kurang dari 3 menit.

---

## 1. Pahami Struktur Folder Repositori Ini
- **[`ea/`](../ea/)** → Tempat mengunduh file robot **`.ex5`** terbaru (`Build v7.97` — **7 EA Champion + Obsidian Bento Quant HUD v3.0**, sudah **Plug & Play Default tanpa perlu `.set`!**).
- **[`presets/`](../presets/)** → *(Opsional)* Preset bantuan `.set` jika ingin mengunci `Fixed Lot 0.01` statis atau mengaktifkan `News Filter` dalam 1 klik.
- **[`backtest/`](../backtest/)** → Bukti grafik kurva ekuitas & tabel perbandingan hasil uji Strategy Tester 5-skenario resmi (`156M+` ticks Gold & `178M+` ticks Bitcoin).
- **[`CHANGELOG.md`](../CHANGELOG.md)** & **[mt5.web.id/changelog](https://mt5.web.id/changelog)** → Timeline riwayat pembaruan tiap EA dari versi awal hingga `Build v7.97`.

---

## 2. Langkah Pemasangan di MetaTrader 5 (PC / Laptop / VPS)

### Langkah A — Masukkan File `.ex5` ke MT5
1. Unduh EA pilihan Anda dari folder **[`ea/`](../ea/)** (`ReyFX-QueenLily.ex5`, `ReyFX-Orchid8.ex5`, `ReyFX-Jasmine8.ex5`, `ReyFX-Gardenia8.ex5`, `ReyFX-Peony5.ex5`, `ReyFX-Dahlia2.ex5`, atau `ReyFX-Saffron8.ex5`).
2. Buka aplikasi **MetaTrader 5** → klik menu **File** (pojok kiri atas) → klik **Open Data Folder**.
3. Masuk ke folder **`MQL5`** → **`Experts`**, lalu tempel (*Paste*) file `.ex5` di sana.
4. Kembali ke MT5, buka panel **Navigator (`Ctrl+N`)**, klik kanan pada **Expert Advisors** → pilih **Refresh**.

### Langkah B — Buka Akun Partner IB (atau Pindah IB) & Izinkan `WebRequest`
> *Catatan: Untuk **Strategy Tester (Backtest)** dan **Akun Demo**, EA langsung berjalan **100% GRATIS** tanpa perlu langkah ini!*

Untuk **Akun Real (Akun Standard maupun Akun Cent mulai `$100 USD`)**:
1. Buka akun trading melalui salah satu link **Partner IB Resmi** kami:
   - ⭐ **JustMarkets (Partner IB Utama):** https://one.justmarkets.link/a/tsany60an1/ *(Kode IB: `tsany60an1`)*
   - 🔵 **Versus Trade Partner IB:** https://one.versustrade.link/links/go/101875?pid=229458 *(Kode IB / Partner ID: `229458`)*
   - 🟢 **Exness Partner IB:** https://one.exnessonelink.com/a/px5bl8qtc6 *(Kode IB: `px5bl8qtc6`)*
2. **Sudah Punya Akun di Broker Tersebut? (Cara Resmi Pindah IB Tanpa KTP Baru):**
   - **JustMarkets (`tsany60an1`):** Login ke Personal Area (`justmarkets.com`) → **Support Hub / Profile → Partner Change** → isi New Partner Code `tsany60an1` + alasan *Automated Trading / Education* → konfirmasi kode 2FA → setelah status **Completed**, **buka Akun Trading MT5 baru**.
   - **Versus Trade (`229458`):** Login ke Client Area (`versus.trade`) → buka **Live Chat 24/7** di pojok bawah dashboard (atau email `support@versus.trade`) → minta akun Anda ditautkan ke **Partner ID / Kode IB `229458`** → setelah dikonfirmasi CS (≤ 24 jam), **buka Akun Trading MT5 baru**.
   - **Exness (`px5bl8qtc6`):** Login ke Exness Personal Area → buka **Live Chat** & ketik `Change partner` → klik tautan **Partner Change Form** dari bot → masukkan kode `px5bl8qtc6` + OTP → setelah email persetujuan (1–3 hari kerja), **wajib buka Akun Trading MT5 baru**.
3. Daftarkan nomor Login MT5 baru Anda hingga berstatus **`ACTIVE`** di **[mt5.web.id/register](https://mt5.web.id/register)** atau via Bot Telegram **[@mt5webidbot](https://t.me/mt5webidbot)** *(cek status kapan saja di **[mt5.web.id/aktivasi](https://mt5.web.id/aktivasi)**)*.
4. Di MetaTrader 5, klik menu **Tools → Options → tab Expert Advisors**, centang **Allow algorithmic trading** & **Allow WebRequest for listed URL**, lalu tambahkan:
   ```text
   https://mt5.web.id
   ```
5. Klik **OK**. *(Verifikasi lisensi hanya berjalan **1 kali** saat `OnInit()`, sehingga beban CPU saat trading `OnTick()` adalah **`0ms`**).*

### Langkah C — Tarik EA ke Chart `H1`
1. Buka chart Emas (`XAUUSD`, `XAUUSD.c`, `XAUUSDm`, `XAUUSD.s`, `GOLD`) atau Bitcoin (`BTCUSD`, `BTCUSDm`, `BTCUSD.s`, `BTCUSDT` untuk `ReyFX-Saffron8`) — EA dilengkapi **Auto-Detect Symbol, Digit (`2`/`3`/`4`), Mata Uang (`USD`/`USC`/`IDC`), & Virtual GTC Expiry**.
2. **Wajib ubah Timeframe chart ke `H1` (1 Hour)**. **Tidak perlu load file `.set`** karena pengaturan default (`Dynamic Risk 2.50%`) sudah otomatis membuka `0.01 lot` pada Akun Standard `$100 USD` maupun menyesuaikan lot otomatis pada Akun Cent `$100`.
3. Pastikan tombol **Algo Trading** berwarna **Hijau**, tarik EA ke chart `H1`, dan klik **OK** — panel **Obsidian Bento Quant HUD v3.0** akan langsung tampil lengkap dengan status per-engine real-time!
