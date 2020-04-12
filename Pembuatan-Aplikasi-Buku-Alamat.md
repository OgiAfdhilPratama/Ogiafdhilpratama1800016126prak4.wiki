# Langkah-Langkah Pembuatan Aplikasi Buku Alamat

1.BUAT FOLDER bukuu-alamat via cmd/terminal **_ng new bukuu-alamat_** jika sudah tunggu selesai
<img width="960" alt="0" src="https://user-images.githubusercontent.com/62319376/79059412-e1524480-7ca3-11ea-91f4-52bfd95fef83.png">
<img width="960" alt="1" src="https://user-images.githubusercontent.com/62319376/79059478-b6b4bb80-7ca4-11ea-86f1-742ce3dda9db.png">

2.selanjutnya adalah ketik **_cd bukuu-alamat_** kemudian ketik **_ng serve_** untuk memanggil localhost:4200 pada cmd
<img width="960" alt="3" src="https://user-images.githubusercontent.com/62319376/79059519-3fcbf280-7ca5-11ea-8e9b-9452ce0a7b54.png">

3.setelah itu kita pasangkan template nya dengan perintah **_ng add @angular/material_** 
<img width="960" alt="6" src="https://user-images.githubusercontent.com/62319376/79059618-3db66380-7ca6-11ea-8d92-0c5b37223a85.png">

4.lalu di **app.module.ts** masukan codingan seperti gambar
<img width="960" alt="111" src="https://user-images.githubusercontent.com/62319376/79059690-317ed600-7ca7-11ea-94d4-b978b69bdf98.png">
<img width="960" alt="112" src="https://user-images.githubusercontent.com/62319376/79059721-92a6a980-7ca7-11ea-9008-aa32ace6202e.png">

5.lalu di **app.component.ts** masukan fungsi" seperti dibawah
<img width="960" alt="113" src="https://user-images.githubusercontent.com/62319376/79059819-8d962a00-7ca8-11ea-9075-1749e98d265a.png">
<img width="960" alt="114" src="https://user-images.githubusercontent.com/62319376/79059833-b9b1ab00-7ca8-11ea-8bd8-35ad9003f137.png">

6.lalu di **app.component.html** masukan fungsi" seperti dibawah
<img width="960" alt="115" src="https://user-images.githubusercontent.com/62319376/79059874-5ffdb080-7ca9-11ea-8171-82190e00d094.png">

7.lalu di **app.component.css** masukan fungsi" seperti dibawah
<img width="960" alt="116" src="https://user-images.githubusercontent.com/62319376/79059937-f5994000-7ca9-11ea-8e35-5148f3f53ed3.png">

8.selanjutnya buat folder tambah-alamat dengan perintah _**ng g c tambah-alamat**_ 
<img width="960" alt="24" src="https://user-images.githubusercontent.com/62319376/79059999-5fb1e500-7caa-11ea-8497-6bc6aaa66dea.png">

9.dan pada **tambah-alamat.component.ts** masukan coding dibawah ini
<img width="960" alt="117" src="https://user-images.githubusercontent.com/62319376/79060035-c59e6c80-7caa-11ea-846f-e906a2887f29.png">

10.pada **tambah-alamat.component.html** masukan codingan seperti dibawah
<img width="960" alt="118" src="https://user-images.githubusercontent.com/62319376/79060129-79076100-7cab-11ea-898a-afd6cb8ed2bd.png">

11.lalu buat juga folder detail-alamat dengan perintah _**ng g c detail-alamat**_
<img width="960" alt="31" src="https://user-images.githubusercontent.com/62319376/79060155-c683ce00-7cab-11ea-9705-fcfa856e7822.png">

12.dan pada **detail-alamat.component.ts** masukan coding seperti ini
<img width="960" alt="119" src="https://user-images.githubusercontent.com/62319376/79060183-21b5c080-7cac-11ea-914d-f9cfa7bbac56.png">

13.pada **detail-alamat.component.html** kita isikan seperti dibawah
<img width="960" alt="120" src="https://user-images.githubusercontent.com/62319376/79060200-62153e80-7cac-11ea-92a2-683aee7109c8.png">

14.buat juga dialog-konfirmasi dengan perintah _**ng g c dialog-konfirmasi**_ 
<img width="960" alt="37" src="https://user-images.githubusercontent.com/62319376/79060217-ae607e80-7cac-11ea-91f5-f7e30300b73e.png">

15.dan pada **dialog-konfirmasi.component.ts** kita isikan seperti ini
<img width="960" alt="121" src="https://user-images.githubusercontent.com/62319376/79060229-ebc50c00-7cac-11ea-8e67-cfa2d22b2a36.png">

