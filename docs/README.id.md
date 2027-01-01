# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · **Bahasa Indonesia** · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** adalah pembaca berita dan pusat informasi serbaguna. Gabungkan langganan Anda dalam satu feed, unduh artikel beserta gambar, dan baca secara offline. RSSrd tidak memerlukan akun maupun server yang dikelola sendiri.

Aplikasi menggunakan antarmuka Android native dan mendukung terjemahan mesin offline, penyimpanan data lokal, serta pencadangan otomatis. RSSrd tidak memerlukan pendaftaran atau server sendiri.

## Mulai cepat

1. Buka menu samping dan pilih **Sumber → + Tambah sumber**.
2. Pilih jenis sumber:
    1. RSS, Atom, dan JSON Feed, dengan deteksi otomatis
    2. JSON Feed
    3. Situs web tanpa RSS
    4. Pemantauan perubahan halaman
    5. Google News
    6. Kanal Telegram publik
3. Masukkan alamat situs web, feed, atau kanal. Jika diinginkan, tentukan nama dan folder.
4. Pilih apakah teks lengkap artikel, gambar, dan terjemahan perlu diunduh. Simpan langganan.
5. Kembali ke feed dan ketuk tombol perbarui. Tab **Semua** menampilkan artikel dari semua sumber yang diaktifkan. Ketuk ikon sumber untuk membuka feed tersendiri.

Untuk memindahkan langganan dari pembaca lain, impor file OPML di bagian **Sumber**.

## Sumber

| Jenis | Contoh | Konten yang tersedia |
| --- | --- | --- |
| RSS dan Atom | URL feed atau situs web | Berita, posting blog, dan tautan ke artikel asli |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Posting dalam format JSON Feed 1 dan 1.1 |
| Telegram | `@telegram` atau `https://t.me/s/telegram` | Teks dan gambar pertama yang tersedia dari pratinjau publik kanal |
| Situs web tanpa RSS | `https://www.python.org/blogs/` | Artikel baru yang ditemukan melalui tautan pada halaman |
| Perubahan halaman | URL halaman dan pemilih CSS opsional | Cuplikan teks dengan tautan yang dapat diklik |
| Google News | `eksplorasi luar angkasa` atau URL feed Google News | Judul, deskripsi, dan tautan berdasarkan topik atau wilayah |

### Situs web tanpa RSS atau pemantauan perubahan halaman

Pilih **Situs web tanpa RSS** jika suatu halaman secara rutin memuat tautan ke artikel baru. Misalnya, pemilih `.news a` membatasi pencarian pada tautan di dalam elemen dengan kelas `news`.

Pilih **Perubahan halaman** jika Anda ingin melacak perubahan pada URL yang sama. Pada pemeriksaan pertama, RSSrd menyimpan versi awal. Pada pemeriksaan berikutnya, Anda menerima kartu baru jika teks atau URL tautan berubah. Versi sebelumnya tetap tersedia hingga pembersihan. Ketuk tautan dalam cuplikan untuk membukanya di browser default.

Untuk melacak harga produk, Anda dapat menentukan `#price` atau `.product .price` jika situs web menggunakan markup tersebut. Untuk menerima peringatan, aktifkan notifikasi di pengaturan sumber dan berikan izin notifikasi di Android.

## Tangkapan layar

| Tampilan standar | Tampilan ringkas |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Tampilan standar RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Tampilan ringkas RSSrd"> |

| Tampilan diperluas | Pengaturan tema dan bahasa |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Tampilan diperluas RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Pengaturan tema dan bahasa RSSrd"> |

| Tema terang |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Tema terang RSSrd"> |  |

## Fitur

### Feed dan membaca

- Beralih antarsumber menggunakan ikon dengan penghitung artikel yang belum dibaca.
- Atur langganan ke dalam folder, cari artikel, dan urutkan dari terbaru ke terlama atau sebaliknya.
- Konfigurasikan filter kata kunci dan kecualikan artikel duplikat.
- Geser untuk berpindah antarartikel. Saat membuka kembali artikel, lanjutkan membaca dari posisi yang tersimpan.
- Sesuaikan ukuran font, perataan teks, tema, dan warna aksen. Antarmuka mendukung 21 bahasa (Inggris, Jerman, Spanyol, Prancis, Italia, Portugis, Belanda, Polandia, Ukraina, Turki, Arab, Rusia, Persia, Ibrani, Hindi, Indonesia, Jepang, Korea, Thai, Vietnam, dan Mandarin) serta 22 varian lokalisasi, termasuk bahasa Tionghoa Sederhana dan Tradisional.
- Gunakan penanda dan riwayat membaca serta buka artikel asli di browser.
- Penampil artikel native.
- Menampilkan gambar dalam layar penuh.

