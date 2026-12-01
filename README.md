**Studi Kasus**

Dalam bidang Teknik Elektro, pengukuran arus listrik merupakan salah satu kegiatan yang penting untuk mengetahui kondisi dan karakteristik suatu rangkaian listrik. Pengukuran biasanya dilakukan secara berkala menggunakan alat ukur seperti amperemeter atau multimeter untuk memperoleh data arus pada waktu tertentu. Hasil pengukuran tersebut dapat menunjukkan adanya perubahan nilai arus selama rangkaian beroperasi. Namun, apabila pengukuran dilakukan berkali-kali, data yang diperoleh akan semakin banyak sehingga diperlukan suatu metode untuk mengolah dan menganalisis hasil pengukuran secara sistematis.

Permasalahan yang dapat terjadi adalah kesulitan dalam menentukan nilai arus terkecil, arus terbesar, serta rata-rata dari sejumlah data pengukuran apabila seluruhnya dihitung secara manual. Selain itu, pengguna juga perlu mengetahui apakah terdapat nilai arus yang melebihi batas aman yang telah ditentukan. Kondisi tersebut penting untuk diperhatikan karena nilai arus yang melampaui batas yang ditetapkan dapat menjadi indikasi bahwa suatu rangkaian atau perangkat listrik perlu diperiksa lebih lanjut. Sebagai contoh, seorang mahasiswa Teknik Elektro melakukan empat kali pengukuran arus pada sebuah rangkaian listrik dalam waktu yang berbeda, kemudian memperoleh hasil pengukuran sebesar 0,5 A, 1,2 A, 2,0 A, dan 1,5 A dengan batas arus aman sebesar 1,5 A.

Berdasarkan permasalahan tersebut, dibuat sebuah program Pengolahan Data Pengukuran Arus menggunakan bahasa pemrograman Java untuk membantu pengguna melakukan analisis terhadap data hasil pengukuran secara otomatis. Program ini memungkinkan pengguna memasukkan jumlah sampel, waktu pengukuran, nilai arus setiap sampel, serta batas arus aman yang ingin digunakan sebagai acuan. Selanjutnya, program akan mengolah data tersebut untuk memperoleh nilai minimum, maksimum, rata-rata, menentukan waktu pengukuran dengan arus terbesar, serta menghitung jumlah sampel yang melebihi batas aman. Hasil pengolahan kemudian ditampilkan dalam bentuk informasi yang terstruktur disertai rekomendasi apakah data pengukuran masih berada dalam batas yang ditentukan atau memerlukan pemeriksaan lebih lanjut.

**Algoritma** Analisis Data Pengukuran Arus Listrik
1. Mulai.
2. Tampilkan menu utama.
3. Masukkan pilihan menu.
4. Jika memilih menu 1, masukkan jumlah sampel pengukuran.
5. Periksa apakah jumlah sampel berada antara 1 sampai 100. Jika tidak, ulangi input.
6. Masukkan batas arus aman.
7. Masukkan waktu dan nilai arus setiap sampel menggunakan perulangan.
8. Periksa apakah nilai arus valid dan tidak negatif. Jika tidak, ulangi input.
9. Tentukan nilai arus minimum dan maksimum.
10. Hitung total seluruh nilai arus.
11. Hitung rata-rata arus dengan membagi total arus dengan jumlah sampel.
12. Tentukan waktu pengukuran dengan nilai arus terbesar.
13. Hitung jumlah sampel yang melebihi batas arus aman.
14. Tampilkan hasil analisis dan rekomendasi.
15. Jika memilih menu 2, tampilkan hasil analisis yang telah tersimpan.
16. Jika memilih menu 3, tampilkan informasi program.
17. Jika memilih menu 4, tampilkan pesan keluar.
18. Jika pilihan tidak sesuai, tampilkan pesan kesalahan.
19. Kembali ke menu utama selama pengguna belum memilih keluar.
20. Selesai.

**Flowchart** Analisis Data Pengukuran Arus Listrik
1. Flowchart Menu Utama
   
<img width="4112" height="3288" alt="image" src="https://github.com/user-attachments/assets/ba1e58b9-2169-4887-8714-1d90303fcfc3" />

2. Flowchart Menu Input dan Analisis Data Arus
   
<img width="3224" height="8836" alt="image" src="https://github.com/user-attachments/assets/78ddccff-d5df-4b72-b9bc-b6a0aebc1748" />

3. Flowchart Menu Tampilkan Hasil Analisis

<img width="2104" height="6248" alt="image" src="https://github.com/user-attachments/assets/001a137e-51ab-4789-99ab-8e2152071f39" />

4. Flowchart Menu Informasi Program dan Menu Keluar

<img width="1808" height="4420" alt="image" src="https://github.com/user-attachments/assets/4c38a231-95ae-4f85-b2a7-28bb6896af6a" />
















    
