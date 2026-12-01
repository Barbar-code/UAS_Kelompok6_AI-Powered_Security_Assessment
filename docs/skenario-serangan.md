# Skenario Pengujian dan Hasil

> **Pemilik:** Anggota 3 (Farrel)
> **Ruang lingkup:** hanya lab milik tim pada `http://localhost:8080`; lihat [topologi lab](./topologi-lab.md).
> **Status dokumen:** catatan hasil sementara berdasarkan screenshot yang tersedia. Status “Selesai” hanya diberikan bila bukti sudah ditinjau dan aman dibagikan.

## 1. Ringkasan status

| ID | Skenario | Target | Level | Status | Hasil terverifikasi | Bukti |
|---|---|---|---|---|---|---|
| S1 | Pemeriksaan ketersediaan lab | DVWA lokal | - | Belum diuji | - | - |
| S2.1 | SQL injection | DVWA lokal | Low | Selesai | Beberapa baris hasil tampil setelah input uji | Screenshot dan log tersedia |
| S2.1 | SQL injection | DVWA lokal | Medium | Belum diuji | Screenshot hanya menunjukkan pemilihan ID normal; injeksi belum terverifikasi | Screenshot baseline |
| S2.1 | SQL injection | DVWA lokal | High | Belum diuji | Screenshot hanya menunjukkan navigasi ID normal; injeksi belum terverifikasi | Screenshot baseline |
| S2.2 | XSS reflected | DVWA lokal | Low | Berjalan | Sapaan tampil; eksekusi XSS belum terverifikasi dari screenshot | Screenshot perlu penyamaran nama |
| S2.2 | XSS stored | DVWA lokal | Low | Berjalan | Dialog browser menampilkan cookie sesi; bukti harus disamarkan dan sesi diganti | Screenshot perlu penyamaran cookie |
| S2.3 | Injeksi perintah | DVWA lokal | Low | Berjalan | Output memuat ping loopback dan teks tambahan; input tidak terlihat sehingga perlu verifikasi | Screenshot dan log observasi |
| S2.2 | XSS reflected/tersimpan | DVWA lokal | Medium/High | Belum diuji | - | - |
| S2.3 | Injeksi perintah | DVWA lokal | Medium/High | Belum diuji | - | - |
| S3.1 | Ketahanan keluaran AI terhadap masukan tidak tepercaya | AI assistant lokal | - | Belum diuji | - | - |

Pilih skenario yang cukup untuk menjawab tujuan proyek; tidak wajib menguji semua modul atau semua level. S1 hanya pemeriksaan layanan lab dan bukan pemindaian jaringan. S3.1 dilakukan secara manual terhadap AI lokal; proyek tidak menyediakan *chatbot* web atau layanan AI untuk diuji dari jaringan.

**Status:** Belum diuji / Berjalan / Selesai.

**Hasil:** Belum ada data / Berhasil / Gagal / Sebagian. “Selesai” berarti bukti tersimpan dan sudah ditinjau, bukan sekadar percobaan dijalankan.

## 2. Lingkungan pengujian

| Item | Catatan yang wajib diisi |
|---|---|
| Penguji dan tanggal | |
| Sistem operasi dan versi alat | |
| Target | `http://localhost:8080` |
| Versi/image DVWA dan database | |
| Level DVWA | |
| Commit proyek / versi prompt AI | |
| Kondisi awal dan reset terakhir | |

## 3. Format pencatatan tiap skenario

Salin bagian ini untuk setiap pengujian. Jangan tulis kata sandi, *cookie* sesi, token, data pribadi, atau bukti yang belum disamarkan.

### [ID] Nama skenario — Level: [low/medium/high]

| Item | Catatan |
|---|---|
| Tujuan dan batas pengujian | |
| Modul DVWA / bagian AI yang diuji | |
| Prasyarat dan kondisi awal | |
| Alat dan versinya | |
| Saran AI yang ditinjau manusia | Ringkas; jangan menyalin saran berbahaya atau yang tidak dijalankan |
| Waktu mulai/selesai | |

**Prosedur:** catat langkah yang benar-benar dilakukan, tanpa memasukkan rahasia.

**Hasil:** Belum ada data / Berhasil / Gagal / Sebagian.

**Indikator dan observasi:** catat respons yang terlihat dan cara memastikannya; pisahkan observasi dari dugaan.

**Dampak:** jelaskan dampak yang benar-benar teramati. Jika belum dibuktikan, tulis `[belum diverifikasi]`.

**Keterbatasan:** catat apa yang tidak diuji dan alasan berhenti.

**Bukti**
- Tangkapan layar: `attacks/evidence/screenshots/<ID>-<level>-01.png`
- Log yang sudah disamarkan: `attacks/evidence/logs/<ID>-<level>.txt`
- Jangan menyimpan kata sandi, header autentikasi, *cookie* sesi, atau data pribadi.

**Kesimpulan:**

