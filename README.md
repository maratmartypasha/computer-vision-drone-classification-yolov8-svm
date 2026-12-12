# UAS Computer Vision — Kelompok 15

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/maratmartypasha/computer-vision-drone-classification-yolov8-svm/blob/main/Kodingan_UAS_Kelompok15.ipynb)

**Image Enhancement, Ekstraksi Fitur, dan Klasifikasi Drone dengan YOLOv8 dan SVM pada YOLO Drone Detection Dataset**

Kelas I · Program Studi Sarjana Sistem Informasi · Fakultas Sains dan Teknologi · Universitas Airlangga · 2026

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Muhammad Hildan Afri Zakaria | 187231039 |
| Marat Martypasha | 187231096 |
| Fikri Rizany Sahdana Putra | 187231106 |
| Birra Sodaq Muttaqi Devari | 187231114 |
| Rifat Fachrial Farhan | 187231117 |

## Dataset

YOLO Drone Detection Dataset (Kaggle): https://www.kaggle.com/datasets/muki2003/yolo-drone-detection-dataset

Kodingan UTS: https://github.com/hildanhildan/Computer-Vision

## Alur Pengerjaan

1. Membuang citra duplikat dan mengubah citra menjadi grayscale.
2. *Image enhancement*: Histogram Equalization, Contrast Stretching, dan CLAHE.
3. *Image filtering*: Median Filter 3×3 pada hasil setiap metode enhancement.
4. Evaluasi enam versi citra dengan MSE dan PSNR untuk menentukan versi terbaik tanpa filter dan dengan filter (CLAHE dan CLAHE + Median Filter).
5. Ekstraksi fitur: Statistik Orde Pertama dan HOG.
6. Klasifikasi *patch* drone dan latar dengan YOLOv8 (yolov8n-cls, 30 epoch) dan SVM, sehingga menghasilkan 8 output.

## Temuan Utama

Dari 1.359 citra, 68 citra duplikat dibuang sehingga tersisa 1.291 citra. Data uji klasifikasi berisi 436 *patch* (218 drone dan 218 latar).

### 1. Image enhancement dan image filtering

![Contoh hasil grayscale, Histogram Equalization, Contrast Stretching, dan CLAHE beserta histogramnya](hasil_uts/bagian_A_contoh.png)

CLAHE mendapat gabungan peringkat MSE dan PSNR terbaik (rata-rata MSE 287,78 dan PSNR 25,40 dB). Median Filter justru menaikkan MSE CLAHE menjadi 301,51 dan menurunkan PSNR-nya menjadi 24,87 dB. Karena *image filtering* tidak meningkatkan performa, versi terbaik dari kedua kelompok (CLAHE dan CLAHE + Median Filter) sama-sama diproses sehingga menghasilkan 8 output.

![Rata-rata MSE dan PSNR enam versi citra](hasil_uas/evaluasi_6_versi.png)

### 2. Ekstraksi fitur

Dari setiap *patch* drone dan latar diambil fitur Statistik Orde Pertama dan HOG. YOLOv8 dilatih pada citra fiturnya, sedangkan SVM dilatih pada vektor fiturnya (5 fitur Statistik Orde Pertama atau 8.100 fitur HOG).

![Contoh patch drone dan latar beserta citra fiturnya](hasil_uas/contoh_patch.png)

### 3. Hasil klasifikasi (data uji)

| Output | Versi | Fitur | Model | Akurasi | Presisi | Recall | F1 |
|---|---|---|---|---|---|---|---|
| Output 1 | CLAHE | Statistik Orde Pertama | YOLOv8 | 0,9358 | 0,9657 | 0,9037 | 0,9336 |
| Output 2 | CLAHE | Statistik Orde Pertama | SVM | 0,6399 | 0,6320 | 0,6697 | 0,6503 |
| Output 3 | CLAHE | HOG | YOLOv8 | 0,9220 | 0,9071 | 0,9404 | 0,9234 |
| Output 4 | CLAHE | HOG | SVM | 0,8670 | 0,8125 | 0,9541 | 0,8776 |
| **Output 5** | **CLAHE + Median Filter** | **Statistik Orde Pertama** | **YOLOv8** | **0,9495** | **0,9667** | **0,9312** | **0,9486** |
| Output 6 | CLAHE + Median Filter | Statistik Orde Pertama | SVM | 0,6491 | 0,6371 | 0,6927 | 0,6637 |
| Output 7 | CLAHE + Median Filter | HOG | YOLOv8 | 0,9266 | 0,9227 | 0,9312 | 0,9269 |
| Output 8 | CLAHE + Median Filter | HOG | SVM | 0,8601 | 0,8153 | 0,9312 | 0,8694 |

![Perbandingan akurasi, presisi, recall, dan F1 delapan output](hasil_uas/perbandingan_output.png)

![Confusion matrix delapan output](hasil_uas/confusion_matrix.png)

### Kesimpulan

- Berdasarkan gabungan peringkat MSE dan PSNR, versi terbaik adalah CLAHE tanpa filter. Median Filter menaikkan MSE dan menurunkan PSNR, sehingga *image filtering* tidak meningkatkan performa berdasarkan MSE dan PSNR.
- Output terbaik adalah **Output 5** (CLAHE + Median Filter → Statistik Orde Pertama → YOLOv8) dengan F1 0,9486.
- YOLOv8 unggul atas SVM pada semua pasangan output. Untuk SVM, fitur HOG jauh lebih baik daripada Statistik Orde Pertama.
- Rata-rata F1 YOLOv8 adalah 0,9332, jauh di atas SVM (0,7653).

## Struktur Repository

```
├── Kodingan_UAS_Kelompok15.ipynb   # notebook lengkap beserta output hasil run
├── hasil_uts/                      # hasil tahap UTS (contoh citra, boxplot, CSV fitur)
└── hasil_uas/
    ├── evaluasi_6_versi.csv / .png # MSE dan PSNR enam versi
    ├── patch_dataset.csv           # daftar patch drone dan latar
    ├── contoh_patch.png            # contoh patch dan citra fitur
    ├── hasil_output.csv            # metrik 8 output pada data uji
    ├── kurva_loss_yolov8.png       # kurva loss pelatihan YOLOv8
    ├── kurva_akurasi_yolov8.png    # kurva akurasi validasi YOLOv8
    ├── confusion_matrix.png        # confusion matrix 8 output
    ├── perbandingan_output.png     # perbandingan metrik 8 output
    └── runs/Output_1, 3, 5, 7/     # log pelatihan YOLOv8 (results.csv, weights/best.pt, dll.)
```

## Cara Menjalankan

1. Klik tombol **Open In Colab** di atas untuk membuka notebook di Google Colab, lalu pilih **Runtime → Change runtime type → GPU**.
2. Jalankan semua sel dari atas ke bawah (**Runtime → Run all**). Dataset diunduh otomatis dari Kaggle melalui `kagglehub`. Jika dataset sudah ada di Google Drive, isi variabel `DATASET_DIR` pada Cell 1.
3. Hasil tersimpan di folder `hasil_uts/` dan `hasil_uas/`, lalu Cell 15 mengemasnya menjadi `hasil_uts_uas.zip`.
