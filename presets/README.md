# ⚙️ Direktori Preset Opsional (`.set`) — Build `v7.85`

> ✅ **PENTING — TIDAK WAJIB DOWNLOAD `.SET`!**
> Seluruh EA pada **Build `v7.85`** sudah **100% Plug & Play Default sejak awal**. Jika Anda langsung menarik file `.ex5` ke chart **`H1`** dan klik **OK** *tanpa file `.set` sama sekali*:
> - Seluruh **190+ parameter strategi internal** sudah otomatis aktif pada titik optimalnya.
> - Mode default **`Dynamic Risk 2.50%`** otomatis membuka **`0.01 lot`** pada **Akun Standard modal `$100 USD`** (dan baru naik ke `0.02 lot` saat ekuitas mencapai `$160 USD`), serta otomatis menyesuaikan ukuran lot pada **Akun Cent `$100` (`10,000 USC`)**.

File `.set` di folder ini **100% bersifat opsional** sebagai jalan pintas 1 klik di menu **Load (`F7`)** hanya jika Anda ingin mengunci `Fixed Lot 0.01` statis (tanpa compounding) atau langsung mengaktifkan `News Filter = ON`:

---

## 1. Profil A — Akun Standard (`Modal Mulai $100+ USD` • Fixed Lot `0.01`) & Strategy Tester
Karena Max Equity Drawdown `Build v7.85` per EA hanya **`$19.86 – $35.47`** pada `0.01` lot, **1 EA di Akun Standard USD sudah dapat dijalankan mulai modal `$100+ USD`** menggunakan **Fixed Lot `0.01`** tetap:
- [`ReyFX-QianNuyou_STANDARD_001.set`](ReyFX-QianNuyou_STANDARD_001.set)
- [`ReyFX-Griffin8_STANDARD_001.set`](ReyFX-Griffin8_STANDARD_001.set)
- [`ReyFX-Phantom5_STANDARD_001.set`](ReyFX-Phantom5_STANDARD_001.set)
- [`ReyFX-Delta2_STANDARD_001.set`](ReyFX-Delta2_STANDARD_001.set)

## 2. Profil B — Akun Cent (`Modal Mulai $100+` / `10,000 USC` • Dynamic Compounding)
Menggunakan **Dynamic Risk `2.50%` per trade** (compounding otomatis mengikuti pertumbuhan saldo, dengan fallback aman `0.02` lot Cent dan `News Filter = ON`):
- [`ReyFX-QianNuyou_CENT_RISK2P5.set`](ReyFX-QianNuyou_CENT_RISK2P5.set)
- [`ReyFX-Griffin8_CENT_RISK2P5.set`](ReyFX-Griffin8_CENT_RISK2P5.set)
- [`ReyFX-Phantom5_CENT_RISK2P5.set`](ReyFX-Phantom5_CENT_RISK2P5.set)
- [`ReyFX-Delta2_CENT_RISK2P5.set`](ReyFX-Delta2_CENT_RISK2P5.set)

---

### Cara Menggunakan File `.set` di MetaTrader 5
1. Simpan file `.set` ke `File → Open Data Folder → MQL5 → Presets`.
2. Tarik EA ke chart **`XAUUSD` (`H1`)** → buka tab **Inputs** → klik **Load** → pilih file `.set` sesuai jenis akun Anda → klik **OK**.
