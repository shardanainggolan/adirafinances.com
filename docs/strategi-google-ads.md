# Strategi Google Ads — adirafinances.com

Disusun 11 Desember 2026. Tujuan: mendatangkan **klik WhatsApp** dari orang yang ingin
**gadai BPKB motor atau mobil** lewat Agen AXI Adira Finance, tanpa membuat akun
Google Ads disuspend.

Semua aturan dan angka di dokumen ini diambil dari sumber yang dibaca langsung. Daftarnya
ada di bagian **Sumber** di akhir. Bagian yang merupakan pendapat atau perkiraan diberi
tanda **[Penilaian]**.

---

## 0. Baca ini dulu: syarat yang menentukan boleh atau tidaknya beriklan

### 0.1 Indonesia mewajibkan Verifikasi Layanan Keuangan

Google mewajibkan pengiklan layanan keuangan yang menargetkan Indonesia lolos
**Financial Services Verification**. Aturan ini berlaku sejak **24 Januari 2023**, dengan
OJK sebagai salah satu regulator yang diakui. Verifikasi berlaku untuk *semua format
iklan dan aset*.

Halaman khusus Indonesia menyebut ada tiga jenis pengiklan:

| Jenis | Siapa | Cara verifikasi |
|---|---|---|
| **Authorized advertiser** | Perusahaan yang berizin langsung dari OJK (di sini: PT Adira Dinamika Multi Finance Tbk) | Verifikasi pihak ketiga lewat vendor Google (**G2RS**). Data usaha harus *persis sama* dengan register OJK. |
| **Approved third party** | Pihak yang mempromosikan layanan keuangan **atas persetujuan** perusahaan berizin, tapi tidak berizin sendiri: broker, reseller, afiliasi, agen pemasaran | **Verifikasinya harus dimulai oleh perusahaan berizin** (Adira), yang menjamin bahwa ia menyetujui promosi pihak ketiga itu. Setelah itu pihak ketiga mendaftar langsung ke Google, tanpa G2RS. |
| **Regulation-exempt** | Pihak yang memang tidak wajib berizin | Lewat G2RS, lalu ke Google. |

**Artinya untuk situs ini:** adirafinances.com dikelola **Agen AXI**, bukan Adira, jadi
masuk kategori **approved third party**. Iklan pinjaman ke pengguna Indonesia hanya bisa
tayang kalau **Adira Finance sendiri** memulai verifikasi untuk akun Google Ads Anda dan
menyatakan menyetujui promosi Anda.

### 0.2 Yang harus dilakukan sebelum mengeluarkan uang iklan

1. **Tanyakan ke Adira atau koordinator AXI Anda**:
   - Apakah agen AXI boleh beriklan di Google Ads atas nama Adira?
   - Kalau boleh, apakah Adira bersedia memulai Financial Services Verification untuk
     akun Anda sebagai *approved third party*?

   **[Penilaian]** Banyak perusahaan pembiayaan punya aturan internal tentang iklan
   berbayar oleh agen. Jawaban Adira bisa "tidak boleh". Kalau begitu, **jangan
   beriklan**, dan teruskan jalur SEO yang sudah berjalan.
2. **Simpan bukti tertulis** keagenan dan izin beriklan, berupa surat penunjukan atau
   perjanjian AXI. Dokumen ini satu-satunya pembelaan kalau ada keluhan merek dagang atau
   tuduhan peniruan identitas.
3. **Jangan "mengakali" verifikasi.** Contohnya: membuat akun baru setelah ditolak,
   menyamarkan iklan pinjaman sebagai iklan lain, atau memakai halaman tujuan yang berbeda
   untuk Google dan untuk pengguna. Kebijakan Misrepresentation menggolongkan pelanggaran
   seperti ini sebagai **"egregious"**: akun langsung disuspend tanpa peringatan dan
   **tidak boleh beriklan lagi selamanya**.

### 0.3 Mengapa bagian ini menentukan "kebal suspend"

Penyebab suspend yang paling mungkin untuk situs ini, dari yang paling berat:

