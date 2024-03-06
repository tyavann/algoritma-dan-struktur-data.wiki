 Running Time
1.jumlah waktu yang digunakan untuk mengeksekusi seluruh operasi di dalam suatu algoritma.
2. binary seacrh akan menerapkan logarithmic time atau lock time.
3. jika dalam simple seacrh jumlah itemnya 100 maka jumlah tebakannya juga 100 sedangkan dalam binary seacrh jika ada 100 item maka jumlah tebakan sebanyak 7. simple seacrh menerapkan linear time sedangkan dalam binary seacrh menerapkan logarithmic time. 
Big O notation
1. Big-O Notation adalah cara untuk mengkonversi keseluruhan langkah-langkah suatu algoritma kedalam bentuk Aljabar.
2. Ini menyatakan batas atas tingkat pertumbuhan suatu algoritma sebagai fungsi dari ukuran masukannya. Dalam istilah yang lebih sederhana, notasi Big O membantu kita memahami bagaimana waktu atau ruang yang dibutuhkan oleh suatu algoritma berubah seiring dengan bertambahnya ukuran input.
Algorithm Running Times Grow At Different Rates
1. kasus bahwasanya ada seseorang yang namanya Bob dan Bob ini diminta untuk menuliskan suatu algoritma yang akan digunakan oleh NASA, algoritma ini akan dijalankan sewaktu melakukan pendataan roket di bulan dimana algoritma ini digunakan untuk membantu proses perhitungan terkait lokasi pendaratan dan untuk kasus ini Bob hanya membutuhkan waktu 10 detik saja. 
2. Bob dihadapkan pada 2 algoritma yaitu simple seacrh dan binary seacrh. algoritma yang akan dipilih Bob harus cepat dan tepat. Binary seacrh jauh lebih cepat dibandingkan simple seacrh tetapi disisi lain simple seacrh jauh lebih mudah untuk diimplementasikan artinya sewaktu Bob menuliskan algrotima simple seacrh ini maka sangat kecil kemungkinan untuk membuat suatu kesalahan atau menghasilkan suatu bugs dalam kode programnya dan tentunya Bob tidak menginginkan adanya bugs pada kode program yang ditulis untuk mendatangkan roket di bulan
3. Pengecekan 1 elemen dibutuhkan waktu 1 mili second, di waktu berlainan Bob mulai melakukan proses kalkulasi terhadap 100 elemen dengan simple seacrh dan harus melakukan pemeriksaan terhadap ratusan elemen sehingga dibutuhkan waktu sekitar 100 mili second, sedangkan Bob menggunakan binary seacrh maka Bob hanya perlu melakukan pengecekan 7 elemen sehingga dibutuhkan waktu 7 mili second(ms)
4. Jika Bob menjalankan 1 miliar elemen dengan binary seacrh maka Bob membutuhkan waktu 30ms karena log basis 2 dari 1 miliar itu berkisar 30 dan dari kasus sebelumnya bisa diliat bahwa binary seacrh 15 kali lebih cepat jika dibandingkan simple seacrh. jika binary seacrh membutuhkan waktu 30ms maka simple seacrh akan membutuhkan waktu 450ms artinya nilai ini masih di bawah threshold yaitu 10 second. dengan alasan inilah akhirnya Bob memutuskan untuk menggunakan simple seacrh.
5. Menggunakan simple seacrh untuk melakukan pencarian pada 1 miliar item maka akan dibutuhkan 1 miliar second atau kata lain 11 hari. permasalahan disini adalah run time binary seacrh dan simple seacrh keduanya tidak berkembang dengan rate yang sama atau kecepatan yang sama . jika 100 elemen simple seacrh membutuhkan 100ms sedangkan binary seacrh membutuhkan 7ms, dalam 10.000 elemen simple seacrh membutuhkan 10 second sedangkan binary seacrh membutuhkan 14 ms, 1.000.000.000 elemen simple seacrh membutuhkan 11 hari sedangkan binary seacrh membutuhkan 32ms, dikondisi ini binary seacrh tidak lagi 15 kali lebih cepat dibandingkan simple seacrh tetapi sudah jauh diatas itu.
6. seiring dengan meningkatnya jumlah item peningkatan jumlah waktu yang dibutuhkan oleh binary seacrh bisa dibilang kecil bila dibandingkan dengan peningkatan waktu simple seacrh yang bisa dibilang besar. jika item yang dibutuhkan cukup besar maka binary seacrh membutuhkan waktu yang jauh lebih sedikit bilang dibandingkan dengan simple seacrh. kita tidak hanya perlu tau waktu algoritma berjalan tetapi juga running time yang terus meningkat seiring dengan peningkatan ukurannya

