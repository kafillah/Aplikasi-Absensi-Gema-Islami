<div align="center">

<img src="public/assets/branding/logo-mts-gema-islami.svg" alt="Logo MTs Gema Islami" width="140" />

# Absensi Madrasah Gema Islami

**Aplikasi absensi siswa MTs (Madrasah Tsanawiyah) Gema Islami, Kota Bekasi**

Di bawah naungan Kementerian Agama

Versi **1.1.0** · Flutter + Supabase · Bahasa Indonesia

</div>

---

## Tentang Aplikasi

Absensi Madrasah Gema Islami adalah aplikasi untuk mencatat kehadiran siswa
melalui scan barcode kartu siswa dan input manual, mengelola siswa, kelas,
tahun ajaran, jadwal mengajar berulang, kalender kegiatan madrasah, izin, dan
koreksi absensi. Orang tua/wali murid dapat melihat data absensi siswa
**tanpa login** dalam mode hanya-lihat (read-only).

Semua data disimpan di Supabase dan merupakan data asli madrasah — tidak ada
data dummy/contoh. Data opsional yang kosong ditampilkan sebagai `-`.

Kepala Madrasah: **Muhammad Lailu Ramadhona, S.Th.**

## Fitur Utama

### Absensi Siswa

- Scan barcode kartu siswa dengan kamera (tombol senter terkunci di posisi tetap).
- Absensi manual lewat halaman siswa, detail kelas, atau kalender pada hari sekolah.
- Aturan jam absensi memakai **waktu server Supabase (Asia/Jakarta)**:
  jam masuk, toleransi menit, jam pulang, hari aktif sekolah, dan aturan
  berbeda per hari (bawaan: masuk 07.00, toleransi 15 menit, pulang 13.00,
  Senin–Jumat).
- Lewat batas toleransi status otomatis **Terlambat**, dengan menit terlambat
  dihitung dari jam masuk (contoh: masuk 07.00, toleransi 15 menit, scan
  07.23 → Terlambat 23 menit).
- **Peringkat Absensi Terpagi** dan **Peringkat Keterlambatan** dengan filter
  periode/kelas dan detail per siswa.
- Hari Minggu/libur: dashboard menampilkan **Libur**, scanner dan absensi
  manual tertutup di semua jalur, dan server menolak absensi hari libur.
- Warna status: hadir hijau terang, terlambat oranye, izin kuning, sakit
  biru, alpa merah, belum absen/libur abu-abu.

### Siswa, Kelas, dan Tahun Ajaran

- Daftar siswa 5 kartu + tombol **Muat 5 Lagi**, pencarian, dan filter dropdown.
- Import CSV siswa: wajib hanya nama lengkap, jenis kelamin, kelas, tahun
  ajaran, dan status; kolom lain opsional. NIS/NISN bila terisi minimal
  8 digit dan disimpan apa adanya.
- Kelas dan tahun ajaran tanpa kapasitas kelas; riwayat tidak dihapus;
  wizard pergantian tahun ajaran (7→8, 8→9, 9→alumni).
- Detail kelas 5 tab: Siswa, Kalender/Rekap, Jadwal, Perhatian, Riwayat.
- **Kartu Identitas Siswa** potrait 54×85,6 mm, tampilan aplikasi sama persis
  dengan PDF; unduh 9 kartu per lembar A4 (depan halaman 1, belakang
  halaman 2 dicerminkan untuk duplex).
- Unduh PDF laporan A4 portrait margin 20 mm dengan kop lengkap (alamat,
  Telp/WA, email, website, NPSN, Nomor Madrasah; kosong tampil `-`).
  Tidak ada fitur Cetak — unduh PDF lalu cetak sendiri.

### Jadwal Mengajar

- Jadwal berulang mingguan/dua mingguan, multi-hari, dan multi-kelas.
- Tampilan Daftar/Mingguan/Bulanan, filter dropdown, duplikasi,
  batal/pindah/pulihkan satu pertemuan, unduh PDF/CSV.
- Import jadwal CSV/XLSX dengan pratinjau duplikat dan bentrok sebelum
  disimpan; pencocokan nama guru longgar terhadap beda ejaan kecil.
- **Jadwal Hari Ini** tampil di dashboard setelah kartu sambutan.
- Sinkronisasi **Google Calendar per pengguna** (setiap pengguna
  menghubungkan akun Google-nya sendiri; tombol Hubungkan langsung membuka
  browser).
- Jadwal hanya dapat dimasukkan/diubah/dihapus/diimport oleh Admin dan
  Kepala Madrasah; guru hanya melihat jadwal yang diampunya.

### Kalender Kegiatan Madrasah

- Jenis kegiatan: **Masuk**, **Libur**, dan **Acara** (Isra Mi'raj, Idul
  Fitri, Idul Adha, Maulid Nabi, rapat guru, pesantren kilat, class meeting,
  dan kegiatan lainnya), satu tanggal atau rentang tanggal, dapat berulang
  setiap tahun.
- **Libur**: jadwal pelajaran tanggal itu tidak ditampilkan dan tidak ada
  sesi absensi; jadwal utama tidak dihapus.
