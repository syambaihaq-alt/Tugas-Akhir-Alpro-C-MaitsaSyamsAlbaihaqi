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

## 3. Pseudocode Alur Utama
```
MULAI
  Siapkan array vitamin (kapasitas 20) dan jumlah = 5 (data contoh)
  ULANGI
    Tampilkan menu
    Baca pilihan
    JIKA pilihan = 1, panggil tambahData
    JIKA pilihan = 2, panggil tampilData
    JIKA pilihan = 3, panggil tandaiDiminum
    JIKA pilihan = 4, panggil cekTerlewat
    JIKA pilihan = 5, panggil urutkanJam
    JIKA pilihan = 6, panggil cariVitamin
    JIKA pilihan salah, tampilkan "Pilihan tidak valid"
  SAMPAI pilihan = 0
  Tampilkan pesan keluar
SELESAI
```

## 4. Kendala dan Perbaikan
(isi nanti saat koding)
