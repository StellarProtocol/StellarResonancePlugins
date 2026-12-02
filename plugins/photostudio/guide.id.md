# Studio Foto

Ambil screenshot yang indah: sembunyikan antarmuka, gerakkan kamera bebas ke mana saja di sekitar
adegan, bekukan momennya, pose-kan siapa saja, foto dalam bentuk potret atau persegi, tambahkan
tampilan dan cahaya — lalu simpan foto beresolusi tinggi. Dengan **Studio Gerak**, kamu bahkan bisa
membuat orang menari.

![Panel Studio Foto](media/photostudio-inworld.png)

## Mulai cepat

1. Pasang plugin-nya lalu jalankan game dalam mode **Dengan mod**. Studio Foto butuh Stellar
   2.38.0 atau yang lebih baru.
2. Tekan **Shift+F10** untuk membuka panel Studio Foto.
3. Tekan **F10** (atau **Tangkap** di bagian bawah panel) untuk mengambil foto. Foto disimpan ke
   folder screenshot-mu (Tangkap → Simpan ke).
4. **Ctrl+F10** menyembunyikan semuanya untuk hasil yang bersih.

Semua hotkey bisa diubah di **Pengaturan Stellar → Hotkey**. Di bagian bawah panel, **Tombol** menampilkan semuanya beserta tombol yang sedang dipasang,
ditambah tombol-tombol kamera bebas.

## Panelnya

Satu panel, dengan tujuh bagian berjajar di sisi kiri:

- **Tangkap** — resolusi (1×, 2× atau 4× layarmu), **Bentuk** foto (Layar, potret 9:16, 4:5,
  2:3, persegi 1:1, lebar 21:9) dengan panduan bingkai, PNG atau JPG, **Kualitas** foto,
  foldernya (**Simpan ke**), dan strip ringkas untuk mode foto game itu sendiri.
- **Sembunyi** — apa yang disembunyikan di layarmu dan di fotomu.
- **Kamera** — kamera bebas, **Lensa** (sudut pandang), **Adegan** (bekukan, reset, waktu) dan
  **Gerakan**.
- **Gaya** — pose-kan siapa saja: pose, ekspresi, kepala dan mata, serta posisi berdirinya.
- **Cahaya** — lampu, dan key light serta rim untuk satu orang.
- **Tampilan** — tampilan yang kamu simpan di bagian atas, lalu warna, kedalaman ruang, white
  balance, LUT, bloom, vinyet dan butiran film.
- **ReShade** — efek ReShade dan preset ReShade siap pakai.

Di bagian atas, **Pertahankan** menjaga tampilanmu tetap aktif setelah panel ditutup (kedalaman
ruang dan butiran film hanya untuk foto). Baris bawah berisi tombol **Tangkap**, satu baris
ukuran dan format foto, dan **Tombol**. **Esc** atau klik di luar menutup daftar tombol.

**Kualitas** (bagian Tangkap) menaikkan kualitas render game itu sendiri: **Supersampling** dan
**Bayangan tinggi** bisa **Mati**, menyala saat **Menyusun** (hanya selama Studio Foto terbuka,
jadi frame rate saat bermain biasa tetap sama) atau **Selalu**. **Tingkatkan bayangan saat
menangkap** beralih ke bayangan tinggi hanya pada saat foto diambil.

## Menyembunyikan sesuatu

Di bagian **Sembunyi**, **Sembunyikan sekarang** menunjukkan berapa banyak yang disembunyikan,
dan **Tampilkan semua** mengembalikan semuanya. Tiap item punya switch **Tampil / Tersembunyi**,
dikelompokkan menjadi **Orang**, **Dunia** dan **Efek** — item yang sama dengan layar foto game
itu sendiri:

- **Saya** dan **Spirit Echo saya** menyembunyikan karaktermu dan Spirit Echo-mu — hanya di
  layarmu sendiri. Kamu masih bisa bergerak dan bertarung, dan pemain lain tetap melihatmu.
