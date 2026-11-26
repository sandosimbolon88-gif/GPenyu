# Kalkulator SROI

Aplikasi untuk menyusun **usulan program** dan **mengevaluasi** hasilnya dengan metode *Social Return on Investment* (SROI), lalu menyiapkan **laporan untuk mitra CSR**.

Bentuknya satu file HTML: dibuka di browser, jalan **tanpa internet**, tanpa instalasi atau akun. Cara hitungnya mengikuti worksheet SROI konsultan dan sudah dicocokkan dengan enam program di worksheet tersebut.

## Mulai dalam 5 langkah

1. Unduh **[Kalkulator-SROI.html](Kalkulator-SROI.html)**, lalu buka dengan Chrome atau Edge (double-click).
2. Pelajari program **CONTOH** yang terbuka otomatis (semua angkanya dummy), atau klik **+ Baru** untuk program sendiri.
3. Di tab **Program**, pilih tahap: **Usulan** untuk proposal, **Evaluasi** untuk menilai program yang sudah berjalan.
4. Ikuti nomor tab dari kiri ke kanan. Progres tiap langkah terlihat di **Ikhtisar**.
5. Simpan pekerjaan: **File ▾ → Simpan program ke file (.json)**.

> **Simpan file JSON setiap selesai bekerja.** Data juga tersimpan otomatis di browser, tapi bisa hilang kalau riwayat browser dihapus atau ganti komputer.

## Isi folder ini

| File | Kegunaan |
| --- | --- |
| [Kalkulator-SROI.html](Kalkulator-SROI.html) | Aplikasinya. Cukup file ini yang dibagikan ke tim. |
| [contoh/CONTOH-Program-SROI.json](contoh/CONTOH-Program-SROI.json) | Data latihan. Buka lewat **File ▾ → Buka file program**. |
| [contoh/CONTOH-Laporan-Mitra.html](contoh/CONTOH-Laporan-Mitra.html) | Contoh laporan untuk mitra CSR, hasil tombol "Simpan laporan HTML". |
| [arsip/](arsip/) | Versi lama (1.1), hanya untuk arsip. |

## Tahap usulan dan evaluasi

| | Usulan | Evaluasi |
| --- | --- | --- |
| Dipakai untuk | Menyusun proposal | Menilai program yang sudah berjalan |
| Urutan tab | Program → Theory of Change → Stakeholder → Outcome & target → Anggaran → Keselarasan → Perkiraan SROI → Laporan | Program → Stakeholder → Anggaran → Outcome → Hasil → Sensitivitas → Theory of Change → Keselarasan → Review → Laporan |
| Angka | Target dan perkiraan (proyeksi) | Realisasi dan data terukur |

Program usulan yang sudah berjalan tidak perlu dibuat ulang: buka **Ikhtisar → Mulai evaluasi**. Angka usulan disimpan sebagai pembanding, lalu laporan menampilkan **usulan vs evaluasi**.

Tab yang tidak dipakai bisa disembunyikan di **⚙ Atur tampilan**. Ini hanya mengubah tampilan; data dan perhitungan tidak berubah.

## Mengisi

- **Bingung cara mengisi suatu kolom? Klik tombol `?` di sampingnya.** Isinya: apa itu, cara mengisi, contoh, dan yang perlu dihindari. Kotak biru 📘 di atas tiap tab berisi langkah singkatnya.
- **Theory of Change:** belum pernah menyusun? Pakai **🧭 Susun dengan panduan** (9 pertanyaan) atau pilih **template** yang paling mirip. Klik **✎** pada kotak untuk mengubah isi, menambah panah, dan indikator.
- **Kolom rupiah boleh diisi rumus** seperti di Excel, misalnya `30.928.000 × 28,1% × 15` atau `17.646.640 / 2`. Hasil hitungnya muncul di bawah kolom.
- **Urutan** stakeholder, input, outcome, lokasi, regulasi, SDGs, unit, dan kotak Theory of Change bisa diubah dengan menggeser tombol **⠿**.
- **Outcome yang belum bisa dirupiahkan** tetap dicatat: centang *Kualitatif*.
- **Manfaat bisnis (creating shared value)** dicatat di tab Keselarasan, terhubung ke outcome sosialnya, dengan status bukti (potensi → proyeksi → terukur → terverifikasi). Manfaat bisnis tidak menambah rasio SROI.