16.pada **dialog-konfirmasi.html** kita isikan seperti dibawah
<img width="960" alt="122" src="https://user-images.githubusercontent.com/62319376/79060283-802f6e80-7cad-11ea-9414-1cb5014b569f.png">

17.lalu download folder** https://github.com/faridsurya/restapi_codeigniter3** setelah itu extract pada xampp/htdocs dan ubah nama folder extract menjadi **rest-api**
<img width="960" alt="45" src="https://user-images.githubusercontent.com/62319376/79060327-f7650280-7cad-11ea-8bec-d82ceb92dd1d.png">

18.Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal
<img width="960" alt="48" src="https://user-images.githubusercontent.com/62319376/79060622-7c9de680-7cb1-11ea-89d8-7d07201cfa01.png">

19.lalu codingan dibawah diisikan pada **api.service.ts**
<img width="960" alt="123" src="https://user-images.githubusercontent.com/62319376/79060352-3abf7100-7cae-11ea-93ee-f529d801efb4.png">

20.lalu jangan lupa akifkan **mysql dan apache di xampp**
<img width="960" alt="124" src="https://user-images.githubusercontent.com/62319376/79060511-0e0c5900-7cb0-11ea-91fb-c401f2cb52c5.png">

21.lalu kita lihat status kita apakah sudah ok atau tidak. untuk melihatnya ketik **http://localhost/rest-api/index.php/api/status**
<img width="960" alt="126" src="https://user-images.githubusercontent.com/62319376/79060728-ccc97880-7cb2-11ea-9e72-eb04330472f4.png">

21.lalu bikin database **buku_alamat** dengan tabel alamat dan sesuaikan kolom seperti ini di **localhost/phpmyadmin**
<img width="960" alt="125" src="https://user-images.githubusercontent.com/62319376/79060549-8e32be80-7cb0-11ea-8a1b-869f0a8ba618.png">

22.Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada **application/config/database.php** dan isikan **buku_alamat** pada atribut database sesuai dengan nama database yang sudah kita buat
<img width="960" alt="53" src="https://user-images.githubusercontent.com/62319376/79060765-4497a300-7cb3-11ea-9c04-269908292fc6.png">

23.status data** ctrl+shift+i dan ctrl+r**
<img width="960" alt="127" src="https://user-images.githubusercontent.com/62319376/79060888-5cbbf200-7cb4-11ea-9945-49ce7373d58e.png">

24.jalankan perintah_** ng build --base-href ./ **_dan pindahkan folder **dist **ke** xampp/htdocs**, ubah nama folder dist menjadi **bukuu-alamat** agar bisa dijalan dibrowser
<img width="960" alt="62" src="https://user-images.githubusercontent.com/62319376/79060938-e79cec80-7cb4-11ea-9d4f-19639d1d50b6.png">
<img width="960" alt="63" src="https://user-images.githubusercontent.com/62319376/79060961-2a5ec480-7cb5-11ea-9ad5-8160f6224d6d.png">

25.lalu Akses melalui browser dengan alamat **localhost/bukuu-alamat**. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web
 <img width="960" alt="64" src="https://user-images.githubusercontent.com/62319376/79061024-f041f280-7cb5-11ea-977b-c2f89afd2234.png">

berikut adalah hasil pembuatan aplikasi buku alamat saya :

1.Tambah alamat
<img width="960" alt="128" src="https://user-images.githubusercontent.com/62319376/79061076-9988e880-7cb6-11ea-9fa3-037a7984ebe7.png">
<img width="960" alt="129" src="https://user-images.githubusercontent.com/62319376/79061103-dead1a80-7cb6-11ea-9a23-0bb31083c3af.png">

2.Detail alamat
<img width="960" alt="130" src="https://user-images.githubusercontent.com/62319376/79061142-35b2ef80-7cb7-11ea-8199-62ac36000456.png">

3.Edit alamat
<img width="960" alt="131" src="https://user-images.githubusercontent.com/62319376/79061177-a3f7b200-7cb7-11ea-9f4e-5ca48d7e35d9.png">

4.Setelah di edit alamat
<img width="960" alt="132" src="https://user-images.githubusercontent.com/62319376/79061181-a65a0c00-7cb7-11ea-8ee6-0684926e5197.png">

5.Hapus alamat
<img width="960" alt="133" src="https://user-images.githubusercontent.com/62319376/79061219-fcc74a80-7cb7-11ea-9d4e-1a119034c88e.png">

6. setelah hapus alamat
<img width="960" alt="134" src="https://user-images.githubusercontent.com/62319376/79061221-ff29a480-7cb7-11ea-8a63-8bfd45a7bc67.png">