| Risiko | Kebijakan Google | Akibat |
|---|---|---|
| Terkesan didukung atau mewakili merek lain tanpa izin ("make it seem like you're supported by another brand… when you're not") | Misrepresentation → *Unacceptable business practices* | **Langsung suspend, permanen** |
| Menyembunyikan identitas atau afiliasi (tidak menyebut bahwa ini situs agen) | Misrepresentation → *Misleading representation* | Iklan ditolak, bisa berujung suspend |
| Beriklan pinjaman tanpa Financial Services Verification | Financial products and services | Iklan tidak tayang |
| Halaman tujuan tidak memuat keterangan wajib pinjaman (tenor, bunga/APR, contoh biaya) | Financial products and services → *Personal loans* | Iklan ditolak |
| Klaim yang tidak bisa dipenuhi ("pasti cair", "tanpa survei", "bunga 0%") | Misrepresentation → *Unreliable claims* / *Unavailable offers* | Iklan ditolak, berulang bisa suspend |
| Keluhan merek dari Adira | Trademarks | Merek dibatasi di teks iklan; peringatan minimal 7 hari sebelum suspend |
| Halaman tujuan error atau tidak bisa dirayapi AdsBot | Destination requirements | Peringatan minimal 7 hari sebelum suspend |

---

## 1. Persiapan halaman sebelum iklan tayang

### 1.1 Keterangan wajib untuk iklan pinjaman

Kebijakan *Personal loans* Google berlaku juga bagi **lead generator** dan pihak yang
menghubungkan konsumen ke pemberi pinjaman. Halaman tujuan iklan wajib menampilkan dengan
jelas:

- **Jangka waktu pengembalian minimum dan maksimum.** Google hanya mengizinkan pinjaman
  dengan pelunasan **61 hari atau lebih**.
- **APR (bunga tahunan) maksimum**, yang umumnya mencakup bunga ditambah biaya. Angka ini
  harus terpisah dari contoh representatif.
- **Contoh representatif total biaya pinjaman**, termasuk semua biaya.
- Untuk produk keuangan secara umum: **alamat fisik** usaha yang menawarkan produk dan
  **semua biaya terkait**. Keterangan ini harus langsung terlihat, tidak boleh
  tersembunyi di balik hover, tab, atau tautan lain.

**Situs saat ini belum memuat bunga per tahun maupun contoh biaya lengkap.** Data yang
dibutuhkan sudah tersedia di halaman resmi Adira SolusiDana (adira.co.id, dibaca
11 Desember 2026):

| Keterangan | Angka resmi Adira |
|---|---|
| Tenor | BPKB motor **12–48 bulan**; BPKB mobil **12–60 bulan** |
| Bunga per tahun (bunga tetap) | BPKB motor **38%–40%**; BPKB mobil **19,5%–26%** |
| Pinjaman | minimal **Rp3.000.000**, maksimal **80% nilai kendaraan**; mobil hingga Rp500 juta |
| Contoh simulasi resmi | Pinjaman Rp10.000.000, 12 bulan. Biaya admin Rp750.000. Asuransi 1,04% × OTR Rp17.000.000 = Rp176.800. Cicilan Rp1.149.000/bulan, total Rp13.788.000. Bunga tetap per tahun 21,83%. Dana diterima Rp10.000.000. |

**Yang perlu ditambahkan ke halaman tujuan:** satu blok "Ringkasan biaya & tenor" yang
menyalin angka di atas, mencantumkan sumbernya (halaman SolusiDana Adira), dan diletakkan
**di layar pertama atau dekat tombol WhatsApp**.

**Catatan penting soal "APR" [Penilaian + hitungan].** Angka Adira adalah **bunga tetap
(flat) per tahun**, bukan APR efektif. Sebagai gambaran, dari contoh resmi di atas
(Rp10 juta, cicilan Rp1.149.000 × 12 bulan, termasuk admin dan asuransi) bunga efektifnya
sekitar **64% per tahun nominal**. Kebijakan Google menyebut APR "umumnya mencakup bunga
ditambah biaya". Karena itu:

1. Tanyakan ke Adira angka **APR/bunga efektif maksimum** resmi yang boleh dipublikasikan.
2. Sampai angka itu ada, tampilkan bunga tetap per tahun **dengan label yang jujur**
   ("bunga tetap per tahun") beserta contoh total biaya lengkap, supaya pengguna bisa
   melihat biaya sebenarnya.

Jangan menghitung dan menerbitkan APR sendiri atas nama Adira.

