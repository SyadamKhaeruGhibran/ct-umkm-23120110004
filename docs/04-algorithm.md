# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Jadwal les

**Input:** `idMurid` (teks), `jenisSesi` (teks: `reguler` / `privat` / `pengganti`), `tanggal` (tanggal), `jamMulai` (teks), tabel `MURID`, tabel `JADWAL`.
**Output:** Baris jadwal baru pada `JADWAL` dengan `statusJadwal` = `terjadwal`, atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca idMurid, jenisSesi, tanggal, jamMulai"]
    I --> D1{"idMurid ada di MURID?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Murid tidak ditemukan"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"tanggal atau jamMulai kosong, atau jenisSesi tidak valid?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Lengkapi tanggal, jam, dan jenis sesi"]
    E2 --> X
    D2 -- "Tidak" --> D3{"Ada jadwal aktif pada tanggal dan jamMulai sama untuk idMurid yang sama atau melibatkan sesi privat?"}
    D3 -- "Ya" --> E3["Tampilkan galat: Jadwal bentrok pada tanggal dan jam tersebut"]
    E3 --> X
    D3 -- "Tidak" --> A1["Buat idJadwal baru dan set statusJadwal ← terjadwal"]
    A1 --> A2["Simpan baris baru ke JADWAL"]
    A2 --> O["Tampilkan data jadwal tersimpan"]
    O --> X
```

**Pseudocode**

```text
SIMPAN_JADWAL_LES(idMurid, jenisSesi, tanggal, jamMulai, MURID, JADWAL)
  JIKA idMurid tidak ada di MURID MAKA
    KEMBALIKAN galat "Murid tidak ditemukan"
  JIKA tanggal kosong ATAU jamMulai kosong ATAU jenisSesi bukan salah satu dari ["reguler", "privat", "pengganti"] MAKA
    KEMBALIKAN galat "Lengkapi tanggal, jam, dan jenis sesi"
  UNTUK SETIAP j DALAM JADWAL
    JIKA j.tanggal == tanggal DAN j.jamMulai == jamMulai DAN j.statusJadwal != "diganti" MAKA
      JIKA j.idMurid == idMurid ATAU jenisSesi == "privat" ATAU j.jenisSesi == "privat" MAKA
        KEMBALIKAN galat "Jadwal bentrok pada tanggal dan jam tersebut"
  idJadwal ← BUAT_ID_JADWAL_BARU(JADWAL)
  jadwalBaru ← { idJadwal, idMurid, jenisSesi, tanggal, jamMulai, statusJadwal: "terjadwal" }
  SIMPAN jadwalBaru ke JADWAL
  KEMBALIKAN jadwalBaru
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `tanggal` atau `jamMulai` dikosongkan | Galat "Lengkapi tanggal, jam, dan jenis sesi"; jadwal tidak disimpan | Validasi kelengkapan jadwal (P1) |
| K2 | `idMurid` = `M-001` sudah punya jadwal `2026-12-14` jam `15:30` berstatus `terjadwal`, lalu dimasukkan lagi di tanggal & jam yang sama | Galat "Jadwal bentrok pada tanggal dan jam tersebut" | Mencegah jadwal bentrok (P1) |
| K3 | `M-001` sudah terjadwal `privat` pada `2026-12-14` jam `15:30`, lalu `M-002` juga didaftarkan `privat` pada tanggal & jam yang sama | Galat "Jadwal bentrok pada tanggal dan jam tersebut" (kelas reguler beda murid tetap diperbolehkan) | Mencegah bentrok jadwal privat (P1, koreksi J04) |

### FW2 · presensi

**Input:** `idJadwal` (teks), `idMurid` (teks), `statusHadir` (teks: `hadir` / `izin` / `alfa`), `nilaiLatihan` (angka 0–5), tabel `JADWAL`, tabel `PRESENSI`.
**Output:** Baris presensi baru pada `PRESENSI`, pembaruan `statusJadwal`, dan `totalHadir` murid, atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca idJadwal, idMurid, statusHadir, nilaiLatihan"]
    I --> D1{"idJadwal ada di JADWAL dan idMurid cocok?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Jadwal atau murid tidak ditemukan"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"Sudah ada presensi untuk idJadwal dan idMurid ini?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Presensi untuk jadwal ini sudah dicatat"]
    E2 --> X
    D2 -- "Tidak" --> D3{"statusHadir valid dan nilaiLatihan antara 0 sampai 5?"}
    D3 -- "Tidak" --> E3["Tampilkan galat: Status hadir atau nilai latihan tidak valid"]
    E3 --> X
    D3 -- "Ya" --> A1["Simpan baris baru ke PRESENSI"]
    A1 --> D4{"statusHadir sama dengan izin?"}
    D4 -- "Ya" --> A2["Ubah statusJadwal menjadi diganti"]
    D4 -- "Tidak" --> A3["Ubah statusJadwal menjadi selesai"]
    A2 --> A4["Hitung totalHadir dari PRESENSI untuk idMurid"]
    A3 --> A4
    A4 --> O["Tampilkan presensi tersimpan dan totalHadir"]
    O --> X
