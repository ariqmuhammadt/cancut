# Review kode CanCut untuk Windows

Kode yang diperiksa: `main` pada commit `19df758`. Tanggal: 1 Januari 2027.
Cabang ini hanya menambahkan dokumen ini. Kode aplikasi tidak diubah.

## Ringkasan

Ada 12 bug yang diurutkan menurut dampaknya, ditambah 10 catatan kecil. Bug bertanda **Bersama** ada di kode yang dipakai kedua aplikasi, jadi muncul juga di review satunya.

Yang sebaiknya diperbaiki lebih dulu: B1, B2, dan B3. Bug terbesar di Windows ternyata ada di kode bersama. Di kode khusus Windows hanya ditemukan catatan kecil.

| No | Kode | Dampak | Bug | Berlaku |
|---|---|---|---|---|
| 1 | B1 | Kritis | Latar buram dan Buram gerak dipakai bersamaan membuat aplikasi tertutup | **Bersama** |
| 2 | B2 | Tinggi | Pekerjaan dari proyek A masuk ke proyek B | **Bersama** |
| 3 | B3 | Tinggi | Rekaman suara hilang tanpa peringatan saat proyek atau jendela ditutup | **Bersama** |
| 4 | B4 | Sedang | Unduhan model subtitle berjalan dua kali dan salah satunya gagal | **Bersama** |
| 5 | B5 | Sedang | Suara pratinjau bisa mati setelah perangkat suara berganti | **Bersama** |
| 6 | B6 | Sedang | Pratinjau dan hasil ekspor berbeda setelah file sumber diganti | **Bersama** |
| 7 | B8 | Sedang | Tanda `<` di subtitle menghapus sisa barisnya | **Bersama** |
| 8 | B7 | Sedang | LUT di dalam klip gabungan dan font impor tidak ikut ke cloud | **Bersama** |
| 9 | B9 | Sedang | Menggeser titik kurva kecepatan bisa menutup aplikasi | **Bersama** |
| 10 | B10 | Sedang | Tab agent bisa tersendat pada video panjang | **Bersama** |
| 11 | B11 | Rendah | "Urungkan semua hasil agent" tidak lengkap pada riwayat panjang | **Bersama** |
| 12 | B12 | Rendah | "Hentikan" pada agent menunggu jawaban AI selesai | **Bersama** |

## Cara memeriksa

- **Dibaca:** hampir semua kode Rust di `src/` dan `src/ui/`, alur rilis, kode khusus Windows, skrip pemasang NSIS, dan skrip build.
- **Dijalankan:** empat program kecil di luar repo untuk B1, B4, B8, dan B9. B8 memakai kode aslinya. B1, B4, dan B9 meniru bagian yang bermasalah.
- **Dibaca di luar repo:** dokumentasi Rust dan Android, serta kode sumber cpal 0.18 dan winit 0.30.
- **Tidak dijalankan:** aplikasi utuh, tes proyek, dan pemasangnya. Pemeriksaan dilakukan di Linux, sedangkan CanCut hanya punya versi Windows dan Android, dan paket Rust-nya belum diunduh.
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

### 2. Pekerjaan dari proyek A masuk ke proyek B (B2)

**Dampak:** Tinggi. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/mod.rs:679-709` (`open`), `:710-724` (`close_project`), `:746-788` (penerima pesan); `src/agent.rs:309-313`; `src/ui/jobs.rs:280-310`

**Yang terjadi:** Menutup proyek tidak menghentikan agent AI atau pekerjaan latar. Editor dipakai ulang untuk proyek berikutnya, jadi agent yang masih berjalan meneruskan perintahnya ke proyek B, dan penanda untuk "Urungkan semua" sudah dikosongkan. Pesan `Relink`, `Tracked`, `Lyrics`, `Frozen`, `Spoken`, dan `Translated` juga tidak memeriksa proyek asalnya. Hanya `Media` dan `Placed` yang membandingkan `self.opened`. `want_subtitle` dan `want_scenes` ikut terbawa. Nomor klip dan media berupa angka kecil per proyek, jadi nomor yang sama hampir pasti ada di proyek B.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Isi proyek lain berubah tanpa diminta: teks subtitle tertimpa terjemahan proyek A, suara baru muncul di timeline, atau media tertaut ke file yang salah. Undo biasa masih bisa dipakai selama proyek belum ditutup.

**Saran perbaikan:** Hentikan agent di `close_project`, beri nilai `opened` pada semua pesan dan tugas agent, abaikan yang nilainya berbeda, dan kosongkan `want_*` di `open`.

### 3. Rekaman suara hilang tanpa peringatan saat proyek atau jendela ditutup (B3)

**Dampak:** Tinggi. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/mod.rs:714` (`self.recorder = None`), `:1228-1238` (`on_exit`), `:848-857` (penjaga tutup jendela); `src/record.rs:16-55`

**Yang terjadi:** Rekaman hanya berada di memori sampai tombol berhenti ditekan. Menutup proyek membuangnya, dan `on_exit` tidak menyimpannya. Penjaga penutupan hanya ada untuk ekspor dan ubah format. Tombol X jendela termasuk pemicunya. Galat mikrofon di tengah rekaman juga diabaikan (`|_| {}`).

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Rekaman yang tidak bisa diulang hilang begitu saja.

