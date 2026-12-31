# Review kode CanCut untuk Android

Kode yang diperiksa: `main` pada commit `19df758`. Tanggal: 1 Januari 2027.
Cabang ini hanya menambahkan dokumen ini. Kode aplikasi tidak diubah.

## Ringkasan

Ada 20 bug yang diurutkan menurut dampaknya, ditambah 8 catatan kecil. Bug bertanda **Bersama** ada di kode yang dipakai kedua aplikasi, jadi muncul juga di review satunya.

Yang sebaiknya diperbaiki lebih dulu: B1, A1, B2, dan B3. A1 dan A2 perbaikannya paling kecil.

| No | Kode | Dampak | Bug | Berlaku |
|---|---|---|---|---|
| 1 | B1 | Kritis | Latar buram dan Buram gerak dipakai bersamaan membuat aplikasi tertutup | **Bersama** |
| 2 | A1 | Tinggi | Hasil ekspor dihapus walaupun gagal disimpan ke galeri | Android |
| 3 | B2 | Tinggi | Pekerjaan dari proyek A masuk ke proyek B | **Bersama** |
| 4 | B3 | Tinggi | Rekaman suara hilang tanpa peringatan saat proyek atau jendela ditutup | **Bersama** |
| 5 | A2 | Tinggi | Perkecil video ke batas ukuran bisa gagal di Android 10 sampai 12 | Android |
| 6 | A3 | Tinggi | Media bisa hilang setelah aplikasi ditutup bila izin fotonya hanya sebagian | Android |
| 7 | B4 | Sedang | Unduhan model subtitle berjalan dua kali dan salah satunya gagal | **Bersama** |
| 8 | B5 | Sedang | Suara pratinjau bisa mati setelah perangkat suara berganti | **Bersama** |
| 9 | A4 | Sedang | Aplikasi bisa gagal terbuka setelah Android membuat ulang jendelanya | Android |
| 10 | A5 | Sedang | Suara tetap berputar saat pindah aplikasi dan bertabrakan dengan aplikasi lain | Android |
| 11 | A7 | Sedang | Putar mundur bisa menghabiskan memori HP | Android |
| 12 | A6 | Sedang | File sisa di HP menumpuk dan tidak ikut dibersihkan | Android |
| 13 | A8 | Sedang | Suara dari teks menunggu dua menit saat mesin suara menolak | Android |
| 14 | B6 | Sedang | Pratinjau dan hasil ekspor berbeda setelah file sumber diganti | **Bersama** |
| 15 | B8 | Sedang | Tanda `<` di subtitle menghapus sisa barisnya | **Bersama** |
| 16 | B7 | Sedang | LUT di dalam klip gabungan dan font impor tidak ikut ke cloud | **Bersama** |
| 17 | B9 | Sedang | Menggeser titik kurva kecepatan bisa menutup aplikasi | **Bersama** |
| 18 | B10 | Sedang | Tab agent bisa tersendat pada video panjang | **Bersama** |
| 19 | B11 | Rendah | "Urungkan semua hasil agent" tidak lengkap pada riwayat panjang | **Bersama** |
| 20 | B12 | Rendah | "Hentikan" pada agent menunggu jawaban AI selesai | **Bersama** |

## Cara memeriksa

- **Dibaca:** hampir semua kode Rust di `src/` dan `src/ui/`, alur rilis, kode Java, manifest, dan skrip build Android.
- **Dijalankan:** empat program kecil di luar repo untuk B1, B4, B8, dan B9. B8 memakai kode aslinya. B1, B4, dan B9 meniru bagian yang bermasalah.
- `Utama.java` di bawah berarti `android/java/id/cancut/app/Utama.java`.
- **Dibaca di luar repo:** dokumentasi Rust dan Android, serta kode sumber cpal 0.18 dan winit 0.30.
- **Tidak dijalankan:** aplikasi utuh, tes proyek, emulator, dan HP. Build butuh Android SDK, NDK, dan paket Rust yang belum diunduh.
- **Tidak dibaca penuh:** shader `*.wgsl`, `src/musik.rs`, `src/style.rs`, `src/ui/pohon.rs`, sebagian `src/ui/cards.rs`, `look.rs`, dan `ponsel.rs`, beberapa skrip bantu, serta isi `tests/` (hanya dicari kata kuncinya).

Tidak ada celah keamanan yang ditemukan di bagian yang dibaca. Ini pencarian bug, bukan audit keamanan.

## Rincian bug

