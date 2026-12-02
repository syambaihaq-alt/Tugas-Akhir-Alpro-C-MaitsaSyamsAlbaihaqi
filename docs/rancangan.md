# Rancangan: Sistem Jadwal Minum Vitamin

## 1. Rancangan Struct
Struct bernama Vitamin menyimpan data satu jadwal minum vitamin:

| Atribut | Tipe | Keterangan |
|---|---|---|
| nama | teks | nama vitamin, misalnya Imboost |
| jam | angka bulat | jam minum, 0 - 23 |
| status | angka bulat | 0 = belum diminum, 1 = sudah diminum |

Semua jadwal disimpan dalam array dengan kapasitas 20 data,
dan variabel jumlah mencatat banyaknya data yang sudah terisi.

Contoh satu data: nama = Imboost, jam = 8, status = 0.

## 2. Daftar Fungsi
| Fungsi | Tanggung jawab |
|---|---|
| tampilMenu | Menampilkan pilihan menu |
| tambahData | Menambah jadwal dengan validasi (jam 0-23, kapasitas 20) |
| tampilData | Menampilkan semua jadwal |
| tandaiDiminum | Mengubah status vitamin menjadi sudah |
| cekTerlewat | Menampilkan vitamin yang jamnya lewat dan belum diminum |
| urutkanJam | Mengurutkan jadwal dari jam paling awal (bubble sort) |
| cariVitamin | Mencari jadwal berdasarkan nama (sequential search) |

## 3. Flowchart Alur Utama
```mermaid
flowchart TD
    A([Mulai]) --> B[Siapkan array 20 data dan jumlah = 5]
    B --> C[Tampilkan menu]
    C --> D[/Baca pilihan/]
    D --> E{Pilihan}
    E -->|1| F[tambahData]
    E -->|2| G[tampilData]
    E -->|3| H[tandaiDiminum]
    E -->|4| I[cekTerlewat]
    E -->|5| J[urutkanJam]
    E -->|6| K[cariVitamin]
    E -->|salah| L[Tampilkan pilihan tidak valid]
    E -->|0| M[Tampilkan pesan keluar]
    F --> C
    G --> C
    H --> C
    I --> C
    J --> C
    K --> C
    L --> C
    M --> N([Selesai])
```

## 4. Kendala dan Perbaikan
(isi nanti saat koding)
