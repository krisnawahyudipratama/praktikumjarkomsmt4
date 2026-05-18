#### Nama :KRISNA WAHYUDI PRATAMA
#### NIM : 103072400048
#### Kelas : IF-04-04
# Program Socket dengan TCP
# Client
<img src="../assets/week7/7.png">

1. Inisialisasi TCP Socket

SOCK_STREAM: Indikator penggunaan protokol TCP yang bersifat connection-oriented (membutuhkan handshake di awal), berbeda dengan UDP.

clientSocket.connect((serverName, serverPort)): Baris krusial untuk membangun koneksi stabil ke server dengan memicu proses TCP Three-Way Handshake sebelum data dikirim.

---

2. Pengiriman Data yang Lebih Simpel

-clientSocket.send(sentence.encode()): Menggunakan fungsi .send(), bukan .sendto().

-Alasan Tanpa Alamat: Karena koneksi TCP sudah terjalin sejak awal, program sudah mengetahui tujuan pengiriman data secara otomatis tanpa perlu menuliskan kembali alamat IP dan port server.
---

3. Penerimaan Data

- clientSocket.recv(2048): Sama seperti pengiriman, fungsi terima datanya pun lebih sederhana. Kita tidak perlu menangkap serverAddress lagi karena dalam satu pipe (pipa) koneksi TCP ini, pengirimnya sudah pasti server yang kita connect tadi.

# Server

<img src="../assets/week7/8.png">

1. Inisialisasi dan Mendengarkan (Listen)

- SOCK_STREAM: Masih konsisten, ini menandakan penggunaan protokol TCP.

- serverSocket.listen(5): Ini bagian baru. Fungsi ini mengubah socket menjadi "pasif". Angka 5 adalah ukuran antrean (backlog). Artinya, server bisa menampung hingga 5 calon client yang mengantre untuk dilayani sebelum server mulai menolak koneksi baru.

---

2. Proses Jabat Tangan (Accept)

- connectionSocket, addr = serverSocket.accept(): Baris ini sangat sakral di TCP.

- - Saat ada client melakukan .connect(), baris ini akan "terbangun" dan menciptakan socket baru khusus untuk client tersebut (connectionSocket).

- - Penting: serverSocket tetap terjaga di pintu depan untuk menunggu tamu lain, sedangkan connectionSocket adalah jalur pribadi untuk mengobrol dengan tamu yang baru masuk.

---

3. Komunikasi Lewat Jalur Pribadi

- connectionSocket.recv(2048): Perhatikan bahwa server menerima data menggunakan connectionSocket, bukan serverSocket. Karena koneksi sudah terjalin secara eksklusif, server tidak perlu memanggil recvfrom untuk tahu siapa pengirimnya.

- connectionSocket.send(...): Begitu juga saat membalas. Server langsung mengirim ke jalur pribadi tersebut. Data otomatis sampai ke client yang tepat.

---

4. Menutup Jalur Pribadi

- connectionSocket.close(): Setelah satu transaksi selesai (terima, ubah jadi kapital, kirim balik), jalur pribadi ini ditutup. Namun, karena ini berada di dalam while True, server akan langsung naik lagi ke atas untuk menunggu accept() berikutnya.

# Output

<img src="../assets/week7/9.png">