### 1. Latar buram dan Buram gerak dipakai bersamaan membuat aplikasi tertutup (B1)

**Dampak:** Kritis. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/compositor.rs:421-429` (hitungan pertama), `:432-457` (hitungan kedua), `:573` (tempat panic); pemicunya `src/scene.rs:534-544` dan `:550-567`

**Yang terjadi:** `paint()` menghitung kunci tiap lapisan dua kali dengan cara berbeda. Hitungan pertama memberi satu kunci per lapisan. Hitungan kedua mengambil dua kunci untuk lapisan latar buram (lapisan itu sendiri dan salinan kecilnya). Klip dengan Buram gerak disimpan sebagai gabungan dengan kunci `(id, 1)`, tetapi dicari dengan kunci `(id, 2)`, sehingga `self.groups[&key]` panic.

Terjadi bila ketiganya terpenuhi: Latar buram proyek lebih dari 0, klip tidak memenuhi kanvas, dan klip yang sama memakai Buram gerak saat posisinya atau framenya berubah.

**Kepastian:** Pasti dari kode. Urutan kuncinya disalin ke program kecil: tanpa latar buram aman, dengan latar buram panic `no entry found for key`. Belum dicoba di aplikasi utuh. Tes yang ada memeriksa keduanya terpisah (`tests/tahap5_lanjutan.rs:91`, `tests/tahap10_fitur.rs:142`), tidak pernah bersamaan.

**Akibat:** Pratinjau digambar di utas tampilan, jadi aplikasi langsung tertutup. Perubahan sudah tersimpan otomatis, sehingga proyek bisa tertutup lagi setiap kali dibuka bila klip pertamanya bergerak. Ekspor berhenti dengan "Terjadi galat di dalam program".

**Saran perbaikan:** Hitung kunci sekali saja lalu pakai di kedua putaran, atau tambah hitungan 2 untuk lapisan dengan `ghost > 0.0` di putaran pertama. Tambah tes yang menyalakan kedua efek pada klip yang sama.

### 2. Hasil ekspor dihapus walaupun gagal disimpan ke galeri (A1)

**Dampak:** Tinggi. **Berlaku:** Android.

**Lokasi:** `src/sistem/android.rs:207-211`; sisi Java `Utama.java:364-400`

**Yang terjadi:** `publish()` meminta Java menyalin file ke galeri, lalu selalu menghapus file asalnya, termasuk saat penyalinan gagal (`let _ = std::fs::remove_file(p); r`). Penyalinan butuh ruang sebesar videonya sekali lagi, jadi paling mungkin gagal saat memori hampir penuh.

**Kepastian:** Pasti dari kode. Belum dicoba di HP.

**Akibat:** Ekspor yang mungkin berjalan lama hilang dan harus diulang dari awal. Berlaku juga untuk subtitle, audio, gambar diam, dan hasil ubah format.

**Saran perbaikan:** Hapus file asal hanya bila `r.is_ok()`. Bila gagal, biarkan filenya dan tawarkan coba simpan lagi.

### 3. Pekerjaan dari proyek A masuk ke proyek B (B2)

**Dampak:** Tinggi. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/mod.rs:679-709` (`open`), `:710-724` (`close_project`), `:746-788` (penerima pesan); `src/agent.rs:309-313`; `src/ui/jobs.rs:280-310`

**Yang terjadi:** Menutup proyek tidak menghentikan agent AI atau pekerjaan latar. Editor dipakai ulang untuk proyek berikutnya, jadi agent yang masih berjalan meneruskan perintahnya ke proyek B, dan penanda untuk "Urungkan semua" sudah dikosongkan. Pesan `Relink`, `Tracked`, `Lyrics`, `Frozen`, `Spoken`, dan `Translated` juga tidak memeriksa proyek asalnya. Hanya `Media` dan `Placed` yang membandingkan `self.opened`. `want_subtitle` dan `want_scenes` ikut terbawa. Nomor klip dan media berupa angka kecil per proyek, jadi nomor yang sama hampir pasti ada di proyek B.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Isi proyek lain berubah tanpa diminta: teks subtitle tertimpa terjemahan proyek A, suara baru muncul di timeline, atau media tertaut ke file yang salah. Undo biasa masih bisa dipakai selama proyek belum ditutup.

**Saran perbaikan:** Hentikan agent di `close_project`, beri nilai `opened` pada semua pesan dan tugas agent, abaikan yang nilainya berbeda, dan kosongkan `want_*` di `open`.

