# Deklarasi Penggunaan Kecerdasan Buatan (AI Usage Disclosure)

Dokumen ini disusun sebagai bentuk transparansi dan integritas akademik atas pemanfaatan alat bantu kecerdasan buatan generatif (*Generative AI*) selama pengerjaan tugas Ujian Tengah Semester (UTS) mata kuliah **Machine Learning**.

## 1. Rincian Peran AI vs. Pengerjaan Mandiri

Seluruh pemanfaatan AI dibatasi sebagai **mitra diskusi teknis, pencari referensi literatur, dan penyusun kerangka awal kode (*code scaffolding*)**. Seluruh eksekusi program, pengujian lokal, dan verifikasi hasil dilakukan secara mandiri.

| Tahap Pengerjaan | Kontribusi AI (Google Gemini) | Pengerjaan & Verifikasi Mandiri (Mahasiswa) |
| :--- | :--- | :--- |
| **1. Pemilihan Dataset & Paper Rujukan** | Membantu menyaring kandidat dataset dari Kaggle/UCI yang memenuhi kriteria (>1.000 baris, $\ge$5 kolom, memiliki paper rujukan klasik, dan selaras dengan algoritma dasar buku Tom M. Mitchell) serta memformat sitasi ke gaya **IEEE** (*Schlimmer, 1987*; *Iba et al., 1988*). | Meninjau kesesuaian dataset dengan ketentuan tugas, menentukan pilihan akhir pada *Mushroom Classification Dataset*, dan mengunduh file dataset (`mushrooms.csv`) secara langsung dari Kaggle. |
| **2. Pemahaman Domain & Metodologi** | Menjelaskan arti kode karakter tunggal pada atribut dataset jamur, konsep *One-Hot Encoding* untuk menghindari bias ordinal, pencegahan *data leakage* melalui `Pipeline`, serta perbedaan skema *batch split* (80:20) dengan *learning curve* (100–1.000 sampel) pada paper rujukan. | Memeriksa struktur aktual kolom dan distribusi kelas pada file CSV lokal, serta memvalidasi kesesuaian alur pemodelan dengan teori di buku *Machine Learning* (Tom M. Mitchell). |
| **3. Penyusunan Kode & Struktur Repositori** | Memberikan contoh struktur folder GitHub, kerangka kode Jupyter Notebook (`pandas` dan `scikit-learn`) untuk melatih *Decision Tree (Entropy)*, *Bernoulli Naive Bayes*, dan *k-Nearest Neighbor*, serta templat awal dokumentasi `README.md`. | Menyiapkan lingkungan kerja lokal, menyusun ulang dan menjalankan seluruh sel kode di Jupyter Notebook, memperbaiki penyesuaian jalur file (*path*), serta menyimpan artefak visualisasi hasil ke folder `results/`. |
| **4. Evaluasi & Pelaporan Hasil** | Menjelaskan cara membaca metrik evaluasi (*Accuracy, Precision, Recall, F1-Score*), aturan pohon keputusan (*feature importance* pada atribut `odor`), dan grafik kurva pembelajaran. | Menghasilkan angka metrik aktual dari eksekusi lokal, memperbarui tabel hasil di `README.md` sesuai output program yang sebenarnya, dan melakukan *commit* serta *push* ke repositori GitHub. |

---

## 2. Batasan Penggunaan AI (Apa yang Tidak Dilakukan AI)

Untuk menjaga keaslian eksperimen, perangkat AI **tidak** digunakan untuk:
1. Menjalankan kode Python, mengakses lingkungan komputer lokal, maupun memproses file `mushrooms.csv` secara langsung.
2. Menghasilkan, memanipulasi, atau mengarang angka metrik evaluasi eksperimen (seluruh angka pada tabel evaluasi berasal murni dari eksekusi Jupyter Notebook lokal).
3. Menggantikan proses verifikasi dan pemahaman mahasiswa terhadap alur kerja algoritma yang diimplementasikan.

---

## 3. Pernyataan Integritas Akademik

Saya menyatakan bahwa seluruh kode yang tersimpan di dalam repositori ini telah saya jalankan, uji, dan pahami alur kerjanya secara mandiri, serta seluruh hasil evaluasi yang dilaporkan merupakan keluaran asli dari eksekusi program pada data yang digunakan.