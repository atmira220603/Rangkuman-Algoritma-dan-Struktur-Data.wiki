Rangkuman-Algoritma-dan-Struktur-Data wiki!
berikut ringkasan 2 video materi meet 2 AlstrukData

# Video 1 : SIMPLE SEARCH & BINAR SEARCH
1. Algoritma dan Running Time
   - Awal video membahas konsep dasar algoritma dan running time.
   - Algoritma didefinisikan sebagai kumpulan instruksi untuk menyelesaikan tugas.
   - Running time menjadi fokus utama, terutama dalam konteks waktu eksekusi algoritma.
2. Algoritma Pencarian Sederhana (Simple Search)
   - Penjelasan langkah-langkah pencarian sederhana.
   - Running time simple search pada kondisi terburuk: O(n).
   - Membahas studi kasus mencari kata dalam kamus menggunakan metode ini.
3. Algoritma Pencarian Biner (Binary Search)
   - Konsep pencarian biner untuk list yang sudah terurut.
   - Perbandingan efisiensi dengan simple search.
   - Penggunaan logaritma basis 2 untuk menjelaskan performa pencarian biner.
4. Implementasi Pencarian Biner dalam Python
   - Penggunaan Python untuk implementasi pencarian biner.
   - Penjelasan indeks dan pembagian list dalam konteks pencarian.
   - Instruksi untuk mahasiswa: mencoba implementasi untuk kasus elemen ditemukan dan tidak ditemukan.
5. Logaritma dan Analisis Waktu Eksekusi
   - Pemahaman logaritma sebagai kunci dalam analisis waktu eksekusi algoritma.
   - Perbandingan jumlah langkah terburuk antara simple search dan binary search.

*Point penitng
-	Algoritma didefinisikan sebagai kumpulan instruksi untuk menyelesaikan tugas tertentu.
-	Tujuan bab pertama adalah membentuk dasar untuk memahami topik-topik selanjutnya.
-	Pembahasan dimulai dengan pembuatan algoritma pencarian sederhana (simple search) untuk mencari elemen dalam suatu list.
-	Running time atau waktu eksekusi algoritma menjadi fokus, dan perbandingan dilakukan antara pencarian sederhana dan pencarian biner.
-	Pencarian biner efisien untuk list yang sudah terurut.
-	Logaritma digunakan untuk menjelaskan performa algoritma pencarian biner.
-	Binary search membutuhkan logaritma basis 2 dari jumlah elemen sebagai langkah terburuknya.
-	Implementasi pencarian biner menggunakan Python dengan penjelasan konsep indeks dan pembagian list.
-	Mahasiswa diminta untuk mencoba mengimplementasikan pencarian biner dalam dua kasus: elemen ditemukan dan elemen tidak ditemukan.
-	Penting untuk memahami konsep logaritma untuk memahami analisis waktu eksekusi algoritma.
-	Pembelajaran disesuaikan dengan penggunaan Python 3.



# Video 2: RUNNING TIME & BIG O NOTATION

a. Simple Search (Linear Time): Pengecekan dilakukan satu persatu, memerlukan waktu sebanding dengan jumlah elemen pada list. Misalnya, 100 elemen membutuhkan 100 pengecekan.

b. Binary Search (Logarithmic Time): Menggunakan pendekatan logaritmik, membutuhkan waktu lebih sedikit. Contohnya, dengan 100 elemen, kita hanya memerlukan 7 pengecekan.

 perbandingan Algoritma : Big O Notation
Dalam membandingkan algoritma, kita menggunakan Big O Notation sebagai notasi khusus yang mendeskripsikan seberapa cepat suatu algoritma. Notasi ini membantu kita membandingkan running time antar algoritma.

 Visualisasi Big O Notation
Dengan ilustrasi penggambaran 16 kotak, kita melihat bagaimana lima jenis notasi berkembang seiring bertambahnya jumlah elemen

 Notasi Big O Umum:
1. O(1) - Constant Time: Algoritma konstan, cepat.
2. O(log n) - Logarithmic Time: Contoh dengan Binary Search
3. O(n) - Linear Time: Contoh dengan Simple Search
4. O(n^2) - Quadratic Time: Contoh dengan Selection Sort
5. O(n!) - Factorial Time: Contoh dengan Traveling Salesperson Problem


*Kesimpulan
Pemilihan algoritma sangat penting, terutama saat jumlah elemen sangat besar. Dalam kasus tertentu, seperti saat mencari data pada phone book, Simple Search tetap dinotasikan sebagai O(n), menunjukkan bahwa kita tetap memeriksa setiap entri dalam skenario terburuk

