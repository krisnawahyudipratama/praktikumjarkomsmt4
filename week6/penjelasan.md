#### Nama :KRISNA WAHYUDI PRATAMA

#### NIM : 103072400048

#### Kelas : IF-04-04

# Pertanyaan

1. Berapa nomor urut segmen TCP SYN yang digunakan untuk memulai sambungan TCP antara
   komputer klien dan gaia.cs.umass.edu? Apa yang dimiliki segmen tersebut sehingga
   teridentifikasi sebagai segmen SYN?
2. Berapa nomor urut segmen SYNACK yang dikirim oleh gaia.cs.umass.edu ke komputer klien
   sebagai balasan dari SYN? Berapa nilai dari field Acknowledgement pada segmen SYNACK?
   Bagaimana gaia.cs.umass.edu menentukan nilai tersebut? Apa yang dimiliki oleh segmen  
   sehingga teridentifikasi sebagai segmen SYNACK?
3. Berapa nomor urut segmen TCP yang berisi perintah HTTP POST? Perhatikan bahwa untuk
   menemukan perintah POST, Anda harus menelusuri content field milik paket di bagian
   bawah jendela Wireshark, kemudian cari segmen yang berisi "POST" di bagian field DATA
   nya.
4. Anggap segmen TCP yang berisi HTTP POST sebagai segmen pertama dalam koneksi TCP.
   Berapa nomor urut dari enam segmen pertama dalam TCP (termasuk segmen yang berisi
   HTTP POST)? Pada jam berapa setiap segmen dikirim? Kapan ACK untuk setiap segmen
   diterima? Dengan adanya perbedaan antara kapan setiap segmen TCP dikirim dan kapan
   acknowledgement-nya diterima, berapakah nilai RTT untuk keenam segmen tersebut?
   Berapa nilai EstimatedRTT setelah penerimaan setiap ACK? (Catatan: Wireshark memiliki
   fitur yang memungkinkan Anda untuk memplot RTT untuk setiap segmen TCP yang dikirim.
   Pilih segmen TCP yang dikirim dari klien ke server gaia.cs.umass.edu pada jendela "daftar
   35
   JARINGAN KOMPUTER
   paket yang ditangkap". Kemudian pilih: Statistics->TCP Stream Graph- >Round Trip Time
   Graph).
5. Berapa panjang setiap enam segmen TCP pertama?
6. Berapa jumlah minimum ruang buffer tersedia yang disarankan kepada penerima dan
   diterima untuk seluruh trace? Apakah kurangnya ruang buffer penerima pernah
   menghambat pengiriman?
7. Apakah ada segmen yang ditransmisikan ulang dalam file trace? Apa yang anda periksa (di
   dalam file trace) untuk menjawab pertanyaan ini?
8. Berapa banyak data yang biasanya diakui oleh penerima dalam ACK? Dapatkah anda
   mengidentifikasi kasus-kasus di mana penerima melakukan ACK untuk setiap segmen yang
   diterima?
9. Berapa throughput (byte yang ditransfer per satuan waktu) untuk sambungan TCP?
   Jelaskan bagaimana Anda menghitung nilai ini.

# Jawaban :

1.  <img src="../assets/week6/2.png">
    Segmen teridentifikasi sebagai SYN karena pada detail header TCP, bendera (Flags) menunjukkan bit SYN bernilai 1 dan ACK bernilai 0.

---

2.  <img src="../assets/week6/3.png">
    Server gaia.cs.umass.edu mengirim segmen SYNACK dengan Sequence Number 0 dan Acknowledgement Number 1 (hasil dari nomor urut SYN client $0 + 1$). Segmen ini valid sebagai SYNACK karena detail bendera (Flags) pada header TCP menunjukkan bit SYN dan ACK aktif (bernilai 1).

---

3.  <img src="../assets/week6/5.png">
    Segmen TCP yang berisi perintah HTTP POST memiliki nomor urut 1. Perintah ini ditemukan dengan memeriksa kolom konten (field DATA) di bagian bawah jendela Wireshark untuk mencari kata "POST".

---

4.  <img src="../assets/week6/6.png">
    Segmen HTTP POST pertama (Frame 4, nomor urut 57273) dikirim pada detik 1.666151, dengan ACK yang diterima 0,02648 detik kemudian (detik 1.692631). Lima segmen berikutnya dikirim secara berurutan dengan nomor urut yang bertambah sesuai panjang data. Grafik menunjukkan nilai SampleRTT untuk enam segmen awal ini berfluktuasi antara 26 ms hingga 195 ms. Dari fluktuasi tersebut, nilai EstimatedRTT dihitung mulai dari 0,02648 detik dan meningkat seiring bertambahnya beban trafik untuk memperhalus estimasi waktu tunggu transmisi.



5.  <img src="../assets/week6/7.png">
    Panjang Segmen TCP

- Segmen Pertama (Frame 4): Memiliki panjang sebesar 565 bytes.

- Segmen Kedua (Frame 5): Memiliki panjang sebesar 1460 bytes.

- Segmen Ketiga (Frame 7): Memiliki panjang sebesar 1460 bytes.

- Segmen Keempat (Frame 8): Memiliki panjang sebesar 1460 bytes.

- Segmen Kelima (Frame 10): Memiliki panjang sebesar 1460 bytes.

- Segmen Keenam (Frame 11): Memiliki panjang sebesar 1460 bytes.

---

6.  <img src="../assets/week6/8.png">
    Nilai window size menunjukkan kapasitas buffer penerima yaitu 5840 bytes. Dalam trace ini, tidak terlihat adanya indikasi bahwa kurangnya ruang buffer penerima menghambat pengiriman, karena tidak ada segmen yang ditransmisikan ulang atau adanya penurunan throughput yang signifikan.

---

7.  <img src="../assets/week6/9.png">
    Dalam file trace ini, tidak terlihat adanya segmen yang ditransmisikan ulang.

---

8.  <img src="../assets/week6/12.png">
   Trace ini menunjukkan bahwa sebagian besar ACK dikirim untuk mengakui akumulasi data dalam jumlah besar sekaligus (sekitar 1460 bytes). Namun pada segmen awal yang berukuran lebih kecil (seperti segmen pertama sebesar 565 bytes), penerima mengirim ACK secara individu untuk setiap segmen. Pola ini terlihat dari Acknowledgement Number yang nilainya meningkat secara bertahap sesuai dengan jumlah data yang berhasil diterima.
---

9.  <img src="../assets/week6/11.png">
    Untuk menghitung throughput, kita dapat menggunakan rumus:
    Throughput = Total Data Transferred / Total Time

# Congestion Control pada TCP

1.  <img src="../assets/week6/13.png">
