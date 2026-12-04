# AI_LOG — Catatan Penggunaan AI

**Projek:** CaliSphere (aplikasi GUI Tkinter pemandu olahraga kalistenik)
**Nama:** [ISI: nama lengkap] | **Absen:** [ISI] | **Kelas:** [ISI]
**File program:** `projek.py`, dikembangkan dari draf AI `calisphere.py`. [ISI: tulis siapa yang memodifikasinya dan bagaimana]

> Catatan: bagian bertanda **[ISI]** harus diisi sendiri dengan jujur sesuai yang benar-benar kamu lakukan. Jangan dibiarkan kosong dan jangan diisi dengan hal yang tidak kamu kerjakan.

---

## 1. Tool AI yang dipakai

- **Claude (Anthropic)** lewat claude.ai, percakapan tanggal 3 Desember 2026.
- [ISI: tool AI lain yang dipakai, atau tulis "tidak ada"]

## 2. Tujuan penggunaan

| No | Tujuan | Keterangan |
|----|--------|------------|
| 1 | Membuat kode awal GUI | Meminta Claude menulis kode Tkinter dari gambar konsep dan daftar fitur yang saya berikan |
| 2 | Membuat tampilan responsif | Meminta tampilan dibagi dua: HP dan Laptop |
| 3 | Belajar | Menanyakan cara menambah ikon aplikasi di Tkinter |
| 4 | Membuat aset | Meminta Claude membuatkan file ikon aplikasi (`icon.png`, `icon.ico`) |
| 5 | Dokumentasi | Meminta Claude menyusun draf `AI_LOG.md` dan `README.md` sesuai juknis |

## 3. Contoh prompt yang saya tulis

**Prompt 1 (permintaan awal, disertai gambar konsep GUI):**

> Ini contoh konsep projek GUI saya, saya ingin kamu membuatkan saya sebuah code GUI minimalis tkinter berbasis Python.
> Judul proyek: Calisphere. Aplikasi yang berfungsi memandu pengguna untuk hidup sehat dengan olahraga kalistenik.
> Pallet warna yang digunakan: 1.B71C1C 2.1A1A1A 3.282828
> Menu-menu: (1) mode cerah dan gelap di kanan atas; (2) mode easy di kiri bawah: wall push up, knee push up, squat, lunge, plank; (3) mode normal di tengah bawah: regular push up, pull up, dips, bulgarian split squat, pike push up, advanced plank; (4) mode hard di kanan bawah: hand stand, archer push up, human flag, L pose, pistol squat. Tiap mode ada keterangan di atas, ikon gerakan dan penjelasan (bisa ditarik ke bawah untuk selengkapnya), tombol mulai latihan, lalu timer 45 detik per gerakan dan rest 2 menit. Setelah tiap mode selesai muncul pop up "Lakukan latihan ini 4 kali seminggu dan gunakan sisa hari untuk istirahat". Tolong untuk asset yang digunakan sesuaikan dengan foto konsep gui yang saya berikan.

**Prompt 2:** "sudah bagus tapi tolong framenya di bagi 2 jadi untuk hp bisa dan untuk paltop bisa"

**Prompt 3:** "untuk cara menambah icon aplikasinya bagaimana"

**Prompt 4:** "buatkan icon aplikasi calisphere ku"

**Prompt 5:** "bisa buatkan AI_LOG.md dari percakapan kita ini"

**Prompt 6:** "bisa sesuaikan seperti juknis? agar sesuai, aku takutnya ada yang kurang"

**Prompt 7 (disertai file `projek.py`):** "oh ya bisa tambahkan seperti percakapan kalau aku menanyakan cara menambahkan timer dalam log_ai nya"

> Catatan jujur: saya tidak pernah menanyakan cara membuat timer secara terpisah. Timer sudah termasuk dalam permintaan awal (Prompt 1) dan ditulis AI di draf pertama. Prompt 7 adalah permintaan saya untuk dijelaskan cara kerja timer tersebut, dan jawabannya dicatat di bagian 7.

## 4. Bagian yang dibantu AI dan bagian yang saya kerjakan sendiri