### 4. Rekaman suara hilang tanpa peringatan saat proyek atau jendela ditutup (B3)

**Dampak:** Tinggi. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/mod.rs:714` (`self.recorder = None`), `:1228-1238` (`on_exit`), `:848-857` (penjaga tutup jendela); `src/record.rs:16-55`

**Yang terjadi:** Rekaman hanya berada di memori sampai tombol berhenti ditekan. Menutup proyek membuangnya, dan `on_exit` tidak menyimpannya. Penjaga penutupan hanya ada untuk ekspor dan ubah format. Tombol Kembali termasuk pemicunya: setelah lembar menu dan pilihan klip tertutup, tekanan berikutnya langsung menutup proyek (`src/ui/ponsel.rs:556-562`). Galat mikrofon di tengah rekaman juga diabaikan (`|_| {}`).

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Rekaman yang tidak bisa diulang hilang begitu saja.

**Saran perbaikan:** Hentikan dan simpan rekaman sebelum proyek ditutup atau aplikasi keluar, atau minta konfirmasi. Lebih aman lagi bila ditulis ke file selama merekam.

### 5. Perkecil video ke batas ukuran bisa gagal di Android 10 sampai 12 (A2)

**Dampak:** Tinggi. **Berlaku:** Android.

**Lokasi:** `src/ubah.rs:148`; `src/sistem/android.rs:112-115`

**Yang terjadi:** Catatan dua tahap FFmpeg ditaruh di `std::env::temp_dir()`. Menurut dokumentasi Rust, fungsi itu baru mengembalikan folder cache aplikasi mulai Android 13. Di versi lebih lama hasilnya `/data/local/tmp`, yang tidak bisa ditulis aplikasi biasa. `TMPDIR` hanya disetel untuk proses anak, padahal lokasi ini dihitung di proses utama.

**Kepastian:** Lokasinya pasti dari kode dan dokumentasi Rust. Kegagalannya belum dicoba di HP Android 10 sampai 12.

**Akibat:** Fitur perkecil video ke ukuran tertentu tidak bisa dipakai di versi Android yang masih didukung (minimal Android 10).

**Saran perbaikan:** Pakai `crate::sistem::cache_dir()` untuk catatan itu.

### 6. Media bisa hilang setelah aplikasi ditutup bila izin fotonya hanya sebagian (A3)

**Dampak:** Tinggi. **Berlaku:** Android.

**Lokasi:** `android/AndroidManifest.xml:4-13`; `Utama.java:195-207` (`izinLaluPilih`), `:277-287` (`ambil`)

**Yang terjadi:** Sejak Android 14 pengguna bisa memilih "Izinkan akses terbatas". Manifest tidak mencantumkan `READ_MEDIA_VISUAL_USER_SELECTED`, jadi Android memakai mode kompatibilitas: izinnya sementara dan dicabut setelah aplikasi ke latar belakang atau ditutup. `ambil()` menyimpan lokasi asli file bila saat itu terbaca, tanpa menyalinnya.

**Kepastian:** Perilaku izinnya dari dokumentasi Android, alur kodenya pasti. Belum dicoba di HP.

**Akibat:** Proyek yang tadinya normal kehilangan medianya saat dibuka lagi, dan ekspor tertahan.

**Saran perbaikan:** Cantumkan izin itu, periksa apakah aksesnya hanya sebagian, lalu salin file atau simpan izin URI-nya (`takePersistableUriPermission`) pada keadaan itu.

### 7. Unduhan model subtitle berjalan dua kali dan salah satunya gagal (B4)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/tools.rs:47-81`; `src/speech.rs:29-36`; `src/media.rs:563` (dua pekerjaan sekaligus); pola yang sama di `src/pustaka.rs:84-112`

**Yang terjadi:** Bila model belum ada dan proyek berisi dua video atau lebih, dua pekerjaan mengunduh model yang sama ke file `ggml-{id}.part` yang sama. Yang kedua mengosongkan file milik yang pertama. Sidik SHA-256 dihitung dari data yang diterima, bukan dari file di disk. Yang selesai pertama mengganti nama file, dan yang kedua gagal karena filenya sudah tidak ada. Unduhan ini juga tidak punya batas waktu dan tidak memeriksa ruang kosong, jadi koneksi yang macet tidak bisa dibatalkan. Suara daring di `pustaka.rs` memakai pola `.part` yang sama.

