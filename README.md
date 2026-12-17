# CreditGuard — UAS Lab Fintech

Dashboard analisis risiko gagal bayar kartu kredit menggunakan Random Forest dan Gradio.

## Paket proyek
Unduh [CreditGuard_Paket_Pengumpulan.zip](./CreditGuard_Paket_Pengumpulan.zip) untuk notebook, dataset, laporan Word dan Markdown, hasil evaluasi, grafik, dan requirements. Model terlatih berukuran besar disimpan pada paket kerja lokal dan tidak disertakan di arsip ringkas.

## Menjalankan
Gunakan Python 3.10+ dengan Jupyter. Ekstrak ZIP, letakkan notebook dan CSV dalam folder yang sama, pasang dependensi dari `requirements.txt`, lalu jalankan sel notebook berurutan.

## Catatan hasil
Metrik acuan pada split uji 80:20 dan threshold 0.50: accuracy 0.8103, precision 0.5915, recall 0.4604, F1 0.5178, ROC-AUC 0.7717, PR-AUC 0.5502. Model hanya baseline akademik pada dataset historis, bukan dasar keputusan kredit otomatis.