### Membaca offline

Aktifkan pengunduhan teks lengkap dan gambar sebelum memperbarui feed. Setelah unduhan selesai, Anda dapat membaca konten yang disimpan secara offline. Jumlah teks yang tersedia bergantung pada konten yang disediakan penerbit bagi pengunjung situs web.

Untuk menyimpan artikel tersendiri tanpa berlangganan sumber, buka artikel di browser dan pilih **Bagikan → RSSrd**. Temukan konten yang disimpan di bagian **Artikel individu**.

### Terjemahan

Di **Pengaturan → Terjemahan**, pilih bahasa target dan waktu dimulainya terjemahan. Tersedia tiga mode: sesuai permintaan, saat dibuka, dan saat diunduh. Anda dapat memilih mode terjemahan terpisah untuk setiap langganan.

RSSrd menggunakan Google ML Kit untuk deteksi bahasa dan terjemahan pada perangkat. Secara default, aplikasi mengunduh model bahasa untuk pertama kalinya melalui Wi-Fi. Setelah itu terjemahan tersedia secara offline. Anda dapat kembali ke teks asli atau menampilkan kedua versi. Di bagian **Penyimpanan**, Anda dapat menghapus terjemahan yang disimpan dan model bahasa yang diunduh secara terpisah. Jika koneksi internet tersedia, terjemahan online digunakan.

### Pembaruan dan notifikasi

- Perbarui feed secara manual, berdasarkan jadwal, pada interval teratur, atau saat membuka aplikasi jika interval yang ditentukan telah berlalu.
- Pilih Wi-Fi, data seluler, atau kedua jenis koneksi untuk pembaruan di latar belakang.
- Aktifkan notifikasi hanya untuk langganan yang diperlukan.
- Pembaruan paralel.
- Jika suatu sumber tidak diperbarui, berarti ada pembatasan dari penyedia.

## Data dan cadangan

RSSrd menyimpan pustaka Anda secara lokal dalam basis data SQLite. Artikel tersimpan, gambar, terjemahan, markah, dan riwayat membaca tersedia secara offline.

| Yang perlu dicadangkan | Lokasi |
| --- | --- |
| Langganan dan folder dalam format OPML | Penyimpanan → OPML |
| Pengaturan aplikasi | Penyimpanan → Pengaturan |
| Artikel, langganan, penanda, dan riwayat membaca | Penyimpanan → Konten |
| Cadangan harian | Penyimpanan → Cadangan harian |

Sebelum menginstal ulang aplikasi, ekspor pengaturan dan konten ke folder di luar aplikasi. Impor menggantikan data terkait yang sudah ada. OPML cocok untuk memindahkan langganan, tetapi tidak berisi artikel itu sendiri. Anda perlu mengunduh ulang model bahasa.

Di **Penyimpanan**, Anda dapat memeriksa ruang yang digunakan konten yang sudah dan belum dibaca, mengatur masa penyimpanan, dan melihat artikel yang memenuhi kriteria pembersihan.

## Batasan

- Kanal Telegram harus memiliki pratinjau publik yang dapat diakses. Kanal privat dan autentikasi melalui akun Telegram tidak didukung.
- Untuk situs web tanpa RSS dan pemantauan perubahan halaman, RSSrd memproses HTML yang dikembalikan server. Konten yang hanya muncul setelah JavaScript dijalankan mungkin tidak tersedia.
- Kelengkapan artikel yang diunduh bergantung pada ketersediaan konten asli dan pembatasan penerbit.
- Saat pertama kali menambahkan sumber RSS atau Atom, aplikasi mengunduh hingga 60 artikel. Pembaruan berikutnya mendukung paginasi jika sumber menyediakan tautan yang sesuai.
- Ketersediaan setiap sumber bergantung pada koneksi internet, pembatasan regional, dan pengaturan VPN.
- Terjemahan offline memerlukan pengunduhan model bahasa terlebih dahulu.
- Android dapat menunda pembaruan latar belakang dan pencadangan untuk menghemat daya baterai.
- Versi sistem operasi minimum yang didukung adalah Android 8.0.

## Yang baru dalam versi 1.1.1 dibandingkan dengan 1.0.31