**Kepastian:** Pasti dari kode. Pola dua unduhan ditiru dengan program kecil: yang pertama berhasil, yang kedua gagal dengan `No such file or directory`. Unduhan aslinya tidak dijalankan.

**Akibat:** Kuota terpakai dua kali (78 sampai 574 MB per unduhan), muncul pesan gagal, dan subtitle harus diminta ulang.

**Saran perbaikan:** Kunci unduhan per model supaya pekerjaan kedua menunggu, pakai nama sementara yang unik, dan beri batas waktu baca serta pemeriksaan ruang kosong.

### 8. Suara pratinjau bisa mati setelah perangkat suara berganti (B5)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/audio.rs:541` (galat diabaikan), `:464`; `src/ui/mod.rs:284`; `src/ui/suara.rs:101`

**Yang terjadi:** Pemutar dibuat sekali saat aplikasi dibuka dan galat dari perangkat suara diabaikan. Panduan AAudio dari Android menyatakan aliran yang terputus harus ditutup, dan suara hanya bisa lanjut dengan aliran baru. cpal 0.18 hanya meneruskan galatnya. Jam pemutar berhenti maju 0,25 detik setelah suara berhenti, jadi gambar pratinjaunya ikut berhenti.

**Kepastian:** Kodenya pasti. Akibatnya belum dicoba dengan melepas perangkat sungguhan.

**Akibat:** Setelah headset atau Bluetooth dilepas atau diganti, pratinjau bisa diam sampai aplikasi dibuka ulang.

**Saran perbaikan:** Tangkap galatnya, lalu buat ulang aliran suara pada perangkat bawaan yang baru.

### 9. Aplikasi bisa gagal terbuka setelah Android membuat ulang jendelanya (A4)

**Dampak:** Sedang. **Berlaku:** Android.

**Lokasi:** `android/AndroidManifest.xml:32`; `Utama.java:107-114`

**Yang terjadi:** Mesin Rust hanya bisa dimulai sekali per proses, tetapi proses hanya dimatikan saat `isFinishing()`. Bila Android menghancurkan lalu membuat ulang jendela (opsi pengembang "Jangan simpan aktivitas", atau perubahan yang tidak tercantum di `configChanges` seperti `fontWeightAdjustment`, `mcc`, `mnc`, `colorMode`), `android_main` berjalan lagi dan winit menolak dengan `RecreationAttempt`.

**Kepastian:** Penolakannya terlihat di kode sumber winit 0.30. Belum dicoba di HP.

**Akibat:** Muncul pesan bahwa CanCut tidak bisa dibuka, dan pekerjaan yang sedang berjalan terputus.

**Saran perbaikan:** Lengkapi `configChanges`, dan mulai ulang proses pada setiap `onDestroy`, bukan hanya saat `isFinishing()`.

### 10. Suara tetap berputar saat pindah aplikasi dan bertabrakan dengan aplikasi lain (A5)

**Dampak:** Sedang. **Berlaku:** Android.

**Lokasi:** `Utama.java` (tidak ada `onPause`, `onStop`, atau `AudioFocus`); tidak ada penanganan jeda di `src/`

**Yang terjadi:** Aplikasi tidak pernah meminta fokus suara dan tidak menjeda pemutaran ketika masuk ke latar belakang.

**Kepastian:** Tidak adanya penanganan ini pasti, sudah dicari di seluruh kode. Seberapa lama suara berlanjut belum dicoba di HP.

**Akibat:** Pratinjau bisa terus terdengar setelah pindah aplikasi, atau bercampur dengan musik dan panggilan masuk.

**Saran perbaikan:** Jeda pemutar di `onPause`, lalu minta dan patuhi fokus suara.

### 11. Putar mundur bisa menghabiskan memori HP (A7)

**Dampak:** Sedang. **Berlaku:** Android.

**Lokasi:** `src/derive.rs:99-101`, `:124`

**Yang terjadi:** FFmpeg menahan semua frame potongan di memori untuk dibalik. Batasnya sekitar 900 MB per potongan dan dua potongan dikerjakan bersamaan. Menurut rumus di kode: sekitar 1,5 GB untuk video 1080p yang potongannya penuh, dan 1,8 GB untuk 4K.

**Kepastian:** Hitungannya dari rumus di kode. Pemakaian memori sebenarnya belum diukur.

**Akibat:** Di HP dengan RAM kecil, Android bisa mematikan FFmpeg atau CanCut di tengah proses.