**Saran perbaikan:** Hentikan dan simpan rekaman sebelum proyek ditutup atau aplikasi keluar, atau minta konfirmasi. Lebih aman lagi bila ditulis ke file selama merekam.

### 4. Unduhan model subtitle berjalan dua kali dan salah satunya gagal (B4)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/tools.rs:47-81`; `src/speech.rs:29-36`; `src/media.rs:563` (dua pekerjaan sekaligus); pola yang sama di `src/pustaka.rs:84-112`

**Yang terjadi:** Bila model belum ada dan proyek berisi dua video atau lebih, dua pekerjaan mengunduh model yang sama ke file `ggml-{id}.part` yang sama. Yang kedua mengosongkan file milik yang pertama. Sidik SHA-256 dihitung dari data yang diterima, bukan dari file di disk. Yang selesai pertama mengganti nama file, dan yang kedua gagal karena filenya sudah tidak ada. Unduhan ini juga tidak punya batas waktu dan tidak memeriksa ruang kosong, jadi koneksi yang macet tidak bisa dibatalkan. Suara daring di `pustaka.rs` memakai pola `.part` yang sama.

**Kepastian:** Pasti dari kode. Pola dua unduhan ditiru dengan program kecil: yang pertama berhasil, yang kedua gagal dengan `No such file or directory`. Unduhan aslinya tidak dijalankan.

**Akibat:** Kuota terpakai dua kali (78 sampai 574 MB per unduhan), muncul pesan gagal, dan subtitle harus diminta ulang.

**Saran perbaikan:** Kunci unduhan per model supaya pekerjaan kedua menunggu, pakai nama sementara yang unik, dan beri batas waktu baca serta pemeriksaan ruang kosong.

### 5. Suara pratinjau bisa mati setelah perangkat suara berganti (B5)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/audio.rs:541` (galat diabaikan), `:464`; `src/ui/mod.rs:284`; `src/ui/suara.rs:101`

**Yang terjadi:** Pemutar dibuat sekali saat aplikasi dibuka dan galat dari perangkat suara diabaikan. Di kode sumber cpal 0.18, WASAPI melaporkan pergantian perangkat lewat galat itu, tetapi tidak pindah ke perangkat baru. Jam pemutar berhenti maju 0,25 detik setelah suara berhenti, jadi gambar pratinjaunya ikut berhenti.

**Kepastian:** Kodenya pasti. Akibatnya belum dicoba dengan melepas perangkat sungguhan.

**Akibat:** Setelah headset atau Bluetooth dilepas atau diganti, pratinjau bisa diam sampai aplikasi dibuka ulang.

**Saran perbaikan:** Tangkap galatnya, lalu buat ulang aliran suara pada perangkat bawaan yang baru.

### 6. Pratinjau dan hasil ekspor berbeda setelah file sumber diganti (B6)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/commands.rs:876-883` (`add_media`); `src/media.rs:585-588` (`key`)

**Yang terjadi:** Bila video diganti dengan versi baru pada lokasi dan nama yang sama lalu diimpor lagi, CanCut mengembalikan media lama tanpa memperbarui ukuran dan waktunya. Pratinjau tetap memakai cache lama, sedangkan ekspor membaca file yang baru.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Potongan yang tampak pas di pratinjau bisa meleset di hasil ekspor. Jalan sementara: Hubungkan ulang.

**Saran perbaikan:** Saat lokasi sama tetapi ukuran atau waktunya berubah, perbarui data media itu. Periksa juga saat proyek dibuka.

### 7. Tanda `<` di subtitle menghapus sisa barisnya (B8)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/takarir.rs:56-67` (`plain`)

**Yang terjadi:** Setiap `<` atau `{` dianggap awal penanda gaya dan semua teks sesudahnya dibuang sampai ada penutup. "I <3 kamu selamanya" menjadi "I", dan "Harga < 50 ribu" menjadi "Harga".

**Kepastian:** Terbukti: pembaca subtitle yang asli dijalankan terpisah dan hasilnya seperti di atas.

**Akibat:** Isi subtitle hilang diam-diam saat impor SRT, VTT, LRC, atau TXT, termasuk file yang diekspor CanCut sendiri.

**Saran perbaikan:** Buang hanya penanda yang dikenal dan punya penutup, misalnya `<i>`, `</b>`, `{\an8}`.

### 8. LUT di dalam klip gabungan dan font impor tidak ikut ke cloud (B7)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/awan.rs:115-117` (`paths`)

**Yang terjadi:** Daftar file yang diunggah hanya melihat klip di tingkat teratas. LUT milik klip di dalam klip gabungan terlewat. Font yang diimpor juga tidak masuk daftar.

**Kepastian:** Pasti dari kode. Belum dicoba dengan akun Google Drive.

**Akibat:** Proyek yang dibuka di perangkat lain bisa tampil dengan warna atau huruf yang berbeda.

**Saran perbaikan:** Telusuri klip sampai ke dalam klip gabungan, dan sertakan font impor yang dipakai.

