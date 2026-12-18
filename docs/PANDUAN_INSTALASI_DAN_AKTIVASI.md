# 📖 Panduan Cepat Instalasi, Multi-Broker & Aktivasi Lisensi (`Build v7.85`)

Panduan ini dirancang agar pengguna baru sekalipun dapat memasang dan menjalankan Expert Advisor **FREE EA MT5 (`mt5.web.id` by ReyFX)** di **Akun Standard maupun Akun Cent** dalam waktu kurang dari 3 menit.

---

## 1. Pahami Struktur Folder Repositori Ini
- **[`ea/`](../ea/)** → Tempat mengunduh file robot **`.ex5`** terbaru (`Build v7.85`) — **sudah Plug & Play Default tanpa perlu `.set`!**
- **[`presets/`](../presets/)** → *(Opsional)* Preset bantuan `.set` jika ingin mengunci `Fixed Lot 0.01` non-compounding atau mengaktifkan `News Filter` dalam 1 klik.
- **[`backtest/`](../backtest/)** → Bukti grafik kurva ekuitas & tabel perbandingan hasil uji Strategy Tester `Build v7.85` vs versi sebelumnya dan EA kompetitor.
- **[`CHANGELOG.md`](../CHANGELOG.md)** & **[mt5.web.id/changelog](https://mt5.web.id/changelog)** → Timeline riwayat pembaruan tiap EA dari versi awal hingga `Build v7.85`.

---

## 2. Langkah Pemasangan di MetaTrader 5 (PC / Laptop / VPS)

### Langkah A — Masukkan File `.ex5` ke MT5
1. Unduh EA pilihan Anda dari folder **[`ea/`](../ea/)** (`ReyFX-QianNuyou.ex5`, `ReyFX-Griffin8.ex5`, `ReyFX-Phantom5.ex5`, atau `ReyFX-Delta2.ex5`).
2. Buka aplikasi **MetaTrader 5** → klik menu **File** (pojok kiri atas) → klik **Open Data Folder**.
3. Masuk ke folder **`MQL5`** → **`Experts`**, lalu tempel (*Paste*) file `.ex5` di sana.
4. Kembali ke MT5, buka panel **Navigator (`Ctrl+N`)**, klik kanan pada **Expert Advisors** → pilih **Refresh**.

### Langkah B — Izinkan `WebRequest` (Khusus Akun Live / Real)
> *Catatan: Untuk **Strategy Tester (Backtest)** dan **Akun Demo**, EA langsung berjalan **100% GRATIS** tanpa perlu langkah ini!*

Untuk **Akun Real (Akun Standard maupun Akun Cent)**:
1. Buka akun trading melalui **Partner IB Utama JustMarkets** (https://one.justmarkets.link/a/tsany60an1/) atau Partner IB Exness (https://one.exnessonelink.com/a/px5bl8qtc6).
2. Pastikan nomor Login MT5 Anda sudah didaftarkan & berstatus **`ACTIVE`** di **[mt5.web.id/register](https://mt5.web.id/register)** atau via Bot Telegram **[@mt5webidbot](https://t.me/mt5webidbot)** *(cek status kapan saja di **[mt5.web.id/aktivasi](https://mt5.web.id/aktivasi)**)*.
3. Di MetaTrader 5, klik menu **Tools → Options → tab Expert Advisors**.
4. Centang:
   - ✅ **Allow algorithmic trading**
   - ✅ **Allow WebRequest for listed URL**
5. Tambahkan URL resmi berikut ke daftar:
   ```text
   https://mt5.web.id
   ```
6. Klik **OK**. *(Verifikasi lisensi hanya berjalan **1 kali** saat `OnInit()`, sehingga beban CPU saat trading `OnTick()` adalah **`0ms`**).*

### Langkah C — Tarik EA ke Chart `H1`
1. Buka chart Emas di broker Anda (`XAUUSD`, `XAUUSD.c`, `XAUUSDm`, atau `GOLD`) — EA sudah dilengkapi **Auto-Detect Symbol, Digit (`2` / `3` desimal), & Mata Uang (`USD`, `USC`, `IDC`)**.
2. **Wajib ubah Timeframe chart ke `H1` (1 Hour)**. **Tidak perlu load file `.set`** karena pengaturan default (`Dynamic Risk 2.50%`) sudah otomatis membuka `0.01 lot` pada Akun Standard `$100 USD` maupun menyesuaikan lot otomatis pada Akun Cent `$100`.
3. Pastikan tombol **Algo Trading** di toolbar atas MT5 berwarna **Hijau**, lalu tarik EA pilihan Anda ke chart `H1` dan langsung klik **OK**.

---

## 3. Keunggulan Baru `Build v7.85`: Auto-Detect Multi-Broker Rollover Session
Setiap broker memiliki zona waktu server yang berbeda (misal **JustMarkets** memakai `GMT+2` Winter / `GMT+3` Summer mengikuti US-DST, sedangkan **Exness** memakai `UTC+0` tetap).

Mulai **Build `v7.85`**, keempat EA Gold mendeteksi zona waktu server broker & jadwal US Daylight Saving Time secara **otomatis (`Auto-Session`)**:
- Mengaktifkan **Rollover Shield** tepat hanya pada jendela penutupan pasar harian emas (`04:50 – 06:02 WIB` Winter / `03:50 – 05:02 WIB` Summer), melindungi akun dari lonjakan spread dini hari tanpa pernah membatalkan order di jam pasar aktif.
- Menolak penempatan pending order baru saat pasar akhir pekan tutup (Sabtu–Minggu).
