# Rekap Data Karyawan

Latihan mandiri terpandu di bidang administrasi umum: merapikan, merekap, dan melaporkan data karyawan sintetis (Desember 2026).

## Tujuan

Menunjukkan kemampuan mengubah data mentah menjadi data rapi dan laporan yang siap disampaikan.

## Sumber Data

[Messy Employee Dataset](https://www.kaggle.com/datasets/desolution01/messy-employee-dataset) dari Kaggle, lisensi CC0 1.0. Seluruh data bersifat sintetis. Jumlah data: 1.020 baris.

## Isi Repositori

| File | Keterangan |
| --- | --- |
| [Latihan_Data_Karyawan.xlsx](Latihan_Data_Karyawan.xlsx) | Data, tabel referensi, rekap, dan PivotTable |
| [Memo_Rekap_Karyawan_Ragil.pdf](Memo_Rekap_Karyawan_Ragil.pdf) | Memo satu halaman |
| [Presentasi_Rekap_Karyawan_Ragil.pdf](Presentasi_Rekap_Karyawan_Ragil.pdf) | Presentasi tiga slide |

## Langkah Pengerjaan

1. **Excel Online:** memisahkan departemen dan wilayah (`LEFT`, `MID`, `FIND`), mengambil penanggung jawab (`VLOOKUP`), menandai gaji tidak valid (`IF`), merekap status (`COUNTIFS`), mewarnai data Pending (pemformatan bersyarat), dan mencocokkan rekap dengan PivotTable.
2. **Word Online:** menyusun memo berisi temuan, tindak lanjut, dan tabel rekap.
3. **PowerPoint Online:** menyajikan ringkasan, grafik per departemen, dan tindak lanjut.

Nama penanggung jawab pada sheet Referensi adalah nama rekaan.

## Hasil

| Status | Jumlah |
| --- | --- |
| Active | 352 |
| Inactive | 312 |
| Pending | 356 |
| **Total** | **1.020** |

Ditemukan 24 data gaji tidak valid yang perlu dicek.

## Bantuan AI

Proyek ini dikerjakan dengan bantuan AI (Claude) untuk mempercepat proses belajar: pemilihan langkah, rumus, teks memo dan presentasi, penyiapan file Excel awal, serta penyusunan README. Eksekusi di Excel, Word, dan PowerPoint Online dilakukan secara mandiri.

## Batasan

- Data `Age` yang kosong tidak dilengkapi.
- Nomor telepon bernilai negatif tidak diperbaiki.
- Tidak mencakup analisis lanjutan, machine learning, atau dashboard.