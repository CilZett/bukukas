# Panduan Buku Kas

## 1. Hosting gratis (GitHub Pages), sebaiknya dari komputer
1. Ekstrak `bukukas.zip` (klik kanan > Extract All).
2. Buat akun di https://github.com.
3. Klik **+** (kanan atas) > **New repository**. Nama: `bukukas`, pilih **Public**, klik **Create repository**.
4. Klik tautan **uploading an existing file**, seret semua isi folder (bukan file zip-nya), lalu **Commit changes**.
5. Buka **Settings > Pages**. Source: **Deploy from a branch**, Branch: **main**, folder **/(root)**, **Save**.
6. Tunggu beberapa menit, muat ulang halaman itu. Alamatnya: `https://NAMAKAMU.github.io/bukukas/`

Kode aplikasi terlihat publik, tetapi catatan keuanganmu hanya tersimpan di perangkatmu. Jangan unggah file backup ke repository.

## 2. Pasang di iPhone
1. Buka alamat tadi di **Safari**.
2. Tekan tombol **Bagikan** (kotak dengan panah ke atas; di iOS baru bisa ada di menu **...**).
3. Pilih **Tambah ke Layar Utama / Add to Home Screen**, lalu **Tambah**.
4. Buka dari ikon **Buku Kas** sekali saat masih online. Setelah itu bisa dipakai offline.

**Penting:** mulai mencatat dari ikon, bukan dari tab Safari, karena datanya bisa terpisah. Menghapus ikon ikut menghapus data, jadi backup dulu.

## 3. Pasang di Windows
Buka alamat yang sama di Edge atau Chrome, lalu klik ikon **Instal** di bilah alamat.

## 4. Backup dan pindah perangkat
- **Data & backup > Export backup (JSON)**. Di iPhone pilih **Simpan ke File > iCloud Drive**.
- iPhone dan Windows **tidak sinkron otomatis**. Untuk memindahkan data: export di satu perangkat, import di perangkat lain. Import menggabungkan data; catatan yang sudah dihapus bisa muncul lagi dari backup lama.
- CSV memakai pemisah titik koma (`;`) dan hanya untuk dibuka di Excel, tidak bisa di-import kembali.

## 5. Memperbarui aplikasi
Unggah file baru ke repository yang sama. Buka aplikasi saat online, tutup, lalu buka lagi.
