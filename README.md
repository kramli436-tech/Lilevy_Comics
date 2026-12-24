<div align="center">
  <img src="./lilevy-comics-showcase.jpeg" width="250" alt="Lilevy UI/UX Design Showcase">
</div>

# Lilevy

**Lilevy** adalah aplikasi Android terpadu untuk membaca komik (**Manga, Manhwa, dan Manhua**) sekaligus menonton **Film Sub Indo, Series/Drama Sub Indo, Anime Sub Indo 1080p FHD, Jadwal Tayang Mingguan, Trailer Bioskop & Anime, serta Berita Anime Bahasa Indonesia**. Seluruh antarmuka mengusung desain minimalis modern (**Obsidian Dark**, **Washi Light**, dan **AMOLED Black**), berjalan **100% lokal tanpa login dan bebas iklan/pop-up**, serta dilengkapi proteksi keamanan dan privasi berlapis.

- **Versi**: 4.2.4
- **Platform**: Android 7.0 ke atas (Responsif untuk HP low-end, ponsel layar penuh, foldable, hingga tablet)
- **Akun / Login**: Tidak diperlukan (seluruh data tersimpan terenkripsi lokal di perangkat & dapat dicadangkan mandiri lewat `.lilevy.json`)

---

## Pembaruan Terbaru (v4.2.4 - Perbaikan Pembaruan Otomatis Lintas Perangkat)

- **Perbaikan Verifikasi Pembaruan Dalam Aplikasi untuk Semua Merek Android**:
  - Memperbaiki kendala error palsu verifikasi sertifikat saat memperbarui aplikasi di sebagian perangkat Android (ColorOS/OPPO/Realme, MIUI/Xiaomi, Vivo, dan Android 9-12) sehingga pembaruan langsung dari dalam aplikasi berjalan mulus sekaligus tetap memverifikasi keaslian tanda tangan APK v2/v3 dan checksum SHA-256 secara ketat.
- **Mencakup Seluruh Peningkatan v4.2.3**:
  - Sampul komik portrait penuh & pencari sampul realtime, perbaikan Tonton Film & Jadwal Anime mingguan, percepatan drastis cold-start/Detail Tayangan/pemutaran video, serta pengerasan keamanan penuh.

---

## Pembaruan Sebelumnya (v4.2.3)

- **Sampul Komik Portrait Penuh & Pencarian Realtime**:
  - Perbaikan rasio sampul portrait pada katalog dan profil komik agar gambar tidak terpotong, disertai pencarian sampul realtime otomatis untuk komik yang sampulnya belum tersedia.
- **Perbaikan Tonton Film, Jadwal Anime & Trailer**:
  - Peningkatan keandalan koneksi katalog Film, fallback multi-sumber serta cache lokal untuk Jadwal Anime mingguan dan Trailer agar selalu stabil dan bebas timeout.
- **Percepatan Cold-Start, Detail Tayangan & Pemutar Video**:
  - Optimalisasi koneksi paralel dan pemanasan awal latar belakang agar pembukaan pertama kali pada Beranda Komik, Pencarian, Tonton, Detail Tayangan, dan pemutaran video jauh lebih cepat dan responsif.
  - Penyempurnaan tampilan kurva header pada layar notifikasi pembaruan aplikasi.
- **Pengerasan Keamanan & Privasi Penuh**:
  - Enkripsi berlapis pada penyimpanan dan cache lokal, perlindungan koneksi jaringan anti-penyadapan, pembersihan menyeluruh jejak statis paket rilis ARM, serta verifikasi otomatis keaslian sertifikat dan SHA-256 sebelum pemasangan pembaruan.

---

## Pembaruan Sebelumnya (v4.2.2)

- **Pengerasan Keamanan & Privasi Lanjutan**:
  - Enkripsi berlapis pada penyimpanan dan cache lokal, perlindungan koneksi jaringan anti-penyadapan, pembersihan total jejak statis paket rilis, serta pra-verifikasi keaslian sertifikat dan SHA-256 sebelum pemasangan pembaruan.
  - Paket rilis dioptimalkan khusus perangkat Android ARM sehingga lebih ringan dan ringkas.
- **Sampul Komik Portrait Penuh & Pencarian Realtime**:
  - Perbaikan rasio sampul portrait pada katalog dan profil komik agar gambar tidak terpotong, disertai pencarian sampul realtime otomatis untuk komik yang sampulnya belum tersedia.
- **Perbaikan Tonton Film, Jadwal Anime & Trailer**:
  - Peningkatan keandalan koneksi katalog Film, fallback multi-sumber serta cache lokal untuk Jadwal Anime mingguan dan Trailer agar selalu stabil dan tidak mudah timeout.
- **Percepatan Cold-Start, Detail Tayangan & Pemutar Video**:
  - Optimalisasi koneksi paralel dan pemanasan awal latar belakang agar pembukaan pertama kali pada Beranda Komik, Pencarian, Tonton, Detail Tayangan, dan pemutaran video jauh lebih cepat dan responsif.
  - Penyempurnaan tampilan kurva header pada layar notifikasi pembaruan aplikasi.

---

## Pembaruan Sebelumnya (v4.2.1)

