# Changelog — Panel Zayy

Semua perubahan penting pada halaman Panel Zayy dicatat di sini.
Format tanggal: DD MMM YYYY (WIB).

## 27 Des 2026

### Ditambahkan
- Kartu kontak **Jika ada kendala, hubungi saya lewat WhatsApp** di bagian bawah halaman, dengan tautan langsung ke chat WhatsApp (nomor tidak ditampilkan di halaman).
- Pencarian **Menu Aplikasi** di atas daftar aplikasi: mengetik akan memfilter kartu aplikasi, dan daftar label/autocomplete bisa dipilih untuk langsung membuka aplikasi (bisa juga lewat keyboard panah + Enter). Tombol **Pilih** di kolom pencarian membuka daftar label aplikasi tanpa perlu mengetik; ada tombol hapus pencarian dan pesan bila tidak ada yang cocok; indikator dot halaman menyesuaikan hasil filter.
- Indikator **dot halaman** Menu Aplikasi dibatasi maksimal **3 dot**, dot aktif diberi animasi **zoom in/out** halus (`@keyframes dotZoom`, skala 0.85 ↔ 1.2) dan dot lain membesar saat hover; animasi otomatis berhenti bila pengguna memilih `prefers-reduced-motion`.
- Aplikasi **Auto Crop** di Menu Aplikasi, mengarah ke https://autocrop-ivory.vercel.app dengan aksen oranye dan chip **Public**.
- Jumlah aplikasi di footer menjadi **7 aplikasi**; meta description dan paragraf perkenalan menyebut Auto Crop.
- Aplikasi **Kalkulator** di Menu Aplikasi, mengarah ke https://kalkulator-tawny.vercel.app dengan aksen lime dan chip **Public**.
- Jumlah aplikasi di footer menjadi **6 aplikasi**; meta description dan paragraf perkenalan menyebut Kalkulator.
- Tombol **Changelog** di footer yang membuka pop-up riwayat perubahan, jadi halaman tetap ringkas dan tidak memanjang ke bawah. Pop-up dibatasi 3 pembaruan terbaru, isi lebih panjang bisa digulir di dalam pop-up, plus tautan ke file ini untuk riwayat lengkap.
- Indikator **dot halaman** di bawah Menu Aplikasi (menggantikan pill "geser ↔" dan scrollbar/seekbar yang dihapus): dot aktif memanjang dan menyala mint, bisa diketuk untuk pindah halaman, dan otomatis muncul hanya saat daftar aplikasi memang bisa digeser ke samping.

### Diubah
- Istilah pada kartu profil dan kartu dukungan Ko-fi diganti menjadi **"proyek"** dan **"pembaruan berikutnya"**.
- **Menu Aplikasi** menjadi carousel kartu yang bisa digeser ke samping: 4 kartu terlihat per layar di ≥640px, 2 kartu di HP, dengan indikator **dot halaman** di bawahnya (bisa diketuk untuk pindah halaman); scrollbar/seekbar tetap disembunyikan.
- Keterangan/deskripsi tiap aplikasi tampil di dalam kartu (sebelumnya disembunyikan untuk pembaca layar).
- **Menu Aplikasi** memakai gaya baru: strip kartu horizontal ramping (ikon berwarna di kiri, nama + chip di kanan), lebar kartu menyesuaikan panjang nama, nama aplikasi selalu satu baris, dengan scroll-snap; scrollbar disembunyikan (`scrollbar-width: none`, `::-webkit-scrollbar { display: none }`).
- Indikator geser di bawah Menu Aplikasi kini berupa deretan **dot** halaman.
- **Dukung Saya** kembali ke gaya kartu vertikal: ikon 40px dengan latar gradasi coral/oranye, judul 15px, deskripsi 12.5px, chevron `›` diganti ikon panah kanan-atas (↗) dalam lingkaran 30px yang bergerak diagonal saat hover.
- Jarak antar bagian dirapatkan (label section, kartu dukungan, footer).
- Tag di kartu perkenalan dirapatkan agar muat satu baris.

### Diperbaiki
- Warna biru saat tombol **Changelog** diklik dihilangkan: `-webkit-tap-highlight-color: transparent`, ikon pop-up Changelog diubah dari biru ke mint, focus ring/outline biru pada dialog, tombol tutup, dan tautan riwayat dihapus, serta warna seleksi teks diganti mint.
- Kartu Dukung Saya menyempit di layar ≥640px karena aturan lebar tile `.menu li` dari media query ikut mengenainya.
- Halaman melebar dan terpotong di layar sempit karena deretan tile aplikasi memaksa lebar minimum; grid diubah ke `minmax(0, 1fr)` dengan `min-width: 0` pada kontainer.
- Jarak judul–deskripsi di kartu Dukung Saya terlalu jauh karena mewarisi `min-height` dari tile dock.
- Ditambahkan penyesuaian khusus layar sangat sempit (≤380px).

## 26 Des 2026

### Ditambahkan
- Aplikasi **Kompres Foto & Video** di Menu Aplikasi, mengarah ke https://compress-khaki.vercel.app/ dengan aksen pink dan chip **Public**.
- Teks perkenalan dan meta description menyebut aplikasi Kompres Foto & Video.
- Jumlah aplikasi di footer menjadi **5 aplikasi**.

### Diubah
- Daftar Menu Aplikasi dan Dukung Saya beberapa kali diubah gaya:
  - kartu vertikal → grid 2 kolom → menu grup → carousel kartu horizontal → rail pill → dock ikon horizontal → strip kartu ramping (27 Des).
- Dukung Saya dikembalikan ke gaya kartu vertikal awal setelah sempat beberapa kali berubah gaya.
- Tata letak desktop memakai kolom kiri lebih ringkas (`0.88fr`) dan kolom kanan lebih lebar (`1.12fr`).

## 22 Des 2026

### Rilis awal
- Halaman Panel Zayy: profil singkat, tautan aplikasi (Tabungan Kelas, Rekap Check Nilai, Undian Nama, Kalender), unduhan APK Panel Zayy, serta tautan dukungan Ko-fi dan Saweria.
- Tema gelap dengan aksen warna per aplikasi, jam & tanggal berjalan, animasi masuk bertahap.
- Label "Dibuat oleh Saya, dibantu AI".
