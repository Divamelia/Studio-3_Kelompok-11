# Fine-Tuning Transformer untuk Klasifikasi Sentimen Bahasa Indonesia (SmSA)

Studio Proyek 3, Pembelajaran Mendalam (IF25-40401), Teknik Informatika, Institut Teknologi Sumatera.

## Anggota Kelompok 11
- Raisya Syifa Saleh (123140169)
- Diva Amelia Saputri (123140212)

## Tujuan
Membandingkan tiga backbone Transformer pretrained dan dua strategi fine-tuning untuk klasifikasi sentimen (negatif, netral, positif) berdasarkan F1 makro, waktu latih, waktu inferensi, dan jumlah parameter.

## Dataset
SmSA dari [IndoNLU](https://github.com/IndoNLP/indonlu/tree/master/dataset/smsa_doc-sentiment-prosa), pembagian resmi.

| Data | Jumlah |
|---|---|
| Latih | 6.000 (stratified dari 10.919 data bersih) |
| Validasi | 1.260 |
| Uji | 500 |

## Konfigurasi Eksperimen
- **Backbone:** `bert-base-multilingual-cased`, `distilbert-base-multilingual-cased`, `indobenchmark/indobert-base-p1`
- **Strategi:** Full Fine-Tuning dan Partial Freezing (embedding dan separuh lapis awal dibekukan)
- **Parameter:** max length 128, batch size 16, 3 epoch, AdamW, learning rate 2e-5
- **Seed:** 42, 123, 2026 (total 18 run)
- **Platform:** Google Colab, GPU Tesla T4

## Hasil (rata-rata ± SD, 3 seed)

| Backbone | Strategi | F1 Makro | Akurasi | Latih (s) | Inferensi (ms/kal.) |
|---|---|---|---|---|---|
| BERT | Full | 0,8019 ± 0,0050 | 0,8373 ± 0,0050 | 210,5 | 2,13 |
| BERT | Partial | 0,7216 ± 0,0456 | 0,7627 ± 0,0234 | 120,2 | 2,01 |
| DistilBERT | Full | 0,7646 ± 0,0172 | 0,7960 ± 0,0183 | 124,8 | 1,01 |
| DistilBERT | Partial | 0,7124 ± 0,0233 | 0,7333 ± 0,0239 | 66,6 | 0,98 |
| IndoBERT | Full | 0,8630 ± 0,0186 | 0,8947 ± 0,0076 | 184,9 | 2,01 |
| **IndoBERT** | **Partial** | **0,8814 ± 0,0128** | **0,9107 ± 0,0083** | **118,8** | **2,01** |

Baseline TF-IDF + Logistic Regression: F1 makro sekitar 0,61 (6.000 data latih).

## Rekomendasi
**IndoBERT dengan Partial Freezing.** F1 makronya tertinggi (setara dengan Full Fine-Tuning dalam rentang SD), dengan waktu latih sekitar 36% lebih singkat dan memori GPU puncak sekitar 29% lebih kecil. Jika kecepatan inferensi menjadi prioritas, alternatifnya DistilBERT Full, dengan F1 sekitar 0,12 lebih rendah.

## Keterbatasan
- Hanya tiga seed, sehingga perbandingan dengan SD bukan uji statistik formal.
- Data uji hanya 500 kalimat.
- Waktu inferensi hanya valid dibandingkan dalam sesi dan GPU yang sama.

## Cara Menjalankan
1. Buka notebook di Google Colab dan pilih runtime GPU.
2. Jalankan semua sel secara berurutan.

## Tautan
- Notebook Colab: _(https://colab.research.google.com/drive/1IPSuVj-GespB4ZaUhNo6FJYhdQZMGiNd?usp=sharing)_
- Hasil eksperimen : _(https://drive.google.com/drive/folders/1Cqq3rLoMcSCJRbFCI_NLd3Ilsi2qg9Aq?usp=drive_link)_

## Referensi
Wilie, B., et al. (2020). IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding. AACL-IJCNLP 2020. https://doi.org/10.18653/v1/2020.aacl-main.85
