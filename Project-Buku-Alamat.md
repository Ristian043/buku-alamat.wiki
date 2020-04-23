### Pada era saat ini berbagai kemajuan teknologi informasi semakin berkembang pesat dan menjangkau seluruh lapisan masyarakat. Dituntut untuk mengikuti perkembangan tersebut dalam sector Pendidikan saat ini lulusannya diharuskan untuk dapat menguasai dan mengaplikasikan teknologi informasi tersebut. Untuk mengakses teknologi informasi tersebut dibutuhkan akses terhadap internet. Internet sendiri saat ini telah menjadi kebutuhan pokok media Pendidikan yang digunakan di berbagai universitas di tanah air dan mancanegara. Dalam rangka media Pendidikan kali ini kita akan mempelajari bagaimana cara membuat Aplikasi buku alamat, yang mana merupakan salah satu tugas mata kuliah Teknologi web lanjut pada semester ini. Aplikasi ini memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data, Aplikasi Buku Alamat tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. Aplikasi ini dibuat menggunakan Angular dan Codeigniter. Angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform) yang artinya Aplikasi yang dibuat menggunakan Angular dapat di distribusikan melalui website , Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga desktop (Linux, Mac, Windows). Berikut cara untuk membuat aplikasi tersebut:
## Membuat Aplikasi Buku Alamat Menggunakan Angular dan Codeigniter
***
### ![Untitled](https://user-images.githubusercontent.com/62328072/80041314-58020400-8526-11ea-8a44-0d0869226990.png)
### Langkah awal kita hubungkan PC dengan jaringan internet karena beberapa paket saat di buat PC harus terhubung dengan internet. Lalu kita buat terlebih dahulu project buku-alamat(saya membuatnya di drive D), perintah untuk membuatnya “ng new buku-alamat” buku-alamat merupakan nama projectnya. Selanjutnya akan muncul dialog menambahkan Angular routing yang digunakan untuk mengatur navigasi pilih “yes”. Kemudian akan muncul pertanyaan lagi format stylesheet yang ingin digunakan(ada 5 pilihan: CSS, SCSS, Sass, Less, dan Stylus). Pada kali ini saya memilih CSS karena saya lebih akrab menggunakan CSS dibanding dengan yang lainnya.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80041416-a1eaea00-8526-11ea-981e-944522ea0e47.png)
### Tunggu beberapa saat hingga seluruh paket telah di buat setelah terinstal, tunggu beberapa saat lagi
### ![Untitled](https://user-images.githubusercontent.com/62328072/80042050-36a21780-8528-11ea-9560-a8dbf33757b9.png)
### Setelah selesai kita akan keluar dan berada di drive D
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043074-dc568600-852a-11ea-8a30-066886391f30.png)
### Selanjutnya kita masuk ke project dengan menggunakan perintah”cd buku-alamat” tunggu hingga proses compileing selesai, kemudian kita copy link “http://localhost:4200/“kemudian kita buka di browser untuk memastikan apakah sudah aktif atau belum.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043152-19227d00-852b-11ea-9556-2e17b88a3710.png)
### Setelah itu kita akan mengintegrasikan MD(Material Desain) ke dalam project Angular dengan menggunakan perintah” ng add @angular/material” setelah terinstal ada 4 pilihan tema dan juga pilihan memasukkan library animasi, 4 tema tersebut diantaranya yang dapat digunakan:
### **indigo-pink**
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043249-60a90900-852b-11ea-8323-4441d475c602.png)
### **pink-bluegrey**
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043378-bbdafb80-852b-11ea-94ff-82e1d5b39872.png)
### **deeppurple-amber**
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043488-0a889580-852c-11ea-9c02-fdbc036726fc.png)
### **purple-green**
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043573-4cb1d700-852c-11ea-90df-af970b317f38.png)
## Menerapkan Template dalam Aplikasi.
***
### Untuk memasang beberapa komponen UI(User Interface) kedalam aplikasi dapat dilakukan dengan langkah berikut ini:
1. ### Memasukkan modul Toolbar Material Desain kedalam modul app.module.ts caranya:
### Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
### Yang ditambahkan kali ini pada baris ke 7 dan 16 pada app.module.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80043801-e4afc080-852c-11ea-89f1-0791a6c12c1a.png)
2. ### Memasukkan komponen desain pada app.component.html
### Yang ke dua adalah memasukkan komponen MD kedalam file app.component.html. dengan cara mengganti seluruh code seperti dibawah ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80044305-4886b900-852e-11ea-8b8f-f1650990583c.png)
## Membuat Desain UI
***
### ![Untitled](https://user-images.githubusercontent.com/62328072/80044463-c77bf180-852e-11ea-912e-4a09172e77bb.png)
### Kita akan membuat UI seperti gambar di atas dengan ketentuan:
1. ### Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
2. ### Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.
## Membuat Toolbar
### Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
1. ### Tambahkan CSS pada file app.component.css dengan kode berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80044701-859f7b00-852f-11ea-894c-d1ab9c0fec25.png)
2. ### Tambahkan modul komponen Button pada app.module.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80044806-d616d880-852f-11ea-861e-742899574009.png)
3. ### Tambahkan button pada app.component.html didalam Toolbar
### ![Untitled](https://user-images.githubusercontent.com/62328072/80044887-18401a00-8530-11ea-9964-fb9e0fde3c76.png)
## Membuat Card Daftar Alamat
***
### Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
1. ### Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80045089-a87e5f00-8530-11ea-88c1-ca1685a5ffa5.png)
2. ### Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80045222-f2ffdb80-8530-11ea-9e3e-06b5b983fe89.png)
3. ### Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
### ![Capture](https://user-images.githubusercontent.com/62328072/80045413-81745d00-8531-11ea-8068-62ec48c23d09.JPG)
## Membuat List Menu
***
### List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80045503-d1ebba80-8531-11ea-9f3a-a7376848acdb.png)
### Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:
### Pada app.module.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80046113-d022f680-8533-11ea-94fa-7a218faecb99.png)
### Pada app.component.html
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048287-f6e42b80-8539-11ea-94a9-b9ccf2871734.png)
### Hasilnya
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048380-3874d680-853a-11ea-848f-ed60191ab165.png)
## Dialog Penambahan Alamat
***
### Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048481-81c52600-853a-11ea-809b-a88fd281bdff.png)
### Untuk menambahkan dialog ikuti langkah berikut:
### Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048568-bfc24a00-853a-11ea-9fe4-718ccef86541.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048610-dcf71880-853a-11ea-969d-9f40870e6765.png)
### Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048680-116ad480-853b-11ea-93b3-54d1839c4462.png)
### Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048768-4d9e3500-853b-11ea-98b2-b1777faad5dc.png)
### (pada gambar di atas terdeteksi error karena saya telah membuatnya sebelumnya)
### Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048834-8807d200-853b-11ea-8823-509a54843c22.png)
### Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048892-b9809d80-853b-11ea-945f-6a2b07eae1a1.png)
### Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80048962-e5038800-853b-11ea-990e-d35016583b06.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80049038-111f0900-853c-11ea-96db-c92118f35189.png)
### Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80049214-7d017180-853c-11ea-9f9c-b854ee86368a.png)
### Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
### Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087103-d9887f00-8584-11ea-8077-e7be5c94cf0e.png)
### Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.
### Hasilnya
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087274-13f21c00-8585-11ea-8f33-bf6b6e6ad2d5.png)
## Dialog Detail Alamat
***
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087460-4e5bb900-8585-11ea-93f6-76929ef47968.png)
### Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:
### Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087553-73502c00-8585-11ea-9df4-ded04986b783.png)
### Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087634-937feb00-8585-11ea-8da5-065bf578f73b.png)
### Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087776-c4602000-8585-11ea-916f-c337e4f888d2.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087828-d8a41d00-8585-11ea-8e95-5e3355653487.png)
### Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087905-fb363600-8585-11ea-9096-bdca70c82890.png)
### Hasilnya
### ![Untitled](https://user-images.githubusercontent.com/62328072/80087979-16a14100-8586-11ea-8dea-8cf0cf535df1.png)
## Membuat Dialog Konfirmasi Hapus Data
***
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088058-33d60f80-8586-11ea-90f2-3646c9f56011.png)
### Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.
### Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088227-6aac2580-8586-11ea-8b5f-21e1e79678f4.png)
### Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088327-8f080200-8586-11ea-8678-44640e2de60a.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088447-b9f25600-8586-11ea-8355-83a45b683e2a.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088508-cf678000-8586-11ea-9e1f-f7b65be0aa0f.png)
### Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088591-ec9c4e80-8586-11ea-99c4-65ddeb9c9ee8.png)
### Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.component.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088699-105f9480-8587-11ea-9c4d-156026e29498.png)
### Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80088818-36853480-8587-11ea-9108-4c6f4c975650.png)
### Pada saat proses terakhir ada sedikit error yaitu pada bagian src/app/dialog-konfirmasi/dialog-konfirmasi.component.ts solusinya didalam constructor() { } di ketik public dialogRef:MatDialogRef<DialogKonfirmasiComponent>
### Sehingga menjadi:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80089021-8401a180-8587-11ea-8c59-de81822afb95.png)
### Hasilnya
### ![Untitled](https://user-images.githubusercontent.com/62328072/80089131-ad223200-8587-11ea-8c2a-906ab853150e.png)
## Membuat Dialog Edit Data
***
### Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.
### Komunikasi Angular dengan Server
### Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.
### Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.
### Membuat API menggunakan Codeigniter
### Pada tahap ini kita sudah memiliki Apache web service.
### API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)
### Instalasi Codeigniter
### Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.
### kita akan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. pada kali ini telah disediakan filenya di repositori github https://github.com/faridsurya/restapi_codeigniter3 sehingga tinggal download saja. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80089813-afd15700-8588-11ea-8ff8-3eb8fe60f7ca.png)
### Pastikan isi folder rest-api adalah seperti berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80089891-d7282400-8588-11ea-97f9-8e25dfb9e071.png)
## Mengatur Koneksi HTTP Angular
***
### Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.
### Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090140-4140c900-8589-11ea-881e-671928f92103.png)
### Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090228-62091e80-8589-11ea-8fdd-fae6691d1832.png)
### Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090311-8107b080-8589-11ea-8d81-3bda7354abcf.png)
### Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090416-abf20480-8589-11ea-8114-f9c9cbf3159a.png)
### Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090518-d8a61c00-8589-11ea-9cb7-fd7cedf78688.png)
### Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
### Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090618-fe332580-8589-11ea-9717-9e18caf21a87.png)
### Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
## Menampilkan Data Server
***
### Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.
### Menyediakan Data pada API
### Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:
### Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090760-32a6e180-858a-11ea-8abc-5593635bd97a.png)
### Buatlah data sample dengan mengeksekusi kode sql berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090832-4fdbb000-858a-11ea-9de2-47defdc0126a.png)
### Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80090902-71d53280-858a-11ea-8570-916b335fe85f.png)
### Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091001-96c9a580-858a-11ea-8ba8-98ffb6deaa47.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091048-aa750c00-858a-11ea-81d6-b4e09a17ec50.png)
### Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.
## Menampilkan Data pada Aplikasi Angular
***
### Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:
### Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091174-db554100-858a-11ea-8f4a-f83bba7c6b96.png)
### kedua, Update file app.component.ts.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091260-fd4ec380-858a-11ea-8ac4-724b6844550b.png)
### Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091336-1fe0dc80-858b-11ea-833b-bc08d48e2546.png)
### Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.
### Ketiga, update file app.component.html sehingga seperti pada kode berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091393-3c7d1480-858b-11ea-8ccc-1f4f51868f60.png)
### Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.
### Sebelum:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091467-5b7ba680-858b-11ea-90c9-49f7291789dc.png)
### Sesudah penambahan data pada server:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091551-777f4800-858b-11ea-9776-6b279d6ecb6c.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091586-8ebe3580-858b-11ea-8776-9411b0b4ae01.png)
## Menambahkan Data Baru
***
### Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:
### Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091694-b6ad9900-858b-11ea-8757-d3b5c549e77d.png)
### Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
### Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091763-d644c180-858b-11ea-940e-421c317f8351.png)
### ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
### Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. ### ### Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.
### Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091841-feccbb80-858b-11ea-92ab-79c08c1a987d.png)
### Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).
### Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).
### Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80091955-2d4a9680-858c-11ea-9406-ead47a82b3c2.png)
## Membuat List Daftar Alamat Otomatis Diperbarui
***
### Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092075-5a974480-858c-11ea-8d50-3a3a69b80a6c.png)
### Hasilnya:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092135-769ae600-858c-11ea-8572-704b792be4a0.png)
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092183-89adb600-858c-11ea-9263-3b8ee6d5b577.png)
## Menampilkan Data
***
### Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:
### Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092266-ac3fcf00-858c-11ea-822b-647f1092fa5e.png)
### Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
### Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092310-caa5ca80-858c-11ea-89cf-025a9b0c4384.png)
### Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
### Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092388-ead58980-858c-11ea-8004-32b02b96b269.png)
### Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.
### Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092453-0b054880-858d-11ea-995f-0a9fd3e02f34.png)
### {{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
## Memperbarui Data
***
### Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:
### Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092597-3d16aa80-858d-11ea-9ba5-83a9ef8fedaa.png)
### Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092660-57508880-858d-11ea-9acd-3f01610dbc09.png)
### Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.
### Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092710-77804780-858d-11ea-8e32-7c0e616c664a.png)
### Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092795-97b00680-858d-11ea-80ae-25d17d23b0ef.png)
### Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
## Menghapus Data
***
### Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092875-bd3d1000-858d-11ea-8054-1b5eea6dda11.png)
### Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
### Ada error terakhir
### ![Untitled](https://user-images.githubusercontent.com/62328072/80092961-db0a7500-858d-11ea-98f5-46aeb7ea1e15.png)
### Solusinya tambahkan kode pada gambar di bawah pada file api.service.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093017-f7a6ad00-858d-11ea-8f8b-09e2b9a6fe46.png)
### Hasilnya
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093105-1c9b2000-858e-11ea-886a-eb8799e69190.png)
### Masih terdapat error solusinya kita hapus data.id pada file tambah-alamat.component.ts
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093190-405e6600-858e-11ea-99cb-290ca9ddaf1f.png)
### Sekarang hasilnya
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093270-5e2bcb00-858e-11ea-83ef-f918ad6cc961.png)
### Error telah diperbaiki
## Mendistribusikan Aplikasi ke Website
***
### Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093385-8d423c80-858e-11ea-823e-fa8bbeb9263e.png)
### Perintah tersebut akan menciptakan folder dist pada proyek Angular
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093456-b531a000-858e-11ea-8b4a-6a3afa2c9ce1.png)
### File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. ### Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
### ![Untitled](https://user-images.githubusercontent.com/62328072/80093533-de523080-858e-11ea-94ec-26aa13311cc1.png)
### File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.