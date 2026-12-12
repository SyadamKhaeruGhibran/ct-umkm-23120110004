# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | 5 | J01, J04, J05 | Pattern Recognition, Evaluation, Decomposition, Algorithm Design |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

#### J01 · Menyusun pertanyaan wawancara narasumber

**Tanggal:** 11 Desember 2026, minggu PTS−4

**Tujuan:** Mendapatkan daftar pertanyaan wawancara untuk narasumber UMKM les privat/bimbel kecil di `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: ChatGPT) buatkan saya pertanyaan wawancara yang sesuai dengan bank kasus yang saya pilih yaitu les privat bimbel

**Ringkasan jawaban AI:** ChatGPT menghasilkan daftar pertanyaan wawancara yang masih terlalu umum dan belum diarahkan pada kejadian nyata di operasional bimbel kecil, sehingga kurang relevan dengan kondisi kasus di lapangan.

**Penilaian saya:** kurang

**Koreksi & alasan:** Sesuai aturan *The Mom Test* di `docs/01-data-lapangan.md` (bagian 2.1), pertanyaan harus menanyakan kejadian spesifik yang sudah terjadi, bukan pendapat atau pertanyaan umum, dan minimal 5 pertanyaan per narasumber (`N1` pengelola, `N2` tutor, `N3` orang tua murid). Pertanyaan kemudian disusun ulang menjadi 5 pertanyaan kejadian nyata per narasumber dan diuji langsung lewat wawancara dengan `N1`–`N3`, yang berhasil mengungkap fakta lapangan nyata (pembayaran TF bulanan lupa kirim bukti di `N1` No. 4 dan konfirmasi ulang kartu iuran di `N3` No. 3). Hasil koreksi dipakai di `docs/01-data-lapangan.md`.

**Pilar CT:** Pattern Recognition

#### J02 · Memeriksa kelayakan 13 pertanyaan wawancara buatan sendiri

**Tanggal:** 11 Desember 2026, minggu PTS−4

**Tujuan:** Memeriksa apakah draf pertanyaan wawancara untuk `N1` (5 pertanyaan), `N2` (4 pertanyaan), dan `N3` (4 pertanyaan) sudah memenuhi syarat `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: Antigravity) pertanyaan yang saya buat ini masih sesuai ga? [daftar 5 pertanyaan N1, 4 pertanyaan N2, dan 4 pertanyaan N3]

**Ringkasan jawaban AI:** AI menilai daftar pertanyaan masih perlu diperbaiki karena `N2` dan `N3` baru berjumlah 4 pertanyaan (kurang dari minimum 5), serta menandai pertanyaan keinginan masa depan seperti *"Informasi apa yang paling dibutuhkan..."* (`N1` No. 5) dan *"Informasi apa yang ingin diperoleh..."* (`N3` No. 4), lalu memberikan versi revisi masing-masing 5 pertanyaan kejadian nyata.

**Penilaian saya:** benar

**Koreksi & alasan:** Penilaian AI terbukti sesuai dengan daftar cek di `docs/01-data-lapangan.md` baris 15 & 131 (minimal 5 pertanyaan kejadian nyata per narasumber, bukan pendapat/keinginan). Daftar pertanyaan hasil revisi langsung digunakan dalam wawancara dengan `N1`, `N2`, dan `N3` di `docs/01-data-lapangan.md`.

**Pilar CT:** Evaluation

#### J03 · Menyusun pohon masalah dari hasil wawancara

**Tanggal:** 12 Desember 2026, minggu PTS−3

**Tujuan:** Memecah masalah utama bimbel menjadi diagram pohon masalah Mermaid (`flowchart TD`) beserta bukti dari data lapangan di `docs/02-decomposition.md`.

**Prompt:**

> (tool AI: Antigravity) lanjut isi decomposition.mdnya

**Ringkasan jawaban AI:** AI mengisi tabel Fitur Wajib (`Jadwal les`, `presensi`, `status SPP per murid`), menyusun pohon masalah `flowchart TD` dengan 1 akar masalah yang menyebut pihak yang rugi dan waktunya, 3 cabang tingkat 1, masing-masing 2 anak di tingkat 2, turun hingga tingkat 3 dengan label `(FW1)`–`(FW3)`, dan tabel bukti dari `01`.

