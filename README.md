# Sistem Nesting Material Baja

Aplikasi web statis (single-file `index.html`, siap GitHub Pages) untuk optimasi nesting material fabrikasi baja 1D (batangan) dan 2D (lembaran).

## Fitur Utama
- **11 Profil Baja & Routing Otomatis**:
  - `L` → **CNC**
  - `PL`, `EXP`, `CHK` → **Cutting Yangli 1B**
  - `WF`, `HBEAM`, `RB`, `FB`, `PI`, `SHS`, `RHS` → **Cutting Yangli 1A**
- **Upload Material List Multi-Format** (`.xlsx`, `.xlsm`, `.xls`, `.xlsb`, `.ods`, `.csv`, `.tsv`, `.txt`, `.json`, `.html`, serta paste dari Excel) dengan **Preview & Pilih Marking**.
- **Aturan Kolom ML DMS**:
  - Marking: kolom `F–H`
  - Profile `PL`, `EXP`, `CHK`: gabungan `I`, `J`, dan `D` (Lebar di kolom `L`)
  - Profile lainnya: gabungan `I`, `J`, `K`, `L`, `M`, `N`, `O`, `P`, dan `D`
  - Panjang: kolom `Q` | Qty: kolom `R` | Berat: kolom `S / R`
- **Mode Nesting 1D**: `Unlimited (>4 mark)` vs `Maks 4 Marking / Batang` dengan perbandingan efisiensi langsung.
- **Spare Potongan 2D (`PL`, `CHK`, `EXP`)**: pilihan preset `0 / 2 / 5 / 10 / 20 mm` atau custom.
- **Export Excel Multi-Sheet** (`BOM_INPUT`, `NESTING_1D`, `NESTING_2D`) dan tampilan siap cetak (`window.print()`).

## Cara Deploy ke GitHub Pages
1. Buat repository baru di GitHub (misalnya `nesting-baja`, set **Public**).
2. Upload `index.html`, `README.md`, dan `.nojekyll` ke branch `main`.
3. Buka **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)** → **Save**.
4. Tunggu ~1 menit, aplikasi aktif di `https://<username>.github.io/nesting-baja/`.
