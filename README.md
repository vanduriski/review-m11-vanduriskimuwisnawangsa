# Review Paper dan GitHub: Klasifikasi Emosi Teks Bahasa Indonesia Menggunakan IndoBERTweet

**Nama:** Vandu Riski Muwisnawangsa  
**NPM:** 1052600052  
**Mata kuliah:** The Implementation of Artificial Intelligence – Pertemuan 11

## 1. Permasalahan

Teks media sosial berbahasa Indonesia sering mengandung bahasa informal, singkatan, emoji, dan penyebutan akun. Karakteristik tersebut menyulitkan sistem NLP dalam memahami emosi pengguna. Penelitian ini ditinjau dari sisi klasifikasi emosi menggunakan IndoBERTweet pada dataset EmoT.

**Jenis data:** Teks.

## 2. Referensi

| Komponen | Keterangan |
|---|---|
| Judul paper | IndoBERTweet: A Pretrained Language Model for Indonesian Twitter with Effective Domain-Specific Vocabulary Initialization |
| Penulis dan tahun | Fajri Koto, Jey Han Lau, Timothy Baldwin (2021) |
| Konferensi | EMNLP 2021 |
| Paper | https://arxiv.org/pdf/2109.04607 |
| GitHub resmi | https://github.com/indolem/IndoBERTweet |
| Kode eksperimen | https://github.com/indolem/IndoBERTweet/tree/main/emotion_EmoT |

## 3. Metode

Penelitian menggunakan Deep Learning berbasis Transformer (BERT). IndoBERTweet mengadaptasi kosakata khusus Twitter bahasa Indonesia. Pada eksperimen EmoT, model pretrained di-fine-tune untuk klasifikasi emosi. Kode resmi menggunakan representasi token yang dirata-ratakan dengan attention mask, dropout, lapisan linear, dan cross-entropy loss.

## 4. Alur Proses

1. **Data:** Dataset EmoT dari repositori resmi, terdiri atas data train, validasi, dan test dengan label disembunyikan.
2. **Pra-pemrosesan:** Lowercase, konversi emoji menjadi teks, normalisasi mention menjadi @USER dan URL menjadi HTTPURL, serta tokenisasi BERT.
3. **Pemodelan:** Fine-tuning IndoBERTweet dengan lapisan klasifikasi emosi, optimizer AdamW, scheduler, dan early stopping.
4. **Evaluasi:** Macro F1-score. README resmi melaporkan skor 79,0% pada EmoT untuk konfigurasi IndoBERT dengan adaptasi kosakata dan 200 ribu langkah pelatihan model bahasa. Angka ini merupakan hasil penelitian asli, bukan hasil pengujian mahasiswa.

## 5. Kelebihan

- Kosakata disesuaikan dengan karakteristik Twitter bahasa Indonesia.
- Transfer learning memungkinkan adaptasi untuk tugas klasifikasi tanpa pretraining dari awal.
- Paper, kode eksperimen, dataset EmoT, dan model dasar tersedia melalui sumber resmi.
- Evaluasi menggunakan macro F1-score yang memperhatikan performa tiap kelas.

## 6. Keterbatasan

- Model berfokus pada domain Twitter sehingga generalisasi ke platform lain perlu diuji.
- Fine-tuning Transformer membutuhkan sumber daya komputasi lebih besar daripada model klasik.
- Kode asli menggunakan library versi lama yang mungkin membutuhkan penyesuaian.
- Model pretrained dasar belum otomatis menjadi classifier emosi.
- Label test disembunyikan sehingga evaluasi mandiri menggunakan data validasi berlabel.

## 7. Insight

Pemilihan model NLP perlu mempertimbangkan karakteristik domain data. Untuk mini project, pendekatan ini dapat digunakan untuk mengelompokkan emosi pada masukan pengguna layanan digital. Misalnya, komentar yang menunjukkan kemarahan atau kekhawatiran dapat membantu tim layanan menentukan prioritas tindak lanjut. Prediksi tetap perlu ditinjau manusia karena konteks, sarkasme, dan ambiguitas bahasa dapat memengaruhi hasil.

