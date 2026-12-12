# 03 · Pattern & Abstraction: Pola, Model Data, dan yang Diabaikan

**Minggu:** PTS−2 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (bagian 5.1, bersama `01`) dan *Abstraction* (bagian 5.2 dan 5.3), masing-masing 15 poin

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition dan Abstraction.** Pattern Recognition: menemukan apa yang berulang di data dan membuktikannya dengan hitungan. Abstraction: memutuskan data apa yang disimpan aplikasi, dan berani membuang sisanya dengan alasan.

## 1. Yang harus ada

**5.1 Pola**

- [ ] **Minimal 3 pola.**
- [ ] Setiap pola punya **hitungan berbentuk "x dari y"** (misalnya "5 dari 20 tiket"), bukan kata "sering" atau "kebanyakan".
- [ ] Setiap pola menyebut **kode bukti** dari `01` (N atau T).
- [ ] Setiap pola punya **akibat untuk desain**: FW, atribut, atau aturan yang lahir dari pola itu.

**5.2 Model data**

- [ ] **Minimal 2 entitas**, masing-masing dengan **minimal 3 atribut**.
- [ ] Setiap atribut punya **tipe** (teks, angka, tanggal, ya/tidak, daftar) dan **contoh nilai**.
- [ ] Setiap entitas punya **1 atribut kunci** (nilai unik, ditandai `PK`).
- [ ] Setiap atribut **dipakai** oleh minimal satu FW, Tantangan Bonus, atau pola. Atribut yang tidak dipakai siapa pun pindahkan ke 5.3.
- [ ] Hubungan antarentitas ditulis, dengan `erDiagram` Mermaid atau satu kalimat.

**5.3 Yang sengaja diabaikan**

- [ ] **Minimal 3 hal**, masing-masing dengan **alasan** yang menunjuk ke data, pola, atau FW.

## 2. Cara mengerjakan

### 2.1 Mencari pola

1. **Hitung per kategori.** Berapa transaksi per jenis barang, per hari, per kanal? Berapa narasumber yang menyebut kejadian yang sama?
2. **Bandingkan kelompok.** Kalau ada baris bermasalah, apa yang sama di antara baris-baris itu dan berbeda dari baris lain?
3. **Cari kata "selalu" dan "tidak pernah"** di datamu, lalu buktikan dengan hitungan.
4. **Tulis penyebutnya.** "5 janji meleset" tidak berarti apa-apa tanpa "dari berapa". Hitung sendiri, misalnya dengan `COUNTIF` di spreadsheet atau mencentang baris satu per satu.

AI sering salah menghitung dari tabel yang ditempel. Kalau kamu memakai AI untuk menghitung, cocokkan hasilnya dengan hitunganmu sendiri, lalu catat di `prompt-journal.md`.

### 2.2 Membuat model data

1. Tulis kata benda yang muncul di Fitur Wajib dan pola. Itu calon **entitas** (tiket, menu, kamar) dan **atribut** (nomor, harga, status).
2. Untuk setiap atribut, tanya: **FW mana yang membaca atau mengubahnya?** Tidak ada jawaban berarti atribut itu dibuang.
3. Pilih satu **kunci** per entitas: nilai yang tidak mungkin sama untuk dua data (nomor tiket, kode menu). Nama orang bukan kunci.
4. Pakai nama atribut yang sama persis di `04-algorithm.md` dan di kode. Format yang dianjurkan: `camelCase`, misalnya `janjiAmbil`.

### 2.3 Memilih yang diabaikan

Abstraksi yang baik terlihat dari apa yang dibuang. Calon yang biasa dibuang: data yang tidak dibaca FW, detail yang tidak mengubah keputusan, dan data pribadi yang tidak perlu.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**, memakai 20 transaksi contoh di `01-data-lapangan.md`. **Data fiktif untuk keperluan pembelajaran.** Hari ke-7 adalah Minggu, kios tutup; "hari kerja" berarti Senin sampai Sabtu.

### Pola

