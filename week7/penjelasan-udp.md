#### Nama :KRISNA WAHYUDI PRATAMA
#### NIM : 103072400048
#### Kelas : IF-04-04
# Program Socket dengan UDP
# Client
1. Import dan Inisialisasi

<img src="../assets/week7/1.png">

Tahap inisialisasi jaringan ini dimulai dengan mengimpor modul socket melalui from socket import *. Alamat dan port tujuan diatur pada komputer lokal (serverName = "localhost") dengan nomor pintu serverPort = 12000. Terakhir, perintah clientSocket = socket(AF_INET, SOCK_DGRAM) digunakan untuk membuat socket berbasis IPv4 (AF_INET) dengan protokol UDP (SOCK_DGRAM) yang mengirim data secara connectionless tanpa perlu jabat tangan di awal.
---

2. Perulangan Utama dan Pengiriman Pesan

<img src="../assets/week7/2.png">

Bagian logika interaksi ini memanfaatkan perulangan while running agar pengguna dapat terus memasukkan input teks melalui message = input("> "). Jika pengguna mengetik "exit", program otomatis memicu logika keluar untuk menghentikan perulangan. Sebelum data dikirim menggunakan fungsi sendto(...)—yang wajib menyertakan alamat tujuan di setiap paket karena sifat UDP yang connectionless—teks tersebut harus dikonversi ke format bytes terlebih dahulu menggunakan perintah message.encode().

---

3. Penerimaan Balasan dari Server

<img src="../assets/week7/3.png">

Setelah mengirim pesan, client menunggu jawaban kembali dari server.

- clientSocket.recvfrom(2048): Fungsi ini membuat program "menunggu" (blocking) sampai ada data yang masuk.

- - 2048 adalah ukuran buffer, yaitu kapasitas maksimal data yang bisa diterima dalam satu waktu.

- - Fungsi ini mengembalikan dua hal: isi pesan (modifiedMessage) dan alamat pengirimnya (serverAddress).

- modifiedMessage.decode(): Kebalikan dari encode. Data byte yang diterima dari server diubah kembali menjadi teks string agar bisa dibaca manusia di layar monitor.

# Server

1. Menghubungkan (Bind)

<img src="../assets/week7/4.png">

Bagian bind adalah proses mengalokasikan port spesifik untuk program ini.

- serverSocket.bind(('', serverPort)):

-  - Tanda '' (string kosong) berarti server akan mendengarkan koneksi dari semua alamat IP yang tersedia di komputer tersebut (baik itu IP lokal maupun IP publik).

- - serverPort (12000) adalah pintu masuknya. Jika Client mengirim ke port 12000, maka kode inilah yang akan menangkap pesannya.

---

2. Perulangan Utama (Logika Pengolahan Pesan)

<img src="../assets/week7/5.png">

Ini adalah "jantung" dari server yang membuatnya terus aktif menunggu kiriman data.

- serverSocket.recvfrom(2048): Server berhenti di baris ini (standby) sampai ada Client yang mengirimkan data. Begitu data sampai, ia menangkap pesannya (message) dan mencatat siapa pengirimnya (clientAddress).

- - .decode() dan .upper():

- - - Pesan yang masuk didekode dari bytes ke teks.

- - - decodedMessage.upper() adalah logika manipulasi teks. Di sini, server diperintahkan untuk mengubah semua huruf menjadi HURUF KAPITAL.

- Logika "Exit": Jika client mengirim kata "exit", server akan mencetak pesan pemberhentian dan mengubah running = False untuk mematikan dirinya sendiri.

- serverSocket.sendto(...): Setelah teks diubah menjadi kapital dan di-encode kembali ke bytes, server mengirimkannya balik ke clientAddress.

- - Inilah alasan mengapa UDP disebut connectionless; server tahu ke mana harus membalas hanya karena ia baru saja menerima informasi clientAddress dari paket yang datang.

# Output

<img src="../assets/week7/6.png">