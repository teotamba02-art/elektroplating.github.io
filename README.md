# PlateChem Lab

Media belajar interaktif tentang **elektroplating** dan **sifat koligatif larutan**. Semuanya berjalan di browser dalam satu file HTML, tanpa instalasi.

## Fitur
- **Materi**: elektroplating, hukum Faraday, anoda aktif dan inert, sifat koligatif, serta hubungan keduanya.
- **Lab animasi**: simulasi bak pelapis untuk Cu, Ni, Ag, dan Zn. Atur arus, konsentrasi, jenis anoda, dan kecepatan waktu, lalu amati ketebalan lapisan, ΔTf, ΔTb, dan π secara langsung.
- **Kuis**: 10 soal dengan pembahasan, sebagian angkanya diacak.

## Cara menjalankan
**Lokal**: unduh `index.html`, lalu buka di browser.

**GitHub Pages**:
1. Upload `index.html` ke repositori.
2. Buka **Settings → Pages**.
3. Pilih *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. Situs aktif di `https://USERNAME.github.io/NAMA-REPO/`.

## Rumus
| Konsep | Rumus |
|---|---|
| Massa endapan | m = Ar · I · t · η / (n · F) |
| Ketebalan | d = m / (ρ · A) |
| Penurunan titik beku | ΔTf = Kf · m · i |
| Kenaikan titik didih | ΔTb = Kb · m · i |
| Tekanan osmotik | π = M · R · T · i |

Konstanta: F = 96485 C/mol, Kf = 1,86 °C·kg/mol, Kb = 0,512 °C·kg/mol, R = 0,08206 L·atm/(mol·K).

## Asumsi
- Larutan ideal dengan disosiasi sempurna, molalitas ≈ molaritas.
- Suhu 298 K, volume bak 2 L, luas benda 100 cm², efisiensi arus 90%.
- Anoda aktif larut 100%, lapisan rata.
- Ketebalan lapisan pada animasi digambar diperbesar.

## Lisensi
MIT
