**Nama:krisna wahyudi pratama**


**Nim:103072400048**


**Laporan Jarkom Week 3**


**Penjelasan**


  - **Laporan Analisis Interaksi Protokol HTTP**


**1. Interaksi Dasar HTTP (GET/Response)**


  - Pada bagian ini, kita menguji cara kerja dasar saat browser meminta sebuah file HTML
sederhana tanpa elemen tambahan (seperti gambar atau skrip).


  - **Inti Percobaan:** Memahami komunikasi satu arah antara _client_ (browser) dan _server_ .


  - **Analisis Wireshark:** Terlihat browser mengirimkan perintah GET untuk meminta file. Server
kemudian menjawab dengan pesan 200 OK, yang artinya permintaan disetujui dan data
dikirim. Karena filenya sangat kecil, semua datanya langsung terkirim dalam satu paket
tunggal tanpa perlu dipecah-pecah.


Hasil tangkapan Wireshark menunjukkan bahwa:


Berdasarkan hasil tangkapan menggunakan Wireshark, dapat diamati bahwa browser mengirimkan
HTTP GET request ke server untuk meminta file yang diinginkan. Selanjutnya, server merespons
permintaan tersebut dengan HTTP response yang memiliki status 200 OK, yang menandakan bahwa
permintaan berhasil diproses dengan baik.


Hal ini menunjukkan mekanisme dasar HTTP, yaitu:


  - Client mengirim permintaan (request) ke server


  - Server memberikan balasan (response) terhadap permitaan tersebut


Selain itu, karena ukuran file yang diminta relatif kecil, respon dari server dikirimkan dalam satu
paket saja tanpa mengalami proses fragmentasi.


**2. Mekanisme Caching (Conditional GET)**


Percobaan kedua bertujuan melihat bagaimana HTTP mengelola efisiensi saat kita mengakses
halaman yang sama berulang kali.


  - **Inti Percobaan:** Melihat fungsi fitur _caching_ pada browser.


  - **Analisis Wireshark:** Saat halaman di- _refresh_, browser mengirimkan header If-Modified-Since.
Ini seperti bertanya ke server, "Ada versi baru tidak sejak terakhir saya buka?".


  - **Hasil:** Jika tidak ada perubahan, server cukup membalas dengan kode 304 Not Modified. Ini
sangat menghemat kuota data ( _bandwidth_ ) dan membuat halaman terasa lebih cepat
terbuka karena browser cukup mengambil data lama yang sudah tersimpan di memori lokal.


Hasil yang diamati:


  - Berdasarkan hasil pengamatan, pada request kedua terlihat adanya header If-Modified-Since
yang dikirim oleh browser ke server. Header ini digunakan untuk menanyakan apakah file
yang diminta mengalami perubahan sejak waktu terakhir diakses.


  - Server kemudian dapat memberikan dua jenis respon, yaitu:


  

`o` 304 Not Modified, jika file tidak mengalami perubahan sejak terakhir diakses


  

`o` 200 OK, jika file telah diperbarui sehingga server mengirimkan ulang data tersebut


Mekanisme ini digunakan untuk:


  - Mengurangi penggunaan bandwidth karena data tidak selalu dikirim ulang


  - Mempercepat waktu akses dengan memanfaatkan cache yang tersimpan di sisi client


**3. Pengiriman Dokumen Berukuran Besar**


Di sini kita menguji bagaimana protokol menangani file yang kapasitasnya melebihi batas satu paket
pengiriman standar.


  - **Inti Percobaan:** Mengamati peran protokol TCP di balik HTTP.


  - **Analisis Wireshark:** Karena ukuran file yang besar, server tidak bisa mengirimkannya
sekaligus. Di Wireshark, muncul keterangan _"TCP segment of a reassembled PDU"_ . Artinya,
dokumen tersebut dipotong menjadi beberapa bagian kecil oleh protokol TCP, lalu disusun
kembali secara utuh saat tiba di browser.


Pada percobaan pengambilan file berukuran besar, ditemukan bahwa:


  - Pada percobaan pengambilan file dengan ukuran besar, dapat diamati bahwa HTTP response
