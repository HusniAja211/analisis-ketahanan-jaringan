# Network Resilience Analyzer

## 1. Informasi Proyek

**Nama Proyek:** Network Resilience Analyzer  
**Mata Kuliah:** Praktikum Struktur Data  
**Deskripsi Singkat:** Program berbasis terminal untuk merepresentasikan topologi jaringan komputer dan menganalisis konektivitasnya melalui simulasi kegagalan perangkat maupun koneksi.

### Anggota Kelompok

Isi identitas seluruh anggota kelompok yang berkontribusi pada proyek.

Nama Tim: KataYoelTim7

### Anggota Kelompok

**Nama Tim:** KataYoelTim7

| No. | Nama Anggota | Akun GitHub |
|:---:|---|---|
| 1 | Syilfa Alamsyah | [GitHub]https://github.com/syilfaalamsyahx |
| 2 | Husni Mubarak | [GitHub]https://github.com/HusniAja211 |
| 3 | Yoel Hamonangan Lingga | [GitHub](https://github.com/username) |
| 4 | Archibald Protosov | [GitHub]https://github.com/arch-user0001 |
| 5 | [Nama Anggota 5] | [GitHub](https://github.com/username) |

## 2. Compiler dan Versi

Program ini ditulis menggunakan bahasa **C** dan dapat dikompilasi menggunakan GCC.

Periksa compiler yang terpasang dengan perintah:

```bash
gcc --version
```

Catat versi GCC yang digunakan saat pengujian pada bagian berikut:

- **Compiler:** GCC
- **Versi:** [Isi sesuai hasil `gcc --version`]
- **Sistem Operasi:** [Isi sistem operasi yang digunakan]

> **Catatan:** Jika ketentuan UAS mewajibkan C++, konfirmasikan terlebih dahulu kepada dosen bahwa penggunaan bahasa C diperbolehkan. Source code proyek ini menggunakan sintaks bahasa C.

## 3. Struktur Data dan Algoritma

### Struktur Data

| Struktur Data | Penggunaan |
|---|---|
| Array | Menyimpan daftar perangkat dan data sementara algoritma. |
| Linked List | Menyimpan daftar koneksi setiap perangkat melalui *adjacency list*. |
| Queue | Menyimpan antrean perangkat yang akan dikunjungi saat BFS. |
| Graph | Merepresentasikan perangkat dan hubungan koneksi dalam jaringan. |

Graph direpresentasikan menggunakan **adjacency list**. Setiap perangkat memiliki linked list yang berisi koneksi-koneksi yang terhubung dengannya. Queue pada BFS diimplementasikan menggunakan array.

### Algoritma

- **Breadth-First Search (BFS):** menelusuri graph untuk menemukan kelompok perangkat yang saling terhubung dan menghitung *Connected Components*.
- **Dijkstra:** mencari jalur dengan total bobot terkecil antara perangkat asal dan tujuan. Algoritma ini digunakan karena bobot koneksi bernilai positif.

## 4. Kompilasi dan Menjalankan Program

Pastikan GCC sudah terpasang dan terminal berada di direktori proyek.

### Linux

Jika seluruh kode program berada dalam satu file bernama `main.c`, jalankan:

```bash
gcc main.c -o network_resilience_analyzer
```

Setelah proses kompilasi berhasil, jalankan program dengan:

```bash
./network_resilience_analyzer
```

### Windows (GCC/MinGW)

Kompilasi program:

```bash
gcc main.c -o network_resilience_analyzer.exe
```

Jalankan program:

```bash
network_resilience_analyzer.exe
```

> Jika source code disimpan dalam beberapa file `.c`, sertakan seluruh file sumber yang diperlukan pada perintah kompilasi. Sesuaikan nama file dan perintah dengan susunan proyek yang digunakan.

## 5. Petunjuk Penggunaan Menu

Setelah program dijalankan, menu utama akan ditampilkan di terminal. Masukkan nomor menu sesuai fitur yang ingin digunakan.

| Pilihan Menu | Fitur | Petunjuk Penggunaan |
|---:|---|---|
| 1 | Tambah perangkat | Masukkan nama perangkat yang ingin ditambahkan ke jaringan. |
| 2 | Tambah koneksi | Masukkan nama dua perangkat yang sudah terdaftar, kemudian masukkan bobot koneksi positif. |
| 3 | Tampilkan topologi | Pilih menu untuk melihat daftar perangkat, status, dan koneksi jaringan. |
| 4 | Analisis konektivitas | Pilih menu untuk menghitung jumlah *Connected Components* pada jaringan menggunakan BFS. |
| 5 | Simulasi kegagalan perangkat | Pilih perangkat yang ingin dinonaktifkan sementara, kemudian amati perubahan konektivitas jaringan. |
| 6 | Simulasi kegagalan koneksi | Pilih koneksi yang ingin dinonaktifkan sementara, kemudian amati perubahan konektivitas jaringan. |
| 7 | Pencarian jalur terpendek | Masukkan perangkat asal dan tujuan untuk mencari jalur dengan total bobot minimum menggunakan Dijkstra. |
| 8 | Keluar | Pilih menu untuk mengakhiri program. |

### Alur Penggunaan yang Disarankan

1. Jalankan program.
2. Tambahkan beberapa perangkat melalui menu **Tambah perangkat**.
3. Hubungkan perangkat melalui menu **Tambah koneksi**.
4. Periksa susunan jaringan melalui menu **Tampilkan topologi**.
5. Jalankan **Analisis konektivitas** untuk mengetahui apakah jaringan terhubung.
6. Coba **Simulasi kegagalan perangkat** atau **Simulasi kegagalan koneksi** untuk melihat dampak kegagalan terhadap jaringan.
7. Gunakan **Pencarian jalur terpendek** untuk mengetahui jalur dengan total bobot minimum antara dua perangkat.
8. Pilih **Keluar** untuk mengakhiri program.

> Nomor dan nama menu pada tabel di atas mengikuti susunan fitur yang direncanakan. Pastikan kembali kesesuaiannya dengan nomor dan teks menu pada source code final sebelum README dikumpulkan.

## 6. Skenario Pengujian

| ID | Skenario Pengujian | Masukan / Kondisi | Jenis Pengujian |
|---|---|---|---|
| TC-01 | Menambahkan perangkat baru ke dalam jaringan. | Memilih menu tambah perangkat, kemudian memasukkan nama perangkat `Router A`. | *Valid Input* |
| TC-02 | Menambahkan koneksi antara dua perangkat yang sudah terdaftar. | Memilih menu tambah koneksi, memasukkan dua nama perangkat yang valid, kemudian memberikan bobot koneksi sebesar 10. | *Valid Input* |
| TC-03 | Menganalisis konektivitas jaringan setelah salah satu perangkat penghubung dinonaktifkan. | Membuat jaringan yang seluruh perangkatnya terhubung, kemudian menonaktifkan perangkat yang menjadi penghubung jaringan. | *Boundary Case* |
| TC-04 | Mencari jalur terpendek antara dua perangkat dalam jaringan. | Memasukkan perangkat asal dan tujuan yang memiliki beberapa kemungkinan jalur dengan bobot berbeda. | *Valid Input* |
| TC-05 | Memvalidasi penambahan koneksi dengan bobot yang tidak sesuai. | Memasukkan dua perangkat yang valid, kemudian memberikan bobot koneksi sebesar `0`. | *Boundary Case* |

Jalankan setiap skenario dan catat keluaran aktual program. Status pengujian hanya ditetapkan **Pass** apabila hasil aktual sesuai dengan hasil yang diharapkan.

## 7. Batasan Program

- Kapasitas maksimum perangkat adalah 20 perangkat.
- Koneksi antarperangkat menggunakan bobot positif.
- Graph bersifat tak berarah (*undirected graph*).
- Dijkstra digunakan untuk bobot positif; bobot negatif tidak didukung.
- Simulasi kegagalan dilakukan terhadap satu perangkat atau satu koneksi dalam satu waktu.
- Analisis konektivitas dilakukan dengan menghitung *Connected Components* menggunakan BFS.
- Program menyimulasikan kegagalan dan memeriksa perubahan konektivitas. Program belum menghitung nilai matematis minimum *Vertex Connectivity* \(\kappa(G)\) atau *Edge Connectivity* \(\lambda(G)\).

## 8. Tujuan Pembuatan

Proyek ini dibuat untuk memenuhi tugas akhir Praktikum Struktur Data serta menerapkan konsep struktur data Graph, Array, Linked List, dan Queue, disertai algoritma BFS dan Dijkstra dalam studi kasus analisis ketahanan jaringan komputer.