Big O Notation Explained
1. merupakan notasi khusus yang bisa digunakan untuk mendeskripsikan seberapa cepat suatu algoritma akan membahas bagaimana implementasi big o notation.
2. disebutkan bahwa big o notation mengekspresikan bagaimana kecepatan suatu algoritma. dihadapkan pada suatu list dengan jumlah elemen n simbol. simple seacrh membutuhkan melakukan pengecekan setiap elemennya oleh karenanya ini akan membutuhkan sejumlah n operations, sehingga penulisan notasinya adalah O(n). big O tidak mengekspresikan kecepatan suatu algoritma dalam satuan detik, big o notation memberikan kita untuk membandingkan jumlah operasi dimana big o akan mengekspresikan bagaimana kecepatan suatu algoritma berkembang.
3. big O Notation disebut istilah seperti itu karena kita menempatkan huruf O besar sebelum menuliskan jumlah operasinya.

Visualizing Different Big O Run Times(Another Simple Case Study) -Studi kasus sederhana dengan kertas dan pensil, untuk menggambarkan 16 kotak
Algorithm 1 -Menggambar 16 box ini satu per satu, menggambarkan 1 box disini berarti satu operasi, jika harus menggambar 16 box maka akan ada 16 operasi. Berapa running time untuk algoritma ini, running timenya adalah linear karena jumlah operasinya akan berbanding lurus dengan jumlah box yang perlu digambarkan.
Algorithm 2
1.  menggambarkan boxnya dengan cara melihat kertasnya. melipat kertas satu kali akan dipandang sebagai satu operasi, 1 operasi bisa menghasilkan 2 box. 
2. lalu coba lipat kertasnya berulang kali dan setelah kita menyentuh liputan ke empat  kita akan akan buka kertasnya dan kita akan mendapatkan 16 grid yang dibutuhkan
3. setiap kali melempar kertas maka jumlah box yang terbentuk adalah 2 kali lipat dari box sebelumnya.  untuk algoritma pertama adalah O(n) atau linear time sedangkan algoritma kedua dikenalnya adalah O(logn). 

Big O Establishes A Worst Case Run Time
1.Dalam kasus ini, kita mau mencari nomor telepon Adit. Nama tersebut ada pada urutan pertama di buku telepon. Maka, kita tidak perlu memeriksa nama satu per satu sampai akhir, kita sudah menemukan nomor telepon Adit di urutan pertama.Adit ini menempati urutan pertama dalam phonebook yang kita miliki, artinya tidak perlu mengecek satu per satu entri dari entri pertama hingga terakhir.  
2. simple seacrh untuk pencarian adit itu tetap dioperasikan sebagai O(n)time. untuk pencarian adit memang kita menemukan adit pada pencarian pertama perlu diingat ini adalah Best Case scenarionya. big o notation berbicara mengenai worst case scenario atau skenario terburuk. kondisi terburuknya adalah kita harus mengecek setiap entri dari phonebook kita. simple seacrh tidak akan mungkin lebih lamban atau lebih buruk dari O(n) time. 

Big O Notation (recap) 
1. Kecepatan algoritma itu tidak diukur dalam satuan detik melainkan diukur berdasarkan pertumbuhan dari jumlah operasinya. Mencari tau seberapa cepat peningkatan dari rantai dari suatu item algoritma seiring dengan meningkatnya jumlah input rantai dari algoritma itu diekspresikan dengan menggunakan big o notation O(logn) lebih cepat dari O(n) dan perbedaan kecepatan ini semakin signifikan seiring dengan meningkatnya jumlah item.












