# ⚙️ Direktori Preset Opsional (`.set`) — Build `v7.95`

> ✅ **PENTING — TIDAK WAJIB DOWNLOAD `.SET`!**
> Seluruh 7 EA pada **Build `v7.95`** sudah dikonfigurasi **Plug & Play Default sejak awal**. Jika Anda langsung menarik file `.ex5` ke chart **`H1`** dan klik **OK** *tanpa file `.set`*:
> - Parameter strategi internal sudah dikunci pada konfigurasi baseline rilisnya.
> - Pada ke-5 EA Gold (`QueenLily`, `Jasmine8`, `Gardenia8`, `Peony5`, `Dahlia2`), mode default **`Dynamic Risk 2.50%`** menyesuaikan ukuran lot terhadap ekuitas pada **Akun Standard** maupun **Akun Cent** (dengan fallback konservatif `0.02 lot`).
> - Pada **`ReyFX-Orchid8 v1.20`**, mode default adalah **`Dynamic Risk 1.00%` per engine** (hingga 8 posisi bisa terbuka bersamaan).
> - Pada **`ReyFX-Saffron8 v1.10`**, mode default adalah *Cluster-Normalized Dynamic Risk `2.50%`* dengan fallback konservatif `0.02 lot` (tersedia juga `ReyFX-Saffron8_BEST.set` untuk `Fixed Lot 0.02` dan `STANDARD_001` untuk `Fixed Lot 0.01`).

File `.set` di folder ini bersifat opsional sebagai jalan pintas 1 klik di menu **Load (`F7`)** apabila Anda ingin mengunci `Fixed Lot 0.01` statis (tanpa compounding) atau mengaktifkan `News Filter = ON`:

---

## 1. Profil A — Akun Standard (`Modal Mulai $100+ USD` • Fixed Lot `0.01`) & Strategy Tester
Mengunci **Fixed Lot `0.01`** tetap untuk penggunaan konservatif mulai `$100+ USD` maupun pengujian Apple-to-Apple Strategy Tester:
- [`ReyFX-QueenLily_STANDARD_001.set`](ReyFX-QueenLily_STANDARD_001.set)
- [`ReyFX-Orchid8_STANDARD_001.set`](ReyFX-Orchid8_STANDARD_001.set)
- [`ReyFX-Jasmine8_STANDARD_001.set`](ReyFX-Jasmine8_STANDARD_001.set)
- [`ReyFX-Gardenia8_STANDARD_001.set`](ReyFX-Gardenia8_STANDARD_001.set)
- [`ReyFX-Peony5_STANDARD_001.set`](ReyFX-Peony5_STANDARD_001.set)
- [`ReyFX-Dahlia2_STANDARD_001.set`](ReyFX-Dahlia2_STANDARD_001.set)
- [`ReyFX-Saffron8_STANDARD_001.set`](ReyFX-Saffron8_STANDARD_001.set)

## 2. Profil B — Akun Cent (`Modal Mulai $100+` / `10,000 USC` • Dynamic Compounding) & Default BTC `0.02`
Menggunakan **Dynamic Risk `2.50%` per trade** (compounding mengikuti pertumbuhan saldo, dengan fallback konservatif `0.02` lot dan `News Filter = ON`):
- [`ReyFX-QueenLily_CENT_RISK2P5.set`](ReyFX-QueenLily_CENT_RISK2P5.set)
- [`ReyFX-Orchid8_CENT_RISK1P0.set`](ReyFX-Orchid8_CENT_RISK1P0.set) *(risk `1.00%` per engine)*
- [`ReyFX-Jasmine8_CENT_RISK2P5.set`](ReyFX-Jasmine8_CENT_RISK2P5.set)
- [`ReyFX-Gardenia8_CENT_RISK2P5.set`](ReyFX-Gardenia8_CENT_RISK2P5.set)
- [`ReyFX-Peony5_CENT_RISK2P5.set`](ReyFX-Peony5_CENT_RISK2P5.set)
- [`ReyFX-Dahlia2_CENT_RISK2P5.set`](ReyFX-Dahlia2_CENT_RISK2P5.set)
- [`ReyFX-Saffron8_CENT_RISK2P5.set`](ReyFX-Saffron8_CENT_RISK2P5.set)
- [`ReyFX-Saffron8_BEST.set`](ReyFX-Saffron8_BEST.set) *(Profil `Fixed Lot 0.02` Bitcoin 24/7)*

---

### Cara Menggunakan File `.set` di MetaTrader 5
1. Simpan file `.set` ke `File → Open Data Folder → MQL5 → Presets`.
2. Tarik EA ke chart **`XAUUSD` (`H1`)** atau **`BTCUSD` (`H1`)** → buka tab **Inputs** → klik **Load** → pilih file `.set` sesuai jenis akun Anda → klik **OK**.
