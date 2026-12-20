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

**Status: belum dijalankan.**

Kode acuan: https://github.com/indolem/IndoBERTweet/blob/main/emotion_EmoT/indobertweet.py

Rencana pengujian: membaca dataset resmi, menguji preprocessing dan tokenisasi, melakukan fine-tuning singkat jika sumber daya memungkinkan, serta mengevaluasi hasil pada data validasi. Notebook akan mengadaptasi kode Python resmi agar dapat dijalankan di Colab.

**Notebook:** [Buka di Google Colab](https://colab.research.google.com/github/vanduriski/review-m11-vanduriskimuwisnawangsa/blob/main/Uji_Coba_IndoBERTweet_EmoT.ipynb). Hasil aktual, screenshot, dan dokumentasi kendala akan ditambahkan setelah pengujian. Tidak ada metrik pengujian pribadi yang diklaim pada tahap ini.

## 9. Sumber

1. Koto, F., Lau, J. H., & Baldwin, T. (2021). IndoBERTweet: A Pretrained Language Model for Indonesian Twitter with Effective Domain-Specific Vocabulary Initialization. EMNLP 2021. https://arxiv.org/pdf/2109.04607
2. Repositori resmi IndoBERTweet: https://github.com/indolem/IndoBERTweet
3. Kode dan dataset EmoT: https://github.com/indolem/IndoBERTweet/tree/main/emotion_EmoT
4. Model pretrained: https://huggingface.co/indolem/indobertweet-base-uncased