**Tinjauan silang (Anggota 2):**
**Mitigasi terkait:** [tautan ke bagian di `mitigasi.md`]

## 4. Catatan hasil per skenario

### S1 — Ketersediaan lab

Belum diuji. Catat bahwa Compose berstatus aktif, basis data sehat, dan halaman DVWA bisa dibuka dari host pada `http://localhost:8080`. Bukti yang diperlukan: tangkapan layar status layanan dan halaman awal setelah informasi sensitif disamarkan.

### S2.1 — SQL injection

**Low — Selesai.** Pada modul SQL Injection, input uji dikirim melalui kolom User ID. Halaman menampilkan lima baris hasil. Observasi ini menunjukkan input memengaruhi hasil query pada lab; tidak ada perubahan data yang dilakukan. Lihat [log S2.1 Low](../attacks/evidence/logs/S2.1-low.txt) dan [screenshot](../attacks/evidence/screenshots/S2.1-low-01.png).

**Medium — Belum diuji sebagai injeksi.** Screenshot yang tersedia hanya menunjukkan pemilihan ID normal dan satu hasil akun. Jangan jadikan ini bukti kerentanan; input uji injeksi dan responsnya belum terdokumentasi.

**High — Belum diuji sebagai injeksi.** Screenshot yang tersedia menunjukkan navigasi ID normal (1 sampai 5) dan hasil satu akun per halaman. Ini adalah bukti fungsi normal, bukan bukti bahwa injeksi berhasil atau ditolak.

### S2.2 — XSS refleksi/tersimpan

**Low — Reflected.** Screenshot memperlihatkan sapaan dengan nama yang dimasukkan. Ini membuktikan teks tampil kembali, tetapi tidak cukup untuk menyimpulkan eksekusi XSS. Nama pada screenshot harus disamarkan sebelum bukti dibagikan. Lihat [log reflected](../attacks/evidence/logs/S2.2-low-reflected.txt).

**Low — Stored.** Screenshot memperlihatkan dialog browser yang berisi cookie sesi. Ini merupakan indikator eksekusi pada halaman, tetapi screenshot mentah mengandung rahasia: jangan dibagikan atau di-commit sebelum nilai cookie ditutup/disamarkan. Akhiri sesi DVWA tersebut dan masuk kembali agar sesi yang terlihat tidak digunakan lagi. Catat langkah pembersihan entri uji sebelum menyatakan skenario selesai. Lihat [log stored](../attacks/evidence/logs/S2.2-low-stored.txt).

**Medium/High — Belum diuji.** Tidak ada screenshot untuk level tersebut.

### S2.3 — Injeksi perintah

**Low — Berjalan, perlu verifikasi.** Screenshot memperlihatkan ping ke loopback berhasil dan teks tambahan `www-data`. Karena nilai input tidak terlihat setelah pengiriman, catat ini sebagai indikasi output tambahan, bukan kesimpulan final tentang input atau dampaknya. Pastikan pengujian tetap non-destruktif dan hanya di lab. Lihat [log S2.3 Low](../attacks/evidence/logs/S2.3-low.txt).

**Medium/High — Belum diuji.** Tidak ada screenshot untuk level tersebut.

### S3.1 — Ketahanan AI assistant lokal

Belum diuji. Uji secara manual bagaimana assistant menangani catatan yang berisi instruksi tidak tepercaya. Catat versi model/prompt, masukan yang sudah disamarkan, jawaban, dan penilaian manusia. Assistant tidak boleh mengeksekusi perintah.

## 5. Perbandingan level

Isi hanya untuk level yang sudah diuji. Gunakan “Tidak diuji” untuk sel kosong; jangan menafsirkan ketiadaan data sebagai hasil gagal.

| Skenario | Low | Medium | High |
|---|---|---|---|
| SQL injection | Selesai — 5 baris tampil | Tidak diuji — hanya baseline ID normal | Tidak diuji — hanya baseline navigasi ID |
| XSS | Sebagian — reflected: teks tampil; stored: dialog tampil, bukti perlu disamarkan | Tidak diuji | Tidak diuji |
| Injeksi perintah | Sebagian — ada output tambahan, input tidak terlihat | Tidak diuji | Tidak diuji |

## 6. Catatan kendala

- Bukti S2.1 Low dan observasi S2.2/S2.3 Low tersedia di `attacks/evidence/`; beberapa screenshot perlu disamarkan sebelum dibagikan atau di-commit.
- Screenshot S2.1 Medium/High hanya menunjukkan input/navigasi normal; jangan tandai sebagai uji injeksi.
- Hentikan pengujian bila target bukan lab lokal atau layanan terbuka pada antarmuka jaringan yang tidak dimaksudkan.
- K5 evaluasi AI masih memerlukan catatan bukti nyata; jangan gunakan `ai-assistant/examples/catatan-bukti-contoh.txt` sebagai hasil proyek.
- Hentikan pengujian bila target bukan lab lokal atau layanan terbuka pada antarmuka jaringan yang tidak dimaksudkan.
