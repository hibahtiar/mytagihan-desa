# MyTagihan Desa 5.1 · BPJS Ketenagakerjaan KC Pamekasan

Versi 5.1.1 · bagian dari LENSA Suite · butuh skrip spreadsheet `MyTagihan_Desa.gs` 2.9.2 (Cocokkan laporan dan Rekap tunggakan juga perlu `Hub.gs` 1.12.0 di LENSA PK).
Menu bisa dimatikan per peran dari LENSA PK › Perangkat & pengguna (perlu `MyTagihan_Desa.gs` server 2.6.2).

Iuran pekerja desa Kab. Pamekasan (Aparat, BPD, BUMDes, LKD, Lembaga Adat, Pekerja Rentan): mutasi peserta,
tagihan bulanan/triwulanan, Trf Bank Jatim, laporan cakupan. Konsepnya sama dengan LENSA PK 2.0.

**Kode di folder ini publik, tetapi tidak berisi data apa pun.** Data peserta (NIK, nama) hanya ada di
spreadsheet MyTagihan milik Anda dan di browser perangkat Anda (selalu tersandi PIN).

- `index.html` — satu aplikasi untuk komputer dan HP. Isinya tampilan MyTagihan yang sama dengan versi Apps Script
  (Beranda, Cakupan, Pekerja, Tagihan, Pengaturan, Riwayat & Urungkan) ditambah
  **Data & sinkron** (sinkron, PIN, cadangan). Mesin hitungnya file .gs yang sama dengan spreadsheet, dijalankan di
  perangkat, sehingga tetap jalan tanpa sinyal.
  - Komputer (≥ 760 px): menu kiri ungu, isi di tengah, formulir di laci kanan (tutup dengan Esc / klik di luar).
  - HP: menu bawah Beranda · Cakupan · Pekerja · Tagihan · Lainnya (Pengaturan, Grafik & iuran, Data & sinkron, tampilan, Kunci).
- Warna pembeda: **ungu terong #5B2A6E** + aksen kuning padi #F2B544 (LENSA PK = petrol, Monitor SPPG = biru).

## 1. Pasang di GitHub Pages (sekali)
1. github.com → **New repository** → nama `mytagihan-desa` → **Public** → Create.
2. **Add file → Upload files** → unggah semua file di folder ini → Commit.
3. **Settings → Pages** → Deploy from a branch → `main` / `(root)` → Save.
4. Buka `https://<nama-akun>.github.io/mytagihan-desa/` di Chrome/Edge (komputer) dan Chrome (HP) →
   **Pasang / Tambahkan ke layar utama**.

Memperbarui: unggah ulang `index.html` (dan `sw.js` bila berubah) → Commit. Data di perangkat tidak hilang.

## 2. Masuk: satu perangkat = satu akses (sejak 3.4)
Setiap perangkat masuk dengan **kode undangan sekali pakai** yang dibuat di **LENSA PK › Perangkat & pengguna**
(pilih aplikasi MyTagihan Desa), dan mendapat kunci sendiri sehingga bisa dicabut satu per satu dari LENSA PK.
Perangkat yang belum terdaftar tidak bisa membuka data.

- **Perangkat lama** (sudah tersambung dengan KUNCI bersama): tidak perlu apa-apa. Setelah `MyTagihan_Desa.gs` 2.5
  terpasang, perangkat terdaftar otomatis saat sinkron berikutnya. KUNCI lama berlaku 14 hari sejak pembaruan
  (atau sampai dimatikan dari LENSA PK).
- **Perangkat baru**: buka alamat aplikasi → tempel pesan / kode undangan (`MTD.…`) → **Masuk**.
- **Dicabut** dari LENSA PK: data MyTagihan (NIK, nama peserta) di perangkat itu dihapus saat ia tersambung.
  **Nonaktifkan setelah terkirim** menerima perubahan terakhirnya dulu; **Cabut sekarang** menolak semua kiriman.
