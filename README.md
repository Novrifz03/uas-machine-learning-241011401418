# uas-machine-learning-241011401418

## Identitas Mahasiswa
- **Nama:** Novri Faudzan Pratama
- **NIM:** 241011401418
- **Kelas:** 05TPLE005

## Deskripsi
Repository ini dibuat untuk memenuhi tugas Ujian Akhir Semester (UAS) mata kuliah Machine Learning. Praktikum ini membahas penerapan beberapa metode machine learning, yaitu K-Means Clustering, Principal Component Analysis (PCA), dan Q-Learning.

## Materi dan Metode

### 1. K-Means Clustering
Melakukan pengelompokan pelanggan kedai kopi berdasarkan jumlah kunjungan dan jumlah belanja. Data terlebih dahulu disamakan skalanya menggunakan StandardScaler.

### 2. PCA dan K-Means
Melakukan penyederhanaan data smartphone yang memiliki tujuh fitur menjadi beberapa komponen utama menggunakan PCA. Setelah itu, data dikelompokkan menggunakan K-Means.

### 3. Q-Learning
Menerapkan pembelajaran penguatan pada sebuah peta labirin. Agent dilatih untuk menemukan jalan menuju tujuan dengan mempertimbangkan reward dan hukuman dari setiap tindakan.

## Ringkasan Hasil

- **K-Means Data Kopi:** Jumlah cluster terbaik adalah 4 dengan nilai silhouette sebesar 0,632517.
- **PCA Smartphone:** Dua komponen utama menjelaskan sekitar 78,95% variasi data. Dengan tiga komponen, nilainya mencapai sekitar 85,81%.
- **K-Means Smartphone:** Jumlah cluster terbaik adalah 4 dengan nilai silhouette sebesar 0,709143.
- **Q-Learning:** Agent berhasil menemukan tujuan dalam 10 langkah dengan total reward 11 tanpa melewati area lumpur.

## Daftar File

| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook berisi kode, proses pengujian, dan analisis |
| `Kopi_Data.csv` | Dataset pelanggan kedai kopi |
| `Smartphone_Data.csv` | Dataset spesifikasi smartphone |
| `Maze_Map.csv` | Dataset peta labirin |
| `README.md` | Informasi dan ringkasan tugas |

## Kesimpulan
Melalui praktikum ini, saya mempelajari cara mengelompokkan data menggunakan K-Means, menyederhanakan data menggunakan PCA, dan melatih agent menggunakan Q-Learning. Dari hasil pengujian, setiap metode memiliki kegunaan yang berbeda sesuai dengan permasalahan yang diselesaikan.