| Kode | Pola | Hitungan | Bukti | Akibat untuk desain |
|---|---|---|---|---|
| P1 | Ganti baterai dan ganti tali selesai di hari masuk dan tidak pernah tertukar. | 11 dari 20 tiket selesai di hari masuk (8 baterai, 3 tali); 0 dari 11 tertukar | T01, T03, T05, T07, T09, T10, T12, T14, T17, T18, T20 | Tiket bernomor (FW1) hanya untuk 9 jam yang menginap. |
| P2 | Janji ambil selalu "dua hari lagi" (Minggu digeser ke Senin), apa pun pekerjaannya. Pekerjaan mesin selalu meleset, kaca tidak pernah. | Janji "dua hari" pada 9 dari 9 jam menginap. Mesin meleset 5 dari 5, lama nyata 3 sampai 4 hari kerja. Kaca meleset 0 dari 4, lama nyata 1 hari kerja | Mesin: T02, T06, T11, T15, T19. Kaca: T04, T08, T13, T16 | Atribut `estimasiHari` per jenis pekerjaan, diambil dari lama terlama yang teramati: mesin 4, kaca 1. Dipakai FW2. |
| P3 | Semua jam yang tertukar atau hampir tertukar adalah jam menginap berciri analog hitam bertali kulit. | 4 dari 9 jam yang menginap berciri analog hitam bertali kulit, dan keempatnya terlibat dalam 2 kejadian tertukar atau hampir tertukar. 0 dari 11 jam yang selesai di tempat terlibat | Tertukar: T02 dan T06; T15 dan T16. Menginap lain: T04, T08, T11, T13, T19 | Ciri jam tidak bisa menjadi pengenal. Setiap jam menginap diberi `noTiket` unik (FW1). |

### Model data

```mermaid
erDiagram
    TIKET }o--|{ JENIS_PEKERJAAN : "memuat"
    TIKET {
        string noTiket PK "D-005, tidak pernah dipakai ulang"
        string panggilan
        string noWa
        string ciriJam
        string kodePekerjaan "daftar kode, satu atau lebih"
        date tglMasuk
        date janjiAmbil "hasil FW2"
        string status "menginap, siap, diambil"
    }
    JENIS_PEKERJAAN {
        string kode PK
        string nama
        int estimasiHari "hari kerja"
    }
```

Satu tiket memuat satu atau lebih jenis pekerjaan; satu jenis pekerjaan bisa muncul di banyak tiket.

| Entitas | Atribut | Tipe | Contoh nilai | Dipakai oleh |
|---|---|---|---|---|
| TIKET | `noTiket` (PK) | teks | `D-005` | FW1, FW3, P3 |
| TIKET | `panggilan` | teks | `Bu Sum` | FW1, FW3 |
| TIKET | `noWa` | teks | `628xxxxxxxxxx` (disamarkan di dokumen ini) | Bonus (pesan wa.me) |
| TIKET | `ciriJam` | teks | `analog perak, rantai` | FW1 (keterangan, bukan pengenal; P3) |
| TIKET | `kodePekerjaan` | daftar teks | `["MSN", "KCA"]` | FW2 |
| TIKET | `tglMasuk` | tanggal | Jumat, hari ke-5 | FW2 |
| TIKET | `janjiAmbil` | tanggal | Rabu, hari ke-10 (hasil FW2) | FW2, FW3 |
| TIKET | `status` | teks | `menginap` (pilihan: `menginap`, `siap`, `diambil`) | FW3 |
| JENIS_PEKERJAAN | `kode` (PK) | teks | `MSN` | FW2 |
| JENIS_PEKERJAAN | `nama` | teks | `Servis mesin` | FW1 |
| JENIS_PEKERJAAN | `estimasiHari` | angka | `4` | FW2, P2 |

Contoh nilai TIKET diambil dari satu tiket, T11 (tiket menginap kelima, jadi `D-005`). Di aplikasi, tanggal disimpan sebagai tanggal kalender; di dokumen ini ditulis sebagai "hari ke-" supaya cocok dengan data `01`.

Isi tabel `JENIS_PEKERJAAN`: `BAT` ganti baterai 0, `TLI` ganti tali 0, `KCA` ganti kaca 1, `MSN` servis mesin 4 (hari kerja). Pekerjaan baterai dan tali tetap ada di tabel karena jam yang menginap bisa juga minta ganti baterai.

### Yang sengaja diabaikan