### 9. Menggeser titik kurva kecepatan bisa menutup aplikasi (B9)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/inspector.rs:994`

**Yang terjadi:** `clamp(kiri + 0.03, kanan - 0.03)` panic bila batas bawah lebih besar dari batas atas. Itu terjadi karena pembulatan ketika tiga titik sudah serapat mungkin, atau bila jarak titik kiri dan kanan kurang dari 0,06, misalnya setelah klip dipotong. Kurva warna di baris 1238 sudah dijaga dengan `hi.max(lo)`.

**Kepastian:** Terbukti untuk hitungannya: 3.048 dari 100.000 posisi uji membuat batasnya terbalik dan `clamp` panic. Belum dicoba lewat tampilan aplikasi.

**Akibat:** Aplikasi tertutup saat titik digeser. Jarang, karena titiknya harus sangat rapat.

**Saran perbaikan:** Pakai penjaga yang sama seperti baris 1238.

### 10. Tab agent bisa tersendat pada video panjang (B10)

**Dampak:** Sedang. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/ui/agent_panel.rs:272`, `:363`; `src/agent.rs:140-145`

**Yang terjadi:** Perkiraan biaya dihitung ulang setiap kali tampilan digambar, dan hitungannya memindai jeda sunyi di seluruh suara semua video.

**Kepastian:** Alurnya pasti dari kode. Lamanya belum diukur di aplikasi.

**Akibat:** Mengetik ide untuk agent terasa berat pada proyek dengan rekaman panjang.

**Saran perbaikan:** Simpan hasil deteksi sunyi per media, dan hitung perkiraan hanya ketika isinya berubah.

### 11. "Urungkan semua hasil agent" tidak lengkap pada riwayat panjang (B11)

**Dampak:** Rendah. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/commands.rs:404`, `:431`; `src/agent.rs:309-313`

**Yang terjadi:** Penandanya berupa kedalaman undo, sedangkan riwayat dibatasi 500 langkah dan langkah terlama dibuang. Setelah batas itu tercapai, sebagian hasil agent tertinggal. Suntingan pengguna sesudah agent selesai juga ikut diurungkan.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Hasil agent tidak sepenuhnya kembali, atau suntingan sendiri ikut hilang (masih bisa di-redo).

**Saran perbaikan:** Simpan nomor revisi, bukan kedalaman, dan sesuaikan ketika langkah terlama dibuang.

### 12. "Hentikan" pada agent menunggu jawaban AI selesai (B12)

**Dampak:** Rendah. **Berlaku:** Bersama (Android dan Windows).

**Lokasi:** `src/llm.rs:126`

**Yang terjadi:** Permintaan yang sudah terkirim tidak diputus. Pembatalan baru diperiksa setelah jawabannya datang, dengan batas 600 detik.

**Kepastian:** Pasti dari kode. Belum dijalankan.

**Akibat:** Agent tampak tidak merespons tombol berhenti, dan token jawaban itu tetap terpakai.

**Saran perbaikan:** Jalankan permintaan di utas sendiri dan abaikan hasilnya begitu dibatalkan, atau baca jawaban secara bertahap.

## Catatan kecil

Dampaknya rendah dan semuanya hanya dari membaca kode.

- `src/ui/dialogs.rs:80-84`: nama yang dilarang Windows (`CON`, `NUL`, `COM1`) tidak dicegah untuk nama proyek atau file.
- `src/ui/dialogs.rs:331`: akhiran nama diganti setelah jendela simpan ditutup. Bila pengguna mengetik akhiran lain, file dengan nama akhir itu bisa tertimpa tanpa pertanyaan Windows.
- `src/ui/konversi.rs:183-193`: hasil ubah format selalu ditaruh di folder asal karena `dir` tidak pernah bisa diisi. Folder yang hanya bisa dibaca membuatnya gagal.
- `src/sistem/windows.rs:85-87`: folder Video dianggap selalu `%USERPROFILE%\Videos`, padahal bisa dipindah, misalnya oleh OneDrive.
- `src/ui/mod.rs:720-723`, `:1228-1238`: unggah otomatis ke cloud hanya berjalan saat proyek ditutup, tidak saat jendela langsung ditutup.
- `src/ui/mod.rs:864`: tombol pintas masih aktif saat jendela izin terjemahan terbuka, jadi klip di belakangnya bisa berubah.
- (Bersama) `src/derive.rs:188-201`: gambar diam ditulis langsung ke nama akhirnya. Bila prosesnya terputus, file yang tidak utuh dipakai lagi di percobaan berikutnya.
- (Bersama) `src/store.rs:195-206`: berkas proyek yang rusak hilang dari daftar tanpa pesan apa pun.
- (Bersama) `src/ui/dialogs.rs:457-463`: "Kosongkan" menghapus file, tetapi catatannya masih di memori. Pengguna hanya diminta memulai ulang aplikasi, tidak dicegah membuka proyek.
- (Bersama) `src/ui/mod.rs:426`: saat beberapa file ditambahkan sekaligus sebagai klip, satu file yang tidak terbaca membatalkan semuanya.
