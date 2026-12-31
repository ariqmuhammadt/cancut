# Gap analysis CanCut dan CapCut

Dibaca pada 1 Januari 2027. CanCut 0.5.3 stabil dan 0.5.4 beta 3, dibandingkan dengan CapCut mobile, desktop, dan web.

Isi: [Celah menurut prioritas](#celah-menurut-prioritas) · [Peta 155 fitur](#peta-155-fitur-capcut-dan-padanannya-di-cancut) · [Sumber dan cara cek](#sumber-dan-cara-cek)

**CanCut sudah menutup sebagian besar pekerjaan edit manual, tetapi tertinggal jauh di AI generatif, templat, kerja tim, dan jumlah platform.** Dari 155 fitur CapCut yang dipetakan, 80 ada di CanCut, 3 baru ada di versi beta, 29 ada sebagian, dan 43 tidak ada.

Untuk kategori 1 sampai 9, yaitu timeline sampai retouch, 69 dari 99 fitur sudah ada, termasuk yang masih beta. Untuk AI, templat, rekam, cloud, dan platform, hanya 5 dari 38.

Angka ini menghitung keberadaan fitur di kode, bukan mutunya. CanCut tidak dijalankan dalam analisis ini, dan setiap fitur dihitung sama berat.

| Kategori | Fitur | Ada | Beta | Sebagian | Tidak ada |
| --- | --- | --- | --- | --- | --- |
| 1. Timeline dan potongan | 20 | 13 | 0 | 4 | 3 |
| 2. Gerak, kecepatan, dan keyframe | 14 | 10 | 2 | 2 | 0 |
| 3. Masker dan potong latar | 9 | 6 | 0 | 2 | 1 |
| 4. Teks dan stiker | 8 | 3 | 0 | 2 | 3 |
| 5. Subtitle dan transkrip | 12 | 10 | 0 | 1 | 1 |
| 6. Audio | 16 | 9 | 0 | 5 | 2 |
| 7. Warna | 8 | 8 | 0 | 0 | 0 |
| 8. Efek dan transisi | 6 | 4 | 0 | 1 | 1 |
| 9. Wajah dan tubuh | 6 | 4 | 0 | 0 | 2 |
| 10. AI | 19 | 2 | 1 | 5 | 11 |
| 11. Templat dan aset | 4 | 0 | 0 | 0 | 4 |
| 12. Rekam | 4 | 0 | 0 | 1 | 3 |
| 13. Foto dan alat kecil | 5 | 2 | 0 | 2 | 1 |
| 14. Ekspor dan publikasi | 13 | 7 | 0 | 2 | 4 |
| 15. Proyek, cloud, dan kerja tim | 4 | 0 | 0 | 1 | 3 |
| 16. Platform | 7 | 2 | 0 | 1 | 4 |
| **Total** | **155** | **80** | **3** | **29** | **43** |

Rincian tiap fitur, sumber CapCut, dan bukti kodenya ada di [peta 155 fitur](#peta-155-fitur-capcut-dan-padanannya-di-cancut).

## Celah menurut prioritas

Celah yang paling layak dikerjakan dulu adalah yang dampaknya tinggi dan sebagian kodenya sudah ada: sinkron cloud, salin-tempel klip, templat, dan klip pendek dari video panjang.

Dampak dan kesulitan di bawah adalah penilaian dari membaca kode, bukan data pengguna. Kesulitan rendah berarti cukup mengubah bagian yang sudah ada. Sedang berarti perlu modul atau model baru. Tinggi berarti perlu server, model besar, atau platform baru.

| Urutan | Celah | Dampak | Kesulitan | Titik awal di kode | No peta |
| --- | --- | --- | --- | --- | --- |
| 1 | Sinkron cloud belum aktif di rilis resmi | Tinggi | Rendah | `src/awan.rs` sudah jadi; pemilik proyek perlu mendaftarkan login Google | 15.1 |
| 2 | Salin-tempel klip, J/K/L, dan pintasan yang bisa diubah | Tinggi | Rendah | Perintah Gandakan dan daftar tombol di `src/ui/mod.rs` | 1.8, 1.18 |
| 3 | Templat proyek yang bisa diisi ulang | Tinggi | Sedang | Proyek sudah berupa data JSON; perlu slot media | 11.1 |
| 4 | Video panjang jadi klip pendek | Tinggi | Sedang | Transkrip, potong adegan, bingkai otomatis, dan Agent AI sudah ada | 10.12 |
| 5 | Bahasa antarmuka selain Indonesia | Tinggi | Sedang | Teks tertulis langsung di `src/ui`, perlu dipisahkan dulu | 16.7 |
| 6 | Edit transkrip per kata | Sedang | Rendah | Waktu per kata sudah dibuat di `src/speech.rs` | 5.10 |
| 7 | Encoder grafis Intel | Sedang | Rendah | Tambah satu mesin di `src/export.rs`; dukungan FFmpeg bawaannya perlu dicek | 14.9 |
| 8 | Teks melengkung | Sedang | Rendah | Penggambar teks di `src/text.rs` | 4.5 |
| 9 | Keyframe untuk masker, crop, efek, dan filter | Sedang | Sedang | Daftar `Prop` di `src/model.rs` | 2.2 |
| 10 | Masker pena dan masker yang mengikuti objek | Sedang | Sedang | Pelacak objek sudah ada di `src/analysis.rs` | 3.3, 3.4 |
| 11 | Pisah vokal dan hapus gema yang lebih akurat | Sedang | Sedang | Model ONNX lokal sudah dipakai untuk hapus latar | 6.5, 6.7 |
| 12 | Ganti sudut multi-kamera | Sedang | Sedang | Penyamaan waktu lewat suara sudah ada | 1.10 |
| 13 | Kamera, webcam, dan rekam layar | Sedang | Sedang | Baru ada perekam mikrofon di `src/record.rs` | 12.1 sampai 12.3 |
| 14 | macOS, iPhone, dan iPad | Tinggi | Tinggi | Usulan kode macOS sudah masuk menurut README | 16.2, 16.4 |
| 15 | Video, gambar, avatar, dan sulih suara buatan AI | Tinggi | Tinggi | Bisa lewat API key pengguna, seperti Agent AI | 10.6 sampai 10.11 |
| 16 | Hapus objek dan naikkan resolusi | Tinggi | Tinggi | Perlu model besar, berat untuk HP | 10.13, 10.15 |
| 17 | Ruang tim dan tautan ulasan | Sedang | Tinggi | Perlu server, yang belum ada di CanCut | 15.2, 15.3 |
| 18 | Ekspor HDR dan video beralfa | Sedang | Tinggi | Seluruh jalur ekspor memakai gambar 8-bit SDR | 14.7, 14.8 |

Pustaka templat, stok video, dan efek yang terus bertambah juga butuh produksi aset berlisensi jelas, bukan hanya kode. Aset dan kode CapCut tidak boleh disalin untuk menutup celah ini.

## Yang sudah lebih baik di CanCut

Keunggulan CanCut ada di biaya, privasi, dan keterbukaan, bukan di jumlah fitur.

- **Fitur Pro tanpa bayar:** auto reframe, camera tracking, filler word remover, dan loudness normalization ditandai Pro di CapCut, dan semuanya ada di CanCut. Mutunya belum dibandingkan.
- **Diproses di perangkat:** subtitle, hapus latar, retouch, pelacakan, dan ekspor tidak mengunggah video.
- **Tanpa watermark dan tanpa akun:** CapCut bebas watermark hanya bila semua aset di timeline gratis.
- **AI pilihan sendiri:** Claude, OpenAI, Gemini, OpenRouter, atau server lokal. Pengguna menentukan data yang boleh dikirim dan menyetujui rencananya.
- **Musik kecil otomatis saat ada ucapan:** panduan CapCut yang dibaca mengatur ini lewat keyframe volume.
- **Sensor wajah yang mengikuti gerakan:** bisa buram atau kotak-kotak, dan bisa per wajah.
- **Musik bawaan bebas dipakai:** 72 lagu dan 71 efek dibuat dari rumus sendiri. Di CapCut, izin pakainya bergantung pada jenis suaranya.
- **Beta:** histogram, waveform, vectorscope, pemeriksaan proyek tanpa AI, dan percobaan membuat proyek CapCut dari timeline CanCut.

Pengiriman ke CapCut hanya mengenal CapCut 10.1 di Windows. Potongan, teks, dan suara terbawa, tetapi efek, transisi, warna, dan keyframe tidak.

## Harga, lisensi, dan privasi

CanCut gratis dengan lisensi GPL-3.0, sedangkan CapCut memakai langganan dan menyimpan data di server.

| Hal | CapCut | CanCut |
| --- | --- | --- |
| Harga di Indonesia | [Standard Rp75.000 dan Pro Rp144.000 per bulan](https://aditerr.com/blog/capcut-pro-price), App Store, dicek 30 Desember 2026 | Gratis, tanpa versi berbayar |
| Kuota AI | [Pro 1.200 kredit per bulan](https://www.capcut.com/resource/capcut-desktop-tutorial) | Tidak ada kuota; biaya API dibayar pengguna ke penyedia AI |
| Lisensi | Aplikasi tertutup | GPL-3.0; versi 0.5.2 dan sebelumnya MIT |
| Video yang diimpor | [Bisa diunggah lebih dulu walau tidak disimpan](https://web-sg.capcut.com/clause/privacy-policy?lang=en) | Tetap di perangkat |
| Lokasi data | [Malaysia, Singapura, dan Amerika Serikat](https://web-sg.capcut.com/clause/privacy-policy?lang=en) | Perangkat pengguna |
| Hak atas konten | [Tetap milik pengguna, dengan lisensi luas dan tanpa batas waktu untuk CapCut](https://web-sg.capcut.com/clause/terms-of-service?lang=en) | Tidak ada syarat serupa di repo |

Paket Standard [berfokus ke HP](https://www.idntimes.com/tech/trend/perbedaan-langganan-capcut-standard-dan-pro-c1c2-01-w8826-s7zv32). Harga di Android dan web bisa berbeda.

Ada tiga hal yang keluar dari perangkat saat memakai CanCut: data yang diizinkan untuk Agent AI, kata kunci pencarian suara di Openverse, dan teks untuk suara Gemini di versi beta. CanCut juga mengunduh model suara dan pembaruan.

## Arti hasil ini menurut tujuannya

- **Memakai:** CanCut cocok untuk edit manual, subtitle bahasa Indonesia, dan video yang tidak boleh diunggah. Untuk templat, avatar, atau kerja tim, CapCut masih lebih lengkap.
- **Berkontribusi:** nomor 2, 6, dan 8 adalah awal yang kecil dan jelas. Pengembangannya membutuhkan Windows, dan perubahan besar diminta lewat issue dulu.
- **Membangun di atasnya:** versi ubahan yang dibagikan harus tetap terbuka dengan lisensi GPL-3.0. Ini menentukan apakah hasilnya boleh dijual sebagai aplikasi tertutup.

Proyek ini masih sangat muda. Repo publiknya mulai 28 Desember 2026, hampir semua commit dari satu orang, dan versi 0.5.3 memperbaiki aplikasi yang tertutup saat dibuka. Simpan salinan proyek penting di tempat lain.

## Yang belum pasti

**Kelengkapan:** CapCut tidak menerbitkan satu daftar resmi berisi semua fiturnya. Peta ini memuat 155 fitur yang disebut di halaman yang dibaca, jadi fitur kecil di dalam aplikasinya masih bisa terlewat.

- **Mutu dan kecepatan:** CanCut hanya dibaca kodenya, tidak dijalankan. Status Ada tidak berarti hasilnya setara CapCut.
- **8K di CapCut:** [satu halaman menyebut 8K](https://www.capcut.com/resource/capcut-standard-vs-pro), sedangkan [panduan desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) hanya sampai 4K.
- **Impor proyek Premiere di CapCut:** [halaman perbandingan](https://www.capcut.com/resource/capcut-vs-filmora) menyebut XML dan FCPXML bisa diimpor, sedangkan [halaman bantuan](https://www.capcut.com/help/how-to-export-pro-project) menyatakan tidak didukung.
- **Penyimpanan gratis CapCut:** [satu halaman](https://www.capcut.com/resource/edit-video-online-free-capcut) menulis 0 GB untuk ruang baru, [halaman lain](https://www.capcut.com/resource/team-projects-in-capcut-who-can-edit-how-to-hand-off-and-what-free-teams-allow) menulis 5 GB per ruang.
- **Fitur yang bergantung wilayah:** Overdub, Auto Reframe, dan video Seedance disebut hanya untuk wilayah tertentu. Ketersediaannya di Indonesia tidak ditemukan.
- **Batas gratis dan Pro:** halaman harga CapCut tidak bisa dibuka, jadi tanda Pro diambil dari artikel dan halaman bantuannya.
- **Laporan bug CanCut:** daftar issue di GitHub tidak bisa dibuka, jadi masalah yang dilaporkan pengguna belum dihitung.

## Peta 155 fitur CapCut dan padanannya di CanCut

Status CanCut dibaca dari kode sumbernya, bukan dari README.

- **Ada:** jalurnya lengkap di kode versi stabil 0.5.3. Beda kecil ditulis di catatan.
- **Beta:** baru ada di 0.5.4 beta 3.
- **Sebagian:** hanya sebagian kegunaannya yang tersedia.
- **Tidak ada:** tidak ditemukan di kode.

Tanda Pro ditulis hanya bila sumbernya menyebut Pro. Tanpa tanda berarti sumbernya tidak menyebut paketnya, bukan berarti gratis.

### 1. Timeline dan potongan

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 1.1 | Timeline banyak track | [Semua platform](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | Track video, audio, dan teks bisa ditambah |
| 1.2 | Split dan split semua track | [Desktop, Ctrl+B dan Ctrl+Shift+B](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Pintasannya sama |
| 1.3 | Ripple trim dan hapus celah | [Desktop, Q dan W](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Q, W, dan Shift+Delete |
| 1.4 | Main Track Magnet dan Auto Snapping | [Desktop, P dan N](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Pintasannya sama |
| 1.5 | Kunci dan bisukan track | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Track juga bisa disembunyikan |
| 1.6 | Undo dan redo | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Sampai 500 langkah |
| 1.7 | Penanda dan label timeline | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | Penanda ada, tanpa nama atau warna |
| 1.8 | Copy, paste, dan duplicate klip | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | Hanya Gandakan (Ctrl+D); tidak ada salin-tempel klip |
| 1.9 | Compound clip | [Desktop](https://www.capcut.com/resource/how-to-trim-all-clips-at-once-in-capcut) | Ada | Klip gabungan, bisa diurai lagi |
| 1.10 | Multi-camera clip | [Desktop, tampilan 4 atau 9 kamera](https://www.capcut.com/resource/multicam-editing) | Sebagian | Menyamakan waktu lewat suara ada; ganti sudut saat diputar tidak ada |
| 1.11 | Freeze | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada | Gambar diam |
| 1.12 | Reverse | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada | Membuat file baru, file asli tetap |
| 1.13 | Crop, rotate, dan mirror | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada | Crop per sisi |
| 1.14 | Split scene | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Potong per adegan |
| 1.15 | Overlay | [Semua platform](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | Ditambah 10 susunan layar terbagi |
| 1.16 | Proxy | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Ada | Ekspor memakai file asli |
| 1.17 | Resolusi pratinjau dan sakelar GPU | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Sebagian | Hanya proxy menyala atau mati |
| 1.18 | Pintasan J, K, L dan ubah pintasan | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Tidak ada | Pintasan CanCut tetap |
| 1.19 | Clip linkage | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Tidak ada |  |
| 1.20 | Impor dari HP lewat kode QR | [Desktop](https://www.capcut.com/resource/capcut-vs-filmora) | Tidak ada |  |

Bukti kode: `src/model.rs`, `src/commands.rs`, `src/ui/timeline.rs`, `src/ui/mod.rs`.

### 2. Gerak, kecepatan, dan keyframe

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 2.1 | Keyframe posisi, skala, rotasi, opasitas, volume | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Ditambah 7 pengaturan warna |
| 2.2 | Keyframe untuk semua pengaturan | [Android](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en), termasuk [masker](https://www.capcut.com/resource/show-one-moving-detail-with-a-mask-still-and-motion-layering-in-capcut) | Sebagian | Masker, crop, efek, dan filter tidak bisa diberi keyframe |
| 2.3 | Keyframe graph | [Desktop](https://www.capcut.com/resource/capcut-vs-alight-motion) | Beta | Stabil: 9 jenis gerak. Beta: kurva bebas |
| 2.4 | Panel dan lompat antarkeyframe | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Beta | Tombol di bilah alat |
| 2.5 | Kecepatan 0,1x sampai 100x | [Android](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | Ada | Rentangnya sama |
| 2.6 | Speed curve | [Desktop, 6 preset](https://www.capcut.com/resource/how-to-use-capcut) | Ada | 6 preset dan kurva sendiri, 0,1x sampai 10x |
| 2.7 | Optical flow | [Desktop](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | Haluskan gerak, dihitung FFmpeg di CPU |
| 2.8 | Motion blur | [Desktop](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | Buram gerak |
| 2.9 | Stabilisasi | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada | Kekuatan 0 sampai 100% |
| 2.10 | Auto reframe | [Desktop, Pro](https://www.capcut.com/resource/how-to-use-capcut) | Ada | Bingkai otomatis, diproses di perangkat |
| 2.11 | Motion tracking untuk teks dan stiker | [Desktop](https://www.capcut.com/resource/track-a-moving-subject-with-text-or-graphics-in-capcut-desktop) | Ada | Posisi dan skala |
| 2.12 | Camera tracking wajah, tubuh, tangan | [Desktop, Pro](https://www.capcut.com/resource/how-to-use-capcut) | Ada | Kunci kamera; tangan dipilih dengan kotak |
| 2.13 | AI movement | [Desktop, Pro](https://www.capcut.com/resource/how-to-use-capcut) | Sebagian | Ada efek goyang dan dorong, dipasang manual |
| 2.14 | Animasi In, Out, dan Loop | [Desktop](https://www.capcut.com/resource/how-to-create-motion-graphics-in-capcut) | Ada | 20 animasi |

Bukti kode: `src/model.rs`, `src/analysis.rs`, `src/derive.rs`, `src/ui/jobs.rs`, `src/ui/rias.rs`.

### 3. Masker dan potong latar

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 3.1 | Masker bentuk | [Desktop dan web](https://www.capcut.com/resource/show-one-moving-detail-with-a-mask-still-and-motion-layering-in-capcut) | Ada | 6 bentuk, satu masker per klip |
| 3.2 | Feather, invert, dan rotasi masker | [Web](https://www.capcut.com/resource/show-one-moving-detail-with-a-mask-still-and-motion-layering-in-capcut) | Ada |  |
| 3.3 | Pen mask | [Desktop](https://www.capcut.com/resource/capcut-vs-filmora) | Tidak ada |  |
| 3.4 | Track mask | [Desktop](https://www.capcut.com/resource/show-one-moving-detail-with-a-mask-still-and-motion-layering-in-capcut) | Sebagian | Hanya potongan kuas yang bisa mengikuti objek |
| 3.5 | Blend | [Semua platform](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | 10 mode selain Normal |
| 3.6 | Chroma key | [Gratis](https://www.capcut.com/resource/pc-professional-video-editor) | Ada | Termasuk bayangan dan pantulan warna |
| 3.7 | Auto removal untuk orang | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Ada | Model MODNet, diproses di perangkat |
| 3.8 | Smart Cutout | [Pro, memakai kredit](https://www.capcut.com/resource/capcut-vs-filmora) | Sebagian | Kuas yang mengisi warna serupa, tanpa pengenalan objek |
| 3.9 | Adjustment layer | [Desktop](https://www.capcut.com/resource/how-to-add-luts-to-capcut-import-cube-files) | Ada | Lapisan penyesuaian |

Bukti kode: `src/model.rs`, `src/style.rs`, `src/matte.rs`, `src/figure.rs`.

### 4. Teks dan stiker

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 4.1 | Teks dan impor font | [Android](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | Ada | File .ttf, .otf, dan .ttc |
| 4.2 | Text templates | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | Contoh teks satu lapis, bukan templat berlapis |
| 4.3 | Text effects | [Desktop](https://www.capcut.com/resource/create-curved-text) | Ada | Garis tepi, bayangan, gradasi, neon, 8 balon |
| 4.4 | Animasi teks | [Desktop](https://www.capcut.com/resource/how-to-create-motion-graphics-in-capcut) | Ada | Termasuk mesin ketik |
| 4.5 | Curve text | [Desktop dan mobile](https://www.capcut.com/resource/create-curved-text) | Tidak ada |  |
| 4.6 | AI font generator | [Desktop](https://www.capcut.com/resource/create-curved-text) | Tidak ada |  |
| 4.7 | Stiker statis, bergerak, dan GIPHY | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Sebagian | 72 emoji dan bentuk; geraknya lewat animasi |
| 4.8 | Stiker buatan AI | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Tidak ada |  |

Bukti kode: `src/text.rs`, `src/model.rs`, `src/ui/cards.rs`, `src/ui/gaya.rs`.

### 5. Subtitle dan transkrip

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 5.1 | Auto captions | [Semua platform](https://www.capcut.com/resource/capcut-vs-alight-motion), [Pro](https://www.capcut.com/resource/capcut-vs-filmora) | Ada | whisper.cpp di perangkat, 99 bahasa termasuk Indonesia, Jawa, Sunda |
| 5.2 | Caption styles | [Desktop, sebagian Pro](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | 52 gaya |
| 5.3 | Keyword Highlight | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Ada | 9 cara, mengikuti waktu ucapan |
| 5.4 | Subtitle dua bahasa dan terjemahan | [Desktop](https://www.capcut.com/resource/capcut-tutorial-for-beginners) | Ada | Perlu layanan AI milik pengguna sendiri |
| 5.5 | Impor file subtitle | [Web: SRT, ASS, LRC](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | SRT, VTT, LRC, TXT; tanpa ASS |
| 5.6 | Ekspor SRT atau TXT | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada |  |
| 5.7 | Auto lyrics | [Web](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | Lirik otomatis, diproses di perangkat |
| 5.8 | Filler word remover | [Desktop, Pro](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Mengenali “eee”, “em”, “anu” |
| 5.9 | Speech gap removal | [Web](https://www.capcut.com/resource/tools-to-edit-a-video-by-editing-its-transcript-what-actually-cuts-the-clip) | Ada | Batas jedanya bisa diatur |
| 5.10 | Transcript-based editing | [Web dan desktop](https://www.capcut.com/resource/tools-to-edit-a-video-by-editing-its-transcript-what-actually-cuts-the-clip) | Sebagian | Mencoret per potongan kalimat, bukan per kata |
| 5.11 | Cari di transkrip | [Web](https://www.capcut.com/resource/tools-to-edit-a-video-by-editing-its-transcript-what-actually-cuts-the-clip) | Ada | Salah ketik kecil tetap ketemu |
| 5.12 | Overdub | [Wilayah tertentu](https://www.capcut.com/resource/tools-to-edit-a-video-by-editing-its-transcript-what-actually-cuts-the-clip) | Tidak ada |  |

Bukti kode: `src/speech.rs`, `src/takarir.rs`, `src/translate.rs`, `src/ui/naskah.rs`.

### 6. Audio

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 6.1 | Volume, fade, dan keyframe volume | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada |  |
| 6.2 | Extract audio | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Pisahkan audio |
| 6.3 | Rekam voiceover | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada |  |
| 6.4 | Reduce noise | [Web, Pro](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | RNNoise, diproses di perangkat |
| 6.5 | Enhance voice | [Desktop, Pro](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | Merapikan nada dan keras suara, tidak menghapus gema |
| 6.6 | Loudness normalization | [Desktop, Pro](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Ke -14 LUFS |
| 6.7 | Isolate voice | [Desktop, ekspornya Pro](https://www.capcut.com/resource/how-to-remove-voice-from-a-video-keep-music) | Sebagian | Hanya untuk lagu stereo dengan vokal di tengah |
| 6.8 | Voice changer | [Desktop](https://www.capcut.com/resource/how-to-use-capcut-on-pc) | Ada | 17 suara |
| 6.9 | Beats | [Mobile dan web](https://www.capcut.com/resource/how-to-sync-music-to-video-beats-in-capcut) | Ada | Jadi penanda di timeline |
| 6.10 | Potong mengikuti musik | [Auto Cut, mobile dan desktop](https://www.capcut.com/help/how-to-use-auto-cut) | Ada | Klip dipendekkan ke penanda |
| 6.11 | Sinkron dua rekaman lewat suara | [Desktop](https://www.capcut.com/resource/multicam-editing) | Ada |  |
| 6.12 | Pustaka musik dan efek suara | [Desktop, tiga jenis lisensi](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | 72 musik dan 71 efek buatan sendiri, plus pencarian Openverse |
| 6.13 | Copyright check | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Sebagian | Membaca keterangan lisensi di file, tidak mengenali lagunya |
| 6.14 | Text to speech | [Lebih dari 200 suara](https://www.capcut.com/tools/text-to-speech) | Sebagian | Suara bawaan perangkat; beta menambah 30 suara Gemini dengan API key sendiri |
| 6.15 | Kloning suara | [Memakai kredit](https://www.capcut.com/resource/capcut-vs-filmora) | Tidak ada |  |
| 6.16 | AI Music | [Platform tidak disebut](https://www.capcut.com/resource/ai-editing-the-capcut-way) | Tidak ada |  |

Bukti kode: `src/audio.rs`, `src/sound.rs`, `src/musik.rs`, `src/pustaka.rs`, `src/record.rs`, `src/gemini.rs` (beta).

### 7. Warna

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 7.1 | Penyesuaian dasar | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Ada | 15 pengatur |
| 7.2 | HSL | [Desktop dan web](https://www.capcut.com/resource/capcut-color-grading) | Ada | 8 warna |
| 7.3 | Curves | [Desktop dan web](https://www.capcut.com/resource/capcut-color-grading) | Ada | Gabungan, merah, hijau, biru |
| 7.4 | Color wheel | [Desktop](https://www.capcut.com/resource/capcut-color-grading) | Ada | Area gelap, sedang, terang |
| 7.5 | LUT | [Desktop, CUBE dan 3DL](https://www.capcut.com/resource/how-to-add-luts-to-capcut-import-cube-files) | Ada | Hanya .cube |
| 7.6 | Auto adjust | [Web dan mobile](https://www.capcut.com/resource/capcut-color-grading) | Ada |  |
| 7.7 | Color match | [Mobile](https://www.capcut.com/resource/capcut-color-grading) | Ada | Mencocokkan dengan klip acuan |
| 7.8 | Filter | [Diperbarui tiap minggu](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | Ada | 118 filter |

Bukti kode: `src/look.rs`, `src/style.rs`, `src/ui/inspector.rs`.

### 8. Efek dan transisi

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 8.1 | Video effects | [Ribuan](https://www.capcut.com/resource/capcut-vs-alight-motion) | Ada | 120 efek, paling banyak 4 per klip |
| 8.2 | Body effects | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada | 10 efek, sudah termasuk dalam 120 |
| 8.3 | Transitions | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada | 106 transisi |
| 8.4 | Remove flickers | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Ada |  |
| 8.5 | Relight | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Sebagian | Satu lampu yang diletakkan manual |
| 8.6 | Pustaka efek daring yang terus bertambah | [Android](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | Tidak ada | Tambahannya ikut versi aplikasi |

Bukti kode: `src/style.rs`, `src/efek.wgsl`, `src/scene.rs`, `src/derive.rs`.

### 9. Wajah dan tubuh

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 9.1 | Haluskan kulit | [Desktop](https://www.capcut.com/resource/video-beauty-filters) | Ada | Termasuk noda, lingkar mata, dan gigi |
| 9.2 | Reshape wajah | [Desktop](https://www.capcut.com/resource/video-beauty-filters) | Ada | 14 pengatur, bisa per wajah |
| 9.3 | Makeup | [Desktop](https://www.capcut.com/resource/video-beauty-filters) | Ada | Bibir, pipi, dan mata; tanpa bulu mata |
| 9.4 | Body reshape | [Desktop](https://www.capcut.com/resource/how-to-slim-body-in-a-picture) | Ada | 7 pengatur |
| 9.5 | Auto Styles | [Platform tidak disebut](https://www.capcut.com/resource/ai-editing-the-capcut-way) | Tidak ada | Semua diatur manual |
| 9.6 | Perbaikan kontak mata | [Platform tidak disebut](https://www.capcut.com/resource/ai-editing-the-capcut-way) | Tidak ada |  |

Bukti kode: `src/figure.rs`, `src/wajah.rs`, `src/rupa.rs`, `src/ui/rias.rs`.

### 10. AI

Pembuatan gambar dan video di CapCut memakai kredit bulanan, dan sebagian modelnya hanya tersedia di wilayah tertentu.

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 10.1 | EditPilot, edit lewat perintah | [Desktop, bahasa Inggris dulu](https://www.capcut.com/tools/edit-pilot) | Beta | Perintah langsung dengan 35 jenis tindakan, AI milik pengguna sendiri |
| 10.2 | AI video maker dari naskah | [Desktop](https://www.capcut.com/resource/how-to-use-capcut-on-pc) | Sebagian | Agent AI menyusun media milik pengguna, tidak membuat gambar baru |
| 10.3 | AI writer | [Desktop](https://www.capcut.com/resource/how-to-use-capcut-on-pc) | Sebagian | Naskah dibuat sebagai bagian dari rencana Agent AI |
| 10.4 | Auto Cut | [Mobile dan desktop](https://www.capcut.com/help/how-to-use-auto-cut) | Sebagian | Per ketukan, jeda, dan adegan sudah ada; tidak ada satu tombol untuk semuanya |
| 10.5 | AI Lab, rangkai otomatis dari banyak klip | [Mobile](https://moderncreator.app/2026-10-30-dan-the-creator-capcut-s-new-update-changes-everything) | Ada | Lewat Agent AI, dengan rencana yang disetujui dulu |
| 10.6 | Text to video dan image to video | [Desktop dan web, kredit](https://pixflow.net/blog/capcut-2026-update/) | Tidak ada |  |
| 10.7 | AI image | [Desktop](https://www.capcut.com/resource/how-to-use-capcut-on-pc) | Tidak ada |  |
| 10.8 | AI design dan Design Studio | [Web](https://pixflow.net/blog/capcut-2026-update/) | Tidak ada |  |
| 10.9 | AI avatar | [Lebih dari 1.000 kategori](https://www.capcut.com/tools/ai-avatar) | Tidak ada |  |
| 10.10 | Lipsync, Mimic Motion, dan AI Dialogue Scene | [Platform tidak disebut](https://www.capcut.com/resource/ai-editing-the-capcut-way) | Tidak ada |  |
| 10.11 | Video translator dan sulih suara | [Desktop, lebih dari 20 bahasa](https://www.capcut.com/resource/translate-a-video) | Tidak ada | Hanya terjemahan subtitle |
| 10.12 | Long video to shorts | [Web](https://www.capcut.com/tools/ai-long-video-to-short-video) | Tidak ada |  |
| 10.13 | AI remove, hapus objek | [Desktop](https://www.capcut.com/features/clean-up-video-with-ai) | Tidak ada |  |
| 10.14 | AI expand dan AI remix | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Tidak ada |  |
| 10.15 | Enhance quality | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | Warna, noise, dan ketajaman; tidak menaikkan resolusi |
| 10.16 | Noise reduction gambar | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada |  |
| 10.17 | Director Mode di Video Studio | [Desktop dan web](https://pixflow.net/blog/capcut-2026-update/) | Tidak ada |  |
| 10.18 | Plugin CapCut di ChatGPT | [Aplikasi ChatGPT di PC](https://www.capcut.com/tools/capcut-x-codex) | Tidak ada | CanCut justru memanggil Claude Code atau Codex dari dalam editor |
| 10.19 | Cari media menurut objek, orang, dan ucapan | [Desktop](https://www.capcut.com/tools/desktop-video-editor) | Sebagian | Hanya menurut ucapan dan teks |

Bukti kode: `src/agent.rs`, `src/llm.rs`, `src/commands.rs`, `src/ui/agent_panel.rs`.

### 11. Templat dan aset

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 11.1 | Templat video siap isi | [Ribuan, sebagian Pro](https://www.capcut.com/resource/capcut-vs-alight-motion) | Tidak ada |  |
| 11.2 | AI templates yang mencocokkan klip | [Platform tidak disebut](https://www.capcut.com/resource/capcut-tutorial-for-beginners) | Tidak ada |  |
| 11.3 | Stok video dan foto | [Desktop dan web](https://www.capcut.com/resource/how-to-use-capcut) | Tidak ada |  |
| 11.4 | Brand Kit | [Teams](https://www.capcut.com/resource/team-projects-in-capcut-who-can-edit-how-to-hand-off-and-what-free-teams-allow) | Tidak ada |  |

Catatan pengembangan CanCut juga menyebut pustaka templat daring belum tersedia.

### 12. Rekam

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 12.1 | Kamera di dalam aplikasi | [Mobile](https://www.capcut.com/resource/how-to-record-a-video-in-capcut) | Tidak ada |  |
| 12.2 | Rekam layar | [Web dan desktop](https://www.capcut.com/resource/record-pc-screen-free-capcut-recorder) | Tidak ada |  |
| 12.3 | Webcam | [Web](https://www.capcut.com/resource/how-to-record-a-video-in-capcut) | Tidak ada |  |
| 12.4 | Teleprompter | [Mobile, gratis](https://www.capcut.com/resource/free-teleprompter-app-capcut-limits) | Sebagian | Untuk rekaman suara, bukan rekaman kamera |

Bukti kode: `src/record.rs`, `src/ui/suara.rs`. Manifest Android hanya meminta izin mikrofon, bukan kamera.

### 13. Foto dan alat kecil

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 13.1 | Photo editor | [Web](https://www.capcut.com/tools) | Sebagian | Foto diedit di timeline, lalu disimpan sebagai PNG |
| 13.2 | Remove image background | [Web](https://www.capcut.com/tools) | Sebagian | Otomatis untuk orang; benda lain memakai kuas |
| 13.3 | Meme, image merge, upscaler, hapus teks dan orang | [Web](https://www.capcut.com/tools) | Tidak ada |  |
| 13.4 | Compress video | [Web](https://www.capcut.com/tools) | Ada | Bisa menetapkan ukuran file terbesar |
| 13.5 | Video converter | [Web](https://www.capcut.com/tools) | Ada | 10 format termasuk GIF, WebM, MKV |

Bukti kode: `src/ubah.rs`, `src/ui/konversi.rs`, `src/ui/awal.rs`.

### 14. Ekspor dan publikasi

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 14.1 | 4K sampai 60 fps | [Desktop](https://www.capcut.com/resource/best-video-format-for-editing); [tanpa batas di Pro](https://www.capcut.com/resource/capcut-vs-filmora) | Ada | Proyeknya punya tes 4K 60 fps |
| 14.2 | 8K | [Disebut di satu halaman](https://www.capcut.com/resource/capcut-standard-vs-pro) | Ada | Pilihannya ada di kode, tetapi tesnya berhenti di 4K |
| 14.3 | MP4 atau MOV, H.264 atau HEVC | [Desktop](https://www.capcut.com/resource/best-video-format-for-editing) | Ada |  |
| 14.4 | Atur bit rate | [Desktop, CBR atau VBR](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | 1 sampai 240 Mbps, tanpa pilihan CBR atau VBR |
| 14.5 | Ekspor audio saja | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | MP3, AAC, WAV, FLAC |
| 14.6 | Ekspor gambar diam | [Desktop](https://www.capcut.com/resource/how-to-slim-body-in-a-picture) | Ada | PNG |
| 14.7 | Ekspor HDR | [Android, 4K 60 fps HDR](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | Tidak ada | Video HDR diubah ke SDR Rec.709 |
| 14.8 | ProRes 4444 dengan alfa | [Mac](https://www.capcut.com/resource/how-to-create-motion-graphics-in-capcut) | Tidak ada |  |
| 14.9 | Akselerasi GPU | [Desktop](https://www.capcut.com/resource/pc-professional-video-editor) | Sebagian | NVIDIA, AMD, dan chip HP; grafis Intel jatuh ke CPU |
| 14.10 | Tanpa watermark | [Bila semua asetnya gratis](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Selalu, karena tidak ada aset berbayar |
| 14.11 | Kirim langsung ke TikTok dan YouTube | [Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | Sebagian | Membuka aplikasi atau halaman unggah, tanpa masuk akun |
| 14.12 | Jadwal posting | [Diuji pihak ketiga](https://bigvu.tv/blog/capcut-free-vs-pro-what-2026s-restructure-gives-you/) | Tidak ada |  |
| 14.13 | Sunting sampul | [Desktop](https://www.capcut.com/resource/how-to-use-capcut) | Tidak ada |  |

Bukti kode: `src/export.rs`, `src/media.rs`, `src/ui/dialogs.rs`, `tests/tahap2_ekspor.rs`.

### 15. Proyek, cloud, dan kerja tim

| No | Fitur CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 15.1 | Sinkron proyek antarperangkat | [Lewat Space](https://www.capcut.com/resource/sync-video-projects-from-phone-to-desktop-handoff-guide) | Sebagian | Kode Google Drive sudah jadi, tetapi login belum aktif di rilis resmi |
| 15.2 | Ruang tim dan peran | [Gratis untuk 2 orang](https://www.capcut.com/resource/team-projects-in-capcut-who-can-edit-how-to-hand-off-and-what-free-teams-allow) | Tidak ada |  |
| 15.3 | Share for review dengan komentar berwaktu | [Web, gratis](https://www.capcut.com/resource/tools-to-comment-on-a-video-draft-without-edit-access) | Tidak ada |  |
| 15.4 | Impor XML dan FCPXML | [Sumber resminya bertentangan](https://www.capcut.com/resource/capcut-vs-filmora) | Tidak ada |  |

Bukti kode: `src/awan.rs`, `src/akun.rs`, `src/ui/cloud.rs`, `assets/google.txt`.

### 16. Platform

| No | CapCut | Di CapCut | CanCut | Catatan CanCut |
| --- | --- | --- | --- | --- |
| 16.1 | Windows | [Windows 10 64-bit](https://www.capcut.com/resource/capcut-desktop-tutorial) | Ada | Windows 64-bit |
| 16.2 | macOS | [10.14 ke atas](https://www.capcut.com/resource/capcut-desktop-tutorial) | Tidak ada | README menyebut usulan kode macOS dan Linux sudah masuk |
| 16.3 | Android | [Google Play](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | Ada | Android 10 ke atas, hanya arm64 |
| 16.4 | iPhone dan iPad | [App Store](https://www.capcut.com/tools/video-editor-download) | Tidak ada |  |
| 16.5 | Web | [Chrome, Edge, Safari](https://www.capcut.com/resource/edit-video-online-free-capcut) | Tidak ada |  |
| 16.6 | Toko aplikasi resmi | [Google Play, App Store, Microsoft Store](https://www.capcut.com/tools/video-editor-download) | Tidak ada | Dipasang dari GitHub; Windows bisa menampilkan peringatan SmartScreen |
| 16.7 | Pilihan bahasa antarmuka | [Situsnya punya pilihan bahasa](https://www.capcut.com/tools/desktop-video-editor) | Sebagian | Hanya bahasa Indonesia |

## Sumber dan cara cek

Semua sumber dibaca pada 1 Januari 2027. Sebagian halaman CapCut terbaca sebagai salinan tersimpan dari Oktober 2026, jadi fitur yang sangat baru bisa terlewat.

### CanCut

- [Repo thumanggors/cancut](https://github.com/thumanggors/cancut), cabang `main` commit `19df758`, versi stabil 0.5.3.
- Tag `v0.5.4-beta3`, commit `b3dc4b3`, 31 Desember 2026, untuk fitur beta.
- Yang dibaca: model data, daftar perintah, antarmuka, mesin gambar, suara, ekspor, dan tes. Kode beta berisi 210 tes, tetapi tidak dijalankan di sini.
- Sebuah fitur dihitung Ada bila tombolnya terlihat di antarmuka dan ada kode yang mengerjakannya.
- Klaim jumlah di README cocok dengan kode: 120 efek, 118 filter, 106 transisi, 52 gaya subtitle, 72 musik, dan 71 efek suara.

### CapCut: panduan dan perbandingan resmi

| Halaman | Tanggal halaman |
| --- | --- |
| [Tutorial CapCut Desktop](https://www.capcut.com/resource/capcut-desktop-tutorial) | 8 Desember 2026 |
| [CapCut vs Alight Motion](https://www.capcut.com/resource/capcut-vs-alight-motion) | 8 Desember 2026 |
| [CapCut vs Filmora](https://www.capcut.com/resource/capcut-vs-filmora) | 8 Desember 2026 |
| [Edit lewat transkrip](https://www.capcut.com/resource/tools-to-edit-a-video-by-editing-its-transcript-what-actually-cuts-the-clip) | 13 Desember 2026 |
| [Masker](https://www.capcut.com/resource/show-one-moving-detail-with-a-mask-still-and-motion-layering-in-capcut) | 13 Desember 2026 |
| [LUT](https://www.capcut.com/resource/how-to-add-luts-to-capcut-import-cube-files) | 14 Desember 2026 |
| [Format video](https://www.capcut.com/resource/best-video-format-for-editing) | 11 Desember 2026 |
| [Proyek tim](https://www.capcut.com/resource/team-projects-in-capcut-who-can-edit-how-to-hand-off-and-what-free-teams-allow) | 4 Desember 2026 |
| [Pelacakan gerak](https://www.capcut.com/resource/track-a-moving-subject-with-text-or-graphics-in-capcut-desktop) | 4 Desember 2026 |
| [Editor PC profesional](https://www.capcut.com/resource/pc-professional-video-editor) | 21 Oktober 2026 |
| [Cara memakai CapCut](https://www.capcut.com/resource/how-to-use-capcut) | 15 Oktober 2026 |
| [Google Play](https://play.google.com/store/apps/details?id=com.lemon.lvoverseas&hl=en) | 19 Oktober 2026 |
| [Color grading](https://www.capcut.com/resource/capcut-color-grading) | 10 September 2026 |
| [Multi-kamera](https://www.capcut.com/resource/multicam-editing) | 31 Desember 2025 |
| [Pengumuman fitur AI](https://www.capcut.com/resource/ai-editing-the-capcut-way) | 13 Agustus 2025 |
| [Kebijakan privasi di luar AS](https://web-sg.capcut.com/clause/privacy-policy?lang=en) | 15 April 2026 |
| [Syarat layanan di luar AS](https://web-sg.capcut.com/clause/terms-of-service?lang=en) | 15 April 2026 |

Halaman CapCut lain dikutip langsung di baris fiturnya.

### Pihak ketiga

Blog berikut dipakai untuk harga dan pembaruan 2026 yang tidak terbaca di situs CapCut.

- [Aditerr, harga di 27 negara](https://aditerr.com/blog/capcut-pro-price)
- [IDN Times, Standard dan Pro](https://www.idntimes.com/tech/trend/perbedaan-langganan-capcut-standard-dan-pro-c1c2-01-w8826-s7zv32)
- [BIGVU, gratis dan Pro](https://bigvu.tv/blog/capcut-free-vs-pro-what-2026s-restructure-gives-you/), yang juga menjual produk pesaing
- [Pixflow, pembaruan 2026](https://pixflow.net/blog/capcut-2026-update/)
- [Modern Creator, AI Lab dan Director Mode](https://moderncreator.app/2026-10-30-dan-the-creator-capcut-s-new-update-changes-everything)