- Sumber media sosial baru: X, Truth Social
- Templat ekstraksi khusus pengguna: JSON, selektor CSS
- Pengunduhan templat secara terpusat dari GitHub
- Penerjemah lokal dihapus karena kualitasnya kurang memuaskan. Hanya Google Translate tanpa kunci API yang dipertahankan
- Dukungan video: Telegram dan halaman web
- Berbagai perubahan tampilan

## Yang baru dalam versi 1.0.31 dibandingkan dengan 1.0.1

### Antarmuka dan membaca

- Antarmuka Android native dalam Kotlin.
- Penghapusan sepenuhnya WebView dan antarmuka JavaScript.
- Penampil artikel yang didesain ulang.
- Animasi perpindahan antarartikel yang mulus.
- Tampilan judul, paragraf, daftar, kutipan, tabel, dan kode sumber yang lebih baik.
- Memperbesar atau memperkecil gambar dengan gestur.
- Menyimpan gambar asli untuk dilihat secara offline.
- Penyesuaian ukuran font judul dan isi artikel secara sinkron.
- Mekanisme yang lebih baik untuk menandai artikel sudah dibaca.
- Bagian Sumber, Pengaturan, dan Penyimpanan yang didesain ulang.

### Kinerja

- Startup dingin aplikasi yang jauh lebih cepat.
- Pemuatan kartu feed per halaman.
- Penggunaan RecyclerView untuk menampilkan artikel.
- Penggunaan RAM dan memori grafis yang dioptimalkan.
- Inisialisasi komponen yang ditunda.
- Pengoptimalan cache dan dekode gambar.
- Beban thread utama aplikasi yang berkurang.

### Jaringan

- Pembaruan sumber secara paralel.
- Batas waktu jaringan adaptif.
- Pengoperasian yang lebih baik saat menggunakan VPN.
- Penanganan kesalahan TLS sementara.
- Pembatasan percobaan ulang koneksi yang tidak efektif.
- Dukungan paginasi RSS dan Atom.
- Penanganan kanal Telegram publik yang lebih baik.
- Peningkatan ukuran maksimum teks yang diunduh.
- Pengurangan unduhan berulang dan lalu lintas internet.

### Penyimpanan data

- Peralihan ke penyimpanan pustaka lokal dalam SQLite.
- Pencarian teks lengkap pada artikel tersimpan.
- Pembacaan dan penulisan data yang dioptimalkan.
- Deduplikasi gambar.
- Unduhan gambar di latar belakang untuk membaca offline.
- Impor dan ekspor pustaka besar secara streaming.
- Perlindungan data yang lebih baik saat memperbarui aplikasi.
- Perlindungan terhadap penghapusan artikel secara massal.
- Pratinjau pembersihan otomatis.
- Grafik penggunaan penyimpanan yang mencakup gambar.
- Pencadangan harian yang lebih baik.

### Terjemahan

- Deteksi bahasa artikel yang dioptimalkan.
- Cache terjemahan yang lebih baik.
- Penggunaan Google ML Kit yang dioptimalkan.
- Dukungan penerjemah online tambahan.
- Kemampuan terjemahan offline tetap tersedia.

### Ukuran aplikasi

- Pengoptimalan kode menggunakan R8.
- Penghapusan sumber daya yang tidak digunakan.
- Kompresi pustaka native.
- Dukungan file instalasi terpisah untuk ARM64, ARM32, x86, dan x86_64.
- File instalasi universal tetap tersedia.

### Stabilitas dan diagnostik

- Diagnostik koneksi jaringan yang diperluas.
- Pengukuran kecepatan startup aplikasi dan pembukaan artikel.
- Pemantauan penggunaan RAM dan memori grafis.
- Pengukuran kelancaran antarmuka dan animasi.
- Penghitungan lalu lintas feed, teks, dan gambar secara terpisah.
- Pengujian beban pustaka besar.
- Verifikasi migrasi data dan pemulihan cadangan.
- Pengujian kompatibilitas otomatis dengan Android 8 dan Android 15.

## Verifikasi APK

Pada 1 Januari 2027, tidak satu pun dari 68 mesin menandai file tersebut sebagai berbahaya (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 byte
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Yang baru

[Rilis GitHub](https://github.com/ipbatman/RSSrd/releases) · [Laporkan bug](https://github.com/ipbatman/RSSrd/issues) · [❤️ Dukung proyek](https://boosty.to/ipbatman/donate)
