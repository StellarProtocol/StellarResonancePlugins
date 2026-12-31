# CooldownBar

Cooldown skill, debuff, dan buff-mu dalam sekali lihat, jadi kamu bisa tahu apa yang akan siap
lagi tanpa harus menatap hotbar. Tampilkan semuanya di satu bilah, atau buat efek tertentu
mengambang di mana saja di layar sebagai ubin atau baris sendiri.

![Bilah cooldown](media/cooldownbar-bar.png)

## Cara pakai

1. Pasang plugin-nya lalu jalankan game dalam mode **Dengan mod**.
2. Bilah akan muncul sebagai overlay. Seret ke mana pun kamu mau — posisinya akan diingat.
3. Setiap efek yang aktif tampil sebagai tile: sian untuk cooldown skill, merah untuk debuff,
   hijau untuk buff. Bilah isi dan angkanya menunjukkan sisa waktu; chip kecil menunjukkan
   jumlah stack atau charge.
4. Tekan **F8**, klik ikon roda gigi di bilah, atau buka CooldownBar dari menu Stellar untuk
   membuka **Pengaturan**. Pengaturan terbuka di tengah bilah.

![CooldownBar — Pengaturan](media/cooldownbar-settings.png)

## Pengaturan

Pengaturan punya dua kolom. Di kiri: **Profil**, **Tampilkan otomatis**, dan **Tampilan**. Di
kanan: **Selalu tampilkan**, daftar untuk memilih item satu per satu. Setiap perubahan langsung
tersimpan.

### Tampilkan otomatis

- **Tampilkan semua cooldown skill**, **Tampilkan semua buff**, dan **Tampilkan semua debuff**
  menampilkan setiap efek aktif dari jenis itu di Bilah, tanpa perlu memilih apa pun.
- Di bawah masing-masing, **Tampilkan item tersembunyi** juga menampilkan efek yang biasanya
  disembunyikan game. Opsi ini hanya bisa dinyalakan saat "Tampilkan semua"-nya menyala.

### Selalu tampilkan

- **Skill / Debuff / Buff** — berpindah di antara tiga daftar. Setiap tab menunjukkan berapa
  item yang sudah kamu pilih.
- **Cari** di daftar menurut nama atau ID; tombol ✕ mengosongkan kotaknya. Setiap baris
  menampilkan ID-nya, dan "+N" berarti masih ada N ID lain dengan nama yang sama.
- **Tersembunyi** — nyalakan untuk ikut menampilkan efek yang biasanya disembunyikan game di
  daftar (diberi tanda "tersembunyi"). Item yang dipilih selalu ada di daftar.
- Centang sebuah baris untuk memilihnya. Item yang dipilih selalu tampil di Bilah, meskipun
  "Tampilkan semua" untuk jenisnya mati. Item yang dipilih naik ke atas daftar. Hapus centangnya
  untuk melupakan item itu beserta pengaturannya.
- Setiap baris yang dipilih punya chip yang menunjukkan di mana item itu tampil (**Bilah**,
  **Mengambang**, **Jangan**). Klik chip atau roda giginya untuk membuka **Pengaturan item**.
- Klik ikon item untuk melihat deskripsinya.

### Pengaturan item

![CooldownBar — Pengaturan item](media/cooldownbar-item-settings.png)

- **Tampil di** — **Bilah**: selalu di Bilah. **Mengambang**: jendela kecil sendiri yang bisa
  kamu taruh di mana saja (lihat di bawah). **Jangan**: tidak pernah ditampilkan, meskipun
  "Tampilkan semua" untuk jenisnya menyala — pakai ini untuk menyembunyikan satu efek yang tidak
  kamu pedulikan.
- **Saat tidak aktif** — **Sembunyikan**: item hanya tampil selama skill cooldown atau buff /
  debuff ada padamu. **Tetap tampil**: item selalu ada di tempatnya. Skill yang tidak cooldown
  bertuliskan "Siap"; buff atau debuff yang tidak kamu miliki tampil dengan ikon redup dan "-".
  Di Bilah, item ini berada paling depan supaya posisinya tidak berpindah.