- **Acara**: jadwal reguler disembunyikan hanya pada tanggal acara, peserta
  menerima notifikasi, dan tersedia absensi acara.
- Peserta: semua guru, guru dan siswa, wali kelas, wali kelas dan siswa,
  siswa, guru tertentu, atau **Semua (guru, siswa, kepsek)**.
- Kalender berwarna: hijau masuk, merah libur, emas/oranye acara, biru
  kegiatan guru/rapat. Di bawah kalender tampil kartu **Guru Mengajar**
  berfoto profil guru pada tanggal terpilih.
- Hanya Admin dan Kepala Madrasah yang mengelola kegiatan; guru melihat,
  menerima notifikasi, menandai sudah dibaca, dan absensi acara dirinya.
- Perubahan kegiatan tercatat di audit log dan langsung memperbarui
  kalender, jadwal, notifikasi, dan absensi.

### Izin dan Koreksi

- Pengajuan izin/sakit/dispensasi/kegiatan sekolah dengan rentang tanggal.
- Persetujuan/penolakan izin dan koreksi absensi oleh pengelola, tercatat
  di audit log beserta petugas pengubah.

### Mode Wali Murid (Tanpa Login)

- Tombol **Masuk sebagai Wali Murid**, satu akses bersama untuk semua wali,
  tanpa akun dan tanpa notifikasi.
- Melihat semua siswa (cari/filter kelas) dengan status absensi hari ini.
- Detail siswa read-only: identitas, absensi hari ini, statistik rajin
  datang/datang paling awal/keterlambatan/izin-sakit-alpa dengan grafik,
  peringkat kelas, kalender, jadwal kelas 7 hari, kegiatan mendatang, dan
  riwayat absensi.
- Data sensitif tidak diekspos: tanpa alamat, telepon orang tua, tanggal
  lahir, barcode, foto siswa, catatan, petugas, dan alasan izin.

### Notifikasi dan Chat

- Dua saklar notifikasi HP terpisah (lokal, tanpa FCM):
  - **Siswa Belum Absen** untuk wali kelas, masuk saat batas toleransi
    keterlambatan lewat (contoh masuk 07.00 + toleransi 15 menit → 07.16).
  - **Jadwal Mengajar**, diberitahu **5 menit sebelum mengajar**.
- Halaman notifikasi kegiatan guru: belum/sudah dibaca, filter baru/lama,
  pengingat sebelum acara, anti notifikasi ganda.
- **Chat grup madrasah** satu grup bersama untuk admin, kepala madrasah, dan
  guru — teks saja, tanpa stiker/gambar/file, realtime, lencana belum
  dibaca. Pesan berumur lebih dari 7 hari terhapus otomatis dari chat dan
  database.

### Tampilan

- Navigasi bawah HP: **Beranda, Scan, Pesan, Kalender, Lainnya** (Siswa dan
  menu lain masuk ke Lainnya); tablet/laptop memakai rail/sidebar.
- Tema hijau madrasah aksen emas, mode terang/gelap/sistem di semua halaman.
- Filter memakai dropdown (bukan chip); pemilih tanggal/jam Bahasa
  Indonesia (`id_ID`); responsif di HP, tablet, dan laptop.
- Login **Ingat Saya**: email tersimpan di perangkat, password hanya melalui
  pengelola kata sandi HP (autofill), tidak pernah disimpan mentah aplikasi.

## Pengguna dan Hak Akses

| Role | Hak akses |
|---|---|
| **Admin** | Pengelola penuh: semua fitur dan semua akun. |
| **Kepala Madrasah** | Sama seperti admin di hampir semua fitur dan Profil Madrasah, tetapi hanya mengelola akun guru; tidak menyentuh akun admin/kepala lain. |
| **Guru** | Absensi, melihat jadwal mengajarnya, kalender kegiatan, notifikasi, chat grup; kelas/tahun ajaran hanya lihat. |
| **Wali Murid** | Tanpa login, hanya melihat semua siswa dan detail absensinya. |

Keamanan ditegakkan dengan Row Level Security (RLS) Supabase; tombol kelola
juga disembunyikan untuk yang tidak berhak. Sign-up publik dimatikan — akun
dibuat pengelola. Penghapusan akun guru/kepala oleh admin memakai masa
tunggu 24 jam (dapat dipulihkan sebelum permanen).

## Teknologi

- **Flutter** (Dart) — Android, Windows, tablet/laptop.
- **Supabase** — PostgreSQL, Auth, Storage (foto siswa/guru/logo), Realtime,
  Row Level Security, dan Edge Functions.
- **Google Calendar API** — sinkronisasi jadwal per pengguna melalui OAuth.
- Paket Android: `id.gemaislami.absensi_siswa_gema_islami`.

## Menjalankan Secara Lokal

Prasyarat: Flutter SDK, Git, dan Android Studio (untuk build Android).

Buka folder proyek di VS Code, lalu jalankan perintah berikut **satu per
satu di terminal VS Code** (bukan di chat), tunggu setiap perintah selesai:

```powershell
git checkout main
git pull
flutter pub get
flutter analyze
flutter test
flutter run
```

