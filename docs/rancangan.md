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
