# Network Resilience Analyzer

## 1. Informasi Proyek

**Nama Proyek:** Network Resilience Analyzer  
**Mata Kuliah:** Praktikum Struktur Data  
**Nama Tim:** KataYoelTim7

**Deskripsi:**

Network Resilience Analyzer merupakan program berbasis terminal yang digunakan untuk merepresentasikan topologi jaringan komputer dan menganalisis konektivitasnya melalui simulasi kegagalan perangkat maupun koneksi.

### Anggota Kelompok

| No. | Nama Anggota | Akun GitHub |
|:---:|---|---|
| 1 | Syilfa Alamsyah | [syilfaalamsyahx](https://github.com/syilfaalamsyahx) |
| 2 | Husni Mubarak | [HusniAja211](https://github.com/HusniAja211) |
| 3 | Yoel Hamonangan Lingga | - |
| 4 | Archibald Protosov | [arch-user0001](https://github.com/arch-user0001) |

## 2. Compiler dan Versi

Program dikembangkan menggunakan bahasa pemrograman **C** dengan GCC sebagai compiler.

Untuk memeriksa versi GCC, jalankan perintah berikut:

```bash
gcc --version
```

Informasi lingkungan pengembangan:

- **Bahasa Pemrograman:** C
- **Compiler:** GCC
- **Versi GCC:** Sesuai compiler yang digunakan.
- **Sistem Operasi:** Linux

## 3. Struktur Data dan Algoritma

### Struktur Data

| Struktur Data | Penggunaan |
|---|---|
| Array | Menyimpan daftar perangkat, status kunjungan, jarak, dan antrean BFS. |
| Linked List | Menyimpan daftar koneksi setiap perangkat menggunakan adjacency list. |
| Queue | Menyimpan antrean perangkat yang akan dikunjungi selama proses BFS. |
| Graph | Merepresentasikan perangkat dan hubungan koneksi dalam jaringan. |

Graph direpresentasikan menggunakan **Adjacency List**. Setiap perangkat memiliki linked list yang menyimpan daftar perangkat lain yang terhubung dengannya.

Graph bersifat tidak berarah (*undirected graph*), sehingga setiap koneksi disimpan dalam dua arah.

Queue diimplementasikan menggunakan array dengan mekanisme `front` dan `rear`.

### Algoritma

**1. Breadth-First Search (BFS)**

Digunakan untuk menelusuri perangkat yang saling terhubung dan menghitung jumlah *Connected Components* dalam jaringan.

BFS juga digunakan untuk menganalisis perubahan konektivitas ketika terjadi simulasi kegagalan perangkat maupun koneksi.

**2. Dijkstra (Shortest Path)**

Digunakan untuk mencari jalur dengan total bobot terkecil antara perangkat asal dan perangkat tujuan.

Algoritma Dijkstra dipilih karena bobot setiap koneksi bernilai positif. Implementasinya menggunakan pendekatan *Greedy* dengan memilih perangkat yang memiliki jarak sementara terkecil pada setiap iterasi.

## 4. Kompilasi dan Menjalankan Program

Pastikan GCC sudah terpasang dan terminal berada di direktori utama proyek.

### Linux

**Kompilasi:**

```bash
gcc main.c -o network_resilience_analyzer
```

**Menjalankan program:**

```bash
./network_resilience_analyzer
```

### Windows (GCC/MinGW)

**Kompilasi:**

```bash
gcc main.c -o network_resilience_analyzer.exe
```

**Menjalankan program:**

```bash
network_resilience_analyzer.exe
```

## 5. Petunjuk Penggunaan Menu

Setelah program dijalankan, menu utama akan ditampilkan di terminal.

| Pilihan | Fitur | Deskripsi |
|:---:|---|---|
| 1 | Tambah perangkat | Menambahkan perangkat baru ke dalam jaringan dengan memasukkan nama perangkat. |
| 2 | Tambah koneksi | Menghubungkan dua perangkat yang telah terdaftar dengan menentukan bobot koneksi. |
| 3 | Tampilkan topologi jaringan | Menampilkan seluruh perangkat, status perangkat, dan daftar koneksinya. |
| 4 | Analisis konektivitas | Menghitung jumlah Connected Components menggunakan BFS. |
| 5 | Simulasi kegagalan perangkat | Menonaktifkan sementara perangkat dan menganalisis perubahan konektivitas jaringan. |
| 6 | Simulasi kegagalan koneksi | Memutus sementara koneksi antara dua perangkat dan menganalisis perubahan konektivitas jaringan. |
| 7 | Cari jalur terpendek | Mencari jalur dengan total bobot terkecil antara dua perangkat menggunakan Dijkstra. |
| 0 | Keluar | Mengakhiri program. |

### Alur Penggunaan

1. Jalankan program melalui terminal.
2. Tambahkan beberapa perangkat melalui menu **Tambah perangkat**.
3. Hubungkan perangkat melalui menu **Tambah koneksi**.
4. Periksa susunan jaringan melalui menu **Tampilkan topologi jaringan**.
5. Jalankan **Analisis konektivitas** untuk mengetahui kondisi keterhubungan jaringan.
6. Gunakan **Simulasi kegagalan perangkat** atau **Simulasi kegagalan koneksi** untuk mengamati dampak kegagalan terhadap jaringan.
7. Gunakan **Cari jalur terpendek** untuk mengetahui jalur dengan total bobot minimum antara dua perangkat.
8. Pilih menu **0. Keluar** untuk mengakhiri program.

## 6. Skenario Pengujian

| ID | Skenario Pengujian | Masukan / Kondisi | Jenis Pengujian |
|---|---|---|---|
| TC-01 | Menambahkan perangkat baru ke dalam jaringan. | Memasukkan nama perangkat `Router A`. | Valid Input |
| TC-02 | Menambahkan koneksi antara dua perangkat. | Memasukkan dua perangkat yang sudah terdaftar dan bobot koneksi sebesar 10. | Valid Input |
| TC-03 | Menganalisis konektivitas setelah kegagalan perangkat. | Menonaktifkan perangkat yang menjadi penghubung beberapa perangkat dalam jaringan. | Functional Testing |
| TC-04 | Mencari jalur terpendek antara dua perangkat. | Memasukkan perangkat asal dan tujuan yang memiliki beberapa kemungkinan jalur dengan bobot berbeda. | Functional Testing |
| TC-05 | Memvalidasi bobot koneksi yang tidak sesuai. | Memasukkan bobot koneksi sebesar 0. | Invalid Input |

Pengujian dilakukan untuk memastikan setiap fitur berjalan sesuai dengan fungsinya serta mampu menangani masukan yang tidak valid.

## 7. Batasan Program

- Kapasitas maksimum perangkat adalah 20 perangkat.
- Setiap perangkat memiliki nama dengan kapasitas maksimum 30 karakter.
- Koneksi antarperangkat menggunakan bobot positif.
- Graph bersifat tidak berarah (*undirected graph*).
- Algoritma Dijkstra digunakan untuk koneksi dengan bobot positif.
- Simulasi kegagalan dilakukan terhadap satu perangkat atau satu koneksi dalam satu waktu.
- Perangkat dan koneksi yang mengalami kegagalan hanya dinonaktifkan sementara dan akan dipulihkan setelah simulasi selesai.
- Analisis konektivitas menggunakan algoritma BFS untuk menghitung jumlah *Connected Components*.

## 8. Tujuan Pembuatan

Proyek Network Resilience Analyzer dibuat untuk menerapkan konsep struktur data Graph, Array, Linked List, dan Queue serta algoritma Breadth-First Search (BFS) dan Dijkstra dalam studi kasus analisis ketahanan jaringan komputer.

Melalui proyek ini, pengguna dapat merepresentasikan topologi jaringan, menganalisis konektivitas, menyimulasikan kegagalan perangkat maupun koneksi, serta mencari jalur terpendek dalam jaringan.