- **Petualang lain**, **Non-pemain**, **Musuh**, **Koleksi** dan **Spirit Echo lain**
  menyembunyikan itu semua di layarmu.
- **Teman**, **Party** dan **Guild** benar-benar menyembunyikan pemain itu, bahkan saat
  Petualang lain masih ditampilkan. Grup yang disembunyikan selalu menang: rekan guild yang
  juga temanmu disembunyikan saat kamu menyembunyikan guild-mu. Anggota party tetap terlihat
  selama kamu menampilkan party.
- **HUD game** menyembunyikan antarmuka game itu sendiri, **Papan nama** menyembunyikan nama di
  atas karakter.
- **Senjata** menyembunyikan senjata semua pemain, bukan cuma punyamu.
- **Efek** menyembunyikan efek skill, buff dan hit berdasarkan siapa penyebabnya: **Milikku**
  (milikmu, milik pet-mu dan milik Battle Imagine-mu), **Party**, **Pemain lain** dan
  **Monster** (termasuk area peringatan bos). Scenery seperti air terjun dan lampu tidak pernah
  disembunyikan. Beberapa efek yang tidak dikaitkan game dengan siapa pun tetap selalu terlihat.

**Orang tertentu**, tepat di bawah **Orang**, menyembunyikan orang pilihanmu. Dengan **Sembunyikan
ini**, buka **Pilih orang yang disembunyikan** dan pilih dari orang-orang di dekatmu; mereka
disembunyikan di samping apa pun yang disembunyikan sakelar, dan ✕ mengeluarkan seseorang dari
daftar. Dengan **Tampilkan hanya ini**, buka **Pilih orang yang ditampilkan**: semua orang di luar
daftar disembunyikan, termasuk yang datang belakangan. Sakelar **Orang** meredup selama mode ini
aktif, dan monster tetap mengikuti sakelar **Musuh**. Peliharaan dan panggilan mengikuti pemiliknya.
Orang yang pergi menjauh tetap ada di daftar berwarna abu-abu dengan tanda **jauh**, dan
disembunyikan lagi saat kembali. Memberi pose pada seseorang membuatnya tampil lagi. Hanya layarmu
yang berubah, dan foto tidak menyertakan orang yang disembunyikan. Daftar dikosongkan saat adegan
berakhir, saat kamu pindah area, saat menekan **Tampilkan semua**, atau saat menutup Studio Foto.

Ini berlaku selama panel terbuka dan di setiap foto. **Saat kamera bebas dimulai** memilih apa
yang langsung disembunyikan begitu kamera bebas dinyalakan: **HUD game**, **Papan nama**,
**Pemain lain**, **Saya** dan **Efek** (Efek mengikuti switch Efek di atas). Semuanya tetap
tersembunyi selama ada adegan yang diatur (beku atau ada orang yang di-pose), dan kembali saat
kamu mereset adegan atau keluar dari kamera bebas tanpa adegan apa pun. Menutup Studio Foto
mengembalikan semuanya. **Ctrl+F10** tetap menyembunyikan semuanya, termasuk overlay Stellar.

## Tampilan

Bilah **Preset** di bagian atas **Tampilan** berisi tampilan yang kamu simpan:

- **‹ ›** berpindah dari satu ke yang lain, atau pilih dari daftar. Hotkey **Tampilan
  berikutnya** melakukan hal yang sama; hotkey ini belum punya tombol sampai kamu memasangnya di
  Pengaturan Stellar → Hotkey.
- **Simpan** menyimpan perubahanmu ke tampilan yang sedang aktif. **Diubah** berarti ada
  perubahan yang belum disimpan, dan **Atur ulang semua** kembali ke tampilan yang tersimpan.
- **Lainnya** berisi **Simpan sebagai...**, **Ganti nama...**, **Impor...**, **Ekspor** dan
  **Hapus...**. Tampilan bawaan tidak bisa diubah, jadi pakai Simpan sebagai untuk menyimpan
  salinanmu sendiri. Ekspor membuat file yang bisa kamu bagikan; Impor membaca file dari folder
  impor. Menghapus tampilan akan meminta konfirmasi dulu. **Esc** atau klik di luar menutup
  daftar Lainnya.