**Selaraskan juga tabel angsuran di situs.** Tabel referensi di situs memakai tenor
11/17/23/29/35 bulan (motor) dan 11/23/35/47 bulan (mobil), sedangkan halaman resmi Adira
menyebut 12–48 dan 12–60 bulan. Sebelum iklan tayang, pastikan angka di halaman tujuan
tidak bertentangan dengan angka resmi. Kalau tabelnya lebih lama, beri label tanggal dan
"referensi, angka final dari Adira setelah survei".

### 1.2 Identitas dan kejujuran (sudah sebagian ada)

Sudah ada di situs dan **jangan dihapus**:

- Pernyataan "Pembiayaan disalurkan oleh PT Adira Dinamika Multi Finance, Tbk, berizin
  dan diawasi OJK".
- Pernyataan "Website ini dimiliki dan dikelola oleh Agen AXI terdaftar di Adira Finance",
  beserta nama dan ID AXI.
- Halaman `/kebijakan-privasi` dan `/syarat-ketentuan`.

Tambahan untuk halaman tujuan iklan:

- Kalimat **"Situs agen, bukan situs resmi Adira"** di bagian atas, dekat tombol.
- Jangan memakai logo Adira dengan cara yang membuat situs ini terlihat seperti
  adira.co.id.

### 1.3 Halaman mana yang diiklankan

| Halaman | Peran di iklan | Alasan |
|---|---|---|
| **Beranda `/`** | **Halaman tujuan utama** untuk semua kata kunci umum gadai BPKB | Sudah memuat penjelasan, persyaratan, tabel angsuran, kalkulator, dan banyak tombol WhatsApp. Satu halaman lengkap lebih mudah dipatuhkan daripada banyak halaman. |
| **`/simulasi`** | Tujuan untuk kata kunci "simulasi / cicilan / angsuran / tabel" | Sesuai niat pencari yang ingin menghitung dulu |
| Halaman cabang (`/adira-finance-…`) | **Belum** dipakai di tahap awal | Pencari nama cabang biasanya mencari alamat kantor (niat navigasi), bukan agen, sehingga risiko keluhan merek dan klik tanpa lead lebih tinggi. Coba di Tahap 3 setelah ada data. |
| `/tentang`, `/kebijakan-privasi` | Sitelink saja | Menambah kepercayaan |

**[Penilaian]** Pertimbangkan membuat halaman khusus iklan `/ajukan` yang ringkas:

- judul yang sesuai kata kunci;
- blok ringkasan biaya dan tenor (bagian 1.1);
- persyaratan dokumen;
- satu tombol WhatsApp besar;
- pernyataan OJK dan agen.

Halaman ini sebaiknya `noindex` agar tidak bersaing dengan beranda di pencarian organik.

### 1.4 Iklan harus mengarah ke halaman web, bukan langsung ke wa.me

Halaman tujuan harus bisa dirayapi AdsBot dan bukan halaman yang "hanya dibuat untuk
mengirim pengguna ke tempat lain". Arahkan iklan ke halaman situs, lalu biarkan pengunjung
menekan tombol WhatsApp di sana. Cara ini juga yang memungkinkan klik WhatsApp diukur
(bagian 4).

---

## 2. Kata kunci

### 2.1 Cara kerja yang direkomendasikan Google

- Google: *"It's critical to use Smart Bidding with broad match."* Broad match bekerja
  paling baik dengan Smart Bidding karena cakupan pencarian yang luas membantu sistem
  belajar.
- **[Penilaian]** Untuk akun baru di kategori sensitif seperti pinjaman, praktik umum
  adalah **mulai dengan phrase dan exact match** plus daftar kata kunci negatif yang kuat.
  Setelah ada sekitar 30 konversi per 30 hari, uji broad match di satu ad group.

### 2.2 Struktur kampanye dan grup iklan

**Kampanye A — Search · Gadai BPKB Umum** (anggaran terbesar)

