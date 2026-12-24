# Optimizer Modul

Menemukan set 5 modul terbaik dari inventarismu untuk atribut yang kamu inginkan, dan bisa
memasangnya untukmu melalui alur pemasangan bawaan game itu sendiri.

![Pengaturan dan Hasil berdampingan](media/module-optimizer.png)

## Cara menggunakan

1. Instal plugin lalu jalankan game dalam mode **Dengan mod**.
2. Masuk ke karakter, buka menu Stellar, lalu klik **Optimizer Modul**. Jendela **Optimizer
   Modul** (pengaturan) terbuka, dan jendela **Hasil Optimizer** terbuka di sampingnya.
3. Di **Kategori**, pilih jenis modul yang dipakai: **Serang**, **Bantu**, dan/atau **Tahan**.
4. Di **Target**, tekan **+ Tambah atribut** lalu pilih atribut yang kamu inginkan. Setiap target
   punya kotak **min** opsional: total terendah yang harus dicapai atribut itu (misalnya
   *Elite Strike 20*).
5. Di **Hasil**, atur **Kombo yang ditampilkan**, lalu tekan **Optimalkan**.
6. Set terbaik muncul di **Hasil Optimizer**, dibandingkan dengan set **Terpasang kini**. Setiap
   kartu menampilkan skornya, seberapa jauh lebih baik dari yang kamu pakai, nilai targetmu, dan
   di baris **Juga** atribut kuat lain dari set itu.

![Detail sebuah hasil](media/moduleoptimizer-results.png)

7. Tekan **Detail** pada kartu untuk melihat 5 modulnya per slot, dan tabel **Kini / Baru /
   Selisih** untuk setiap atribut yang berubah.
8. Tekan **Terapkan**, lalu **Konfirmasi** dalam beberapa detik. Jendela menampilkan slot mana
   saja yang akan berubah sebelum ada yang dipasang.

![Target tanpa minimum](media/moduleoptimizer-targets.png)

## Tips

- **Minimum-lah yang membuat sebuah atribut wajib.** Hasil diurutkan menurut skor total, jadi
  target dengan kotak **min** kosong tidak mengubah hasil. Jendela pengaturan memberi tahu hal
  ini, dan hasilnya juga mencatatnya. Atur minimum untuk atribut yang benar-benar kamu perlukan.
- Pencarian berjalan di latar belakang dengan tampilan progres, jadi game tetap berjalan selama
  pencarian. Tekan **Batal** untuk menghentikannya.
- Modul yang kamu dapat selama bermain langsung dihitung, tanpa perlu login ulang (perlu
  framework Stellar 2.41.0).
- Kalau muncul "Tidak ada kombinasi yang mencapai semua minimum.", turunkan sebuah minimum atau
  nyalakan lebih banyak kategori.
- Penerapan berjalan lewat alur pemasangan bawaan game dan tidak pernah melewati
  pemeriksaannya. Penerapan juga diverifikasi: setelah perubahan, set yang terpasang diperiksa
  ulang dan slot yang diabaikan server dipasang ulang sekali. Kalau masih ada slot yang tidak
  menempel, jendela menyebutkan slot itu agar kamu bisa menekan **Terapkan** lagi.
- Kalau modulmu berubah dari tempat lain saat penerapan berjalan, prosesnya berhenti dan
  menanyakan apakah mau dilanjutkan.