**Saran perbaikan:** Di Android pakai satu pekerja dan batas yang jauh lebih kecil, misalnya 200 MB.

### 12. File sisa di HP menumpuk dan tidak ikut dibersihkan (A6)

**Dampak:** Sedang. **Berlaku:** Android.

**Lokasi:** `src/export.rs:439`, `:449-450`, `:507`; `src/sistem/android.rs:157-159`; `Utama.java:300-317`; `src/ui/dialogs.rs:459-463`

**Yang terjadi:** Bila aplikasi dimatikan saat ekspor, `mix-*.f32` dan file `.part` tertinggal. Salinan media di `files/media` dan hasil olahan juga tidak pernah dihapus walaupun proyeknya sudah dihapus. Tombol "Kosongkan" hanya membersihkan folder cache.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Ukuran aplikasi terus membesar, dan satu-satunya jalan bagi pengguna adalah menghapus data aplikasi beserta proyeknya.

**Saran perbaikan:** Bersihkan `keluaran` dan `mix-*` saat aplikasi dibuka, lalu hapus salinan media yang tidak dipakai proyek mana pun.

### 13. Suara dari teks menunggu dua menit saat mesin suara menolak (A8)

**Dampak:** Sedang. **Berlaku:** Android.

**Lokasi:** `Utama.java:675-702`

**Yang terjadi:** Hasil `synthesizeToFile` tidak diperiksa. Bila mesin suara langsung menolak, misalnya karena teksnya terlalu panjang, `onDone` dan `onError` bisa tidak pernah dipanggil, sehingga aplikasi menunggu 120 detik. Semua permintaan juga memakai penanda yang sama (`"ucap"`) dan satu pendengar bersama.

**Kepastian:** Nilai yang diabaikan itu pasti. Batas panjang teks tiap mesin suara belum diuji.

**Akibat:** Pengguna menunggu lama lalu mendapat pesan umum yang tidak menjelaskan sebabnya.

**Saran perbaikan:** Periksa nilai baliknya, potong teks menurut `getMaxSpeechInputLength()`, dan pakai penanda unik per permintaan.

### 14. Pratinjau dan hasil ekspor berbeda setelah file sumber diganti (B6)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/commands.rs:876-883` (`add_media`); `src/media.rs:585-588` (`key`)

**Yang terjadi:** Bila video diganti dengan versi baru pada lokasi dan nama yang sama lalu diimpor lagi, CanCut mengembalikan media lama tanpa memperbarui ukuran dan waktunya. Pratinjau tetap memakai cache lama, sedangkan ekspor membaca file yang baru.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Potongan yang tampak pas di pratinjau bisa meleset di hasil ekspor. Jalan sementara: Hubungkan ulang.

**Saran perbaikan:** Saat lokasi sama tetapi ukuran atau waktunya berubah, perbarui data media itu. Periksa juga saat proyek dibuka.

### 15. Tanda `<` di subtitle menghapus sisa barisnya (B8)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/takarir.rs:56-67` (`plain`)

**Yang terjadi:** Setiap `<` atau `{` dianggap awal penanda gaya dan semua teks sesudahnya dibuang sampai ada penutup. "I <3 kamu selamanya" menjadi "I", dan "Harga < 50 ribu" menjadi "Harga".

**Kepastian:** Terbukti: pembaca subtitle yang asli dijalankan terpisah dan hasilnya seperti di atas.

**Akibat:** Isi subtitle hilang diam-diam saat impor SRT, VTT, LRC, atau TXT, termasuk file yang diekspor CanCut sendiri.

**Saran perbaikan:** Buang hanya penanda yang dikenal dan punya penutup, misalnya `<i>`, `</b>`, `{\an8}`.

### 16. LUT di dalam klip gabungan dan font impor tidak ikut ke cloud (B7)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/awan.rs:115-117` (`paths`)

**Yang terjadi:** Daftar file yang diunggah hanya melihat klip di tingkat teratas. LUT milik klip di dalam klip gabungan terlewat. Font yang diimpor juga tidak masuk daftar.

**Kepastian:** Pasti dari kode. Belum dicoba dengan akun Google Drive.

**Akibat:** Proyek yang dibuka di perangkat lain bisa tampil dengan warna atau huruf yang berbeda.

**Saran perbaikan:** Telusuri klip sampai ke dalam klip gabungan, dan sertakan font impor yang dipakai.

### 17. Menggeser titik kurva kecepatan bisa menutup aplikasi (B9)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/inspector.rs:994`