## Laporan untuk mitra CSR

Tab **Laporan** → klik **Ringkas untuk mitra CSR** → **Cetak / PDF** atau **Simpan laporan HTML**.

Pilihan "Ringkas untuk mitra CSR" tidak menampilkan catatan kelengkapan, review internal, serta PIC dan status koordinasi unit. Bagian lain bisa dicentang sendiri. **Periksa isinya sebelum dikirim.** File JSON dan CSV tetap membawa semua data, jadi jangan kirim keduanya ke pihak luar.

## Menyimpan dan bekerja bersama tim

| Kebutuhan | Caranya |
| --- | --- |
| Menyimpan atau memindahkan program | **File ▾ → Simpan program ke file (.json)** |
| Membuka file dari rekan | **File ▾ → Buka file program** |
| Cadangan semua program di browser | **File ▾ → Backup semua program** |
| Mengolah di Excel | **File ▾ → Ekspor peta dampak (CSV)** |
| Laporan untuk mitra | Tab **Laporan** → Cetak/PDF atau Simpan laporan HTML |

Tidak ada penyuntingan bersama secara langsung. Saran alur tim: satu orang menyusun dan menyimpan JSON, reviewer membuka file itu dan mengisi tab **Review**, lalu JSON dikembalikan ke penyusun.

## Cara hitung (ringkas)

```text
Nilai bersih tahun t  = nilai kotor × (1 − deadweight) × (1 − attribution) × (1 − displacement) × (1 − drop-off)
Nilai saat ini        = nilai tahun t × (1 + r)^(tahun acuan − t)     → untuk manfaat dan investasi
r                     = rata-rata BI Rate tahun-tahun yang dihitung
SROI                  = total manfaat saat ini ÷ total investasi saat ini
Payback (bulan)       = investasi saat ini ÷ (manfaat saat ini ÷ jumlah bulan periode)
```

Tahun acuan: tahun akhir untuk evaluasi, tahun awal untuk usulan. Rasio SROI-nya sama; yang berbeda hanya nilai rupiah yang ditampilkan.

Rasio **1 : 2** berarti estimasi nilai sosial sekitar Rp 2 untuk setiap Rp 1 investasi, dalam lingkup analisis. Ini bukan uang yang kembali ke perusahaan.

## Kalau ada masalah

| Masalah | Yang perlu diperiksa |
| --- | --- |
| Rasio belum muncul | Anggaran (tab Input) harus lebih dari 0 dan minimal satu outcome punya nilai. Lihat daftar peringatan di tab Hasil. |
| Outcome tidak masuk total | Di tab Stakeholder, kolom **Material?** untuk stakeholder-nya berisi "Tidak"; atau outcome dicentang *Kualitatif*. |
| Angka terbaca salah | Tulis `3.600.000` atau `3600000` untuk 3,6 juta; desimal pakai koma (`3,5`). Cek hasil bacaan di bawah kolom. |
| Tab tertentu tidak terlihat | Buka **⚙ Atur tampilan**, centang tabnya. |
| Data lama tidak muncul | Buka di browser dan komputer yang sama, atau buka file JSON cadangan. |

## Keterbatasan

- Satu rate (rata-rata) dipakai untuk semua tahun, seperti worksheet konsultan.
- Payback menganggap manfaat merata setiap bulan.
- Aplikasi tidak mengisi angka apa pun; semua angka dan sumbernya dari pengguna.
- Saran regulasi dan target SDGs hanya untuk mempercepat pengisian; nomor, pasal, dan status berlakunya perlu dicek ulang.
- Hasilnya bergantung pada mutu data dan asumsi. Checklist di aplikasi bukan sertifikasi atau assurance independen.

Rujukan: Cabinet Office (2012), *A Guide to Social Return on Investment*; Social Value International, *Principles of Social Value*; Porter & Kramer (2011), *Creating Shared Value*.
