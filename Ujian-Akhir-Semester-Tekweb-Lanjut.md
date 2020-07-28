**Membuat Front End (Angular)**

Untuk dapat membuat Front End ( Angular) dapat dilakukan dengan langkah-langkah sebgai berikut :

1. Membuat project terlebih dahulu dan diberi nama UAS Tekweb Lanjut seperti berikut ;
   Selanjutnya buat compononent login dan aplikasi dengan menggunakan perintah ng g c login dan ng g c aplikasi seperti bertikut ;
2. Setelah itu install material design dengan 
   Menggunakan perintah ng add @angular/material seperti berikut ;
   Buatlah folder dengan nama Material di app, dan namai file tersebut dengan material.ts isikan code seperti berikut ;
   Buka file app.module.ts dan tambahkan module design seperti berikut ;
3. Kemudian jika sudah kita diatur routing uka file app-routing.module.ts dan import component login dan aplikasi seperti berikut ;
4. Lalu memuat halaman UI
   
**Bagian Login**

  langkah-langkah yang digunakan untuk membuat bagian login sebagai berikut ;
  * Bukalah file app.component.html dan isikan code seperti berikut;
  * Selanjutnya buka file login.component.html dan isikan code seperti berikut;
  * Lalu buka file login.component.css dan isikan code seperti berikut ;
  * Kemudian lanjut kita buka file login.component.ts dan isikan code seperti berikut ;
 
Sehingga tampilannya akan muncul seperti berikut ;

**Bagian Aplikasi**

  * Buka file aplikasi.component.html dan isikan code seperti berikut ;
  * Lalu tambahkan css pada file aplikasi.component.css seperti berikut ;
    Sehingga tampilannya akan muncul sebagai berikut ;

5. Berikutnya memuat dialog untuk menambahkan data 
   untuk dapat memuat dialog untuk menambahkan data dapat dilakukan langkah-langkah sebagai berikut;
   * Membuat component baru di cmd dengan menuliskan perintah ng g c tambah-pengunjung sebagai berikut ;
   * Kemudian buka file tambah-pengunjung.component.html dan isikan code seperti berikut ;
   * Lalu buka app.module.ts dan tambahkan entryComponents seperti berikut ;
   * Setelah itu buka file aplikasi.component.ts dan tambahkan beberapa code seperti berikut ;
     Sehingga hasil tampilannya akan menjadi sebagai berikut ;

**Membuat Back End**

1. Siapkan terlebih dahulu databasenya. Namai database tamu dan membuat tabel dengan nama aplikasi dan isikan seperti berikut ;
2. Jika sudah download CodeIgniter, maka ekstrak dan nama folder tersebut dengan nama restapi seperti berikut ;
3. Lalu kita atur terlebih dahulu koneksi ke databasenya, pada file app/config/database.php. Pada database sesuaikan dengan nama database yang kalian 
   buat masing-masing seperti berikut ;
4. Selanjutnya rename file env menjadi .env dan ubah pada bagian production menjadi development agar mengetahui error di bagian mana seperti berikut ;
5. Kemudian buat file model dengan nama aplikasiModel.php pada folder app/Models seperti di bawah ini sesuaikan dengan isi tabel masing-masing seperti 
   berikut ;
6. Lalu kita membuat file Controller dengan nama file aplikasi.php seperti berikut ;
7. Jika sudah kita mengkonfigurasi Routes.php menjadi seperti berikut ;
8. Berikutnya jika sudah kita lakukan testing melalui POSTMAN 
   * Bagian ini menampilkan seluruh isi database dengan menggunakan GET seperti berikut ;
   * Lalu bagian ini menampilkan data dari database sesuai id yang dipilih dengan method GET menunjuk pada id seperti berikut ;
   * selanjutnya untuk bagian ini menampilkan data setelah di tambah dengan method POST sebagai berikut ;
   * Bagian ini menampilkan data setelah di update dengan method PUT sebagai berikut ;
   Lalu setelah itu cek dalam database seperti berikut ;
   * Bagian ini menampilkan data setelah di hapus dengan method DELETE
   Lalu setelah itu cek dalam database seperti berikut ;
**Menghubungkan angular dan CodeIgniter**

1. Pastikan folder restapi di dalam xampp/htdcos seperti berikut ;
2. Buka app.module.ts dan tambahkan beberapa code seperti berikut ;
3. Lalu buat api service di angular dengan perintah ng g service api seperti berikut ;
4. Jika sudah maka isikan code seperti di bawah ini pada file api.service.ts sebagai berikut ;
5. Bukalah aplikasi.component.ts dan tambahkan beberapa code sebagai berikut ;

**Menampilkan data ke user interface**

Untuk dapat menampilkan data ke user interface dapat dilakukan langkah sebagai berikut ;
   * Bukalah file aplikasi.component.html dan ubah code menjadi seperti berikut ;

**Membuat fungsi insert data**

  * Bukalah file api.service.ts dan buat fungsi simpan() sebagai berikut ;
  * Selanjutnya tambahkan code di tambah-pengunjung.component.ts sebagai berikut ;
  * Kemudian jika sudah tambahkan code dalam tambah-pengunjung.component.html sebagai berikut ;
  
**Membuat fungsi edit data**

  * Bukalah kembali api.service.ts dan tambahkan fungsi ubah sebagai berikut ;
  * Kemudian tambahkan fungsi edit dalam file aplikasi.component.ts sebagai berikut ;
  * Tambahkan trigger click di aplikasi.component.html sebagai berikut ;
  * Selanjutnya buka tambah-pengunjung.component.ts sebagai berikut ;

**Membuat fungsi hapus data**

  * Bukalah kembali api.service.ts dan tambahkan fungsi hapus sebagai berikut ;
  * Tambahkan fungsi hapus dalam file aplikasi.component.ts sebagai berikut ;
  * Berikutnya tambahkan trigger click di aplikasi.component.html sebagai berikut ;
  
TERIMAKASIH:)




   



 

