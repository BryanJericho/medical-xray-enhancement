# Peningkatan Kualitas Citra X-Ray
**Unsharp Masking + Morphological Top-Hat Transform**

> Tugas Akhir Mata Kuliah Visi Komputer — Pendekatan klasik untuk peningkatan citra medis

---

## Tentang Project

Project ini menerapkan dua teknik peningkatan citra klasik pada citra X-Ray menggunakan Python. Seluruh pipeline dibangun dari nol — tidak ada scikit-image, tidak ada model pretrained. Evaluasi dilakukan secara kuantitatif menggunakan PSNR dan SSIM yang juga diimplementasi manual.

Fokus utamanya bukan sekadar membuat gambar "terlihat lebih tajam", tapi memahami mekanisme di balik setiap metode dan mengukur tradeoff-nya secara objektif.

---

## Metode

### 1. Unsharp Masking

Prinsipnya sederhana: blur citra asli, ambil selisihnya (high-frequency component), lalu tambahkan kembali dengan faktor penguat tertentu.

```
output = original + α × (original − GaussianBlur(original))
```

Tiga variasi parameter yang diuji:

| Konfigurasi | sigma | alpha |
|:-----------:|:-----:|:-----:|
| Ringan      | 1.0   | 1.0   |
| Sedang      | 1.5   | 1.5   |
| Kuat        | 2.0   | 2.0   |

---

### 2. Morphological Top-Hat Transform

Berbeda dengan konvolusi linier, metode ini memanfaatkan operasi morfologi untuk mengekstrak detail lokal yang tidak seragam — cocok untuk struktur anatomis dalam citra X-Ray.

```
White Top-Hat (WTH) = f − Opening(f)      # detail terang
Black Top-Hat (BTH) = Closing(f) − f      # detail gelap

output = f + strength × WTH − strength × BTH
```

Radius structuring element (disk) yang diuji: **10**, **15**, **20** piksel.

---

### 3. Pipeline Kombinasi

Citra diproses dua tahap: Unsharp Masking terlebih dahulu, kemudian hasilnya diteruskan ke Top-Hat Transform dengan `strength = 0.4`. Tujuannya melihat apakah penggabungan keduanya memberikan hasil yang lebih baik secara metrik.

---

## Evaluasi

| Metrik | Keterangan |
|--------|-----------|
| **PSNR** | Peak Signal-to-Noise Ratio, dihitung dari MSE, satuan dB |
| **SSIM** | Structural Similarity Index, menggunakan Gaussian window, rentang 0–1 |
| **Std Ratio** | Rasio standar deviasi enhanced vs. original — mengukur keberagaman intensitas |

Semua metrik dihitung manual tanpa scikit-image.

---

## Cara Menjalankan

**1. Install dependensi**
```bash
pip install numpy scipy matplotlib
```

**2. Siapkan citra input**

Letakkan file citra X-Ray (`.jpg` atau `.png`) di folder yang sama dengan notebook.

**3. Sesuaikan path citra**

Buka notebook, cari sel ke-3, dan ubah variabel berikut:
```python
img_path = "nama_file_xray.jpg"
```

**4. Jalankan notebook**

Klik `Run All` atau jalankan sel satu per satu secara berurutan.

---

## Struktur File

```
├── XRay_Enhancement_Visi_Komputer.ipynb   # Notebook utama
├── unnamed.jpg                            # Contoh citra X-Ray input
└── README.md
```

---

## Output Notebook

Setelah dijalankan, notebook menghasilkan:

- Histogram dan statistik citra original
- Visualisasi perbandingan tiga variasi parameter per metode
- Difference map antar citra (perubahan piksel dari aslinya)
- ROI crop untuk melihat detail peningkatan secara lokal
- Bar chart perbandingan PSNR, SSIM, dan Std Ratio
- Ringkasan metrik semua metode di akhir notebook

---

## Dependensi

| Library | Digunakan untuk |
|---------|----------------|
| `numpy` | Operasi matriks dan aritmetika piksel |
| `scipy` | Gaussian filter, grey erosion/dilation morfologi |
| `matplotlib` | Pembacaan citra (`mpimg`), visualisasi, dan plotting hasil |
