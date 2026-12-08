# Kalkulator Hukum Faraday 2

Kalkulator web sederhana untuk menghitung massa zat yang mengendap pada elektrolisis dan membandingkan dua zat berdasarkan Hukum Faraday 2. Seluruh kode ada dalam satu file HTML tanpa pustaka tambahan.

## Dasar Teori

Hukum Faraday 2 menyatakan bahwa massa zat yang diendapkan oleh muatan listrik yang sama berbanding lurus dengan massa ekuivalennya.

- Massa ekuivalen: e = Ar / n
- Perbandingan massa: m₁ : m₂ = e₁ : e₂
- Massa endapan: m = (Ar / n) × (I × t / F)

Keterangan:

- m = massa zat yang mengendap (gram)
- Ar = massa atom relatif
- n = valensi atau jumlah elektron yang terlibat
- I = arus listrik (ampere)
- t = waktu (detik)
- F = konstanta Faraday, 96.500 C/mol

## Fitur

- Mode 1, Massa dari arus: masukkan Ar, valensi, arus, dan waktu untuk mendapatkan massa endapan, muatan listrik, massa ekuivalen, dan mol elektron.
- Mode 2, Bandingkan dua zat: masukkan massa zat 1 beserta Ar dan valensi kedua zat untuk mendapatkan massa zat 2.
- Validasi input: kolom kosong atau nol akan menampilkan pesan kesalahan.
- Mendukung mode terang dan gelap sesuai pengaturan perangkat.
- Tampilan responsif untuk layar ponsel.

## Cara Menjalankan

1. Salin kode ke sebuah file bernama index.html.
2. Buka file tersebut di browser.
3. Tidak perlu instalasi, server, atau koneksi internet.

## Cara Menggunakan

1. Pilih tab Massa dari arus atau Bandingkan dua zat.
2. Isi semua kolom dengan angka lebih dari 0.
3. Tekan tombol Hitung.
4. Baca hasil beserta rincian perhitungannya di bawah tombol.

## Contoh

Mode 1: tembaga (Ar 63,5, n 2) dialiri arus 2 A selama 1930 detik menghasilkan massa endapan 1,27 gram.

Mode 2: jika perak (Ar 107,9, n 1) mengendap 4,316 gram, maka tembaga (Ar 63,5, n 2) yang dialiri muatan sama mengendap 1,27 gram.

## Asumsi

- Arus konstan selama elektrolisis.
- Seluruh muatan dipakai untuk mengendapkan zat (efisiensi arus 100%).
- Pada mode 2, kedua sel dirangkai seri sehingga muatannya sama.

## Struktur File

- index.html : HTML, CSS, dan JavaScript dalam satu file
- README.md : dokumentasi ini

## Lisensi

Bebas digunakan untuk keperluan belajar dan mengajar.
