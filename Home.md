# UTS - VISUALISASI INFORMASI
***

Visualisasi Data adalah proses menampilkan data / informasi dalam grafik grafik, angka dan bar. Visualisasi Data biasanya dicapai dengan mengekstraksi data dari sistem TI yang mendasarinya. Data ini umumnya dalam bentuk angka, statistik, dan aktivitas keseluruhan. Data diproses menggunakan perangkat lunak Visualisasi Data dan ditampilkan di dasbor sistem.

### Tujuan Visualisasi Data

Tujuan utama dari visualisasi data adalah untuk mengkomunikasikan informasi secara jelas dan efisien kepada pengguna lewat grafik informasi yang dipilih, seperti tabel dan grafik. Visualisasi yang efektif membantu pengguna dalam menganalisis dan penalaran tentang data dan bukti. Ia membuat data yang kompleks bisa diakses, dipahami dan berguna

### Manfaat dari visualisasi data diantaranya adalah:

* Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
* Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
* Membantu pengguna untuk menentukan keputusan.

### Framework yang digunakan pada visualisasi data ini adalah:

* Codeigniter v3.x.x (PHP Framework)
* Uikit v3.x.x (UI Framework)
* Google Charts (Visualization Framework)

### Syarat Pengembangan

* Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
* PHP (otomatis tersedia jika menggunakan Xampp).
* Mysql (otomatis tersedia jika menggunakan Xampp).

### Tahapan Visualisasi

Tahapan yang dapat kita lakukan adalah sebagi berikut:
* Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi.Tahap pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data.
* Menyusun problem statement yang dapat menggambarkan informasi apa saja yang akan disampaikan kepada pengguna.
* Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.
* Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart.
* Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus.

### Algoritma Konversi

Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

* Buatlah variabel array C.
* Lakukan perulangan untuk setiap data.
* Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
* Jika terdapat region yang sama dalam C maka jumlahkan unit.

Pertama kita atur layout pada file visin.php di folder views.
![](https://github.com/nitarosiana/Visualisasi-Informasi/blob/master/gmbr1.PNG)

Kemudian mengambil data dari variable php
![](https://github.com/nitarosiana/Visualisasi-Informasi/blob/master/gmbr2.PNG)

Untuk menggambar grafik maka, seperti code dibawah ini:
![](https://github.com/nitarosiana/Visualisasi-Informasi/blob/master/gmbr3.PNG)

Menentukan pemakaian/pemilihan chart
![](https://github.com/nitarosiana/Visualisasi-Informasi/blob/master/gmbr4.PNG)

Penambahan fungsi untuk grafik yang akan dibuat
![](https://github.com/nitarosiana/Visualisasi-Informasi/blob/master/gmbr5.PNG)

Hasil output seperti dibawah ini:
![](https://github.com/nitarosiana/Visualisasi-Informasi/blob/master/gmbr6.PNG)