- Perangkat yang **7 hari tidak sinkron** terkunci (data tetap ada) sampai sinkron berhasil.
- **Keluar**: Data & sinkron › Keluar dari perangkat ini (perubahan dikirim dulu, lalu data dihapus).
- **Hanya lihat**: perangkat dengan hak lihat tidak bisa mengubah data (ditolak di perangkat dan di spreadsheet).
- **Log**: setiap perubahan tercatat di sheet **LOG_AKSES** (waktu, pengguna, perangkat, tindakan, hasil);
  Riwayat aktivitas dan kolom "Dicatat Oleh" memakai nama pengguna perangkat. Daftar perangkat di sheet **PERANGKAT**.

Sambungan ke LENSA PK (sekali, di laptop): menu **MyTagihan Desa › Aplikasi 3.0 (GitHub) › Kunci admin untuk LENSA PK**
→ di LENSA PK › Perangkat & pengguna › MyTagihan Desa: tempel alamat /exec deployment sinkron + kunci admin itu.

Setelah tersambung: sinkron otomatis saat aplikasi dibuka, tiap 5 menit, dan 3 detik setelah setiap perubahan.
Sejak 4.1 (skrip 2.6) yang ditarik hanya **baris yang berubah**, bukan seluruh sheet; bila isi perangkat ternyata berbeda
dengan spreadsheet, sheet itu ditarik utuh sekali (memperbaiki diri). Galat program di perangkat ikut terkirim (tanpa NIK)
dan tampil di Pusat Kendali LENSA PK.
Tanpa sinyal: perubahan tersimpan di perangkat dan terkirim saat sinyal kembali (tidak tercatat dua kali; ID peserta
dan riwayat sama di HP dan spreadsheet, jadi Urungkan tetap berlaku).

## 3. PIN wajib (sejak 4.0 — perangkat menyimpan NIK)
Setelah masuk, perangkat yang belum ber-PIN langsung diminta **membuat PIN** (4–12 angka, diketik dua kali) sebelum
data tampil; tidak bisa dilewati, dan tidak ada lagi tombol "Lepas PIN". Isi data di perangkat tersandi AES-256 dengan
kunci dari PIN, dan terkunci lagi setelah 15 menit ditinggal. Rumusnya sama dengan LENSA PK dan Monitor SPPG
(kit PIN bersama LENSA Suite); perangkat yang sudah ber-PIN di versi 3.x tetap memakai PIN lamanya.
Ganti PIN: Data & sinkron › **Ganti PIN**. Lupa PIN → "Hapus data di perangkat ini" di layar PIN, lalu masuk lagi
dengan kode undangan: data di spreadsheet tetap utuh.

## IBR dari Gudang (sejak 4.1 · skrip 2.6)
Unggah **Daftar Iuran Belum Rinci** (.xlsx, semua pembina) sekali lewat **LENSA PK › Impor laporan**. Laporan disimpan di
Gudang Laporan KC, lalu saldo IJT NPP desa dikirim otomatis ke spreadsheet MyTagihan (±1 menit; satu NPP dengan beberapa
transaksi dijumlah). Tercatat di Riwayat sebagai "Impor IBR" oleh Gudang LENSA Suite dan bisa diurungkan. Impor IBR
langsung di MyTagihan (Pengaturan › Data IBR) tetap ada sebagai cadangan.

## Yang perlu sinyal
Hitung tagihan, mutasi, impor peserta/IBR, laporan, dan Urungkan jalan di perangkat. Yang dijalankan Google Drive
(perlu sinyal, perubahan dikirim dulu): **arsip .xlsx tagihan**, **template impor Excel**, **daftar arsip**, dan **PDF Lampiran Triwulan** (lanskap). PDF Tagihan, Trf Bank Jatim, dan
Laporan cakupan dibuat di perangkat (juga di iPhone dan tanpa sinyal). Setelah tagihan dibuat, arsip ke Drive dibuat otomatis bila ada sinyal;
bila tidak, tekan **Simpan arsip .xlsx ke Drive** nanti.

