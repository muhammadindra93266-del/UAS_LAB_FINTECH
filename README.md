# CreditGuard — UAS Lab Fintech

Dashboard analisis risiko gagal bayar kartu kredit menggunakan Random Forest dan Gradio.

## Paket proyek
Unduh [CreditGuard_Paket_Pengumpulan_Final.zip](./CreditGuard_Paket_Pengumpulan_Final.zip) untuk notebook, dataset, laporan Word dan Markdown, hasil evaluasi, grafik, dan requirements.

## Demo
Demo Gradio aktif saat diperiksa pada 17 Desember 2026:  https://3517477de021760dc0.gradio.live

Link share bersifat sementara dan dapat berhenti ketika runtime notebook ditutup.

## Menjalankan
Gunakan Python 3.10+ dengan Jupyter. Ekstrak ZIP, letakkan notebook dan CSV dalam folder yang sama, pasang dependensi dari `requirements.txt`, lalu jalankan sel notebook berurutan.

## Catatan hasil
Metrik acuan pada split uji 80:20 dan threshold 0.50: accuracy 0.8103, precision 0.5915, recall 0.4604, F1 0.5178, ROC-AUC 0.7717, PR-AUC 0.5502. Model adalah baseline akademik pada dataset historis, bukan dasar keputusan kredit otomatis.

##Google colab
https://colab.research.google.com/drive/16uISKFH75IbCvWwRKGlca59lAashR-_D?usp=sharing