| Hal | Alasan |
|---|---|
| Jam yang selesai di tempat (baterai, tali) tidak diberi tiket | P1: 11 dari 20 selesai di hari masuk dan 0 tertukar. Tiket untuk mereka hanya menambah antrean ketik. |
| Merek dan model jam | Tidak ada di nota dan tidak dibaca FW1 sampai FW3. `ciriJam` cukup sebagai keterangan. |
| Pelanggan sebagai entitas sendiri (riwayat servis per orang) | Tidak ada FW yang membutuhkan riwayat. `panggilan` dan `noWa` cukup disimpan di tiket. |
| Biaya servis | Tetap ditulis di nota kertas Pak Darto. Tidak dibaca FW1 sampai FW3. |

## 4. Cek sebelum commit

- [ ] Ada 3 pola, masing-masing dengan hitungan "x dari y", kode bukti, dan akibat untuk desain.
- [ ] Hitungan sudah kucocokkan sendiri dengan data di `01`, bukan hanya dari jawaban AI.
- [ ] Ada 2 entitas dengan masing-masing 3 atribut bertipe, contoh nilai, dan 1 kunci.
- [ ] Setiap atribut punya isian "Dipakai oleh".
- [ ] Ada 3 hal yang sengaja diabaikan, masing-masing dengan alasan.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Pola

| Kode | Pola | Hitungan ("x dari y") | Bukti | Akibat untuk desain |
|---|---|---|---|---|
| P1 | Penyampaian jadwal lewat WhatsApp berjalan rutin tanpa kasus terlewat, dengan mekanisme jadwal pengganti jika murid izin. | 3 dari 3 narasumber memakai grup/chat WA untuk info jadwal dan 0 dari 3 narasumber melaporkan jadwal terlewat; 2 dari 3 narasumber menjelaskan aturan perubahan/jadwal pengganti. | N1 (No. 1), N2 (No. 1, 2, 5), N3 (No. 1, 5) | FW1 (Jadwal les) menyimpan `jenisSesi` (`reguler`, `privat`, `pengganti`), `tanggal`, `jamMulai`, dan `statusJadwal` di satu daftar terpusat agar tutor dan pengelola melihat jadwal yang sama. |
| P2 | Pencatatan manual ganda di buku pengelola dan kartu murid memicu pencocokan ulang dan risiko pembayaran transfer terlewat. | 3 dari 3 narasumber menyebut penggunaan dua catatan terpisah (buku/pembukuan dan kartu murid); 2 dari 3 narasumber melaporkan kejadian pencocokan ulang dan pembayaran SPP transfer terlewat di catatan bulan lalu. | N1 (No. 2, 3, 4, 5), N2 (No. 2), N3 (No. 2, 3) | FW2 (`PRESENSI`) dan FW3 (`PEMBAYARAN_SPP`) disatukan dalam satu alur data: jumlah pertemuan dihitung langsung dari presensi `hadir`, dan pembayaran mencatat `metodeBayar` (`tunai`/`transfer`) serta status `sudahLunas`. |
| P3 | Informasi kehadiran harian dan progres latihan murid belum tersedia seketika bagi orang tua. | 2 dari 3 narasumber menunjukkan jeda informasi kepada orang tua: 1 dari 1 orang tua paling sering menanyakan kehadiran lewat chat, dan 1 dari 1 tutor menyampaikan nilai latihan (bintang) baru dilaporkan tiap semester. | N1 (No. 2), N2 (No. 4), N3 (No. 4) | Rekap `statusHadir` pada `PRESENSI` (FW2) langsung menampilkan jumlah hadir per murid, dan atribut `nilaiLatihan` disimpan tiap pertemuan untuk mendukung Tantangan Bonus (rapor progres sederhana). |

### 5.2 Model data

```mermaid
erDiagram
    MURID ||--o{ JADWAL : "memiliki"
    MURID ||--o{ PRESENSI : "dicatat dalam"
    JADWAL ||--o{ PRESENSI : "menghasilkan"
    MURID ||--o{ PEMBAYARAN_SPP : "membayar"
    MURID {
        string idMurid PK "M-001, unik"
        string panggilan "Murid A"
        string jenisProgram "reguler atau privat"
        string skemaSpp "per_pertemuan atau bulanan"
        int tarifSpp "tarif dasar"
    }
    JADWAL {
        string idJadwal PK "J-001, unik"
        string idMurid "pemilik jadwal"
        string jenisSesi "reguler, privat, atau pengganti"
        date tanggal
        string jamMulai "contoh: 15:30"
        string statusJadwal "terjadwal, selesai, atau diganti"
    }
    PRESENSI {
        string idPresensi PK "PR-001, unik"
        string idMurid
        string idJadwal
        date tanggal
        string statusHadir "hadir, izin, atau alfa"
        int nilaiLatihan "skor bintang 1-5"
    }
    PEMBAYARAN_SPP {
        string idSpp PK "SPP-001, unik"
        string idMurid
        string periode "contoh: 2026-12"
        int jumlahPertemuan
        int totalTagihan
        string metodeBayar "tunai atau transfer"
        boolean sudahLunas "ya atau tidak"
    }
```

