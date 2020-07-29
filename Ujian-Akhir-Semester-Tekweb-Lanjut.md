**Membuat Front End (Angular)**

Untuk dapat membuat Front End ( Angular) dapat dilakukan dengan langkah-langkah sebgai berikut :

1. Membuat project terlebih dahulu dan diberi nama UAS Tekweb Lanjut seperti berikut ;
   Selanjutnya buat compononent login dan aplikasi dengan menggunakan perintah ng g c login dan ng g c aplikasi seperti bertikut ;
2. Setelah itu install material design dengan 
   Menggunakan perintah ng add @angular/material seperti berikut ;
   Buatlah folder dengan nama Material di app, dan namai file tersebut dengan material.ts isikan code seperti berikut ;

   <img width="813" alt="17" src="https://user-images.githubusercontent.com/62317603/88752674-b6252f80-d184-11ea-92d8-59207abb935e.PNG">

   Buka file app.module.ts dan tambahkan module design seperti berikut ;
   
  <img width="851" alt="9" src="https://user-images.githubusercontent.com/62317603/88752956-4794a180-d185-11ea-99dc-07a624e6e85f.PNG">

3. Kemudian jika sudah kita diatur routing uka file app-routing.module.ts dan import component login dan aplikasi seperti berikut ;
4. Lalu memuat halaman UI
   
**Bagian Login**

  langkah-langkah yang digunakan untuk membuat bagian login sebagai berikut ;
  * Bukalah file app.component.html dan isikan code seperti berikut;

    <img width="588" alt="1" src="https://user-images.githubusercontent.com/62317603/88753781-58dead80-d187-11ea-9671-2ecdd81de1d6.PNG">

  * Selanjutnya buka file login.component.html dan isikan code seperti berikut;
  
    
    <img width="836" alt="2" src="https://user-images.githubusercontent.com/62317603/88753840-80357a80-d187-11ea-98d1-d21151b9eedc.PNG">

  * Lalu buka file login.component.css dan isikan code seperti berikut ;

    <img width="732" alt="3" src="https://user-images.githubusercontent.com/62317603/88753918-ab1fce80-d187-11ea-82c6-679425fa1b6a.PNG">

  * Kemudian lanjut kita buka file login.component.ts dan isikan code seperti berikut ;

    <img width="852" alt="4" src="https://user-images.githubusercontent.com/62317603/88754020-d60a2280-d187-11ea-955a-50075d336a92.PNG">    
 
Sehingga tampilannya akan muncul seperti berikut ;

**Bagian Aplikasi**

  * Buka file aplikasi.component.html dan isikan code seperti berikut ;
    
    <img width="904" alt="5" src="https://user-images.githubusercontent.com/62317603/88754028-daced680-d187-11ea-825f-1ca47b9c871f.PNG">

  * Lalu tambahkan css pada file aplikasi.component.css seperti berikut ;
    Sehingga tampilannya akan muncul sebagai berikut ;

    <img width="867" alt="7" src="https://user-images.githubusercontent.com/62317603/88754247-68122b00-d188-11ea-95cc-d760fef15ee5.PNG">


5. Berikutnya memuat dialog untuk menambahkan data 
   untuk dapat memuat dialog untuk menambahkan data dapat dilakukan langkah-langkah sebagai berikut;
   * Membuat component baru di cmd dengan menuliskan perintah ng g c tambah-pengunjung sebagai berikut ;
  
     
   * Kemudian buka file tambah-pengunjung.component.html dan isikan code seperti berikut ;

     <img width="878" alt="8" src="https://user-images.githubusercontent.com/62317603/88754288-7eb88200-d188-11ea-95cd-ec0730688029.PNG">

   * Lalu buka app.module.ts dan tambahkan entryComponents seperti berikut ;

     <img width="851" alt="9" src="https://user-images.githubusercontent.com/62317603/88754464-e79ffa00-d188-11ea-8ee8-991e3e951696.PNG">

   * Setelah itu buka file aplikasi.component.ts dan tambahkan beberapa code seperti berikut ;
     Sehingga hasil tampilannya akan menjadi sebagai berikut ;

**Membuat Back End**

1. Siapkan terlebih dahulu databasenya. Namai database tamu dan membuat tabel dengan nama aplikasi dan isikan seperti berikut ;

2. Jika sudah download CodeIgniter, maka ekstrak dan nama folder tersebut dengan nama restapi seperti berikut ;

   <img width="715" alt="6" src="https://user-images.githubusercontent.com/62317603/88754527-1ae28900-d189-11ea-8a5b-541c8f59ec95.PNG">
  
3. Lalu kita atur terlebih dahulu koneksi ke databasenya, pada file app/config/database.php. Pada database sesuaikan dengan nama database yang kalian 
   buat masing-masing seperti berikut ;

   <img width="717" alt="11" src="https://user-images.githubusercontent.com/62317603/88754640-685ef600-d189-11ea-82e3-a939cbe48e1b.PNG">

4. Selanjutnya rename file env menjadi .env dan ubah pada bagian production menjadi development agar mengetahui error di bagian mana seperti berikut ;

   <img width="775" alt="12" src="https://user-images.githubusercontent.com/62317603/88754699-8debff80-d189-11ea-90d2-d6280065a87d.PNG">