Target `flutter analyze` adalah **0 issue** dan semua `flutter test` lulus
sebelum aplikasi dijalankan/dibagikan.

## Menyiapkan Supabase

### Migrasi Database (SQL Editor)

Migrasi dijalankan lewat **SQL Editor Dashboard Supabase** (bukan CLI),
satu per satu dan **berurutan** sesuai nama file di `supabase/migrations/`:

1. Buka Dashboard Supabase → **SQL Editor** → **New query**.
2. Salin isi satu file migrasi, tempel, lalu klik **Run**.
3. Ulangi untuk file berikutnya sampai migrasi terakhir
   (`20261220000016_hapus_pesan_chat_7_hari.sql`).
4. Bila peringatan RLS muncul, pilih **Run and enable RLS**.

Migrasi bersifat idempoten (aman dijalankan ulang), tetapi urutannya tetap
harus dijaga karena migrasi berikutnya bergantung pada yang sebelumnya.

### Edge Functions

Deploy setiap function di `supabase/functions/` lewat Dashboard Supabase
(**Edge Functions** → pilih function → ganti isi file → atur Verify JWT →
**Deploy**). Pengaturan Verify JWT **tidak boleh tertukar**:

| Edge Function | Verify JWT | Keterangan |
|---|---|---|
| `create-user` | **Aktif** | Membuat akun guru/kepala oleh pengelola. |
| `reset-user-password` | **Aktif** | Reset password pengguna oleh pengelola. |
| `account-deletion` | **Aktif** | Masa tunggu dan penghapusan permanen akun. |
| `google-calendar-sync` | **Mati** | Callback OAuth Google tidak membawa JWT. |

Secret Google Calendar (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
`GOOGLE_REDIRECT_URI`) disimpan sebagai secret Edge Function di Supabase —
jangan pernah menaruh client secret, password, atau token di kode aplikasi
atau mengirimkannya lewat chat. Panduan lengkap: `docs/GOOGLE-CALENDAR.md`.

## Build APK Rilis

APK rilis ditandatangani dengan keystore `android/upload-keystore.jks`
(alias `upload`) yang dibaca dari `android/key.properties`
(`storeFile` harus `../upload-keystore.jks`). **Cadangkan file keystore dan
password-nya di dua tempat di luar folder proyek** — tanpa keystore yang
sama, update berikutnya tidak bisa menimpa instalasi lama.

Di terminal VS Code, satu per satu:

```powershell
git checkout main
git pull
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

Hasilnya di `build\app\outputs\flutter-apk\app-release.apk`. Peringatan
`source value 8 is obsolete` adalah normal, bukan error. Pastikan yang
dibagikan adalah APK **rilis**, bukan debug/universal yang ukurannya jauh
lebih besar.

Rilis diterbitkan lewat **GitHub Releases** (tag `v1.1.0`, judul
"Absensi Madrasah Gema Islami v1.1.0", label rilis **Tidak ada**/bukan
pra-rilis, lampirkan `app-release.apk`). Repositori bersifat privat, jadi
unduhan Releases hanya untuk akun berakses repo — ke guru, bagikan file
APK-nya langsung (misalnya lewat WhatsApp/Drive).

## Struktur Proyek

```text
.
├── android/                  # Konfigurasi Android (signing rilis, izin)
├── docs/                     # Panduan: Google Calendar, deploy, masa tunggu akun
├── lib/
│   ├── main.dart             # Titik masuk aplikasi, locale id_ID
│   ├── core/                 # Konfigurasi, tema, utilitas bersama
│   ├── models/               # Model data
│   ├── services/             # Layanan Supabase, jadwal, notifikasi, PDF
│   ├── widgets/              # Komponen tampilan bersama
│   └── features/
│       ├── auth/             # Login dan Ingat Saya
│       ├── calendar/         # Kalender absensi + kartu Guru Mengajar
│       ├── chat/             # Chat grup madrasah (Pesan)
│       ├── classes/          # Kelas dan tahun ajaran
│       ├── dashboard/        # Beranda, statistik, peringkat
│       ├── events/           # Kalender Kegiatan Madrasah + notifikasi
│       ├── guardian/         # Mode Wali Murid tanpa login
│       ├── guru/             # Pengelolaan akun guru
│       ├── leave/            # Izin dan koreksi
│       ├── scan/             # Scanner barcode
│       ├── schedules/        # Jadwal mengajar dan import
│       ├── settings/         # Profil Madrasah/Saya, keamanan, aplikasi
│       └── students/         # Siswa, import CSV, kartu identitas
├── public/assets/branding/   # Logo madrasah dan ikon aplikasi
├── supabase/
│   ├── migrations/           # Migrasi SQL (jalankan berurutan via SQL Editor)
│   └── functions/            # Edge Functions
├── test/                     # Pengujian otomatis
└── windows/                  # Konfigurasi Windows
```

## Pengembang

**Muhamad Kafillah, S.Pd.**
Website: https://www.kafiedu.my.id/home

---

<div align="center">

Absensi Madrasah Gema Islami v1.1.0 — MTs Gema Islami, Kota Bekasi

</div>