| Ad group | Contoh kata kunci (phrase `"…"`, exact `[…]`) | Halaman tujuan |
|---|---|---|
| BPKB Motor | "gadai bpkb motor", "pinjaman jaminan bpkb motor", "dana tunai jaminan bpkb motor", "gadai bpkb motor adira finance" | `/` |
| BPKB Mobil | "gadai bpkb mobil", "pinjaman jaminan bpkb mobil", "dana tunai jaminan bpkb mobil", "gadai bpkb mobil adira finance" | `/` |
| Jaminan BPKB (umum) | "pinjaman jaminan bpkb", "gadai bpkb", "pinjaman dana jaminan bpkb", "kredit multiguna jaminan bpkb" | `/` |
| Simulasi | "simulasi gadai bpkb", "tabel angsuran gadai bpkb", "cicilan gadai bpkb motor", "simulasi pinjaman bpkb mobil" | `/simulasi` |

**Kampanye B — Search · Merek Adira** (anggaran kecil dan terpisah, mulai setelah izin
dari Adira jelas)

| Ad group | Contoh kata kunci | Catatan |
|---|---|---|
| Adira + BPKB | [adira finance gadai bpkb], "gadai bpkb adira", "pinjaman bpkb adira", "solusidana adira" | Menurut kebijakan merek Google, memakai merek sebagai *kata kunci* tidak dibatasi. Memakainya di *teks iklan* bisa dibatasi kalau pemilik merek mengeluh. Pastikan izin Adira ada. |
| Adira umum | [adira finance], [pt adira finance] | Banyak pencari ini nasabah yang ingin bayar angsuran atau menghubungi CS. Pasang negatif yang ketat (2.3) dan pantau laporan istilah penelusuran setiap minggu. |

**Kampanye C (Tahap 3, opsional) — Search · Kota/Cabang**, contohnya "gadai bpkb
cikupa" dan "adira finance tegal", dengan target lokasi di kota tersebut. Halaman
tujuannya halaman cabang yang sesuai. Jalankan hanya setelah Kampanye A punya data
konversi.

**[Penilaian]** **Performance Max, Display, dan Demand Gen tidak disarankan di awal.**
Kontrol atas penempatan dan teksnya lebih sedikit, padahal kategori pinjaman sangat ketat.
Pertimbangkan setelah Search stabil.

### 2.3 Kata kunci negatif (pasang di tingkat akun atau daftar bersama)

Kata kunci negatif mengecualikan istilah pencarian agar iklan fokus pada kata kunci yang
penting. Negatif **tidak** mencocokkan varian dekat, jadi tulis variasinya satu per satu.

| Kelompok | Daftar negatif |
|---|---|
| Nasabah lama / layanan | bayar angsuran, cara bayar, cek angsuran, cek tagihan, virtual account, denda, pelunasan, ambil bpkb, bpkb keluar, customer service, call center, komplain, login, adiraku, aplikasi |
| Cari kerja | loker, lowongan, karir, gaji, kerja di adira, magang |
| Penarikan / masalah | debt collector, tarik motor, penarikan, kendaraan ditarik, lelang, over kredit, oper kredit |
| Bukan produk ini | pegadaian, gadai emas, gadai hp, pinjol, pinjaman online tanpa jaminan, kta, kpr, kredit motor baru, beli motor, dp motor, adira insurance, asuransi |
| Janji yang tidak bisa dipenuhi | tanpa survei, tanpa bpkb, bpkb hilang, bi checking jelek, langsung cair 1 jam, tanpa jaminan |
| Urusan administrasi | cek bpkb, balik nama, mutasi, pajak kendaraan, samsat, stnk hilang |
| Lokasi di luar wilayah layanan | (sesuaikan dengan wilayah yang benar-benar bisa diproses) |

### 2.4 Cara memvalidasi volume dan biaya per klik

Volume dan CPC untuk Indonesia **tidak saya karang**. Ambil sendiri dari **Keyword Planner**
(Tools → Planning → Keyword Planner → *Get search volume and forecasts*). Masukkan
kata-kata kunci di atas, set lokasi Indonesia dan bahasa Indonesia, lalu catat *Top of
page bid (low/high range)*. Angka itu menjadi input rumus anggaran di bagian 3.

---

## 3. Anggaran

### 3.1 Rumus

```
Biaya per lead (CPL)  = CPC rata-rata ÷ tingkat konversi (klik WA ÷ klik iklan)
Anggaran bulanan      = target lead per bulan × CPL
Anggaran harian       = anggaran bulanan ÷ 30,4
```

### 3.2 Patokan dari data para ahli