- Memilih tampilan lain saat masih ada perubahan yang belum disimpan akan menyimpannya sebagai
  **Tampilan belum disimpan (dari …)** di urutan teratas daftar. Tampilan yang disimpan juga
  bisa menyimpan lampu dan preset ReShade-mu.

Di bawah bilah itu, tiap efek — **Warna**, **Kedalaman ruang**, **White balance**, **LUT**,
**Bloom**, **Vinyet** dan **Butiran film** — punya switch Nyala / Mati sendiri dan bisa dibuka
untuk slider-nya. Kedalaman ruang dan butiran film ditandai **Hanya foto**. Untuk LUT, taruh
strip PNG 256×16 atau 1024×32 di folder LUT (**Buka folder LUT**), lalu tekan **Pindai ulang**.

## ReShade

Studio Foto bisa memakai efek **ReShade** — di layar dan di foto-fotomu.

1. Di launcher Stellar, buka halaman Studio Foto dan biarkan **ReShade** tercentang di bawah
   **Dependensi** (di Linux / Proton, biarkan juga **Microsoft shader compiler** tercentang).
   Launcher akan mengunduh dan memeriksanya sebelum game dimulai.
2. Jalankan game dalam mode **Dengan mod**. ReShade hanya dipakai saat Dengan mod; peluncuran
   **Vanilla** tetap tanpa ReShade.
3. Buka bagian **ReShade**: nyalakan ReShade dengan switch di bagian atas, pilih **Preset**
   (atau **Tidak ada** untuk tanpa efek), dan nyalakan/matikan efek di **Efek di preset ini**.
4. Di bawah **Unduh preset**, tambahkan tampilan siap pakai dengan satu klik — milik Studio
   Foto sendiri dan preset **Komunitas**, plus tautan ke preset yang kamu ambil sendiri dari
   **Hal. pembuat** — dan di bawah **Paket shader** unduh paket efek yang mereka pakai. Preset
   yang sudah diunduh langsung muncul di daftar Preset.

Sesuaikan tiap efek di menu ReShade-nya sendiri (default-nya **Home**). Foto potret, persegi
dan lebar melewatkan efek yang butuh kedalaman; Studio Foto memberitahumu saat itu terjadi.

## Kamera bebas

Tekan **Alt+F10** (atau **Mulai kamera bebas** di bagian Kamera) untuk mengambil alih kamera.

- **Mengitari** (default): **klik kanan mouse** berputar mengelilingi orang, **scroll mouse**
  mendekat atau menjauh, **Q / E** turun / naik. **Klik** karakter lain untuk mengitari mereka;
  **Backspace** kembali ke dirimu.
- **Terbang**: tekan **Tab** (atau pilih **Terbang** di **Mode**), lalu **WASD** untuk bergerak,
  **klik kanan mouse** untuk melihat sekeliling, **Q / E** untuk turun / naik.
- **Z / C** memiringkan kamera, **Shift + scroll** zoom (sudut pandang), **R** kembali ke
  tampilan game.
