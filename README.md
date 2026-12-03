# CaliSphere

> Pemandu hidup sehat dengan olahraga kalistenik

## Deskripsi Singkat

**CaliSphere** adalah aplikasi desktop berbasis Python (Tkinter) yang memandu pengguna berlatih kalistenik, yaitu latihan kebugaran yang memakai berat badan sendiri sebagai beban sehingga bisa dilakukan di mana saja tanpa alat. Aplikasi ini menyediakan panduan gerakan lengkap dengan ikon *stickman*, deskripsi, dan cara melakukan, serta timer latihan otomatis yang mengatur durasi latihan dan istirahat untuk setiap gerakan.

Pengguna dapat memilih tingkat latihan sesuai kemampuan: Mudah (pemula), Sedang (terbiasa), atau Sulit (terlatih).

## Daftar Fitur

### 1. Tiga Tingkat Latihan
| Mode | Sasaran | Gerakan |
|------|---------|---------|
| **Mudah** | Pemula | Wall Pushup, Knee Pushup, Squat, Lunge, Plank |
| **Sedang** | Terbiasa | Pushup, Pullup, Dips, Bulgarian Squat, Pike Pushup, Advanced Plank |
| **Sulit** | Terlatih | Handstand, Archer Pushup, Human Flag, L Sit, Pistol Squat |

### 2. Panduan Gerakan
- Setiap gerakan dilengkapi ikon *stickman* yang digambar langsung dengan kanvas Tkinter.
- Deskripsi singkat tiap gerakan, dengan tombol **Selengkapnya / Tutup** untuk menampilkan atau menyembunyikan penjelasan cara melakukan gerakan.
- Kartu informasi untuk setiap mode yang menjelaskan tujuan dan sasaran penggunanya.

### 3. Timer Latihan Otomatis
- Durasi latihan **30 detik** per gerakan.
- Durasi istirahat **2 menit** antar gerakan.
- Lingkaran progres animasi (*countdown ring*) dan tampilan waktu `MM:SS`.
- Penanda status: LATIHAN, ISTIRAHAT, atau DIJEDA.
- Saat istirahat, ditampilkan ikon dan nama gerakan selanjutnya.
- Bunyi bel pada 3 detik terakhir dan saat pergantian fase.
- Tombol **JEDA/LANJUT**, **LEWATI**, dan **Akhiri latihan**.
- Daftar gerakan dengan penanda progres (✓ selesai, ● sedang berjalan, ○ menunggu) pada tampilan laptop.

### 4. Popup Selesai Latihan
Setelah semua gerakan selesai, muncul popup berisi saran agar latihan dilakukan 4 kali seminggu dan sisa hari digunakan untuk istirahat.

### 5. Tampilan Responsif (HP dan Laptop)
- **Tampilan Laptop**: sidebar navigasi, kolom informasi di kiri, dan daftar gerakan di kanan.
- **Tampilan HP**: satu kolom dengan navigasi bawah dan tombol MULAI yang tetap di bawah.
- Tampilan berpindah otomatis sesuai lebar jendela, atau dapat diganti manual lewat tombol di pojok kanan atas.

### 6. Tema Terang dan Gelap
Tombol di pojok kanan atas untuk berganti antara tema terang dan tema gelap, dengan aksen warna kuning.

### 7. Fitur Pendukung
- Logo aplikasi dan ikon jendela (opsional, dari `ikon.png` / `ikon.ico`).
- Scroll dengan roda mouse pada daftar gerakan.
- Tombol dengan sudut membulat dan efek sorot saat kursor diarahkan.

## Cara Menjalankan Program

1. Buka folder aplikasi CaliSphere.
2. Klik dua kali file **`CaliSphere.exe`**.
3. Aplikasi akan terbuka pada halaman beranda. Tekan **AYO LATIHAN**, pilih mode latihan, lalu tekan **MULAI** untuk memulai timer.

> Tidak perlu menginstal Python atau pustaka tambahan jika menjalankan lewat file `.exe`.

## Teknologi yang Digunakan
- Python 3
- Tkinter (antarmuka grafis)
- Modul standar: `math`, `os`

## Pembuat

| | |
|---|---|
| **Nama** | Ardiansyah Nuha Fahreza |
| **Absen** | 4 |
| **Kelas** | 11 TKJ 1 |