- **Mengambang** (hanya untuk item Mengambang):
  - **Gaya** — **Ubin** (ubin persegi, seperti di Bilah) atau **Baris** (ikon, nama, dan sisa
    waktu efek di dalam sebuah bilah).
  - **Ukuran** — **Bawaan** mengikuti **Ukuran mengambang bawaan**, atau pilih 75% sampai 200%
    khusus untuk item ini.
  - **Tampilkan nama** (Ubin) — **Bawaan** mengikuti **Tampilkan nama di ubin**, atau nyalakan /
    matikan nama khusus untuk ubin ini.
- **Hapus dari daftar** membatalkan pilihan item. **Selesai** menutup jendela.

### Tampilan

- **Latar** mengatur seberapa pekat panel bilah. Warnanya mengikuti temamu.
- **Sembunyikan saat kosong** (mati secara bawaan) menyembunyikan bilah selama tidak ada yang
  aktif. Bilah muncul lagi saat cooldown atau efek berikutnya, dan selalu tampil di editor tata
  letak HUD. Selama tersembunyi, buka Pengaturan dengan **F8** atau dari menu Stellar.
- **Ukuran mengambang bawaan** — ukuran setiap item Mengambang yang memakai **Bawaan**.
- **Tampilkan nama di ubin** — menulis nama efek di bawah ubinnya, di Bilah maupun di ubin
  Mengambang.
- Tekan **?** di samping opsi untuk penjelasan singkat.

## Item Mengambang

1. Pilih efek di **Selalu tampilkan**, buka **Pengaturan item**-nya, lalu atur **Tampil di** ke
   **Mengambang**.
2. Pilih **Gaya**-nya: **Ubin** atau **Baris**.
3. Buka editor tata letak HUD. Semua item Mengambang tampil di sana, jadi seret masing-masing ke
   tempat yang kamu mau. Untuk **Baris**, seret tepinya untuk mengatur panjangnya.
4. Di luar editor, item Mengambang hanya muncul selama efeknya aktif, kecuali kamu mengatur
   **Saat tidak aktif** ke **Tetap tampil**.
5. Kamu bisa punya maksimal 50 item Mengambang. Saat ke-50-nya terpakai, **Mengambang** tidak
   bisa dipilih untuk item lain sampai kamu mengembalikan salah satunya ke **Bilah**.

![CooldownBar — Mengambang](media/cooldownbar-floating.png)

## Profil

- Profil menyimpan semua pengaturanmu: apa yang tampil otomatis, item yang kamu pilih, dan opsi
  tampilan. Buat beberapa susunan (misalnya satu untuk raid) dan berpindah di antaranya.
- **Baru** membuat profil, dimulai dari salinan profil saat ini atau dari pengaturan baru.
  **Ganti nama** dan **Hapus** berlaku untuk profil yang sedang dipilih. **Bawaan** tidak bisa
  dihapus.
- Setiap karakter mengingat profil yang terakhir dipakainya dan otomatis beralih ke profil itu
  saat login. Karakter yang belum pernah memilih memakai **Bawaan**.
- Menghapus profil mengembalikan karakter yang memakainya ke **Bawaan**.

## Tips

- Pengaturan dari versi lama dikonversi otomatis dan tampilannya tetap sama.
- Efek yang tidak punya gambar sendiri menampilkan ikon pengganti.
- Sisa waktu ditampilkan dalam detik sampai 99 dtk (dengan desimal di bawah 10 dtk), lalu dalam
  menit (mis. "8m"), lalu dalam jam. Stack ditampilkan sampai 99, lalu "99+".
- Buff yang me-refresh timer-nya saat dapat stack baru akan tetap terlihat dengan hitung
  mundur yang akurat untuk seluruh durasi yang di-refresh.