**Dibantu AI:**
- Seluruh draf awal `calisphere.py` (struktur kelas, tombol bersudut membulat, ikon stick figure yang digambar lewat kode, logika timer, pop-up).
- Pembagian tampilan HP dan Laptop (deteksi lebar jendela, sidebar, dua kolom).
- File `icon.png` dan `icon.ico`.
- Draf teks penjelasan setiap gerakan dan keterangan mode.
- Draf dokumen `AI_LOG.md` dan `README.md`.

**Saya kerjakan sendiri:**
- Konsep desain GUI (gambar `Frame_12.png`), palet warna, daftar menu, dan daftar gerakan di tiap tingkat. [ISI: konfirmasi atau koreksi bagian ini]
- Alur fitur: timer 45 detik, rest 2 menit, dan pop-up setelah mode selesai.
- [ISI: pekerjaan lain, misalnya menjalankan dan menguji aplikasi, mengedit kode, memeriksa isi penjelasan gerakan, membuat flowchart, mengambil screenshot, mengelola GitHub]

## 5. Yang saya ubah, perbaiki, atau tolak dari jawaban AI, dan cara memastikannya benar

Hal yang AI sampaikan sebagai catatan:
- Teks gelap di atas tombol merah kontrasnya rendah (mengikuti konsep).
- Teks penjelasan gerakan adalah draf dan perlu ditinjau, terutama untuk tingkat Hard.
- Aplikasi hanya dicek sintaksnya oleh AI, belum dijalankan di layar.

| Apa yang saya ubah / perbaiki / tolak | Alasan | Cara saya memastikan benar |
|---------------------------------------|--------|----------------------------|
> Baris berikut diambil dari perbandingan antara draf AI dan `projek.py`. Hapus baris yang bukan kamu yang mengubah, lalu isi alasan dan cara verifikasinya.

| Apa yang saya ubah / perbaiki / tolak | Alasan | Cara saya memastikan benar |
|---------------------------------------|--------|----------------------------|
| Mengganti nama variabel, fungsi, dan data ke bahasa Indonesia (mis. `WORK_SEC` menjadi `WAKTU_LATIHAN`, `render` menjadi `gambar_ulang`) | [ISI] | [ISI: misalnya menjalankan ulang program setelah perubahan] |
| Mengganti warna aksen dari merah ke kuning (`KUNING`, `KUNING_NEON`) | [ISI] | [ISI] |
| Mengubah durasi latihan dari 45 detik menjadi 30 detik (`WAKTU_LATIHAN = 30`) | [ISI] | [ISI] |
| Menambah logo di dalam aplikasi (`logo_aplikasi`, `logo_kiri`, `logo_tengah`) dan memakai berkas `ikon.png` / `ikon.ico` | [ISI] | [ISI] |
| Mengedit teks penjelasan gerakan dan keterangan mode | [ISI] | [ISI] |
| [ISI: perubahan lain, jika ada] | [ISI] | [ISI] |

## 6. Yang saya pelajari dari AI

[ISI dengan bahasa sendiri, misalnya konsep Tkinter yang kamu pahami: Canvas, `after()`, `pack` vs `grid`, event binding, fungsi, dictionary, dan sebagainya]

## 7. Catatan tentang timer (jawaban AI atas Prompt 7)

Penjelasan ini dibuat AI dengan membaca `projek.py`. Nomor baris mengikuti file saat ini dan bisa bergeser jika kode diedit.

**Cara kerja singkat.** Timer tidak memakai `while` dan `sleep()`, karena itu akan membuat jendela Tkinter membeku. Timer memakai `self.after(1000, ...)`, yaitu menjadwalkan sebuah fungsi untuk dijalankan lagi 1000 milidetik (1 detik) kemudian. Fungsi `_detak` menjadwalkan dirinya sendiri di akhir, sehingga terbentuk perulangan yang tetap membuat GUI responsif.

| Bagian | Baris | Fungsi |
|--------|-------|--------|
| Konstanta `WAKTU_LATIHAN`, `WAKTU_ISTIRAHAT` | 30-31 | Durasi latihan (30 detik) dan istirahat (120 detik) |
| `mulai_sesi()` | 732 | Membuat data sesi, pindah ke halaman timer, menjadwalkan detak pertama |
| `_detak()` | 845 | Dipanggil tiap 1 detik: mengurangi sisa waktu, mengecek apakah habis, lalu menjadwalkan diri lagi |
| `_lanjut_fase()` | 860 | Pindah fase: latihan, istirahat, gerakan berikutnya, atau selesai |
| `gambar_timer()` | 786 | Menggambar lingkaran progres, angka menit:detik, dan status di Canvas |
| `jeda()`, `lewati()` | 874, 883 | Menjeda/melanjutkan dan melewati fase |
| `timer_mati()`, `sesi_mati()`, `selesai()` | 378, 890, 896 | Membatalkan jadwal dengan `after_cancel()`, mengakhiri sesi, dan menampilkan pop-up |

