# Topologi Lab AI-Powered Security Assessment

## Tujuan dan batas ruang lingkup

Lab ini menyediakan target DVWA untuk pembelajaran keamanan aplikasi web. Aplikasi hanya dipublikasikan ke alamat *loopback* host `http://localhost:8080`; jangan mengubah pemetaan port menjadi terbuka ke seluruh antarmuka jaringan. Jaringan bridge biasa memungkinkan host mengakses aplikasi, tetapi container DVWA mungkin dapat membuat koneksi keluar. Jangan gunakan lab untuk menguji sistem di luar cakupan milik tim.

Jaringan Docker menggunakan bridge biasa, bukan mode `internal`; karena itu, binding port ke `127.0.0.1` membatasi akses masuk dari host lain tetapi tidak memblokir koneksi keluar dari container. Tidak ada subnet atau alamat IP container yang ditetapkan secara statis; alamat internal Docker dapat berubah dan bukan alamat target yang dijanjikan proyek. AI assistant hanya menerima URL target lokal `http://localhost:8080` (atau ekuivalen *loopback* pada port 8080).

## Arsitektur

1. **Mesin host** menjalankan Docker Desktop dan peramban. Akses target melalui `http://localhost:8080`.
2. **Compose service `dvwa`** menjalankan container `dvwa-web` dari image `vulnerables/web-dvwa:latest`, mendengarkan pada `80/tcp`, dan berstatus `running` saat verifikasi.
3. **Compose service `db`** menjalankan container `dvwa-db` dari image `mysql:8.0`. Statusnya `running (healthy)` saat verifikasi. Aplikasi mengaksesnya melalui nama service `db` pada port internal `3306`.
4. Kedua container terhubung ke jaringan bridge lokal `uas-lab-net`. Database menyimpan data pada volume Docker `uas-lab_dvwa-db-data`, yang dipasang di `/var/lib/mysql`.

## Diagram

Diagram sumber tersedia di [lab/network-diagram.svg](../lab/network-diagram.svg); versi PNG untuk pratinjau tersedia di [lab/network-diagram.png](../lab/network-diagram.png).

## Status Compose yang diverifikasi

Pada pemeriksaan terakhir, `docker compose -f .\lab\docker-compose.yml ps` menunjukkan `dvwa-web` aktif dan port `127.0.0.1:8080` dipetakan ke `80/tcp`; `dvwa-db` aktif dengan status `healthy`. Pemeriksaan konfigurasi Compose dan Docker mengonfirmasi image, jaringan, serta volume yang ditampilkan pada diagram.

| Komponen | Konfigurasi aktual |
|---|---|
| Project Compose | `uas-lab` |
| Service/container web | `dvwa` / `dvwa-web` — `vulnerables/web-dvwa:latest` |
| Status web | `running` |
| Publikasi web | `127.0.0.1:8080` → container `80/tcp` |
| Service/container database | `db` / `dvwa-db` — `mysql:8.0` |
| Status database | `running (healthy)` |
| Port database | `3306/tcp` untuk koneksi internal; tidak ada `ports` yang mempublikasikan database ke host |
| Network | `uas-lab-net`, driver `bridge`, scope `local` |
| Volume data | `dvwa-db-data` di Compose, nama Docker aktual `uas-lab_dvwa-db-data`, mount `/var/lib/mysql` |

Status container adalah snapshot saat pemeriksaan dan dapat berubah setelah container dihentikan atau dimulai ulang. Nama network dan volume mengikuti konfigurasi Compose yang saat ini dijalankan.

## Konfigurasi target

| Item | Nilai |
|---|---|
| Aplikasi | DVWA |
| URL dari host | `http://localhost:8080` |
| Login awal DVWA | `admin` / `password` |
| Nilai level yang diminta saat awal | `low` (pastikan nilainya di antarmuka DVWA sebelum pengujian) |
| Nama proyek Compose | `uas-lab` |
| Jaringan Docker | `uas-lab-net` (bridge; DVWA mungkin dapat terhubung keluar) |
| Persistensi basis data | Compose volume `dvwa-db-data` (nama Docker aktual `uas-lab_dvwa-db-data`) pada `/var/lib/mysql` |

Kredensial tersebut hanya untuk lab lokal. Jangan memakai konfigurasi ini untuk layanan publik atau produksi. Ganti kata sandi DVWA setelah *setup* awal bila diperlukan oleh prosedur pengujian.

## Menjalankan dan memeriksa lab

Dari direktori proyek pada PowerShell:

```powershell
docker compose -f .\lab\docker-compose.yml config
docker compose -f .\lab\docker-compose.yml up -d
docker compose -f .\lab\docker-compose.yml ps
```

Pastikan layanan `db` berstatus sehat sebelum melakukan pengujian. Buka `http://localhost:8080` dari host, masuk ke pengaturan keamanan DVWA, lalu verifikasi/pilih level yang akan diuji. Variabel `DVWA_DEFAULT_SECURITY` bergantung pada dukungan image; jangan menganggap level aktif hanya dari berkas Compose. Binding `127.0.0.1` membatasi akses masuk melalui port yang dipublikasikan, tetapi tidak membatasi koneksi keluar container. Jangan meneruskan port tersebut ke router atau jaringan lain. Jika isolasi koneksi keluar diperlukan, terapkan aturan firewall yang sesuai sebelum menjalankan lab.

## Reset

Reset akan menghapus volume basis data dan seluruh data DVWA. Jalankan `.\lab\reset-lab.ps1` lalu ketik `RESET` saat diminta, atau gunakan `-ConfirmReset` hanya setelah memastikan kehilangan data memang diinginkan. Alternatif lintas platform tersedia pada `lab/reset-lab.sh` dan memerlukan argumen `--yes` untuk mode tanpa interaksi.

## Batasan dan catatan

- Jangan memindai alamat atau jaringan di luar target `localhost:8080`.
- Jangan mengubah pemetaan port menjadi `8080:80` tanpa alamat `127.0.0.1`.
- Jangan menganggap alamat container tetap; hanya URL host di atas yang didukung oleh proyek.
- Jangan menaruh bukti yang berisi kata sandi, *cookie* sesi, atau data pribadi tanpa penyamaran.
