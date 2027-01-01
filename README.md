<div align="center">

# SIMRS

**Sistem informasi rumah sakit, dari loket pendaftaran sampai buku besar.**<br>
Dibangun untuk RS umum kelas C di Indonesia, dengan SATUSEHAT dan BPJS tersambung sejak awal.

![Status: preview](https://img.shields.io/badge/status-preview-orange)
![Platform: Windows dan Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue)
![.NET 10](https://img.shields.io/badge/.NET-10-512bd4)
![PostgreSQL 16 dan 17](https://img.shields.io/badge/PostgreSQL-16%20%7C%2017-336791)
![Lisensi: uji coba](https://img.shields.io/badge/lisensi-uji%20coba-lightgrey)

[Coba sendiri](#coba-sendiri) ·
[Fitur](#yang-sudah-didukung) ·
[Integrasi](#integrasi-nasional) ·
[Video](#video-skenario) ·
[Beri masukan](#memberi-masukan) ·
[Lisensi](#lisensi-dan-pihak-ketiga)

<img src="gambar/lembar-kerja-dokter.png" alt="Lembar kerja dokter: identitas, tanda vital, alergi, dan episode kehamilan pasien dalam satu layar" width="860">

</div>

> *SIMRS is a hospital information system for mid-size Indonesian hospitals: EMR, pharmacy,
> billing, accounting, with SATUSEHAT (HL7 FHIR R4) and BPJS integration. This repository
> distributes free trial builds for Windows and Linux. Documentation is in Indonesian.*

> [!WARNING]
> **Ini versi uji coba, bukan untuk pelayanan pasien sungguhan.** Jangan memasukkan data
> pasien sungguhan. Semua data di sini karangan. Lisensinya melarang pemakaian klinis
> sampai ada kesepakatan terpisah ([butir 8](LICENSE.txt)).

## Apa ini

SIMRS adalah aplikasi web yang berjalan di jaringan lokal rumah sakit. Satu sistem memegang
pendaftaran, rekam medis elektronik, penunjang, farmasi, logistik, kasir, klaim, akuntansi,
dan kepegawaian. Datanya tersimpan di PostgreSQL milik Anda sendiri.

Sasaran rancangannya **rumah sakit umum kelas C, swasta, sekitar 120 tempat tidur, bekerja
sama dengan BPJS**. Aturan yang membentuknya: UU 44/2009 dan Permenkes 82/2013 (SIMRS
wajib), Permenkes 24/2022 (rekam medis elektronik), serta SE Menkes 1030/2023 (integrasi
ke SATUSEHAT).

### Kenapa layak dicoba

| | |
|---|---|
| **Satu sistem, satu basis data** | Biaya yang lahir dari pelayanan masuk jurnal lewat aturan posting yang bisa diaudit. Tidak ada input ulang antara kasir dan akuntansi |
| **Data medis mengacu ke SATUSEHAT** | Isian di layar dan kode yang dipilih petugas disusun menurut playbook dan petunjuk teknis SATUSEHAT, jadi yang dicatat sekali sudah membentuk data yang diminta saat dilaporkan. [Selengkapnya](#mengacu-ke-satusehat) |
| **Integrasi bukan tempelan** | SATUSEHAT dan BPJS berangkat lewat antrean di latar belakang. Pelayanan tidak menunggu server luar, dan tetap jalan saat internet putus |
| **Keselamatan pasien di dalam alur** | Peringatan alergi menahan peresepan. Darah tanpa uji silang serasi tidak keluar. Nilai kritis laboratorium menuntut tindak lanjut |
| **Jejak audit dan hak akses** | Siapa membuka data apa tercatat, termasuk yang hanya membaca. Izin diatur per peran. Akun administrator tidak bisa mengerjakan pelayanan, itu disengaja |
| **Berjalan di server Anda** | Tidak ada data yang dikirim ke pembuatnya. Sistem baru menghubungi pihak luar bila Anda sendiri menyalakan integrasinya |
| **Dibuktikan, bukan diklaim** | Lihat [bagian bukti](#bagaimana-kami-membuktikannya): tur otomatis di peramban sungguhan dan pengujian terhadap gerbang sandbox Kemenkes |

## Tangkapan layar

Gambar di halaman ini berasal dari satu uji coba pada **1 Desember 2026**: satu kunjungan pemeriksaan
kehamilan, dari pendaftaran sampai kasir dan pengiriman ke SATUSEHAT. Pasiennya karangan, dan nama tenaga
kesehatan uji disamarkan. Layar lainnya, termasuk akuntansi, dapat ditonton di [video](#video-skenario).

<table>
<tr>
<td width="50%"><img src="gambar/asuhan-kehamilan.png" alt="Asuhan kehamilan: usia kehamilan, taksiran persalinan, dan sebaran kunjungan per trimester"><br><sub><b>Asuhan kehamilan.</b> Taksiran persalinan, faktor risiko, dan sebaran kunjungan per trimester.</sub></td>
<td width="50%"><img src="gambar/kasir.png" alt="Kasir: tagihan pasien yang sudah lunas dan rekap setoran"><br><sub><b>Kasir.</b> Tagihan per pasien dan rekap setoran menurut cara bayar.</sub></td>
</tr>
</table>

## Yang sudah didukung

Lebih dari 300 layar, dikelompokkan dalam modul menurut bagian menunya. Menu hanya
menampilkan layar yang boleh dibuka peran Anda.

| Bagian | Yang bisa dikerjakan |
|---|---|
| **Pelayanan** | **Pendaftaran** (pasien baru, penggabungan berkas ganda, kontrol ulang, rencana rawat inap, SEP BPJS). **Antrean** poliklinik dan papan ruang tunggu. **IGD** (triase, pasien tak dikenal, keputusan dokter). **Rawat inap** (CPPT, papan tempat tidur, obat stok ruangan). **Kamar operasi**, **kamar bersalin**, asuhan kehamilan dan nifas. **Register** TB, HIV, dan penyakit lain. **Rujukan** masuk dan keluar. **Rekam medis**: SOAP, diagnosis ICD-10, alergi, resume medis, adendum, lampiran pindaian, persetujuan tindakan, koding, sertifikat kematian |
| **Penunjang** | **Laboratorium** (spesimen, nilai rujukan per kelompok umur, nilai kritis, antarmuka alat). **Radiologi** (worklist DICOM, sisi kanan atau kiri, citra dibuka dari arsip rumah sakit atau SATUSEHAT, kelengkapan pengirimannya diperiksa). Dokter diberi tahu bila **hasil dikoreksi**. **Bank darah**. **Gizi** (asuhan gizi terstandar) dan **dapur** (porsi per waktu makan). **Rehabilitasi medik**. **Sterilisasi pusat** dan **binatu** |
| **Farmasi dan logistik** | **Apotek**: kaji resep, racikan, alat kesehatan, penjualan bebas, stok dilacak per batch dan diambil menurut tanggal kedaluwarsa terdekat, pemeriksa kedua obat high alert, penanda obat mirip (LASA), laporan dan pemusnahan narkotika. **Pengadaan**: permintaan, pesanan, persetujuan berjenjang, utang usaha, retur. **Persediaan**: penerimaan, distribusi ke depo, stok opname, penelusuran batch |
| **Administrasi** | **Kasir**: tagihan, titipan pasien, titipan penunjang. **Klaim dan piutang**: klaim penjamin, koding iDRG dan INA-CBG, pelunasan, umur piutang. **Kepegawaian**: berkas pegawai, skala gaji, daftar gaji, THR, PPh 21 beserta berkas untuk Coretax |
| **Keuangan** | **Kas dan bank**: bukti kas, rekening, transfer antar-rekening, rekonsiliasi bank, pinjaman bank. **Buku besar** menurut PSAK: jurnal otomatis dan manual, bagan akun dan aturan posting, cadangan kerugian piutang, aset tetap dan penyusutan, kunci buku. **Remunerasi**: kebijakan jasa pelayanan (bobot tiap peran per layanan, porsi jasa BPJS per lini) dan jasa pelayanan dokter, yang dicatat saat tagihan terbit (BPJS: saat klaim dibayar). **Pajak**: PPN keluaran dan masukan, SPT Masa PPN, PPh 21 masa, PPh 23 dan 4 ayat (2), rekonsiliasi fiskal, pajak tangguhan. **Laporan keuangan**: neraca saldo, neraca, laba rugi per lini layanan, arus kas, perubahan ekuitas, sasaran pendapatan |
| **Manajemen dan mutu** | Dasbor direksi, indikator mutu, laporan SIRS (RL), insiden keselamatan pasien, pencegahan infeksi (PPI), kecelakaan kerja (K3RS) |
| **Sistem** | Master data (tenaga kesehatan, jadwal praktik, layanan dan tarif, katalog obat dan barang, pemasok, penjamin, formulir asesmen, dan lainnya). Pengguna, peran dan izin, jejak audit, pemantauan integrasi, kesehatan cadangan, masa simpan arsip |

Tampilan responsif, jadi visite dokter bisa memakai tablet. Aplikasi seluler terpisah
sengaja tidak dibuat.

## Integrasi nasional

Dua hal berlaku untuk semuanya:

- **Bawaannya mati.** Integrasi baru menyala bila Anda mengisi kredensialnya sendiri.
  Kredensial itu diterbitkan Kemenkes dan BPJS, bukan oleh paket ini.
- **Sistem berjalan penuh tanpanya.** Pengiriman ke luar selalu lewat antrean di latar
  belakang. Kegagalan di sisi luar tidak pernah membatalkan kunjungan.

Kolom *Keadaan* menjawab satu pertanyaan: **seberapa jauh integrasinya sudah dibuktikan.**

| Integrasi | Fungsinya | Keadaan (26 Des 2026) |
|---|---|---|
| **SATUSEHAT** (HL7 FHIR R4) | Data master dan data klinis tiap kunjungan, resume medis, tagihan. Di loket pendaftaran, NIK pasien dicek ke MPI SATUSEHAT dan didaftarkan di sana bila belum ada. Di lembar kerja ada juga tombol **SATUSEHAT Rekam Medis (SSRME)**: minta persetujuan pasien, akses darurat IGD, dan pembukaan rekam medis nasional oleh dokter penanggung jawab | **Terbukti di sandbox Kemenkes.** Produksi menunggu registrasi sistem rekam medis ke Kemenkes dan kredensial produksi |
| **SATUSEHAT Webhook** | Menerima jawaban penjamin (eligibilitas, persetujuan, hasil klaim) | Penerima dan pembuka pesan terenkripsi (HPKE) ada, diuji dengan vektor RFC 9180. **Kiriman sungguhan dari Kemenkes belum pernah terlihat** |
| **DICOM Router Kemenkes** | Menerbitkan `ImagingStudy` dari citra modalitas. Citranya dibaca kembali dari SATUSEHAT dan dibuka di layar SIMRS, tanpa PACS | **Terbukti di sandbox** dengan router resmi rilis 17 Desember 2026 (26 Des 2026), memakai citra buatan. Router dipasang terpisah |
| **Arsip citra** (Orthanc, opsional) | Menyimpan gambar radiologi di rumah sakit. SIMRS membandingkan isinya dengan SATUSEHAT, mengirim ulang gambar yang kurang, dan membuka gambar bagi dokter dari arsip | **Terbukti di sandbox** bersama router resmi, termasuk saat internet putus dan router kehilangan gambarnya (26 Des 2026). Alatnya tiruan dan citranya buatan, **belum dengan alat radiologi sungguhan**. Butuh mesin Linux tersendiri; pemasangnya ikut di dalam zip |
| **BPJS VClaim** | Kepesertaan, rujukan, SEP, surat kontrol, rencana kontrol, PRB | Dibangun menurut dokumentasi resmi, alamatnya diadu ke gerbang BPJS, diuji dengan simulator. **Belum dengan kredensial rumah sakit sungguhan** |
| **BPJS Antrean Online** | Nomor antrean dan waktu tiap tahap pelayanan | Sama dengan VClaim. Sisi masuk (Mobile JKN memanggil rumah sakit) **belum dibuat** |
| **BPJS Aplicares** | Ketersediaan tempat tidur untuk Mobile JKN | Sama dengan VClaim |
| **BPJS i-Care JKN** | Riwayat pelayanan peserta di layar dokter | Dibangun, alamat endpoint-nya belum terbukti |
| **E-Klaim** (iDRG dan INA-CBG) | Data klaim dari kunjungan, koding iDRG lalu INA-CBG, grouping, top-up, Special CMG, final, dan lembar klaim, lewat aplikasi E-Klaim di jaringan rumah sakit | Diuji terhadap aplikasi **E-Klaim 5.10.9 sungguhan** yang terpasang di komputer pengembang, dengan setelan latihan Kemenkes (rumah sakit tiruan): ke-25 kriteria **DO Uji Coba iDRG** dijalankan berurutan (video **iDRG 1**), beserta tautan kunjungan SATUSEHAT. Tombol kirim klaim ke pusat data tidak pernah ditekan. **Belum di rumah sakit sungguhan.** Sistem ini tidak pernah menggrup sendiri |
| **SISRUTE** | Rujukan antar-fasilitas | Diuji dengan simulator menurut dokumentasi resmi |
| **SIRANAP** | Ketersediaan tempat tidur per kelas | Diuji dengan simulator. **Protokolnya belum diverifikasi ke API sungguhan** |
| **Alat laboratorium** (HL7 v2) | Hasil alat masuk sebagai draf lembar hasil | Diuji dengan simulator alat |
| **Worklist radiologi** (DICOM) | Jadwal pemeriksaan ke modalitas | Diuji dengan simulator modalitas |

Siapa menerbitkan kredensial apa, ada di [PIHAK-KETIGA.md](PIHAK-KETIGA.md#4-layanan-luar-yang-butuh-izin-penyelenggaranya).

### Mengacu ke SATUSEHAT

Bagian medis SIMRS dibangun dengan SATUSEHAT sebagai acuan. Isian yang tampil di layar, kode
yang dipilih petugas, dan urutan pencatatannya disusun supaya memenuhi data yang diminta
SATUSEHAT. Petugas mencatat sekali, dan bahan laporannya ikut terbentuk.

Acuannya, dari yang paling berwenang:

1. **Halaman interoperabilitas** tiap modul: apa yang dikirim dan urutannya.
2. **Petunjuk teknis dan playbook** tiap modul: ruas mana yang wajib.
3. **Lampiran terminologi**: daftar nilai berkode (KFA, KPTL, LOINC, SNOMED CT, dan lainnya).
4. **Koleksi Postman** resmi: bentuk muatan yang terbukti diterima.
5. **Gerbang SATUSEHAT**: hakim terakhir. Sebuah muatan baru dianggap benar bila gerbang
   menerimanya dan salinannya terbaca kembali dari sana.

**Cakupan.** Seluruh use case dan koleksi Postman yang terbit sampai **15 Desember 2026**
(penarikan terakhir kami) sudah tercakup di dalam sistem dan diuji. Pengujiannya terhadap
gerbang sandbox, atau terhadap simulator bila gerbangnya belum bisa menjawab. Pengecualiannya
tiga macam:

- **Langkah yang menunggu jawaban pihak ketiga.** Penjamin atau BPJS-K belum menerbitkan
  jawabannya di sandbox, faskes tujuan rujukan belum menjawab, atau gerbang tidak menyediakan
  jalur baca. Ada juga hasil verifikasi klaim yang sengaja dimasukkan koder dari berita acara
  penjamin. Muatannya sudah siap, tetapi tidak bisa dibuktikan sampai lawan bicaranya menjawab.
- **Pelayanan luar gedung**, yaitu pemeriksaan kesehatan di UKS dan Posyandu. Itu kami tunda.
- **Unit pengelola darah (UPD)**, yaitu seleksi donor sampai pengolahan komponen darah. Itu kami tunda, karena
  rumah sakit sasarannya memiliki bank darah yang menerima darah dari PMI, bukan unit donor.

Acuan ini **terus berubah**. Kemenkes memperbarui playbook dan koleksi Postman dari waktu ke
waktu, dan aturan gerbang bisa berubah dalam hitungan jam. Integrasi SIMRS diperbarui
mengikutinya, dan perubahan yang berdampak ditulis di catatan rilis. Karena itu angka cakupan
di [bagian bukti](#bagaimana-kami-membuktikannya) selalu bertanggal, dan **belum semua langkah
terpenuhi**.

## Bagaimana kami membuktikannya

Angka di bawah diukur pada **27 Desember 2026** dan akan basi. Tanggalnya sengaja ditulis. Tangkapan dasbor Kemenkes
di bawahnya bertanggal sendiri.

| Yang diukur | Hasil | Cara |
|---|---|---|
| Langkah interoperabilitas SATUSEHAT yang jadi tugas sistem rumah sakit | **509 dari 527** terbukti diterima gerbang sandbox. 18 belum | Daftar langkah resmi Kemenkes per modul (34 modul), diadu mesin dengan bukti dari gerbang. 61 langkah lain dikerjakan pihak lain |
| Jenis pesan yang pernah diterima gerbang | 129 | Berkas bukti ditulis mesin dari antrean sesudah rantai dijalankan |
| Jenis resource di dasbor Monitoring Integrasi SATUSEHAT (sandbox) | **19 dari 19** terisi oleh **satu kunjungan**, rentang 30 Nov sampai 1 Des 2026, diperbarui 1 Des 2026 pukul 08.48 WIB | Dasbor milik Kemenkes di sisi mereka. Pukul 00.14 WIB hari itu seluruh jenisnya masih kosong; sesudah satu kunjungan antenatal dijalankan di aplikasi, semuanya terisi |
| Tur otomatis | **566 tes** di 52 berkas, 32 di antaranya pemotret layar yang hanya dijalankan bila diminta | Peramban sungguhan yang menekan tombol seperti petugas: tes yang hijau berarti tombolnya benar-benar bekerja |

**Di sisi SIMRS**, layar pengiriman per kunjungan menunjukkan apa yang sudah diterima dan apa yang masih
perlu perhatian:

<img src="gambar/pengiriman-satusehat.png" alt="Pengiriman SATUSEHAT satu kunjungan: 39 terkirim, tidak ada yang tertahan atau gagal" width="860">

**Di sisi Kemenkes**, dasbor mereka sesudah kunjungan yang sama:

<img src="gambar/dasbor-monitoring-satusehat.jpg" alt="Dasbor Monitoring Integrasi SATUSEHAT di sandbox: seluruh 19 jenis resource terisi" width="860">

<sub>Dasbor Monitoring Integrasi SATUSEHAT milik Kemenkes (lingkungan sandbox), tangkapan layar pengembang SIMRS,
1 Desember 2026. Angkanya berasal dari uji coba dengan pasien karangan, <b>bukan volume pasien</b>.</sub>

Satu aturan kami: **tes hijau bukan bukti integrasi.** Yang dihitung adalah muatan yang
benar-benar diterima gerbang, dibaca kembali dari salinannya di sana.

## Coba sendiri

Anda butuh **dua hal** di komputer: ASP.NET Core Runtime 10 dan PostgreSQL 16 atau 17.
Aplikasinya sendiri tidak memasang apa pun ke sistem Anda. Ia hanya folder yang dijalankan.

**1. Pasang prasyaratnya** (lewati bila sudah ada)

Windows 10/11 (PowerShell):

```powershell
winget install -e --id Microsoft.DotNet.AspNetCore.10
winget install -e -i --id PostgreSQL.PostgreSQL.17
```

Catat sandi pengguna `postgres` yang Anda tetapkan. Buka ulang terminal sesudahnya.

Ubuntu 24.04 (juga di WSL):

```bash
sudo apt update
sudo apt install -y aspnetcore-runtime-10.0 postgresql unzip
sudo -u postgres psql -c \
  "ALTER USER postgres PASSWORD 'sandi-pilihan-anda'"
```

Distribusi lain: pasang dua komponen itu menurut petunjuknya.

**2. Unduh paketnya** dari halaman [Releases](https://github.com/team-basis/simrs/releases)
dan bongkar ke folder biasa. Satu zip yang sama dipakai di Windows dan Linux.

**3. Jalankan sekali** (`jalankan.bat` di Windows, `bash jalankan.sh` di Linux). Ia membuat
`setelan.json` lalu berhenti.

**4. Isi dua hal di `setelan.json`**: sandi PostgreSQL Anda, dan sandi administrator pertama
(minimal 10 karakter).

**5. Jalankan lagi.** Start pertama memakan beberapa menit karena aplikasi membuat basis
data dan menanam katalog. Selesai bila konsol menulis `Now listening on: http://localhost:5000`.

**6. Buka <http://localhost:5000>**, masuk sebagai `admin`, ikuti ganti sandi dan pasang
aplikasi autentikator. Lalu buka **Pengaturan → Rumah sakit & akses → Data contoh** dan tekan **Isi Data Contoh**.
Dalam kira-kira satu menit terisi poliklinik, dokter, jadwal, stok, 40 pasien karangan, dan
satu akun per peran. Layar itu menampilkan daftar akunnya.

Panduan lengkapnya, termasuk pemecahan masalah: **[docs/PANDUAN.md](docs/PANDUAN.md)**
(juga ada di dalam zip).

### Yang perlu diketahui

- **Akun demo bersandi awal sama, tertulis di layar, dan wajib diganti saat pertama masuk.** Jangan
  membuka aplikasi ke jaringan yang tidak Anda percayai.
- **Dari komputer lain**, aplikasi menolak HTTP dan meminta HTTPS. Isi rekam medis tidak
  boleh lewat jaringan tanpa enkripsi. Di komputer yang sama, `localhost` tidak butuh sertifikat.
- **Zona waktu** bawaannya WIB. Bila komputer Anda berzona lain, aplikasi berhenti dengan
  pesan yang jelas. Ubah `TimeZone` di `setelan.json` (`Asia/Makassar` untuk WITA, `Asia/Jayapura` untuk WIT).
- **Memperbarui**: bongkar zip baru ke folder baru, salin `setelan.json`, jalankan. Selama masa
  pratinjau, **tiap versi dimulai dari basis data kosong**: arahkan `ConnectionStrings` ke basis
  data baru, karena data pratinjau sebelumnya tidak dibawa. Setelan dari Preview 3 perlu ditambah satu
  baris ([panduan](docs/PANDUAN.md#memperbarui-ke-versi-baru)).
- **Yang sudah dicoba**: aplikasinya berjalan di Windows 11 (tempat ia dikembangkan) dan di
  Linux. Langkah Ubuntu 24.04 di atas sudah dijalankan dari distro bersih sampai data contoh
  tertanam. Perintah `winget` baru diperiksa terhadap katalognya. macOS **belum diuji**.

## Rilis

Tiap rilis di halaman [Releases](https://github.com/team-basis/simrs/releases) memuat:

| Berkas | Isinya |
|---|---|
| `simrs-<versi>.zip` | Aplikasi, peluncur Windows dan Linux, contoh setelan, panduan, pemasang arsip citra (opsional), lisensi, daftar komponen pihak ketiga |
| `simrs-<versi>.sbom.cdx.json` | SBOM (CycloneDX): daftar pustaka pihak ketiga di dalam paket, untuk pemindai keamanan. Tidak dibutuhkan untuk memasang |
| `SHA256SUMS.txt` | Sidik jari berkas untuk memeriksa unduhan Anda |
| Catatan rilis | Yang berubah, hasil pengukuran, dan batasan versi itu |

Periksa unduhan Anda:

```powershell
# Windows
(Get-FileHash simrs-<versi>.zip -Algorithm SHA256).Hash
```
```bash
# Linux
sha256sum -c --ignore-missing SHA256SUMS.txt
```

Versi tertulis di bawah layar masuk dan di `VERSI.txt`. Sebutkan versi itu saat melapor.
Seluruh rilis ditandai **preview**: sesuatu bisa berubah antarversi.

## Video skenario

Baru mengenal SIMRS? Mulai dari **[SIMRS dalam 3 menit](https://youtu.be/m2v28btZ4gw)**: seluruh unit
rumah sakit, SATUSEHAT, akuntansi, persediaan, remunerasi, penggajian, dan aset tetap dalam satu video pendek.

Video skenario di bawah menjalankan aplikasinya langsung, dengan narasi, dan seluruh datanya karangan. **S0**
memperlihatkan paket yang baru dipasang sampai siap dipakai. **S1** sampai **S5** pelayanan
pasien, dari rawat jalan sampai rawat inap, operasi, pulang atas permintaan sendiri, dan
persalinan.
**AK1** dan **AK2** memperlihatkan jurnal akuntansi yang lahir dari kegiatan rumah sakit,
beserta pekerjaan bagian akuntansinya. **SATUSEHAT** memperlihatkan pengiriman ke SATUSEHAT yang menyala.
**Laboratorium dan radiologi** serta **Arsip citra** memperlihatkan pemeriksaan penunjang yang sampai ke SATUSEHAT.
**iDRG 1** dan **iDRG 2** memperlihatkan klaim BPJS dari SIMRS ke aplikasi E-Klaim sungguhan, menurut DO 25 Kriteria Uji Coba iDRG.

| Video | Isinya | Tonton |
|---|---|---|
| **S0** | Dari paket yang baru diunduh sampai aplikasi siap dipakai | [Tonton](https://youtu.be/wVcS1q4viYw), 8 menit |
| **S1** | Rawat jalan poli umum dengan dua pasien: pendaftaran, pemeriksaan, penahanan alergi, laboratorium, radiologi, farmasi, kasir | [Tonton](https://youtu.be/_HOl75SaXoM), 18 menit |
| **S2** | IGD: pasien tak dikenal ditangani tanpa menunggu identitas, obat dari troli, identitas dilengkapi pada berkas yang sama, tagihan lunas | [Tonton](https://youtu.be/eGOlacXyW50), 11 menit |
| **S3** | IGD ke rawat inap ke operasi ke pulang, dengan obat pulang dari depo farmasi rawat inap, resume medis, dan satu tagihan untuk IGD dan rawat inapnya (satu tagihan itu belum ada di Preview 5, menyusul di rilis berikutnya) | [Tonton](https://youtu.be/ZdFD1HyvLGM), 25 menit |
| **S4** | Rawat inap, pasien pulang atas permintaan sendiri: siapa yang menyatakan tercatat, surat pernyataan tercetak, obat pulang diserahkan, tagihan lunas, pernyataannya masuk antrean SATUSEHAT | [Tonton](https://youtu.be/jaPZ4P2czdA), 10 menit |
| **S5** | Kehamilan, persalinan, bayi baru lahir, dan nifas: pemeriksaan kehamilan, persalinan di kamar bersalin, bayi berberkas sendiri dan dirawat gabung, perawatan esensial dan skrining hipotiroid, masa nifas, ibu dan bayi pulang bersama | [Tonton](https://youtu.be/34-QVXeYf0E), 15 menit |
| **AK1** | Akuntansi: jurnal yang lahir dari kegiatan rumah sakit, dari obat diterima sampai klaim BPJS disetujui dan dibayar, dibuka dengan neraca, laba rugi, dan stok awal bulan | [Tonton](https://youtu.be/3AnKe_rLuC0), 16 menit |
| **AK2** | Akuntansi: utang pemasok, aset tetap, gaji, jasa dokter, dan penyusutan, ditutup dengan neraca dan laba rugi dua periode serta kartu stok | [Tonton](https://youtu.be/IafFxzJEcSY), 11 menit |
| **SATUSEHAT** | Uji coba integrasi di sandbox Kemenkes: satu kunjungan antenatal di poli kebidanan, dijalankan enam peran, dari keluhan utama dan keluhan penyerta berkode SNOMED CT sampai penyerahan obat, mengisi ke-19 jenis resource pada Ringkasan Transaksi FHIR, termasuk ImagingStudy lewat DICOM Router. Jawaban `HTTP 201` diperlihatkan dari layar aplikasinya sendiri, dan seluruh resource kunjungan dibaca kembali dari SATUSEHAT dan cocok, ditutup dengan tangkapan dashboard SATUSEHAT hari rekaman | [Tonton](https://youtu.be/G1WxN-Xuo1k), 21 menit |
| **Laboratorium dan radiologi** | Satu pasien dari permintaan pemeriksaan sampai hasilnya dibaca kembali dari SATUSEHAT sandbox: alergi kontras, satu tabung untuk tiga pemeriksaan, dan USG dengan dua belas citra | [Tonton](https://youtu.be/tloSAbgxpT8), 11 menit |
| **Arsip citra** | SIMRS, modalitas, Orthanc, dan DICOM Router: tiga pasien radiologi, masing-masing 20 gambar. Yang pertama berjalan normal, yang kedua internetnya putus, dan yang ketiga server penerimanya terganggu lalu router-nya rusak. Ketiganya sampai lengkap tanpa pasien dipotret ulang | [Tonton](https://youtu.be/7flDw61fXqY), 14 menit |
| **iDRG 1** | Gladi DO 25 Kriteria Uji Coba iDRG: koder casemix membawa empat klaim BPJS dari data kunjungan sampai klaim final tanpa membuka E-Klaim, dan layar E-Klaim dibuka di tiap titik untuk membuktikan datanya sampai dan sama. Termasuk kasus yang tidak bisa dikelompokkan dan kelompok INA-CBG yang gagal, yang tidak bisa difinalkan | [Tonton](https://youtu.be/3jiwsPWMp_0), 33 menit |
| **iDRG 2** | Pelengkap iDRG 1: empat kasus dari panduan *Perhatian Khusus Pengodean iDRG*. PCI pada STEMI, kode lima karakter iDRG yang diganti induknya di INA-CBG, kemoterapi tanpa kode kunjungan kemoterapi yang dibetulkan koder, dan penolakan E-Klaim untuk pasien TB yang belum divalidasi SITB | [Tonton](https://youtu.be/Jf1NbuyKHQ8), 22 menit |

S0 sampai S5, AK1, dan AK2 direkam pada 9 dan 10 Desember 2026 dari **Preview 3**, dan belum direkam ulang untuk
rilis terbaru. Beberapa layar dan langkahnya bisa berbeda dengan paket yang Anda unduh.

S0 sampai S5, AK1, dan AK2 **tidak membuktikan pengiriman ke Kemenkes**: integrasi dimatikan pada rekamannya.
Pengirimannya dibuktikan video **SATUSEHAT**, direkam 18 Desember 2026 dengan pengiriman menyala ke sandbox
Kemenkes: 26 dari 26 resource kunjungannya dibaca kembali dan cocok, tidak satu pun pengiriman gagal. Video itu rekaman uji coba, bukan pernyataan sertifikasi atau
registrasi dari Kemenkes.

**Laboratorium dan radiologi** direkam 24 Desember dan **Arsip citra** 26 Desember 2026, keduanya ke sandbox Kemenkes dengan
DICOM Router resmi, alat radiologi tiruan, dan citra buatan. Gangguan di video Arsip citra dibuat sendiri di komputer uji;
server SATUSEHAT tidak disentuh.

iDRG 1 dan iDRG 2 direkam pada 15 Desember 2026, sebelum rilis terbaru, jadi layar klaimnya bisa sedikit berbeda dengan
paket yang diunduh. E-Klaim berjalan di komputer pengembang, ID Kunjungan diambil dari SATUSEHAT lingkungan uji coba,
dan klaim tidak dikirim ke Kementerian Kesehatan maupun BPJS. Keduanya rekaman uji coba, bukan pernyataan lulus
onboarding iDRG dari Kemenkes.

## Memberi masukan

Kode sumber tidak dibuka, jadi yang kami minta dari Anda adalah **masukan**. Itu yang
menentukan ke mana sistem ini berkembang.

| Anda ingin | Pakai |
|---|---|
| Melaporkan yang **rusak** | [Laporan galat](https://github.com/team-basis/simrs/issues/new?template=bug.yml) |
| Melaporkan yang **membingungkan** atau terlalu panjang | [Pengalaman mencoba](https://github.com/team-basis/simrs/issues/new?template=pengalaman-uji.yml) |
| Mengusulkan **fitur atau perubahan alur** | [Saran](https://github.com/team-basis/simrs/issues/new?template=saran.yml) |
| **Bertanya**, berdiskusi, berbagi cerita | [Discussions](https://github.com/team-basis/simrs/discussions) |
| Melaporkan **kerentanan** | [Kebijakan keamanan](SECURITY.md), jangan di issue publik |

**Yang paling kami cari dari orang rumah sakit**: alur yang tidak sesuai kenyataan di unit
Anda, istilah yang tidak dipakai di tempat Anda, laporan yang Anda butuhkan, dan aturan
regulasi yang kami tafsirkan keliru. Sebutkan **peran Anda**. Layar yang sama terlihat
berbeda dari tiap meja.

**Jangan pernah melampirkan** data pasien sungguhan, isi `setelan.json`, sandi, atau
token. Aturan lengkapnya di [CONTRIBUTING.md](CONTRIBUTING.md).

## Lisensi dan pihak ketiga

### Lisensi SIMRS: uji coba

Hak cipta © 2026 Basis. Teks lengkap: **[LICENSE.txt](LICENSE.txt)**.

| Boleh | Tidak boleh |
|---|---|
| Memasang dan menjalankan di komputer Anda atau organisasi Anda, gratis, untuk mencoba dan menilai | Memakainya untuk pelayanan pasien sungguhan atau memasukkan data pasien sungguhan |
| Membagikan paket **utuh dan tidak diubah** beserta lisensinya | Menjual, menyewakan, atau menarik biaya atas paket ini |
| Mengirim masukan. Kami boleh memakainya tanpa kewajiban apa pun kepada Anda | Mengubah, membongkar (dekompilasi), atau membuat karya turunan. Kode sumber tidak termasuk dalam lisensi |

Pemakaian untuk pelayanan sungguhan memerlukan **kesepakatan tersendiri**. Hubungi
basisapp.admin@gmail.com. Perangkat lunak ini diberikan apa adanya, tanpa jaminan.

### Komponen dan layanan pihak lain

SIMRS memakai pustaka sumber terbuka, menanam katalog terminologi milik penerbit lain, dan
tersambung ke layanan yang butuh izin penyelenggaranya. Semuanya ada di
**[PIHAK-KETIGA.md](PIHAK-KETIGA.md)**. Ringkasnya:

| Hal | Ringkasan |
|---|---|
| **Pustaka** | Entity Framework Core, Npgsql, Firely SDK (FHIR), ClosedXML, QRCoder, Tabulator, Tailwind CSS, dan lainnya. Lisensinya MIT, Apache-2.0, BSD-3-Clause, PostgreSQL License, atau SIL OFL. Tiap pustaka tetap tunduk pada lisensinya sendiri |
| **Yang Anda pasang sendiri** | ASP.NET Core Runtime 10 (MIT) dan PostgreSQL (PostgreSQL License). Tidak ikut dalam paket |
| **Terminologi** | ICD-10, ICD-9-CM, LOINC, SNOMED CT (sebagian kecil), KFA, KPTL, kewilayahan. Milik penerbitnya, ditanam dari terbitan Kemenkes |
| **SNOMED CT** | Indonesia anggota SNOMED International. Pemakaian di negara anggota tidak berbayar, tetapi pemakaiannya didaftarkan lewat kanal resmi |
| **Layanan luar** | SATUSEHAT, BPJS, E-Klaim, SISRUTE, SIRANAP butuh kredensial dari penyelenggaranya. Paket ini tidak membawa kredensial siapa pun |

> This material contains content from LOINC (http://loinc.org). LOINC is copyright
> Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes
> (LOINC) Committee and is available at no cost under the license at
> http://loinc.org/license. LOINC® is a registered United States trademark of
> Regenstrief Institute, Inc.

SIMRS dibuat secara mandiri. Ia **tidak berafiliasi dengan dan tidak disahkan oleh** Kemenkes
atau BPJS Kesehatan.

## Yang belum ada, dan yang sengaja tidak dibuat

**Belum ada**

- Pemakaian dengan **kredensial produksi** SATUSEHAT dan BPJS. Untuk SATUSEHAT, itu
  menunggu registrasi sistem rekam medis ke Kemenkes.
- **Langkah SATUSEHAT yang menunggu jawaban pihak ketiga**, dan **pelayanan luar gedung**
  (UKS dan Posyandu). Rinciannya di [bagian Mengacu ke SATUSEHAT](#mengacu-ke-satusehat).
- **Antrean Online sisi masuk**: Mobile JKN memanggil rumah sakit untuk jadwal dan nomor antrean.
- **Verifikasi DPJP atas catatan perawat** dan catatan farmasi klinis. Itu keputusan komite medis.
- **Pengenalan teks (OCR)** pada lampiran pindaian, dan pemindaian langsung dari alat.

**Sengaja tidak dibuat**

- **Arsip citra radiologi (PACS) buatan sendiri.** Arsipnya memakai Orthanc, atau PACS yang sudah ada. SIMRS mengurus
  worklist, kelengkapan gambarnya, dan menerbitkan `ImagingStudy` lewat DICOM Router.
- **Aplikasi seluler.** Web responsif di tablet sudah cukup untuk visite dokter.
- **Menggrup iDRG atau INA-CBG sendiri.** Pengelompokan dikerjakan aplikasi E-Klaim milik Kemenkes.

## Pertanyaan yang sering muncul

**Bisakah dipakai di rumah sakit kami sekarang?**
Belum untuk pelayanan sungguhan. Lisensi uji coba melarangnya, dan integrasi produksi
belum dibuktikan. Untuk menjajaki pemakaian sungguhan, hubungi basisapp.admin@gmail.com.

**Kenapa kode sumbernya tidak dibuka?**
Pada tahap preview, kode sumber tetap privat dan lisensi melarang perubahan. Pendapat Anda
soal ini kami baca di [Discussions](https://github.com/team-basis/simrs/discussions).

**Apakah data saya dikirim ke pembuatnya?**
Tidak. Aplikasi berjalan di komputer Anda dan menyimpan data di PostgreSQL Anda. Ia baru
menghubungi pihak luar bila Anda menyalakan sebuah integrasi dan mengisi kredensialnya.

**Perlu internet?**
Hanya untuk mengunduh paket dan prasyaratnya. Dipakai sehari-hari, aplikasi ini tidak
membutuhkannya.

**Windows atau Linux?**
Keduanya. Zip-nya sama. Lihat [bagian pemasangan](#coba-sendiri).

**Di mana dokumentasi lengkapnya?**
[docs/PANDUAN.md](docs/PANDUAN.md) untuk pemasangan dan penggunaan awal.

## Isi repositori ini

| Berkas | Isinya |
|---|---|
| [docs/PANDUAN.md](docs/PANDUAN.md) | Panduan memasang dan mencoba |
| [LICENSE.txt](LICENSE.txt) | Lisensi uji coba |
| [PIHAK-KETIGA.md](PIHAK-KETIGA.md) | Komponen, katalog, dan layanan pihak lain |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Cara memberi masukan |
| [SECURITY.md](SECURITY.md) | Melaporkan kerentanan |
| [Releases](https://github.com/team-basis/simrs/releases) | Paket yang bisa diunduh |

Kode sumber aplikasi dikelola secara privat.