- **LocaliQ Search Advertising Benchmarks** (edisi 2026), kategori *Finance & Insurance*:
  CPC rata-rata **US$3,39**, CTR **9,83%**, tingkat konversi **2,64%**, biaya per lead
  **US$74,44**. Data ini dari ribuan akun klien LocaliQ dan **bukan data Indonesia**.
  Pakai hanya sebagai gambaran pola (misalnya konversi di keuangan cenderung rendah), bukan
  sebagai harga.
- Google: Target CPA sebaiknya dievaluasi dalam 30 hari terakhir dengan **minimal 30
  konversi**.
- Google: Maximize conversions akan berusaha **menghabiskan seluruh anggaran harian**.
- Google: anggaran harian bisa terpakai **hingga 2× rata-rata** pada hari tertentu,
  sementara rata-rata bulanannya tetap.

### 3.3 Cara menentukan anggaran awal [Penilaian]

1. Ambil CPC dari Keyword Planner (bagian 2.4). Misalnya hasilnya **Rp X**.
2. Untuk perkiraan awal, anggap tingkat konversi klik WhatsApp sekitar **5–10%**. Klik WA
   lebih mudah terjadi daripada isi formulir. Ganti asumsi ini dengan data nyata setelah 2
   minggu.
3. Targetkan **minimal 30 klik WhatsApp per bulan**, agar Smart Bidding punya cukup data
   sesuai saran Google. Anggaran bulanan minimal = 30 × (Rp X ÷ tingkat konversi).

Contoh hitungan (bukan angka pasar, ganti dengan data Anda): kalau CPC Rp5.000 dan
konversi 5%, CPL ≈ Rp100.000, jadi 30 lead ≈ **Rp3.000.000/bulan ≈ Rp100.000/hari**.

**Pembagian awal yang disarankan [Penilaian]:**

| Kampanye | Porsi |
|---|---|
| A · Gadai BPKB Umum | 70–80% |
| B · Merek Adira | 20–30% (hanya setelah izin jelas) |
| C · Kota/Cabang | 0% di awal |

**Jangan menilai hasil dalam seminggu pertama.** Masa belajar strategi bidding "tidak
pernah lebih dari 7 hari", dan dipicu oleh strategi baru, perubahan susunan kampanye/kata
kunci, atau perubahan tujuan konversi. Perubahan anggaran, target, materi iklan, dan
lokasi tidak memicu masa belajar ulang.

---

## 4. Pelacakan konversi klik WhatsApp (wajib sebelum tayang)

Tanpa pelacakan konversi, Smart Bidding tidak bisa bekerja. Google juga mewajibkan
pelacakan untuk Maximize conversions.

### 4.1 Membuat konversi di Google Ads

Menu yang tertulis di bantuan Google:

1. **Goals → Summary → + Create conversion action**.
2. Pada "Conversions on a website", pilih **Edit data sources**. Masukkan domain
   `adirafinances.com`, lalu **Scan**.
3. Karena yang diukur adalah **klik tombol/tautan**, pilih **Set up with code** (cara URL
   hanya untuk page load).
4. Pilih **Use Google Tag Manager** → **Set up in Google Tag Manager**.
5. Atur:
   - Kategori: *Contact* atau *Lead*.
   - Count: **One** per klik iklan, supaya beberapa klik WA dari orang yang sama tidak
     dihitung berkali-kali.
   - Jadikan **Primary** agar dipakai untuk bidding.

### 4.2 Pemicu di Google Tag Manager

1. Pasang kontainer GTM di `app/layout.tsx`, bersama Google tag.
2. Buat Trigger **Click – Just Links** dengan kondisi *Click URL contains* `wa.me`.
   Semua tombol WhatsApp di situs memakai `https://wa.me/6281546901704`.
3. Buat Tag **Google Ads Conversion Tracking** (Conversion ID dan Label dari langkah 4.1)
   dengan pemicu tersebut. Tambahkan juga tag **Conversion Linker**.
4. Uji dengan **Preview**: klik tombol WA dan pastikan tag terpicu.

**Batasan:** klik tombol WA belum berarti pesan terkirim. Untuk mengukur lead yang
sungguh-sungguh (misalnya sampai disurvei), Google menyediakan **Enhanced conversions for
leads / offline conversion import**, yaitu impor data lead yang lolos ke Google Ads. Mulai
15 Juni 2026 impor ini dipindahkan ke **Data Manager API**. **[Penilaian]** Ini tahap
lanjutan. Mulailah dengan konversi klik WA.