Hubungan antarentitas (satu kalimat): Satu murid (`MURID`) memiliki banyak jadwal les (`JADWAL`), banyak catatan kehadiran (`PRESENSI`) yang masing-masing terkait dengan satu jadwal, serta banyak catatan tagihan SPP (`PEMBAYARAN_SPP`).

| Entitas | Atribut | Tipe | Contoh nilai | Dipakai oleh |
|---|---|---|---|---|
| MURID | `idMurid` (PK) | teks | `M-001` | FW1, FW2, FW3, Bonus |
| MURID | `panggilan` | teks | `Murid A` | FW1, FW2, FW3, Bonus |
| MURID | `jenisProgram` | teks | `reguler` | FW1, P1 |
| MURID | `skemaSpp` | teks | `per_pertemuan` | FW3, P2 |
| MURID | `tarifSpp` | angka | `50000` | FW3, P2 |
| JADWAL | `idJadwal` (PK) | teks | `J-001` | FW1, FW2 |
| JADWAL | `idMurid` | teks | `M-001` | FW1, FW2 |
| JADWAL | `jenisSesi` | teks | `reguler` | FW1, P1 |
| JADWAL | `tanggal` | tanggal | `2026-12-14` | FW1 |
| JADWAL | `jamMulai` | teks | `15:30` | FW1, P1 |
| JADWAL | `statusJadwal` | teks | `terjadwal` | FW1 |
| PRESENSI | `idPresensi` (PK) | teks | `PR-001` | FW2, P2 |
| PRESENSI | `idMurid` | teks | `M-001` | FW2, FW3, Bonus |
| PRESENSI | `idJadwal` | teks | `J-001` | FW2 |
| PRESENSI | `tanggal` | tanggal | `2026-12-14` | FW2, FW3 |
| PRESENSI | `statusHadir` | teks | `hadir` | FW2, FW3, P2, P3 |
| PRESENSI | `nilaiLatihan` | angka | `5` | Bonus, P3 |
| PEMBAYARAN_SPP | `idSpp` (PK) | teks | `SPP-001` | FW3, P2 |
| PEMBAYARAN_SPP | `idMurid` | teks | `M-001` | FW3, P2 |
| PEMBAYARAN_SPP | `periode` | teks | `2026-12` | FW3, P2 |
| PEMBAYARAN_SPP | `jumlahPertemuan` | angka | `4` | FW3, P2 |
| PEMBAYARAN_SPP | `totalTagihan` | angka | `200000` | FW3 |
| PEMBAYARAN_SPP | `metodeBayar` | teks | `transfer` | FW3, P2 |
| PEMBAYARAN_SPP | `sudahLunas` | ya/tidak | `ya` | FW3, P2 |

### 5.3 Yang sengaja diabaikan

| Hal | Alasan (tunjuk data, pola, atau FW) |
|---|---|
| Integrasi pengiriman pengingat otomatis ke WhatsApp | P1 (`3 dari 3 narasumber` di `01`): penyampaian pengingat H-1 reguler dan H-1 jam privat di WhatsApp sudah berjalan tanpa jadwal terlewat, dan tidak diminta oleh FW1–FW3. |
| Unggah file gambar bukti transfer SPP di aplikasi | Aplikasi statis di browser (`localStorage`) tidak menyimpan berkas gambar; kendala P2 diatasi dengan mencatat `metodeBayar` (`tunai`/`transfer`) dan status `sudahLunas` pada FW3. |
| Data pribadi lengkap (nama lengkap murid/orang tua, nomor HP, alamat) | Aturan privasi repo publik melarang penyimpanan data pribadi nyata, dan FW1–FW3 cukup mengenali murid melalui `idMurid` dan kode `panggilan`. |
| Penggajian dan jadwal honor guru/tutor | Tidak termasuk dalam FW1–FW3 maupun Tantangan Bonus, serta tidak muncul sebagai masalah dalam wawancara N1–N3 di `01`. |
