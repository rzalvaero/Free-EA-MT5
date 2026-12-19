# ⚙️ Direktori Preset Opsional (`.set`) — Build `v7.92`

> ✅ **PENTING — TIDAK WAJIB DOWNLOAD `.SET`!**
> Seluruh 6 EA pada **Build `v7.92`** sudah dikonfigurasi **Plug & Play Default sejak awal**. Jika Anda langsung menarik file `.ex5` ke chart **`H1`** dan klik **OK** *tanpa file `.set`*:
> - Parameter strategi internal sudah dikunci pada konfigurasi baseline rilisnya.
> - Pada ke-5 EA Gold (`QianNuyou`, `Javelin8`, `Griffin8`, `Phantom5`, `Delta2`), mode default **`Dynamic Risk 2.50%`** menyesuaikan ukuran lot terhadap ekuitas pada **Akun Standard** maupun **Akun Cent** (dengan fallback konservatif `0.02 lot`).
> - Pada **`ReyFX-Satoshi8 v1.10`**, mode default adalah *Cluster-Normalized Dynamic Risk `2.50%`* dengan fallback konservatif `0.02 lot` (tersedia juga `ReyFX-Satoshi8_BEST.set` untuk `Fixed Lot 0.02` dan `STANDARD_001` untuk `Fixed Lot 0.01`).

File `.set` di folder ini bersifat opsional sebagai jalan pintas 1 klik di menu **Load (`F7`)** apabila Anda ingin mengunci `Fixed Lot 0.01` statis (tanpa compounding) atau mengaktifkan `News Filter = ON`:

---

## 1. Profil A — Akun Standard (`Modal Mulai $100+ USD` • Fixed Lot `0.01`) & Strategy Tester
Mengunci **Fixed Lot `0.01`** tetap untuk penggunaan konservatif mulai `$100+ USD` maupun pengujian Apple-to-Apple Strategy Tester:
- [`ReyFX-QianNuyou_STANDARD_001.set`](ReyFX-QianNuyou_STANDARD_001.set)
- [`ReyFX-Javelin8_STANDARD_001.set`](ReyFX-Javelin8_STANDARD_001.set)
- [`ReyFX-Griffin8_STANDARD_001.set`](ReyFX-Griffin8_STANDARD_001.set)
- [`ReyFX-Phantom5_STANDARD_001.set`](ReyFX-Phantom5_STANDARD_001.set)
- [`ReyFX-Delta2_STANDARD_001.set`](ReyFX-Delta2_STANDARD_001.set)
- [`ReyFX-Satoshi8_STANDARD_001.set`](ReyFX-Satoshi8_STANDARD_001.set)

## 2. Profil B — Akun Cent (`Modal Mulai $100+` / `10,000 USC` • Dynamic Compounding) & Default BTC `0.02`
Menggunakan **Dynamic Risk `2.50%` per trade** (compounding mengikuti pertumbuhan saldo, dengan fallback konservatif `0.02` lot dan `News Filter = ON`):
- [`ReyFX-QianNuyou_CENT_RISK2P5.set`](ReyFX-QianNuyou_CENT_RISK2P5.set)
- [`ReyFX-Javelin8_CENT_RISK2P5.set`](ReyFX-Javelin8_CENT_RISK2P5.set)
- [`ReyFX-Griffin8_CENT_RISK2P5.set`](ReyFX-Griffin8_CENT_RISK2P5.set)
- [`ReyFX-Phantom5_CENT_RISK2P5.set`](ReyFX-Phantom5_CENT_RISK2P5.set)
- [`ReyFX-Delta2_CENT_RISK2P5.set`](ReyFX-Delta2_CENT_RISK2P5.set)
- [`ReyFX-Satoshi8_CENT_RISK2P5.set`](ReyFX-Satoshi8_CENT_RISK2P5.set)
- [`ReyFX-Satoshi8_BEST.set`](ReyFX-Satoshi8_BEST.set) *(Profil `Fixed Lot 0.02` Bitcoin 24/7)*

---

### Cara Menggunakan File `.set` di MetaTrader 5
1. Simpan file `.set` ke `File → Open Data Folder → MQL5 → Presets`.
2. Tarik EA ke chart **`XAUUSD` (`H1`)** atau **`BTCUSD` (`H1`)** → buka tab **Inputs** → klik **Load** → pilih file `.set` sesuai jenis akun Anda → klik **OK**.
