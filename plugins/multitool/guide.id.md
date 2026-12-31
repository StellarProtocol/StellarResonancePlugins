# MultiTool

Beberapa alat kecil yang bikin main lebih nyaman, dalam satu jendela: bisukan instrumen pemain lain, terima undangan
secara otomatis dari orang yang kamu pilih, buka semua bahasa yang ada di klien game ini, tampilkan dialog NPC
seketika, pertarungan lebih mulus, screensaver saat kamu sedang AFK, serta merapikan beberapa layar bawaan game. Alat Dungeon juga membantumu menyelesaikan dungeon lebih cepat.

![Hub MultiTool](media/hub.png)

## Memulai

1. Pasang plugin-nya lalu jalankan game dalam mode **Dengan mod**.
2. Masuk ke karakter, buka menu Stellar, lalu klik **MultiTool**.
3. Klik kartu alat untuk membukanya. Tiap kartu menunjukkan apa yang sedang dilakukan alat itu saat ini.
4. Jendela MultiTool tampil dalam bahasa yang kamu pilih di pengaturan Stellar. Kalau bahasanya diganti di sana, MultiTool langsung ikut berubah.

## Bisukan Instrumen

Senyapkan instrumen pemain lain yang sedang tampil di dekatmu. Hanya nadanya yang hilang: pemainnya, animasinya, dan
papan namanya tetap seperti biasa.

![Bisukan Instrumen](media/band-mute.png)

- **Aktifkan** menyalakan atau mematikan pembisuan.
- **Mode** memilih cara kerja daftarmu:
  - **Daftar hitam**: pemain di daftarmu dibisukan, yang lain bermain seperti biasa.
  - **Daftar putih**: semua orang dibisukan kecuali pemain di daftarmu.
- **Terdengar sekarang** menampilkan semua orang yang sedang kamu dengar bermain. Klik nama untuk
  menambahkannya ke daftarmu.
- **Dibisukan** / **Diizinkan** adalah daftar tersimpanmu. Klik nama untuk menghapusnya lagi.
  **Bunyikan semua** atau **Hapus daftar izin** mengosongkan daftar.

Daftarmu tetap tersimpan meski game ditutup, jadi pemain yang kamu bisukan tetap terbisukan saat mereka bermain di
dekatmu lagi.

## Terima Undangan Otomatis

Terima undangan dan permintaan secara otomatis. Tiap jenis punya tiga pilihan: **Mati** (kamu jawab sendiri), **Terdaftar** (hanya dari pemain di daftar) dan **Semua** (dari siapa pun).

![Terima Undangan Otomatis](media/auto-accept.png)

- **Party**: undangan party, dan permintaan bergabung ke party-mu.
- **Sosial**: ajakan emote bersama dan ajakan naik tunggangan bersama.
- **Permintaan ketua party**: anggota party meminta mengambil alih posisi ketua saat kamu yang memimpin.
- Tiap pemain di daftar punya sakelar **Party**, **Sosial** dan **Ketua** sendiri, yang dipakai saat jenis itu diatur ke **Terdaftar**. Hapus pemain dengan **✕** di barisnya, atau kosongkan daftar dengan **Hapus semua**.
- Setelah diterima, kartu undangan game tertutup sendiri.

### Menambahkan pemain

![Tambah Pemain](media/add-player.png)

- **Dari kartu nama**: buka kartu nama pemain mana pun (klik nama atau avatarnya) lalu tekan
  **Terima Otomatis** di deretan tombol kartu itu. Pemain itu masuk ke daftarmu, dan jendela kecil terbuka untuk memilih
  apa saja yang diterima darinya. Semua sakelar mulai dalam keadaan **Mati**.
- **Lewat nama atau UID**: klik **Tambah pemain…**, ketik sebagian nama atau UID, lalu tekan **Cari**. Nama bisa sama, jadi cek UID-nya sebelum menekan **Tambah**. Game membatasi seberapa sering kamu bisa mencari, jadi tunggu beberapa detik di antara pencarian.

## Bahasa & Teks

Tampilkan semua bahasa teks dan suara yang ada di klien game ini di **Pengaturan › Bahasa** milik game, bukan hanya
yang tersedia di wilayahmu, dan buat teks percakapan NPC langsung muncul.

![Bahasa & Teks](media/language-text.png)

- **Buka semua bahasa teks** menambahkan semua bahasa teks ke daftar bahasa game.
- **Buka bahasa suara tambahan** menambahkan bahasa suara yang ada di klienmu.
- Perubahan bahasa berlaku setelah game dimulai ulang. Setelah itu, pilih bahasanya di pengaturan game itu sendiri.
- **Tanpa animasi teks** (di bagian **Dialog NPC**): kalimat percakapan NPC langsung muncul
  utuh, bukan huruf demi huruf. Berlaku mulai kalimat berikutnya, tanpa restart. **Mati** secara default.

## Performa

Pertarungan lebih mulus di dungeon dan raid yang ramai. Sembunyikan efek skill pemain lain, dan gambar ulang daftar party lebih jarang.