tidak dikirimkan dalam satu paket saja. Data yang dikirim oleh server dipecah menjadi
beberapa bagian dalam bentuk segmen TCP.


Di Wireshark ditandai dengan:


  - “TCP segment of a reassembled PDU”, yang menunjukkan bahwa data asli telah dibagi
menjadi beberapa segmen dan kemudian disusun kembali (reassembly).


Hal ini menunjukkan bahwa:


  - Protokol HTTP berjalan di atas protokol TCP


  - TCP akan membagi data besar menjadi beberapa segmen agar dapat dikirim melalui jaringan


**4. Halaman Web dengan Objek Tambahan (Embedded Objects)**


Halaman web modern biasanya tidak hanya berisi teks, tapi juga gambar atau ikon. Percobaan ini
melihat proses pengunduhan elemen-elemen tersebut.


  - **Inti Percobaan:** Mengamati banyaknya permintaan ( _request_ ) untuk satu alamat URL.


  - **Analisis Wireshark:** Ternyata satu klik ke sebuah URL bisa memicu banyak permintaan GET.
Hal ini terjadi karena file HTML utama hanya berisi "kerangka" atau instruksi. Begitu browser
membaca ada perintah menampilkan gambar, ia otomatis mengirim permintaan tambahan
secara terpisah untuk mengambil file gambar tersebut hingga halaman tampil sempurna.


Hasil pengamatan menunjukkan:


  - Berdasarkan hasil pengamatan, terdapat lebih dari satu HTTP GET request yang dikirimkan
oleh browser. Hal ini terjadi karena selain mengambil file HTML utama, browser juga
mengirimkan request tambahan untuk setiap objek yang terdapat pada halaman tersebut,
seperti gambar.


Kondisi ini terjadi karena:


  - File HTML hanya berisi referensi atau tautan ke objek lain


  - Browser perlu mengambil setiap objek tersebut secara terpisah melalui request HTTP
tambahan


Oleh karena itu, satu halaman web dapat menghasilkan banyak HTTP request untuk memuat seluruh
konten secara lengkap.


**5. Autentikasi HTTP**


Terakhir, kita menguji bagaimana HTTP menangani akses halaman yang diproteksi kata sandi.


  - **Inti Percobaan:** Mengevaluasi tingkat keamanan pada jalur HTTP standar.


  - **Analisis Wireshark:** Data _username_ dan _password_ memang tidak terlihat secara langsung
karena menggunakan format Base64. Namun, perlu diingat bahwa Base64 hanyalah metode
pengkodean biasa, bukan enkripsi rahasia. Siapa pun yang bisa menyadap paket data
tersebut bisa dengan mudah mengubahnya kembali ke teks asli.


  - **Kesimpulan Keamanan:** Penggunaan HTTP murni sangat berisiko untuk data sensitif. Inilah
alasan mengapa penggunaan HTTPS (yang sudah terenkripsi) menjadi kewajiban di internet
saat ini.


Hasil Analisis:


Berdasarkan hasil pengamatan, data username dan password yang dikirimkan dalam proses
autentikasi HTTP dikodekan menggunakan metode Base64.


Namun, perlu diperhatikan bahwa encoding Base64:


  - Bukan merupakan bentuk enkripsi


  - Dapat dengan mudah didekode kembali ke bentuk aslinya


Oleh karena itu, dapat disimpulkan bahwa penggunaan HTTP tanpa tambahan keamanan seperti
HTTPS tidak aman untuk pertukaran data yang bersifat sensitif, karena informasi penting masih dapat
dengan mudah diakses oleh pihak yang tidak berwenang.


**Kesimpulan**


**Secara garis besar, praktikum ini memperjelas bahwa HTTP adalah protokol yang berbasis**
**permintaan dan tanggapan (** _**request-response**_ **). Mulai dari pengambilan data sederhana, sistem**
_**cache**_ **untuk kecepatan, hingga pembagian data besar lewat segmen TCP. Namun, dari sisi privasi,**
**HTTP memiliki kelemahan besar pada sistem autentikasinya yang mudah dibaca, sehingga proteksi**
**tambahan seperti SSL/TLS pada HTTPS sangat diperlukan untuk menjaga keamanan data**
**pengguna.**