```

**Pseudocode**

```text
CATAT_PRESENSI(idJadwal, idMurid, statusHadir, nilaiLatihan, JADWAL, PRESENSI)
  JIKA idJadwal tidak ada di JADWAL ATAU JADWAL[idJadwal].idMurid != idMurid MAKA
    KEMBALIKAN galat "Jadwal atau murid tidak ditemukan"
  UNTUK SETIAP p DALAM PRESENSI
    JIKA p.idJadwal == idJadwal DAN p.idMurid == idMurid MAKA
      KEMBALIKAN galat "Presensi untuk jadwal ini sudah dicatat"
  JIKA statusHadir bukan salah satu dari ["hadir", "izin", "alfa"] ATAU nilaiLatihan < 0 ATAU nilaiLatihan > 5 MAKA
    KEMBALIKAN galat "Status hadir atau nilai latihan tidak valid"
  idPresensi ← BUAT_ID_PRESENSI_BARU(PRESENSI)
  tanggal ← JADWAL[idJadwal].tanggal
  SIMPAN { idPresensi, idMurid, idJadwal, tanggal, statusHadir, nilaiLatihan } ke PRESENSI
  JIKA statusHadir == "izin" MAKA
    JADWAL[idJadwal].statusJadwal ← "diganti"
  SELAIN ITU
    JADWAL[idJadwal].statusJadwal ← "selesai"
  totalHadir ← 0
  UNTUK SETIAP p DALAM PRESENSI
    JIKA p.idMurid == idMurid DAN p.statusHadir == "hadir" MAKA
      totalHadir ← totalHadir + 1
  KEMBALIKAN { idPresensi, statusJadwal: JADWAL[idJadwal].statusJadwal, totalHadir }
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K4 | Mencatat presensi dua kali untuk `idJadwal` = `J-001` dan `idMurid` = `M-001` | Galat "Presensi untuk jadwal ini sudah dicatat"; jumlah hadir tidak bertambah ganda | Akurasi hitung pertemuan (P2, N1) |
| K5 | Murid berhalangan dengan `statusHadir` = `izin` dan `nilaiLatihan` = `0` | `statusJadwal` berubah menjadi `diganti`, dan `totalHadir` tidak bertambah | Mekanisme jadwal pengganti saat izin (N3 No. 5) |

### FW3 · status SPP per murid

**Input:** `idMurid` (teks), `periode` (teks, format `YYYY-MM`), `metodeBayar` (teks: `tunai` / `transfer`), `konfirmasiBayar` (ya/tidak), tabel `MURID`, tabel `PRESENSI`, tabel `PEMBAYARAN_SPP`.
**Output:** Catatan `PEMBAYARAN_SPP` (`idSpp`, `idMurid`, `periode`, `jumlahPertemuan`, `totalTagihan`, `metodeBayar`, `sudahLunas`), atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca idMurid, periode, metodeBayar, konfirmasiBayar"]
    I --> D1{"idMurid ada di MURID?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Murid tidak ditemukan"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"periode kosong atau metodeBayar bukan tunai atau transfer?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Lengkapi periode dan metode bayar"]
    E2 --> X
    D2 -- "Tidak" --> A1["Set jumlahPertemuan ← 0"]
    A1 --> L1{"Masih ada baris PRESENSI yang belum dicek?"}
    L1 -- "Ya" --> D3{"idMurid cocok, bulan tanggal sama dengan periode, dan statusHadir hadir?"}
    D3 -- "Ya" --> A2["jumlahPertemuan ← jumlahPertemuan + 1"]
    D3 -- "Tidak" --> L1
    A2 --> L1
    L1 -- "Tidak" --> A3["totalTagihan ← jumlahPertemuan × tarifSpp"]
    A3 --> D4{"konfirmasiBayar sama dengan ya dan totalTagihan > 0?"}
    D4 -- "Ya" --> A4["sudahLunas ← ya"]
    D4 -- "Tidak" --> A5["sudahLunas ← tidak"]
    A4 --> A6["Simpan atau perbarui PEMBAYARAN_SPP"]
    A5 --> A6
    A6 --> O["Tampilkan status SPP murid"]
    O --> X