## Impor massal per NPP (BUMDes, LKD, LAD, Rentan, …)
Pengaturan › Peserta › **Impor massal per NPP** (atau tombol di menu Pekerja).
Unduh laporan **Daftar Upah Tenaga Kerja** per NPP dari sistem dalam bentuk **PDF** (NIK lengkap), pilih semua file
sekaligus. NPP baru dibuat otomatis lengkap dengan program, acuan upah, dan tarif JKK dari laporan; kelompok & desa
ditebak dari nama badan usaha dan bisa dikoreksi. NPP yang sudah ada dan berbeda: pilih **Ganti** (samakan dengan
laporan, peserta yang tidak ada dinonaktifkan per tanggal pilihan) atau **Tambah saja**. Satu kali simpan = satu
aktivitas di Riwayat (bisa dibatalkan). Unduhan Excel/CSV sistem memotong NIK, jadi barisnya ditolak.
PDF Pekerja Rentan (**Rincian Tenaga Kerja Aktif per Wadah**, tanpa kolom upah) juga terbaca; iurannya memakai acuan
upah kelompok Pekerja Rentan. Nomor HP di PDF itu tidak disimpan.

## NPP gabungan (4.7 · server 2.8.0)
Satu NPP bisa memuat beberapa kelompok, misalnya Kader Posyandu + Kader PKK. Ditandai di **Data NPP** (Kelompok lain di NPP yang
sama) atau saat **impor per NPP** (nama yang memuat dua kelompok dikenali, lalu dipastikan). Desa dihitung ikut di semua kelompok itu,
orangnya dihitung sekali, tagihannya tetap satu per NPP. **Pilah nama** (Profil desa) bersifat pilihan. Pekerja Rentan (BPU) dan
BUMDesma tidak bisa digabung. Kelengkapan desa = 5 kelompok: Aparat, BPD, BUMDes, LKD (cukup salah satu isinya), Pekerja Rentan.

## Cakupan & kotak cari (4.8)
Menu **Cakupan**: kabupaten → kecamatan → desa → nama pekerja, dengan penunjuk lokasi dan tombol sebelum/sesudah. **Semua desa** menampilkan
178 desa sekaligus (program Aparat didahulukan, ketuk untuk rincian tiap kelompok) dengan saringan; **Kelompok** menampilkan desa ikut & total
pekerja, ketuk untuk desa yang belum ikut. Komputer: daftar di kiri, rincian di kanan. **Kotak cari** mencari desa, nama, NIK, atau NPP dari mana saja.
Laporan bertanggal, saringan kelompok, dan LKD dipecah ada di Cakupan › Laporan.

## Cocokkan laporan (4.9 · server 2.9.0 · Hub LENSA 1.12.0)
Laporan **Monitoring** dan **ITW-ITB** diunggah sekali di LENSA PK › Impor laporan; ±1 menit kemudian (dan tiap pagi) Hub mengirimnya ke
spreadsheet MyTagihan. Hanya pembanding, data peserta tidak berubah, tanpa NIK. Di Cakupan › **Cocokkan laporan** dan di tiap desa:
program & pekerja menurut Monitoring (dibandingkan pada tanggal laporannya), NPP nonaktif, NPP yang tidak ada di laporan, bulan terakhir
iuran (kuning belum 1-3 bulan, merah lebih dari 3 bulan), dan lembaga desa yang belum dicatat. **Samakan** mengubah program satu NPP
setelah pengaruh iurannya ditampilkan (bisa dibatalkan lewat Riwayat).

## Beranda, Pekerja, Tagihan (5.0 · server 2.9.1)
- **Beranda**: *Pekerjaan bulan ini* (mutasi, saldo IBR, tagihan, surat; tandanya dibaca dari data, tidak perlu dicentang) dan
  *Perlu perhatian*. Di komputer grafik dan iuran (dulu menu Dasbor) menyatu di Beranda; di HP ada di Lainnya › Grafik & iuran.
- **Pekerja**: cari dulu; daftar nama muncul setelah mencari atau menyaring. Tambah, nonaktifkan, dan riwayat mutasi ada di sini.
  NIK di daftar dan rincian ditutup (4 angka akhir); tekan Tampilkan untuk melihat utuh.
- **Tagihan** tiga langkah: *Pilih* → *Periksa* (angka dihitung, belum ada yang disimpan) → *Hasil* (Excel, Word, PDF, arsip).

