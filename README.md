# Progres 1: Inisialisasi Arsitektur Modular dan Routing
Pengembangan dimulai dengan menetapkan fondasi aplikasi menggunakan konsep Modular. Alih-alih menyatukan semua kode dalam satu file, project ini dipisahkan 
menjadi bagian-bagian kecil agar lebih mudah dikelola. Langkah krusial di tahap ini adalah pembuatan file .htaccess dan routes.php. 
Melalui konfigurasi ini, kita berhasil mengimplementasikan Routing App, di mana setiap permintaan `URL (seperti /login atau /dashboard)` 
diarahkan secara bersih tanpa memperlihatkan ekstensi `file .php. File index.`php bertugas sebagai pintu utama (Front Controller) yang 
memanggil komponen layout seperti header dan footer 
secara otomatis untuk menjaga konsistensi tampilan.

# Progres 2: Implementasi OOP pada Model Autentikasi
Setelah struktur dasar terbentuk, progres berlanjut ke penerapan Object-Oriented Programming (OOP). Kita membuat folder models untuk memisahkan 
logika data dari antarmuka pengguna. File pertama yang dibuat adalah `User.php`, yang berisi Class User. Di dalam class ini, fungsi login dikemas dalam sebuah method yang aman. 
Penggunaan OOP di sini memastikan bahwa proses autentikasi terlindungi dari serangan SQL Injection karena input pengguna disanitasi sebelum diproses. 
Pada tahap ini, sistem login multi-role `(Admin dan User)` juga diaktifkan menggunakan Session PHP.

# Progres 3: Pengembangan Model Barang dan Fitur CRUD
Progres ketiga adalah membangun inti dari aplikasi, yaitu manajemen barang. Kita membuat class Barang.php yang merangkum semua fungsi database `(Create, Read, Update, Delete)`. 
Dengan pendekatan OOP, file tampilan seperti tambah.php dan `edit.php` tidak lagi berisi query SQL mentah, melainkan hanya memanggil method dari objek Barang. Hal ini membuat
kode menjadi lebih ringkas dan profesional. Di tahap ini, fitur keamanan tambahan diterapkan, di mana hanya pengguna dengan role Admin yang diberikan izin untuk mengakses 
fungsi tambah, edit, dan hapus data.

# Progres 4: Optimasi Dashboard dengan Search dan Pagination
Setelah fitur dasar CRUD berjalan, fokus beralih pada pengalaman pengguna `(User Experience)`. Kita menambahkan fitur Filter Pencarian dan Pagination 
pada halaman Dashboard. Secara teknis, logika ini dikelola di dalam model Barang menggunakan perintah SQL LIMIT dan OFFSET. Narasi kodenya dirancang 
agar pencarian dan perpindahan halaman dapat bekerja secara sinkron; artinya, pengguna tetap bisa mencari barang meskipun sedang berada di halaman 
kedua atau ketiga. Hal ini memastikan performa aplikasi tetap ringan meskipun data barang berjumlah sangat banyak.

# Progres 5: Finalisasi Desain Responsive dan Testing
Tahap akhir adalah memastikan aplikasi terlihat profesional di semua perangkat. Dengan mengintegrasikan Bootstrap 5, seluruh komponen mulai dari navbar, form, hingga 
tabel dibuat menjadi Responsive. Kita melakukan pengujian dengan mengubah ukuran layar browser untuk memastikan elemen aplikasi menyesuaikan diri secara otomatis (mobile-first). 
Terakhir, seluruh alur aplikasi diuji kembali—mulai dari proses login, pengelolaan data barang oleh Admin, hingga pembatasan akses untuk User biasa—untuk memastikan tidak ada 
bug dan semua fungsi berjalan sesuai rencana.

## Tampilan Login
<img width="1920" height="1080" alt="Screenshot (179)" src="https://github.com/user-attachments/assets/9d2266ba-aab7-4290-882c-beb63e46c80b" />


## Tampilan Dasboard (Admin)
<img width="1920" height="1080" alt="Screenshot (180)" src="https://github.com/user-attachments/assets/ea4f612a-6ae4-4630-8f97-2ed369b335bd" />

## Tampilan Menambahkan Barang
<img width="1920" height="1080" alt="Screenshot (182)" src="https://github.com/user-attachments/assets/e36e4ce0-8fb3-4f27-8851-be35e44d7c49" />



