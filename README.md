# Split Bill Calculator 

A tiny Node.js utility to **split a restaurant bill proportionally** based on individual item contributions, while accounting for:

- A **fixed discount** (`diskonNominal`)
- A **service fee** (`serviceFee`)
- Multiple items per person
- **Colorized console output** (ANSI) per person for easy reading

> ✨ The script accepts a list of line-items with the format `"NAME : Item"` → `price`. It aggregates per person and distributes the **final payable amount** proportionally to their total contribution.

---

## Features

- ✅ Sum individual item contributions per person  
- ✅ Apply **global discount** and **service fee**  
- ✅ Split final payable proportionally to contributions  
- ✅ Show per-item payable and per-person totals  
- ✅ Colorized CLI output per person

---

## How it works

1. **Calculate** total raw bill from all item prices.
2. **Validate** that contributions ≥ declared total bill (here total bill is computed from items).
3. **Apply** discount and service fee → `totalAkhir`.
4. **Distribute** `totalAkhir` to each item/person **by percentage** of their contribution.

Formula:
```
persentase_kontribusi = kontribusi_item / total_kontribusi_semua_item
harus_dibayar_item    = totalAkhir * persentase_kontribusi
```

---

## Getting Started

### 1) Clone & open
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

### 2) Run
```bash
node index.js
```

> If your file isn’t named `index.js`, adjust the command accordingly.

---

## Configuration

In the file, edit these constants as needed:

```js
const diskonNominal = 70500; // discount applied to the whole bill
const serviceFee = 11200;    // service fee added to the whole bill

const kontribusi = {
  "REIN : Sundubu Jjigae": 46900,
  "REIN : Kimchi": 13900,
  "PUT : Sundubu Jjigae": 46900,
  "SEA : Topokki Maknae": 35900,
};
```

- Use the `"NAME : Item"` pattern so the script can properly aggregate per person.
- Currency is treated as integer amounts (IDR) for accuracy.

---

## Example

**Input items**:
- REIN: Sundubu Jjigae (46.900), Kimchi (13.900) → **60.800**
- PUT: Sundubu Jjigae (46.900) → **46.900**
- SEA: Topokki Maknae (35.900) → **35.900**

**Totals**:
- **Total Tagihan (raw)**: **143.600**
- **Diskon**: **70.500**
- **Service Fee**: **11.200**
- **Total Akhir**: **84.300**

**Per-item proportional payable** (rounded display):
- REIN : Sundubu Jjigae → Harus dibayar ≈ **27.532,52**
- REIN : Kimchi → Harus dibayar ≈ **8.159,96**
- PUT : Sundubu Jjigae → Harus dibayar ≈ **27.532,52**
- SEA : Topokki Maknae → Harus dibayar = **21.075,00**

**Per-person**:
- REIN → Total kontribusi **60.800** → **Total final ≈ 35.692,48**
- PUT → Total kontribusi **46.900** → **Total final ≈ 27.532,52**
- SEA → Total kontribusi **35.900** → **Total final = 21.075,00**

---

## Output Preview

```
DETAIL PEMBAYARAN:
  Total Tagihan: Rp 143600
  Total Diskon: Rp 70500
  Service Fee: Rp 11200
  Total Setelah Diskon dan Service Fee: Rp 84300.00

HASIL PEMBAYARAN:
  REIN : Sundubu Jjigae => Harga Rp 46.900, Harus Dibayar Rp 27.532,521
  REIN : Kimchi => Harga Rp 13.900, Harus Dibayar Rp 8.159,958
  PUT : Sundubu Jjigae => Harga Rp 46.900, Harus Dibayar Rp 27.532,521
  SEA : Topokki Maknae => Harga Rp 35.900, Harus Dibayar Rp 21.075

TOTAL TAGIHAN PER ORANG:
  REIN => Total Kontribusi Rp 60.800
  PUT  => Total Kontribusi Rp 46.900
  SEA  => Total Kontribusi Rp 35.900

TOTAL TAGIHAN AKHIR PER ORANG ( SETELAH DISKON ):
  REIN => Total Final Rp 35.692,479
  PUT  => Total Final Rp 27.532,521
  SEA  => Total Final Rp 21.075
```


---