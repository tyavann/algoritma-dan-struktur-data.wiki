Chapter overview:
landasan buku 
tulis alghoritma (biner search)
pelajaran running time pada suatu algoritma (Big O notation)
introduction:
algoritma adlaah sekumpulan intruksi untuk menyelesaikan suatu tugas 
algoritma dipilh dalam buku tersebut.
implementasi setiap algoritma dalam buku tersebut dalam bahasa favorit.
Binary seacrh 

1. misalkan anda sedang mencari sebuah kata dikamus dan kata itu dimulai dengan K anda bisa mulai awal dan terus membaik halaman hingga anda mencapai 
namun kemungkinan besar anda akan memulai dari halaman tengah, karena anda tahu huruf K akan berada didekat bagian tengah kamus
2. ini adalah masalah pencarian 
3. pencarian biner adalah sebuah algoritma masuknya adalah elemen 
4 jika elemenya yang anda cari ada dalam daftar itu. pencarian biner akan mengembalikan posisi lokasi elemen tersebut. jika tidak pencarian biner akan menghasilkan nol

Simple Seacrh (Problem) Example
1. semisal kita berpikir angka 1-100
2. dan kita mencoba untuk menebak angka yang ada dipikiran saya dengan tebakan sesedikit mungkin
3. untuk setiap tebakan yang diberikan akan saya beri tau apakah tebakan tadi terlalu kecil, terlalu tinggi, atau tepat
Simple Seacrh Way
1. semisal saja menebak 1,2,3,4,dst
2. semisal saja mulai menjawab 1 lalu karena angkanya terlalu rendah maka saya akan menjawab too low

Better Way to Seacrh (Binary Seacrh)
Cara yang lebih baik untuk memecahkan masalah dengan binary search dimulai dari angka 50, dimana angka 50 angka tengahnya karena totalnya 100 dan ketika menebak 50  bisa dipahami dan dibilang sebagai too low sudah mengeliminasi sebanyak 50 langkah tebakan kedua yaitu nilai tengah dari 50-100 yaitu 75 dan responnya too high atau terlalu tinggi atau dikatakan salah walaupun tebakan kedua salah sudah mengeliminasi setengah dari sisa angka yang ada dengan menggunakan binary search kita selalu menebak angka diposisi tengah dan kita akan selalu mengeliminasi setengah dari jumlah angka yang tersisa setiap kali kita melakukan tebakan angka berikutnya adalah 63 karena 63 adalah nilai tengah 50-75. 63 masih too high lakukan terus sampai tebakan 57.

Binary Seacrh Performance Explained
teknik pencarian data dengancara berulang kali membagi separuh dari jumlah data yang dicari sampai sehingga memperkecil lokasi pencarian menjadi satu data. Dengan teknik ini kita akanmembuang setengah dari jumlah data.

Binary seacrh adalah bagian pertama dalam algoritma yang sudah di pelajari dan ini merupakan detail dari berapa banyak angka yang dapat di eliminasi setiap kali melakukan tebakan. karena jumlah angkanya 100, pada tebakan pertama sudah mengeliminasi sebanyak 50 angka, tebakan kedua mengeliminasi sebanyak 25 angka, tebakan berikutnya mengeliminasi 13 angka, tebakan selanjutnya mengeliminasi 7 angka, tebakan berikutnya mengeliminasi 4 angka, tebakan berikutnya mengeliminasi 2 angka, hingga tebakan terakhir pasti akan menemukan.

Binary Seacrh in Python

Menggunakan binary seacrh pada python harus menampung sejumlah nilai pada array. Dalam hal posisi index yang pertama adalah 0, posisi kedua memiliki index 1 dst. 