### 4.3 Privasi

Pastikan `/kebijakan-privasi` menyebut penggunaan cookie dan tag iklan Google untuk
pengukuran. **[Penilaian]** Ini sejalan dengan UU Pelindungan Data Pribadi.

---

## 5. Teks iklan (Responsive Search Ads)

Batasnya: judul maksimal 30 karakter, deskripsi maksimal 90 karakter. Semua contoh di
bawah sudah dihitung dan masuk batas.

**Judul**

| Judul | Karakter |
|---|---|
| Gadai BPKB Motor & Mobil | 24 |
| Pinjaman Jaminan BPKB | 21 |
| Dana Tunai Jaminan BPKB | 23 |
| Agen AXI Adira Finance | 22 |
| Simulasi Cicilan Online | 23 |
| Konsultasi Lewat WhatsApp | 25 |
| Pinjaman Mulai Rp3 Juta | 23 |
| Kendaraan Tetap Anda Pakai | 26 |
| Cek Syarat Gadai BPKB | 21 |
| Diproses Adira Finance | 22 |
| Tenor Mobil s.d. 60 Bulan | 25 |
| Tenor Motor s.d. 48 Bulan | 25 |
| Gadai BPKB Motor Adira | 22 |
| Gadai BPKB Mobil Adira | 22 |
| Cicilan Tetap Tiap Bulan | 24 |

**Deskripsi**

| Deskripsi | Karakter |
|---|---|
| Gadai BPKB motor/mobil lewat Agen AXI Adira Finance. Cek simulasi cicilan, lalu chat WA. | 88 |
| Tenor motor 12–48 bln, mobil 12–60 bln. Bunga & biaya sesuai ketentuan Adira Finance. | 85 |
| Pembiayaan disalurkan Adira Finance, berizin dan diawasi OJK. Situs dikelola Agen AXI. | 86 |
| Siapkan BPKB, STNK & e-KTP. Kendaraan tetap dipakai. Ada survei sebelum disetujui. | 82 |

**Saran penyematan (pin) [Penilaian]:** sematkan "Agen AXI Adira Finance" di posisi
judul 2 agar status agen selalu terlihat. Ini mengurangi risiko *misleading
representation*.

**Yang tidak boleh ditulis**, karena bertentangan dengan *Unreliable claims*, *Unavailable
offers*, *Clickbait*, atau fakta produk:

- "Pasti cair" / "100% disetujui"
- "Tanpa survei"
- "Bunga 0%" / "bunga termurah"
- "Cair 1 jam"
- "Situs resmi Adira" / "Adira Finance Official"
- "BI checking jelek tetap bisa"
- Angka pinjaman atau cicilan yang tidak ada di halaman tujuan
- Gaya tulisan yang meniru notifikasi sistem

**Aset tambahan:**

- **Sitelink:** Simulasi Cicilan (`/simulasi`), Persyaratan (`/#persyaratan`), Tentang
  Kami (`/tentang`), Wilayah Layanan (`/#wilayah`).
- **Callout:** "Konsultasi via WhatsApp", "Motor & Mobil", "Tenor hingga 60 bulan (mobil)".
- **Structured snippet** jenis "Layanan": Gadai BPKB Motor, Gadai BPKB Mobil, Simulasi
  Cicilan.
- **Lead form asset:** membutuhkan tautan kebijakan privasi. Kebijakan lead form juga
  membatasi *affiliate network / lead aggregator* "at Google's sole discretion". **[Penilaian]**
  Lewati dulu dan fokus ke klik WhatsApp.
- **Message asset (WhatsApp):** saya **tidak bisa memastikan** dari halaman resmi Google
  apakah aset pesan WhatsApp tersedia untuk akun Anda (halaman bantuannya tidak ditemukan
  saat dicek). Kalau opsi ini muncul di akun, pastikan nomornya sama dengan nomor di situs.

---

## 6. Langkah membuat kampanye di Google Ads (alur sesuai bantuan Google, 2026)

> Google menyebut pengguna baru bisa mendapat alur onboarding yang sedikit berbeda.
> Nama tombol bisa bergeser sedikit, tapi urutannya sama.

**A. Persiapan akun**