## Rekap tunggakan, Desa hampir lengkap, Periksa data, Bagikan (5.1 · server 2.9.2)
- **Rekap tunggakan** (Beranda › Perlu perhatian, Tagihan, atau Cakupan): iuran yang belum dibayar per desa, per kelompok, dan per kecamatan
  beserta perkiraan rupiahnya, unduhan Excel, dan teks WhatsApp. Bulan yang belum dibayar dibaca dari laporan ITW-ITB; rupiahnya =
  pekerja × acuan upah di MyTagihan, dikurangi saldo IBR, tanpa denda. Bulan berjalan tidak dihitung (bisa diikutkan). NPP yang tidak ada di
  ITW-ITB (Pekerja Rentan) atau sudah nonaktif tidak ikut dihitung dan jumlahnya disebutkan.
- **Desa hampir lengkap** (Beranda › Perlu perhatian atau Cakupan): desa yang tinggal kurang satu kelompok, dengan tanda (Belum dihubungi,
  Dihubungi, Siap daftar) dan catatan. Tersimpan di sheet `garapan_desa` (dibuat otomatis) dan sama di semua perangkat. Desanya keluar
  sendiri dari daftar begitu kelompok yang kurang sudah punya pekerja.
- **Periksa data** (menu Pekerja, atau Pengaturan / Lainnya › Peserta): peserta JP yang sudah / segera mencapai usia pensiun (umur dibaca dari NIK, tahap
  usia menurut PP 45/2015), NIK yang janggal, dan kelengkapan NPP. Tidak ada yang berubah sendiri; Bebas JP tetap ditekan petugas.
- **Bagikan** (Cakupan, halaman kecamatan/desa, Rekap tunggakan, Hampir lengkap): ringkasan angka tanpa nama dan NIK, teksnya bisa diubah dulu.

## BUMDesma (tingkat kecamatan)
Kelompok **BUMDesma**: satu NPP per kecamatan, tanpa desa (pilihan Desa terkunci "— tingkat kecamatan —" di Mutasi
dan NPP). Tidak ikut kelengkapan desa; di Laporan cakupan tampil per kecamatan (ada / belum, jumlah peserta).

## Laporan cakupan (peta, heatmap, PDF, presentasi)
Cakupan › Laporan.
- **Peta kecamatan** (atas = utara): warna = keterisian kelompok, yaitu porsi pasangan desa × kelompok yang sudah
  punya peserta. Bisa diganti ke jumlah peserta atau cakupan target (bila target diisi). Ketuk kecamatan untuk rinciannya.
- **Heatmap desa × kelompok** per kecamatan: angka = peserta, merah muda + 0 merah = belum ada. Ketuk desa → profil desa.
- **LKD digabung / dipecah** (Posyandu, PKK, Kartar, RT/RW) di Filter; berlaku untuk tampilan, PDF, dan presentasi.
- **Lingkup**: seluruh kabupaten atau satu kecamatan (untuk rapat / lampiran surat camat).
- **Simpan PDF A4**: tegak, logo BPJS Ketenagakerjaan, tanpa kop dan tanda tangan. Kabupaten: ringkasan + peta +
  tabel, lalu satu halaman per kecamatan (heatmap + kelompok yang belum ada pesertanya). Dibuat di perangkat.
- **Mode presentasi**: layar penuh, geser / panah kiri-kanan, Esc untuk keluar. Kabupaten: sampul, peta & peringkat,
  kelompok, lalu tiap kecamatan. Satu kecamatan: sampul, heatmap, daftar kelompok yang belum ada pesertanya.

## Catatan
- Cadangan: Data & sinkron › Unduh cadangan (.json), terkunci PIN yang sama. Kunci / token perangkat tidak ikut.
- Satu akun GitHub dengan LENSA PK: alamat, simpanan, dan service worker terpisah (`mytagihan-desa-…`).

## Tampilan & huruf (4.6)
- Tampilan Nusantara Modern dan **mode malam**: otomatis gelap saat HP/komputer memakai mode gelap; **Mode malam/terang** di menu Lainnya (HP)
  atau menu samping (komputer), dan **Data & sinkron › Tampilan** (Ikut perangkat / Terang / Malam), diingat per perangkat.
- Huruf **Plus Jakarta Sans** tertanam di index.html (tetap jalan tanpa sinyal), lisensi SIL Open Font License 1.1 — lihat `LISENSI-HURUF.txt`.