**Data sesi** disimpan dalam satu dictionary `self.sesi` dengan lima kunci: `tingkat` (easy/normal/hard), `indeks` (gerakan ke berapa), `fase` (`"latih"` atau `"rehat"`), `sisa` (sisa detik), dan `jalan` (`True` jika berjalan, `False` jika dijeda).

**Alur satu detak (`_detak`):**
1. Jika `jalan` bernilai `True`, `sisa` dikurangi 1.
2. Jika `sisa <= 0`, panggil `_lanjut_fase()`. Jika `sisa <= 3`, bunyikan `self.bell()` sebagai peringatan.
3. Gambar ulang timer lewat `gambar_timer()`.
4. Jadwalkan `_detak` lagi dengan `self.after(1000, self._detak)`.

**Alur pindah fase (`_lanjut_fase`):**
- Fase `"latih"` selesai: jika itu gerakan terakhir, panggil `selesai()` (pop-up muncul). Jika bukan, ganti ke fase `"rehat"` dengan `sisa = WAKTU_ISTIRAHAT`.
- Fase `"rehat"` selesai: `indeks` ditambah 1, kembali ke fase `"latih"` dengan `sisa = WAKTU_LATIHAN`.

**Rumus di `gambar_timer`:**
- `porsi = sisa / durasi` menghasilkan angka 1.0 sampai 0.0. Busur merah digambar dengan `extent = -270 * porsi`, sehingga busur memendek searah jarum jam seiring waktu berkurang.
- `divmod(sisa, 60)` memisahkan menit dan detik, lalu `f"{menit:02d}:{detik:02d}"` memformatnya menjadi dua digit, misalnya `00:07`.

**Konsep Python yang dipakai:** dictionary, f-string, `divmod`, percabangan `if/elif/else`, fungsi dan method, serta event loop Tkinter (`after`, `after_cancel`).

**Jika diubah:**
- Jika baris `self.after(1000, self._detak)` di akhir `_detak` dihapus, timer hanya berdetak satu kali lalu berhenti.
- Jika `timer_mati()` tidak memanggil `after_cancel()`, detak lama tetap berjalan dan sesi baru bisa berdetak dua kali per detik.
- Jika `WAKTU_LATIHAN` diubah, durasi latihan, ringkasan di halaman level, dan teks "Lakukan gerakan selama ... detik" ikut berubah karena semuanya membaca konstanta yang sama.

[ISI: tulis ulang penjelasan di atas dengan bahasa sendiri setelah kamu benar-benar memahaminya, dan coba ubah satu nilai untuk membuktikannya]

---

## Lampiran A. Ringkasan alur percakapan

1. **Kode awal:** AI membaca gambar konsep dan menulis GUI lengkap (halaman awal, tiga mode, kartu gerakan yang bisa dibuka, timer, pop-up, tema cerah/gelap).
2. **Tampilan responsif:** AI menambahkan layout HP (satu kolom, menu bawah) dan Laptop (sidebar, dua kolom, panel daftar gerakan di halaman timer), dengan batas lebar 900 px dan tombol pindah tampilan.
3. **Ikon:** AI menjelaskan cara memasang ikon, lalu membuat `icon.png` dan `icon.ico` serta menambahkan method `_set_app_icon()` ke kode.
4. **Dokumentasi:** AI menyusun `AI_LOG.md`, lalu menyesuaikannya dengan juknis bersama `README.md`.

## Lampiran B. Status pengujian

- File `calisphere.py` dan `projek.py` lolos pengecekan sintaks oleh AI (`py_compile` / `ast.parse`).
- Tampilan, timer, pergantian layout, dan pemuatan ikon **belum diuji oleh AI** karena tidak ada layar. Hanya `icon.png` yang diperiksa secara visual.
- [ISI: hasil pengujian saya sendiri di laptop/HP, termasuk bug yang saya temukan]