- **Pengerasan Keamanan & Privasi Paket Aplikasi**:
  - Seluruh konfigurasi internal dan data sensitif dilindungi enkripsi berlapis sehingga tidak terekspos pada berkas aplikasi.
  - Aktivasi tanda tangan digital modern (APK Signature Scheme v2 & v3) untuk perlindungan keaslian dan integritas pemasangan yang lebih kuat.
  - Pembersihan menyeluruh metadata build dan informasi versi pustaka dari paket APK rilis.
  - Peningkatan proteksi kode serta optimasi keamanan komponen pemutar tertanam.

---

## Pembaruan Sebelumnya (v4.2.0)

- **Identitas & Desain Terpadu "Lilevy"**:
  - Redesain menyeluruh 14 layar menjadi lebih sederhana, konsisten dengan aksen merah crimson, Navbar kurva transparan penuh, serta penyatuan pengalaman baca Komik dan Tonton Video dalam satu aplikasi.
  - Desain baru layar notifikasi pembaruan aplikasi dan halaman panduan awal pengguna.
- **Tonton Terpadu (Film, Series, Anime 1080p FHD & Berita ID)**:
  - Pemutar langsung di dalam aplikasi (1080p FHD / 720p HD) tanpa browser eksternal, bebas iklan dan pop-up, lengkap dengan **Subtitle Indonesia (CC)**, pilihan Season & Episode, **Season & Bagian Terkait**, serta panel **Tautan Unduh** (termasuk **Unduhan Batch Full Episode** untuk anime tamat).
  - Status Anime **Sedang Tayang** dan **Tamat** tersinkronisasi secara realtime dengan **Jadwal Mingguan (WIB/WITA/WIT)** beserta poster vertikal resmi.
  - Perbaikan pembukaan anime Tamat dan percepatan drastis waktu muat halaman **Detail Tayangan**.
- **Komik Anti-Judul Ganda, Sampul Portrait Konsisten & Unduh Rentang Chapter**:
  - Deduplikasi pintar lintas sumber untuk Manga, Manhwa, dan Manhua sehingga tidak ada judul ganda dan daftar chapter selalu lengkap.
  - Sampul komik portrait konsisten antara grid katalog dan halaman profil komik tanpa gambar terpotong.
  - Fitur baru **Unduh Rentang Chapter Offline** (pilih langsung dari chapter awal hingga akhir sesuai kebutuhan) serta **Auto-Muat** saat gulir tanpa tombol tambahan.
- **Performa Anti-Lag & Bebas ANR**:
  - Perpindahan 5 tab utama instan tanpa memuat ulang layar, optimalisasi memori dan pemuatan gambar agar responsif bahkan pada perangkat Android spesifikasi rendah.
- **Profil Kreatif, Koleksi Kartu Foil 3D, Arena Mini-Game & Wrapped**:
  - Ubah foto profil & bio sesuka hati, koleksi **Kartu Foil 3D** gratis harian, **4 Mini-Game** di Arena Arcade, **Lilevy Wrapped** terpadu, **1.120 Lencana Kolektor**, serta **Widget Layar Utama** bergaya Bento.
- **Peningkatan Keamanan & Privasi Lokal**:
  - Penyimpanan data lokal terenkripsi berbasis Android Keystore, perlindungan layar baca anti-tangkapan layar, penguncian ketat pemutar tertanam, serta verifikasi integritas & koneksi jaringan berlapis.

---

## Fitur Utama

### 1. Komik (Manga, Manhwa, Manhua)
- **Beranda Komik**: Sorotan 10 Update Baru loop dua arah, Lanjut Baca, Untuk Kamu, Mood Baca, dan Auto-Muat tanpa batas.
- **Pembaca Bebas Iklan**: Mode Webtoon Vertikal & Manga RTL, Auto-Scroll, Filter Mata Malam, kontrol kecerahan, navigasi tombol volume, Simpan Panel Favorit, Jurnal & Rating `1-5★`, serta **Unduh Rentang Chapter Offline**.
- **Pencarian Berfaset**: Filter format, multi-genre (sertakan/kecualikan), rating minimum, status, dan pencarian cepat tanpa duplikasi.

### 2. Tonton Terpadu (Film & Series, Anime, Berita ID)
- **Film & Series Sub Indo**: Pemutar 1080p FHD terkunci anti pop-up dengan Subtitle Indonesia (CC), pilihan Season & Episode, Trailer Bioskop & Anime, serta Tautan Unduh.
- **Anime Sub Indo**: Tab **Sedang Tayang**, **Tamat**, dan **Jadwal Mingguan** (WIB/WITA/WIT), pemutar HD/FHD langsung bebas iklan, riwayat posisi tonton otomatis (*Auto-Resume*), serta **Unduhan Batch Full Episode**.
- **Berita ID**: Berita anime lokal dan global terbaru dalam Bahasa Indonesia.

### 3. Gamifikasi, Utilitas & Privasi Lokal
- **Misi Harian & Mingguan**, Level/XP, Perisai Streak, **Koleksi Kartu Foil 3D**, **Arena Mini-Game**, **Lilevy Wrapped**, dan **1.120 Lencana Kolektor**.
- **Widget Layar Utama Android** & **Cadangkan/Pulihkan Data Mandiri (`.lilevy.json`)**.
- **3 Pilihan Tema Minimalis**: *Obsidian Dark*, *Washi Light*, dan *AMOLED Black*.

---

## Privasi

Seluruh data favorit, bookmark, riwayat baca/tonton, catatan, panel tersimpan, streak, level/XP, kartu koleksi, 1.120 lencana, preferensi tampilan, dan unduhan offline tersimpan secara terenkripsi dan lokal di perangkat Anda tanpa memerlukan akun.
