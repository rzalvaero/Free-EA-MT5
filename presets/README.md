# ⚙️ Direktori Preset Resmi (`.set`) — Build `v7.85`

 Seluruh EA pada **Build `v7.85`** sebenarnya **sudah terkalibrasi otomatis sejak awal** (*Plug & Play* — tanpa load `.set` pun sudah langsung memakai pengaturan optimal `Dynamic Risk 2.50%` dengan fallback konservatif `0.02` lot).

Namun, untuk memudahkan Anda menyesuaikan profil modal dengan 1 klik pada tombol **Load** di jendela input EA (`F7`), gunakan file preset resmi berikut:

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