- **]** zoom in dan **[** zoom out (tahan untuk terus), **\\** mereset sudut pandang. **Kamera →
  Lensa** juga punya slider **Sudut pandang** (10–100°). Tombol-tombolnya ditampilkan di layar.
- **Space** membekukan adegan, **H** menyembunyikan petunjuk tombol, **Esc** atau **Alt+F10**
  keluar dari kamera bebas.
- **U** (atau **Tampilkan UI game** di bagian Kamera) menampilkan antarmuka game sementara kamera
  bebas tetap aktif, jadi kamu bisa memakai jendela game dan slider-nya: klik, seret, dan roda
  mouse di atas jendela game diteruskan ke game. Tombol keyboard tetap dipakai kamera bebas, jadi
  buka jendela game dengan mengeklik. Tidak pernah ikut di foto, dan mati saat kamu keluar dari
  kamera bebas.

**Gerakan** mengatur **Kecepatan**, **Sensitivitas**, **Kehalusan**, **Radius jangkauan** dan
**Balik sumbu Y** kamera.

## Membekukan adegan

**Space** di kamera bebas (atau **Bekukan** di Kamera → Adegan) menjeda seluruh game di layarmu —
semua orang, semua skill dan efek, dan karaktermu sendiri. Keluar dari kamera bebas membuat
dunia tetap beku; tekan **Lanjutkan** atau **Space** lagi untuk melanjutkan. Game tetap berjalan
di server: pertarungan terus berlangsung, dan apa pun yang terjadi akan terlihat saat kamu
melanjutkan. Monster yang terbunuh saat beku tetap ada di layar sampai kamu melanjutkan.

Saat beku, menu game itu sendiri (seperti panel samping mode foto game) terbuka dan tertutup dengan
normal, dan pose atau **Momen** yang kamu pilih langsung terlihat.

**Waktu** di panel yang sama mengunci jam dunia game ke **Jam** yang kamu pilih — saat
**Menyusun** atau **Selalu**. Hanya game-mu yang terpengaruh.

## Memose orang

Di bagian **Gaya**, pilih seseorang di **Orang**: **‹ ›** berpindah ke orang-orang di dekatmu,
atau buka daftarnya dan cari berdasarkan nama. Kamu ada di paling atas, lalu semua orang di
sekitar, dari yang terdekat, lengkap dengan jaraknya; titik menandai orang yang sudah punya pose.
Di kamera bebas kamu juga bisa mengeklik karakter.

- **Pose** — membuka daftar semua pose di game. Cari, saring dengan **Semua**, **Milikku** atau
  **NPC**, dan beri bintang (★) pada pose yang ingin kamu taruh di atas. Pose yang belum kamu buka
  ditandai **belum dimiliki** — tetap bisa dipakai, dan seperti semua pose, hanya terlihat di
  layarmu. Seret **Momen** ke frame yang tepat; ▶ / ❚❚ memutar atau menahannya.
- **Ekspresi** — pindah dengan **‹ ›** atau cari di daftar. Dengan **Tahan** menyala, ekspresi
  bertahan sampai kamu mengubahnya.
- **Kepala dan mata** — **Bawaan**, **Lensa** (melihat ke kamera) atau **Bebas**, dan **Kunci**.
  Di **Bebas**, seret titik di grid untuk membidik, atau geser dengan panah; **Langkah** (Halus ·
  Normal · Kasar) mengatur seberapa jauh tiap tekan panah bergerak.
- **Posisi** — geser mereka ke **samping**, **maju** atau mundur, dan naik atau turun (**tinggi**),
  sampai 50 m ke tiap arah dari tempat mereka berdiri, lalu **Putar** mereka. Pakai slider, atau
  tekan **Geser di dunia** untuk menyeret pegangan di kaki mereka: titiknya menggeser di sepanjang
  tanah (**Shift** = naik / turun), panah menggeser di satu garis, dan cincin memutar (**Ctrl** =
  langkah 15°). Menyeret ruang kosong tetap memutar kamera seperti biasa. Menggeser dirimu sendiri
  membuat salinan dirimu, dan dirimu yang asli hanya disembunyikan di layarmu. **Reset posisi**
  mengembalikan mereka ke tempat semula, menghadap ke arah yang sama.

**Atur ulang orang ini** mengembalikan pose, ekspresi, kepala dan mata, arah hadap, dan posisinya ke
normal, dan orangnya tetap ada di adegan. **Hapus salinan** menghapus salinannya dan menampilkan
orang aslinya lagi.

Pemain lain dan NPC di-pose sebagai salinan yang hanya kamu bisa lihat; orang aslinya disembunyikan
sampai kamu menghapus salinannya atau mereset adegan.

![Pemain yang dipanggil, dipindahkan dengan pegangan Posisi](media/photostudio-summon-place.png)

### File pose MMD

Switch **Game / File MMD** di atas daftar pose memilih dari mana pose diambil. **File MMD**
menampilkan file pose .vmd dan .vpd di folder poses (lihat **Lokasi file** di bawah); sub-folder
menjadi grup. **Buka folder** membukanya dan **Muat ulang** membacanya lagi. Pilih file untuk
langsung mem-pose orang yang dipilih: pose satu frame ditahan, dan .vmd yang bergerak diputar
berulang, dengan **Momen** untuk memilih frame. Ekspresi, kepala dan mata, serta Posisi tetap bisa
dipakai di atasnya. File pose berlaku untukmu dan pemain lain, bukan untuk NPC, dan hanya
menggerakkan tubuh.

### Panggil pemain

**+ Panggil** mendatangkan pemain yang tidak ada di dekatmu. Ketik nama atau UID lalu tekan
**Cari**. Nama bisa kembar, jadi cek UID-nya, lalu tekan **Panggil**. Mencari dengan UID tetap bisa
walaupun jeda pencarian nama game sedang berjalan. Pemain yang dipanggil langsung dipilih di Gaya,
dan kamu bisa mem-pose serta memindahkannya seperti orang lain. Hanya kamu yang melihatnya, dan
pemain aslinya disembunyikan di layarmu selama dia dipanggil. Di daftar orang, dia tampil dengan
potretnya dan tanda **DIPANGGIL**; ✕ (atau **Hapus salinan**) memulangkannya. Sampai 20 pemain bisa
dipanggil sekaligus.

## Cahaya

Di bagian **Cahaya**:

- **+ Lampu di kamera** (atau **L** di kamera bebas) menaruh lampu di posisi kamera;
  **Shift+L** memindahkan lampu yang dipilih ke sana. Sampai 8 lampu, masing-masing dengan switch
  Nyala / Mati sendiri. Pilih satu lampu untuk mengatur **Warna**, **Kekuatan** dan
  **Jangkauan**-nya, menempatkannya di **Sekitar** orang yang dipilih (**Tinggi**, **Jarak**),
  atau **Pindah ke sini (kamera)** dan **Duplikat**. **Tampilkan penanda lampu** menampilkan
  penanda bernomor di posisi lampu; penanda ini tidak pernah ikut di foto.
- **Cahaya orang** (di grup Lampu) mengatur seberapa kuat lampu mewarnai karakter (orang lain di
  dekat lampu mana pun juga ikut terwarnai).
- **Cahaya orang** (grup tersendiri) memberi satu orang **Key light** dari **Arah** yang dipilih
  dan **Rim** berwarna di rambut, penutup kepala dan senjata. Pilih orangnya dari daftar yang bisa
  dicari, sama seperti di Gaya; di sini titik menandai orang yang key light atau rim-nya menyala.

Foto tetap menyimpan pendar dari cahaya terang, misalnya rim light yang kuat.

## Mengakhiri adegan

**Atur ulang adegan** (Kamera → Adegan) membatalkan pembekuan, menghapus salinan yang di-pose dan
cahaya, dan mengembalikan semua orang ke normal. Pindah zona, cutscene, atau mematikan Studio
Foto melakukan hal yang sama.

## Studio Gerak (beta)

Studio Gerak membuat orang menari dengan gerakan MMD (file .vmd) — kamu, salinan, pemain yang tidak
ada di dekatmu, bahkan monster, semuanya serempak. Buka dengan ubin **Studio Gerak** di peluncur
Stellar setelah kamu masuk ke dunia. Hotkey-nya (putar semua / hentikan, jeda / lanjutkan,
tampilkan / sembunyikan jendela) belum punya tombol sampai kamu memasangnya di Pengaturan Stellar → Hotkey.

![Studio Gerak dengan beberapa penari yang serempak](media/photostudio-motionstudio.png)

1. **Lagu** — taruh setiap lagu di foldernya sendiri di dalam folder motions, persis seperti saat
   kamu mengunduhnya (**Buka folder** membukanya). File yang ditaruh langsung di folder motions
   tampil sebagai **File lepas**. File baru muncul sendiri. **Pakai lagu ini** memberi tiap penari
   sebuah tarian, menambahkan file wajah / bibir, dan memilih kamera serta musiknya; kamu tetap bisa
   mengganti file tiap penari setelahnya.
2. **Penari** — kamu selalu ada di daftar; ikon mata menyembunyikanmu hanya di layarmu.
   **+ Salinan** menambahkan salinan dirimu. **+ Pemain** membuka **Klon pemain**: cari pemain mana pun
   dengan nama atau UID, bahkan yang tidak ada di dekatmu, lalu tambahkan sebagai salinan yang hanya
   kamu lihat. **+ Monster** membuka **Tambah monster** (eksperimental: banyak monster hanya menari
   sebagian atau tidak sama sekali, dan yang menari dengan baik ditandai hijau). Sampai 20 salinan.
   Tiap penari mendapat file **Tarian** dan bisa ditambah file wajah, bibir, atau tangan.
3. **Putar** — **Putar semua** memulai semua orang serempak. **Jeda** menahan semua orang di
   posenya, seret linimasa atau ketik waktu untuk melompat, **Putar dari sini** melanjutkan dari
   momen itu, dan **Hentikan** mengakhirinya. **Ulang** mengulang lagunya, dan **Hitung mundur**
   memberimu beberapa detik sebelum mulai.
4. **Simpan setelan** mengingat susunan lagu: siapa yang menari dan di mana mereka berdiri.

- **Posisi** — panah di kartu salinan menggeser dan memutarnya sampai 50 m dari tempatnya, dengan
  slider atau pegangan di dunia yang sama seperti di Gaya › Posisi. **Ke saya**, **Hadap aku**, dan
  **Hadap kamera** adalah pintasan; **Selesai** atau **Esc** mengakhirinya. Tombol kamera melakukan
  hal yang sama untuk **Titik dasar kamera**, titik yang dikelilingi file kamera.
- **Musik** memutar file .wav atau .mp3 lagunya dengan **Volume** sendiri; hanya kamu yang
  mendengarnya.
- **Kamera** memutar file kamera lagunya dan disimpan untuk lagu itu; hanya kamu yang melihatnya.
  **Sembunyikan HUD** menyembunyikan HUD game dan jendela HUD dari mod-mu selama diputar, tapi
  jendela Studio Gerak tetap terbuka.
- **Mulut** bergerak mengikuti file wajah / bibir lagunya. Kalau ada yang terlihat aneh, **Lainnya ›
  Perbaikan gerak…** bisa menurunkan lengan yang masuk ke badan (**Perbaiki lengan**), membuka mulut
  lebih lebar, atau menggeser waktunya.

## Lokasi file

Studio Foto menyimpan filenya di folder game, di `stellar\plugindata\stellar.photostudio.data`:

- `motions` — lagu dan tarian untuk Studio Gerak.
- `poses` — file pose MMD untuk Gaya › File MMD.

File dari versi sebelumnya dipindahkan ke sana secara otomatis pada kali pertama.

## Meminimalkan dan menutup

- **–** di panel mengecilkannya jadi strip kecil tanpa mengubah apa pun.
- **✕** di panel atau strip, atau **Ctrl+Shift+F10**, menutup Studio Foto sepenuhnya: keluar
  dari kamera bebas, membatalkan pembekuan, mereset orang dan lampu yang di-pose, dan
  menampilkan semua yang kamu sembunyikan. Kalau ada salah satu dari itu yang masih berjalan,
  kotak kecil **Tutup Photo Studio?** menyebutkan apa yang akan berakhir, dengan **Batal** dan
  **Tutup**.
- Di mode foto game itu sendiri, strip ringkas berisi tampilanmu, beberapa slider, **Tangkap**
  dan **Panel penuh** (matikan di Tangkap → Mode foto game).
- Saat Studio Foto ditutup, pil adegan dan kamera menunjukkan tombol untuk membukanya lagi.
