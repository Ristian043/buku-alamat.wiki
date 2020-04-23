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