1. Buat akun Google Ads dengan email bisnis, zona waktu Jakarta, mata uang IDR.
2. Selesaikan **verifikasi pengiklan** (identitas) kalau diminta.
3. Selesaikan **Financial Services Verification Indonesia** sebagai *approved third party*.
   Langkah ini dimulai oleh Adira (bagian 0.1).
4. Buat konversi klik WhatsApp (bagian 4) dan pastikan statusnya aktif sebelum kampanye
   dibuat.
5. Tautkan Google Analytics 4 dan Search Console (opsional, tapi membantu).

**B. Membuat kampanye Search**

1. **Campaigns → Campaigns → ikon + → New campaign.**
2. Pilih objective **Leads**, lalu campaign type **Search**.
3. Pada *Use these conversion goals*, pilih konversi **klik WhatsApp** saja dan hapus yang
   lain. Klik **Continue**, lalu beri nama kampanye, misalnya `A | Search | Gadai BPKB |
   ID`.
4. **Bidding:**
   - Minggu 1–4: **Conversions** (Maximize conversions) tanpa target.
   - Setelah sekitar 30 konversi dalam 30 hari: aktifkan **Target CPA** di sekitar CPA
     rata-rata yang Google sarankan.
5. **Networks:** matikan **Display Network**. Search partners boleh dimatikan di awal
   **[Penilaian]**.
6. **Locations:**
   - Pilih wilayah yang **benar-benar bisa diproses**. Daftar wilayah di situs: Jabodetabek,
     Jawa Barat, Jawa Tengah & DIY, Jawa Timur, Bali & Nusa Tenggara, Sumatra, Kalimantan,
     Sulawesi–Maluku–Papua. Kalau mau hemat, mulai dari Jabodetabek dan Jawa.
   - Pada *Location options*, pilih **Presence: People in or regularly in your targeted
     locations**.
7. **Languages:** Indonesian (boleh tambah English).
8. **AI Max for Search** **[Penilaian]**: biarkan **nonaktif** di awal. Google mengklaim
   rata-rata +14% konversi pada CPA serupa (data internal Google). Tapi fitur ini bisa
   membuat judul sendiri (*text customization*) dan mengirim pengunjung ke halaman lain
   (*final URL expansion*). Untuk iklan pinjaman yang teksnya harus patuh, aktifkan hanya
   setelah kampanye stabil. Pakai **URL controls** untuk mengecualikan halaman yang tidak
   cocok, seperti halaman cabang, `/kebijakan-privasi`, dan `/syarat-ketentuan`.
9. **Assets:** tambahkan sitelink, callout, dan structured snippet (bagian 5). Klik
   **Save and continue**.
10. **Ad groups:** pilih *Standard*. Buat ad group sesuai bagian 2.2 dan tempel kata kunci
    satu per baris.
11. **Ads:** isi **Final URL** (`https://adirafinances.com/` atau `/simulasi`), lalu judul,
    deskripsi, dan path (misalnya `gadai-bpkb` / `motor-mobil`). Klik **Done**, lalu
    **Save and continue**.
12. **Budget:** isi anggaran harian dari bagian 3.3.
13. **Review:** periksa daftar masalah, lalu **Publish**.
14. Tambahkan daftar **kata kunci negatif** (bagian 2.3) lewat Tools → Shared library →
    Negative keyword lists, lalu terapkan ke semua kampanye.

---

## 7. Optimasi setelah tayang

| Kapan | Tindakan |
|---|---|
| Hari 1–3 | Cek status iklan (*Approved* / *Eligible (limited)* / *Disapproved*). Kalau ditolak, baca alasan kebijakannya, perbaiki halaman atau teks, lalu ajukan banding. Jangan membuat iklan duplikat untuk mengakali. |
| Mingguan | Buka **Search terms**. Tambahkan istilah yang tidak relevan ke daftar negatif. Istilah relevan yang menghasilkan klik WA dijadikan kata kunci exact. |
| Mingguan | Bandingkan jumlah klik WA di Google Ads dengan chat WA yang benar-benar masuk. Kalau jauh berbeda, periksa tag GTM. |
| Minggu ke-4+ | Kalau konversi ≥30 per 30 hari, pindah ke **Target CPA**. Naikkan anggaran bertahap; perubahan anggaran tidak memicu masa belajar ulang. |
| Bulanan | Catat lead yang lolos (disurvei atau cair). **[Penilaian]** Kalau volumenya cukup, pertimbangkan *enhanced conversions for leads* agar Google mengoptimalkan ke lead berkualitas, bukan sekadar klik. |
| Berkala | Uji judul baru. Cek *Ad strength*, tapi jangan mengorbankan kepatuhan demi skor "Excellent". |