```

**Pseudocode**

```text
HITUNG_DAN_TANDAI_SPP(idMurid, periode, metodeBayar, konfirmasiBayar, MURID, PRESENSI, PEMBAYARAN_SPP)
  JIKA idMurid tidak ada di MURID MAKA
    KEMBALIKAN galat "Murid tidak ditemukan"
  JIKA periode kosong ATAU metodeBayar bukan salah satu dari ["tunai", "transfer"] MAKA
    KEMBALIKAN galat "Lengkapi periode dan metode bayar"
  jumlahPertemuan ← 0
  UNTUK SETIAP p DALAM PRESENSI
    JIKA p.idMurid == idMurid DAN AMBIL_BULAN(p.tanggal) == periode DAN p.statusHadir == "hadir" MAKA
      jumlahPertemuan ← jumlahPertemuan + 1
  totalTagihan ← jumlahPertemuan * MURID[idMurid].tarifSpp
  JIKA konfirmasiBayar == "ya" DAN totalTagihan > 0 MAKA
    sudahLunas ← "ya"
  SELAIN ITU
    sudahLunas ← "tidak"
  idSpp ← CARI_ATAU_BUAT_ID_SPP(idMurid, periode, PEMBAYARAN_SPP)
  SIMPAN_ATAU_PERBARUI { idSpp, idMurid, periode, jumlahPertemuan, totalTagihan, metodeBayar, sudahLunas } ke PEMBAYARAN_SPP
  KEMBALIKAN { idSpp, idMurid, periode, jumlahPertemuan, totalTagihan, metodeBayar, sudahLunas }
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K6 | Murid dengan `skemaSpp` = `per_pertemuan` memiliki `0` presensi `hadir` di `periode` = `2026-12` meski `konfirmasiBayar` = `ya` | `jumlahPertemuan` = `0`, `totalTagihan` = `0`, dan `sudahLunas` = `tidak` (tidak ditandai lunas untuk tagihan nol) | Tagihan per pertemuan mengikuti jumlah hadir (N1 No. 3) |
| K7 | Murid dengan `skemaSpp` = `bulanan` (`tarifSpp` = `50000`) dan `metodeBayar` = `transfer` hadir `3` kali saat bukti belum dikonfirmasi (`konfirmasiBayar` = `tidak`) | `totalTagihan` = `150000` (sesuai `jumlahPertemuan`, bukan flat), dan `sudahLunas` = `tidak` sebelum dikonfirmasi | Aturan SPP bulanan TF tetap per pertemuan & mencegah status salah (P2, N1 No. 3–4, koreksi J05) |

### Uji tangan: FW3 (`HITUNG_DAN_TANDAI_SPP`)

Input yang dicoba: `idMurid` = `M-001` (`skemaSpp` = `per_pertemuan`, `tarifSpp` = `50000`), `periode` = `2026-12`, `metodeBayar` = `transfer`, `konfirmasiBayar` = `ya`, dengan data `PRESENSI`:
* `PR-001`: `idMurid = M-001`, `tanggal = 2026-12-05`, `statusHadir = hadir`
* `PR-002`: `idMurid = M-001`, `tanggal = 2026-12-06`, `statusHadir = izin`
* `PR-003`: `idMurid = M-001`, `tanggal = 2026-12-12`, `statusHadir = hadir`
* `PR-004`: `idMurid = M-001`, `tanggal = 2026-12-13`, `statusHadir = hadir`
* `PR-005`: `idMurid = M-002`, `tanggal = 2026-12-13`, `statusHadir = hadir`

| Langkah | `jumlahPertemuan` | `totalTagihan` | `sudahLunas` | Keterangan |
|---|---|---|---|---|
| Cek `idMurid`, `periode`, `metodeBayar` | 0 | - | - | Valid (`M-001` ada, `2026-12`, `transfer`) |
| Cek `PR-001` (`M-001`, `2026-12`, `hadir`) | 1 | - | - | Cocok semua, tambah 1 |
| Cek `PR-002` (`M-001`, `2026-12`, `izin`) | 1 | - | - | Bukan `hadir`, dilewati |
| Cek `PR-003` (`M-001`, `2026-12`, `hadir`) | 2 | - | - | Cocok semua, tambah 1 |
| Cek `PR-004` (`M-001`, `2026-12`, `hadir`) | 3 | - | - | Cocok semua, tambah 1 |
| Cek `PR-005` (`M-002`, `2026-12`, `hadir`) | 3 | - | - | `idMurid` bukan `M-001`, dilewati |
| Hitung tagihan (`skemaSpp` = `per_pertemuan`) | 3 | 150000 | - | `3 * 50000` |
| Cek `konfirmasiBayar` = `ya` dan `totalTagihan > 0` | 3 | 150000 | `ya` | Status diset lunas |

Output: `{ idSpp: "SPP-001", idMurid: "M-001", periode: "2026-12", jumlahPertemuan: 3, totalTagihan: 150000, metodeBayar: "transfer", sudahLunas: "ya" }`.