**Penilaian saya:** benar

**Koreksi & alasan:** Setelah diperiksa terhadap syarat di `docs/02-decomposition.md` bagian 1 dan bukti `N1`–`N3` di `docs/01-data-lapangan.md`, jumlah node, penomoran tingkat, label FW, serta rujukan bukti (`N1` No. 1–5, `N2` No. 1–4, `N3` No. 2–5) sudah cocok tanpa ada klaim yang dikarang. Hasilnya langsung dipakai di `docs/02-decomposition.md`.

**Pilar CT:** Decomposition

#### J04 · Deteksi bentrok jadwal sesi privat pada FW1

**Tanggal:** 12 Desember 2026, minggu PTS−1

**Tujuan:** Merancang pseudocode `SIMPAN_JADWAL_LES` (FW1) di `docs/04-algorithm.md` untuk mencegah jadwal bentrok.

**Prompt:**

> (tool AI: Antigravity) lanjut algorithm.md

**Ringkasan jawaban AI:** AI menyusun pseudocode `SIMPAN_JADWAL_LES` yang mengecek jadwal bentrok hanya ketika `j.idMurid == idMurid`, `j.tanggal == tanggal`, dan `j.jamMulai == jamMulai` sama.

**Penilaian saya:** salah

**Koreksi & alasan:** Kondisi tersebut hanya mencegah duplikasi jadwal untuk murid yang sama, tetapi gagal menolak dua murid berbeda yang sama-sama memesan kelas `privat` di tanggal dan jam yang sama. Saat diuji memakai Node.js dengan `M-001` (`privat`, `2026-12-14`, `15:30`) lalu menambahkan `M-002` (`privat`, `2026-12-14`, `15:30`), fungsi awal mengembalikan `{ ok: true }`. Setelah dikoreksi agar waktu yang sama ditolak jika `j.idMurid == idMurid ATAU jenisSesi == "privat" ATAU j.jenisSesi == "privat"` (sedangkan kelas `reguler` beda murid tetap diizinkan), uji `assert.strictEqual` menghasilkan galat `"Jadwal bentrok pada tanggal dan jam tersebut"` dan mencetak `semua uji koreksi lulus`. Koreksi dipakai di `docs/04-algorithm.md` (FW1 dan kasus tepi `K3`).

**Pilar CT:** Algorithm Design

#### J05 · Perhitungan tagihan SPP skema bulanan pada FW3

**Tanggal:** 12 Desember 2026, minggu PTS−1

**Tujuan:** Merancang pseudocode `HITUNG_DAN_TANDAI_SPP` (FW3) di `docs/04-algorithm.md` agar sesuai aturan pembayaran bimbel di lapangan.

**Prompt:**

> (tool AI: Antigravity) lanjut algorithm.md

**Ringkasan jawaban AI:** AI memisahkan rumus `totalTagihan`: jika `skemaSpp == "per_pertemuan"` dikalikan `jumlahPertemuan * tarifSpp`, sedangkan jika `bulanan` langsung memakai `tarifSpp` tanpa dikalikan jumlah pertemuan.

**Penilaian saya:** salah

**Koreksi & alasan:** Berdasarkan jawaban `N1` No. 3 & 5 di `docs/01-data-lapangan.md`, wali murid yang meminta pembayaran bulanan via transfer (TF) pun nominal SPP-nya tetap dihitung berdasarkan jumlah pertemuan anak dari buku dan kartu absen. Pada uji Node.js untuk murid `bulanan` dengan `tarifSpp = 50000` dan `3` kali hadir, fungsi awal menghasilkan `50000`, sedangkan rumus koreksi (`jumlahPertemuan * tarifSpp`) menghasilkan `150000` (`semua uji koreksi lulus`). Koreksi dipakai di `docs/04-algorithm.md` (FW3 dan kasus tepi `K7`).

**Pilar CT:** Evaluation

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