5. Kemudian buat file model dengan nama aplikasiModel.php pada folder app/Models seperti di bawah ini sesuaikan dengan isi tabel masing-masing seperti 
   berikut ;
  
   <img width="739" alt="13" src="https://user-images.githubusercontent.com/62317603/88754758-baa01700-d189-11ea-9b74-1b99d87a0254.PNG">


6. Lalu kita membuat file Controller dengan nama file aplikasi.php seperti berikut ;

   <img width="725" alt="14 b" src="https://user-images.githubusercontent.com/62317603/88754828-ea4f1f00-d189-11ea-84b8-30fd832923ef.PNG">
   <img width="733" alt="14 d" src="https://user-images.githubusercontent.com/62317603/88754836-f0dd9680-d189-11ea-8db5-f4fc5bad53aa.PNG">
7. Jika sudah kita mengkonfigurasi Routes.php menjadi seperti berikut ;

   <img width="825" alt="15" src="https://user-images.githubusercontent.com/62317603/88755080-7b25fa80-d18a-11ea-8ece-5c254da388b3.PNG">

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

   <img width="715" alt="6" src="https://user-images.githubusercontent.com/62317603/88755189-c17b5980-d18a-11ea-967d-9de5da258387.PNG">

2. Buka app.module.ts dan tambahkan beberapa code seperti berikut ; 
 
   <img width="746" alt="16" src="https://user-images.githubusercontent.com/62317603/88755247-e4a60900-d18a-11ea-89e6-84fba61abab9.PNG">

3. Lalu buat api service di angular dengan perintah ng g service api seperti berikut ;
4. Jika sudah maka isikan code seperti di bawah ini pada file api.service.ts sebagai berikut ;

   <img width="814" alt="18" src="https://user-images.githubusercontent.com/62317603/88755307-11f2b700-d18b-11ea-922a-3fd2861d8c28.PNG">

5. Bukalah aplikasi.component.ts dan tambahkan beberapa code sebagai berikut ;
 
   <img width="865" alt="19" src="https://user-images.githubusercontent.com/62317603/88755427-57af7f80-d18b-11ea-80a8-4bce8a7e83a4.PNG">

**Menampilkan data ke user interface**

Untuk dapat menampilkan data ke user interface dapat dilakukan langkah sebagai berikut ;
   * Bukalah file aplikasi.component.html dan ubah code menjadi seperti berikut ;

     <img width="948" alt="20" src="https://user-images.githubusercontent.com/62317603/88755476-7746a800-d18b-11ea-93c3-b77a18fa9250.PNG">

**Membuat fungsi insert data**

  * Bukalah file api.service.ts dan buat fungsi simpan() sebagai berikut ;


  * Selanjutnya tambahkan code di tambah-pengunjung.component.ts sebagai berikut ;


  * Kemudian jika sudah tambahkan
    <img width="756" alt="24" src="https://user-images.githubusercontent.com/62317603/88761185-d4952600-d198-11ea-826e-1ed8d7a31ae1.PNG">code dalam tambah-pengunjung.component.html sebagai berikut ;
  
**Membuat fungsi edit data**   

  * Bukalah kembali api.service.ts dan tambahkan fungsi ubah sebagai berikut ;

   <img width="753" alt="21" src="https://user-images.githubusercontent.com/62317603/88761010-77997000-d198-11ea-9ca8-bd350bdcca76.PNG">

  * Kemudian tambahkan fungsi edit dalam file aplikasi.component.ts sebagai berikut ;

    <img width="756" alt="24" src="https://user-images.githubusercontent.com/62317603/88761185-d4952600-d198-11ea-826e-1ed8d7a31ae1.PNG">

  * Tambahkan trigger click di aplikasi.component.html sebagai berikut ;
    
    <img width="852" alt="23" src="https://user-images.githubusercontent.com/62317603/88761244-f0003100-d198-11ea-91b6-6339c35484b4.PNG">

  * Selanjutnya buka tambah-pengunjung.component.ts sebagai berikut ;

    <img width="852" alt="23" src="https://user-images.githubusercontent.com/62317603/88761244-f0003100-d198-11ea-91b6-6339c35484b4.PNG">


**Membuat fungsi hapus data**

  * Bukalah kembali api.service.ts dan tambahkan fungsi hapus sebagai berikut ;
    
    <img width="733" alt="27" src="https://user-images.githubusercontent.com/62317603/88761742-ed520b80-d199-11ea-8648-f76667b0e00d.PNG">

  * Tambahkan fungsi hapus dalam file aplikasi.component.ts sebagai berikut ;

    <img width="708" alt="28" src="https://user-images.githubusercontent.com/62317603/88761748-f04cfc00-d199-11ea-95ef-403ae93977c6.PNG">

  * Berikutnya tambahkan trigger click di aplikasi.component.html sebagai berikut ;

    <img width="915" alt="29" src="https://user-images.githubusercontent.com/62317603/88761754-f511b000-d199-11ea-87d7-26e82e382f28.PNG">


maaf pak sebelumnya jika kerja saya kurang memuaskan saya udah mentok sampe sini maaf jika banyak yang kuatang. mungkin diluar pembelajaran saya bakal berusaha lagi.
TERIMAKASIH:)




   



 