---

## 8. Daftar periksa "kebal suspend"

- [ ] Izin tertulis Adira untuk beriklan, dan Adira memulai Financial Services
      Verification untuk akun ini.
- [ ] Surat penunjukan agen AXI disimpan.
- [ ] Halaman tujuan menampilkan: tenor min–maks, bunga per tahun min–maks (atau APR
      maksimum resmi), contoh total biaya lengkap dengan admin dan asuransi, serta alamat
      fisik.
- [ ] Pernyataan "situs agen, bukan situs resmi Adira" dan pernyataan OJK terlihat jelas.
- [ ] Tidak ada klaim "pasti cair", "tanpa survei", "bunga 0%", "resmi Adira".
- [ ] Angka di iklan sama dengan angka di halaman tujuan.
- [ ] Halaman cepat, tidak error untuk AdsBot, dan tidak langsung redirect ke wa.me.
- [ ] Hanya satu akun Google Ads, tidak membuat akun cadangan.
- [ ] Konversi klik WhatsApp aktif dan teruji dengan GTM Preview.
- [ ] Kebijakan privasi menyebut tag pengukuran iklan.

---

## Sumber

**Kebijakan Google Ads**

- Financial products and services:
  https://support.google.com/adspolicy/answer/2464998
- Financial Services Verification — regulator dan tanggal berlaku per negara (Indonesia:
  OJK dkk., 24 Januari 2023): https://support.google.com/adspolicy/answer/12390454
- Financial Services Verification — Indonesia (kategori pengiklan, approved third party,
  G2RS): https://support.google.com/adspolicy/answer/15332527
- Misrepresentation: https://support.google.com/adspolicy/answer/6020955
- Trademarks: https://support.google.com/adspolicy/answer/6118
- Destination requirements: https://support.google.com/adspolicy/answer/6368661
- Lead form requirements: https://support.google.com/adspolicy/answer/9472930

**Bantuan Google Ads**

- Membuat kampanye Search: https://support.google.com/google-ads/answer/9510373
- Melacak klik di situs sebagai konversi:
  https://support.google.com/google-ads/answer/6331304 dan
  https://support.google.com/google-ads/answer/12216424
- Target CPA: https://support.google.com/google-ads/answer/6268632
- Maximize conversions: https://support.google.com/google-ads/answer/7381968
- Status strategi bidding dan masa belajar:
  https://support.google.com/google-ads/answer/6263057
- Jenis pencocokan kata kunci: https://support.google.com/google-ads/answer/7478529
- Kata kunci negatif: https://support.google.com/google-ads/answer/2453972
- Lead form assets: https://support.google.com/google-ads/answer/9423234
- Enhanced conversions for leads: https://support.google.com/google-ads/answer/15713840
- AI Max for Search:
  https://blog.google/products/ads-commerce/google-ai-max-for-search-campaigns/ dan
  ringkasan Google Marketing Live 2025: https://support.google.com/google-ads/answer/16290177

**Produk dan data industri**

- Adira SolusiDana (tenor, bunga per tahun, contoh simulasi; dirender 11 Desember 2026):
  https://www.adira.co.id/produk/metalink/Kredit-Multiguna-Jasa
- LocaliQ, Search Advertising Benchmarks (edisi 2026):
  https://localiq.com/blog/search-advertising-benchmarks/
- OJK, POJK 22/2023 tentang Pelindungan Konsumen dan Masyarakat di Sektor Jasa Keuangan:
  https://ojk.go.id/id/regulasi/Pages/Pelindungan-Konsumen-dan-Masyarakat-di-Sektor-Jasa-Keuangan.aspx

**Hal yang tidak bisa saya pastikan dari sumber resmi:**

- ketersediaan aset pesan WhatsApp di Google Ads Indonesia;
- angka CPC dan volume pencarian Indonesia, yang harus diambil dari Keyword Planner;
- apakah Adira mengizinkan agen AXI beriklan berbayar.