## 8. Uji Coba di Google Colab

**Status: berhasil dijalankan pada 20 Desember 2026.**

[Notebook Google Colab](https://colab.research.google.com/github/vanduriski/review-m11-vanduriskimuwisnawangsa/blob/main/Uji_Coba_IndoBERTweet_EmoT.ipynb) — adaptasi kode resmi, bukan reproduksi penuh.

### Konfigurasi dan hasil

| Parameter | Hasil |
|---|---|
| Perangkat | NVIDIA T4 GPU |
| Dataset asli train / validasi | 3.521 / 440 |
| Subset train / validasi | 1.000 / 300 |
| Epoch / batch size | 1 / 16 |
| Learning rate | 0,00005 |
| Training step | 63 |
| Rata-rata training loss akhir | 1,1346 |
| Accuracy validasi | 72,33% |
| Macro F1 | 71,97% |
| Prediksi benar | 217 dari 300 |

| Emosi | Precision | Recall | F1 |
|---|---:|---:|---:|
| Anger | 0,67 | 0,88 | 0,76 |
| Fear | 0,80 | 0,73 | 0,77 |
| Happy | 0,76 | 0,73 | 0,75 |
| Love | 0,79 | 0,77 | 0,78 |
| Sadness | 0,60 | 0,50 | 0,55 |

Rata-rata loss turun dari 1,6308 pada step 10 menjadi 1,1346 pada step 63. Kategori sadness masih sulit dikenali: 30 dari 60 contoh benar dan 14 diprediksi sebagai anger.

### Prediksi contoh baru

| Teks | Prediksi | Skor model |
|---|---|---:|
| Aku senang sekali hari ini! | happy | 0,372059 |
| Aku sedih karena kehilangan barang kesayangan. | sadness | 0,772303 |
| Kesal banget, sudah menunggu lama! | sadness | 0,689042 |
| Aku takut menghadapi ujian besok. | fear | 0,947590 |
| Aku sayang keluargaku. | love | 0,393393 |

Empat dari lima contoh sesuai interpretasi emosi yang diharapkan. Kalimat ketiga lebih mengarah pada anger, tetapi diprediksi sadness. Skor softmax bukan jaminan kebenaran. Contoh ini bukan pengukuran akurasi formal.

### Kendala dan analisis

Muncul konflik dependensi huggingface-hub dengan gradio, gradio-client dan diffusers serta peringatan HF_TOKEN. Pengujian dilanjutkan karena impor library berhasil, CUDA aktif, dan model publik dapat diunduh tanpa token. Seluruh sel kode berhasil dijalankan tanpa perubahan konfigurasi.

Macro F1 eksperimen 71,97% berbeda 7,03 poin persentase dari hasil paper 79,0%. Perbandingan ini hanya deskriptif karena subset validasi dan konfigurasi pelatihan berbeda. Pengembangan selanjutnya dapat menggunakan data latih penuh, menambah epoch dengan pemantauan validasi, dan menganalisis kesalahan antarkelas.

### Dokumentasi screenshot

**Gambar 1. Pelatihan IndoBERTweet (63 step, rata-rata loss akhir 1,1346).**

![Hasil pelatihan](01-training.png)

**Gambar 2. Evaluasi pada 300 data validasi dan confusion matrix.**

![Hasil evaluasi](02-evaluation.png)

**Gambar 3. Prediksi emosi pada lima contoh teks baru.**

![Hasil prediksi](03-prediction.png)

## 9. Sumber

1. Koto, F., Lau, J. H., & Baldwin, T. (2021). IndoBERTweet: A Pretrained Language Model for Indonesian Twitter with Effective Domain-Specific Vocabulary Initialization. EMNLP 2021. https://arxiv.org/pdf/2109.04607
2. Repositori resmi IndoBERTweet: https://github.com/indolem/IndoBERTweet
3. Kode dan dataset EmoT: https://github.com/indolem/IndoBERTweet/tree/main/emotion_EmoT
4. Model pretrained: https://huggingface.co/indolem/indobertweet-base-uncased