![Performa](media/performance.png)

**Sembunyikan** (sakelar yang **Nyala** menyembunyikan jenis efek itu):

- **Efek pemain lain**: menyembunyikan efek skill yang dipakai pemain lain. Ini dilihat dari siapa yang memakai skill, jadi serangan bos yang mengenai pemain lain tetap terlihat. Tiga baris di bawahnya untuk penyesuaian:
  - **…pet & panggilan mereka**: ikut sembunyikan pet, panggilan, dan proyektil yang mereka tembakkan.
  - **…heal & buff mereka**: ikut sembunyikan lingkaran heal dan area dukungan. Biarkan **Mati** agar tetap tahu di mana harus berdiri.
  - **…efek mereka padaku**: ikut sembunyikan heal, perisai, dan efek lain yang mereka berikan padamu.
- **Efekku sendiri**: menyembunyikan visual skill milikmu.
- **Efek bos & monster**: menyembunyikan visual skill bos dan monster itu sendiri.
- **Peringatan & penanda penting**: peringatan serangan bos, zona bahaya, dan lingkaran bidik.
  ⚠️ Menyalakan ini menyembunyikan peringatan bos, sehingga raid bisa jadi tidak bisa dimainkan. Biarkan **Mati**.

Penanda lantai raid dan dungeon selalu terlihat. Efek yang disembunyikan juga tanpa suara.

**Daftar party**: **Kurangi pembaruan daftar party** menggambar ulang bar HP dan ikon buff di daftar party paling banyak **10 / dtk** atau **5 / dtk**. Paling terasa di raid. Bar HP bisa telat sampai 0,1 detik (atau 0,2 detik di 5 / dtk), dan ikon buff tetap tampil.

**Di mana** memilih apakah kedua fitur bekerja **Di mana saja** atau hanya di **Dungeon & raid** (bawaan). Semuanya mulai dalam keadaan **Mati**, jadi nyalakan yang kamu mau.

## Hemat Daya

Nyalakan screensaver game saat kamu sedang AFK. Frame rate diturunkan dan layar ditutupi.

![Hemat Daya](media/power-saving.png)

- **Masuk mode hemat daya** langsung memulainya.
- Hotkey-mu menyalakan dan mematikannya: **End** secara default, bisa diganti di **Pengaturan › Hotkey**.
- Untuk keluar, tekan tombol **Exit** di screensaver atau hotkey-mu. Juga berakhir saat kamu logout.

## Penyesuaian UI Game

Perbaikan kecil untuk layar bawaan game. Masing-masing punya sakelar sendiri, dan keduanya **Mati** secara default.

![Penyesuaian UI Game](media/game-ui-tweaks.png)

- **Hadiah kartu bulanan › Tutup otomatis**: hadiah harian
  kartu bulanan sebenarnya sudah diberikan saat kamu login. Opsi ini menutup popup hadiahnya untukmu dan
  menandainya sudah dilihat, jadi tidak muncul lagi.
- **Lemari pakaian › Gabungkan tab pakaian dan aksesori**: Lemari pakaian
  menampilkan slot pakaian dan slot aksesori berdampingan dalam satu tab, jadi kamu tidak perlu ganti tab.
  Slot aksesori tetap memperbesar ke kepala seperti sebelumnya, dan karaktermu berada di tengah ruang yang
  tersisa. Tab skin senjata tidak berubah. Berlaku saat kamu membuka Lemari pakaian berikutnya.

![Lemari pakaian dengan tab yang digabung](media/wardrobe-merge.png)

## Dungeon

Selesaikan dungeon lebih cepat. Tiap fitur punya sakelar sendiri dan **Mati** secara default.

![Dungeon](media/dungeon.png)

- **Langsung tampilkan tombol Keluar**: tombol di layar hasil langsung menjadi Keluar tanpa menunggu voting.
  Di mode Tag di Starland, hasil tim dilewati dan hasilmu sendiri langsung tampil.
- **Keluar dungeon otomatis**: keluar sendiri setelah waktu yang kamu atur di **Keluar setelah** (0–10 detik,
  0 = langsung). Hanya bekerja saat **Langsung tampilkan tombol Keluar** menyala.
- **Lewati layar hitung mundur mulai**: menyembunyikan hitung mundur layar penuh dan menampilkan versi kecil di HUD.
- **Lewati cutscene**: cutscene kemunculan bos, kematian bos, dan cerita tidak diputar. Pose kemenangan tetap ada.
- **Tampilkan hitung mundur cutscene di HUD**: menunjukkan berapa lama pemain lain masih menonton cutscene yang kamu lewati.

Opsi keluar tidak mengubah layar saat kalah, maupun layar hasil Tower Defend, World Boss, dan Trial Road.

Dikontribusikan oleh **EGYN**.

## Catatan

- MultiTool hanya bisa dibuka saat kamu berada di dunia game, dan jendelanya tertutup saat kamu logout.
- Pembisuan hanya memengaruhi apa yang kamu dengar. Pemain lain tetap saling mendengar seperti biasa.