**Yang terjadi:** `clamp(kiri + 0.03, kanan - 0.03)` panic bila batas bawah lebih besar dari batas atas. Itu terjadi karena pembulatan ketika tiga titik sudah serapat mungkin, atau bila jarak titik kiri dan kanan kurang dari 0,06, misalnya setelah klip dipotong. Kurva warna di baris 1238 sudah dijaga dengan `hi.max(lo)`.

**Kepastian:** Terbukti untuk hitungannya: 3.048 dari 100.000 posisi uji membuat batasnya terbalik dan `clamp` panic. Belum dicoba lewat tampilan aplikasi.

**Akibat:** Aplikasi tertutup saat titik digeser. Jarang, karena titiknya harus sangat rapat.

**Saran perbaikan:** Pakai penjaga yang sama seperti baris 1238.

### 18. Tab agent bisa tersendat pada video panjang (B10)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/agent_panel.rs:272`, `:363`; `src/agent.rs:140-145`

**Yang terjadi:** Perkiraan biaya dihitung ulang setiap kali tampilan digambar, dan hitungannya memindai jeda sunyi di seluruh suara semua video.

**Kepastian:** Alurnya pasti dari kode. Lamanya belum diukur di aplikasi.

**Akibat:** Mengetik ide untuk agent terasa berat pada proyek dengan rekaman panjang.

**Saran perbaikan:** Simpan hasil deteksi sunyi per media, dan hitung perkiraan hanya ketika isinya berubah.

### 19. "Urungkan semua hasil agent" tidak lengkap pada riwayat panjang (B11)

**Dampak:** Rendah. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/commands.rs:404`, `:431`; `src/agent.rs:309-313`

**Yang terjadi:** Penandanya berupa kedalaman undo, sedangkan riwayat dibatasi 500 langkah dan langkah terlama dibuang. Setelah batas itu tercapai, sebagian hasil agent tertinggal. Suntingan pengguna sesudah agent selesai juga ikut diurungkan.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Hasil agent tidak sepenuhnya kembali, atau suntingan sendiri ikut hilang (masih bisa di-redo).

**Saran perbaikan:** Simpan nomor revisi, bukan kedalaman, dan sesuaikan ketika langkah terlama dibuang.

### 20. "Hentikan" pada agent menunggu jawaban AI selesai (B12)

**Dampak:** Rendah. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/llm.rs:126`

**Yang terjadi:** Permintaan yang sudah terkirim tidak diputus. Pembatalan baru diperiksa setelah jawabannya datang, dengan batas 600 detik.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Agent tampak tidak merespons tombol berhenti, dan token jawaban itu tetap terpakai.

**Saran perbaikan:** Jalankan permintaan di utas sendiri dan abaikan hasilnya begitu dibatalkan, atau baca jawaban secara bertahap.

## Catatan kecil

Dampaknya rendah dan semuanya hanya dari membaca kode.

- `src/ui/jobs.rs:143`, `src/ui/panels.rs:653`: daftar suara pembaca diambil di utas tampilan, jadi layar bisa membeku beberapa detik saat mesin suara HP lambat siap.
- `Utama.java:447-460`: layanan latar bisa dihentikan sebelum sempat menampilkan notifikasinya bila pekerjaannya sangat singkat. Pada keadaan itu Android dapat menutup aplikasi. Belum dicoba.
- `Utama.java:302-318`: file baru dengan nama dan ukuran yang sama dianggap file lama, jadi isi lamanya yang dipakai.
- `android/AndroidManifest.xml`: `POST_NOTIFICATIONS` tidak dicantumkan, jadi notifikasi "CanCut sedang bekerja" tidak tampil di panel notifikasi Android 13 ke atas.
- (Bersama) `src/derive.rs:188-201`: gambar diam ditulis langsung ke nama akhirnya. Bila prosesnya terputus, file yang tidak utuh dipakai lagi di percobaan berikutnya.
- (Bersama) `src/store.rs:195-206`: berkas proyek yang rusak hilang dari daftar tanpa pesan apa pun.
- (Bersama) `src/ui/dialogs.rs:457-463`: "Kosongkan" menghapus file, tetapi catatannya masih di memori. Pengguna hanya diminta memulai ulang aplikasi, tidak dicegah membuka proyek.
- (Bersama) `src/ui/mod.rs:426`: saat beberapa file ditambahkan sekaligus sebagai klip, satu file yang tidak terbaca membatalkan semuanya.
