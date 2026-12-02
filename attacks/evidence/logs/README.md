# Log bukti

Log di folder ini merangkum observasi dari screenshot pengujian DVWA lokal.
Nama akun, cookie sesi, token, kata sandi, dan data pribadi tidak boleh dimasukkan
ke log. Screenshot yang memuat informasi tersebut harus disamarkan sebelum
dibagikan atau di-commit.

| Log | Screenshot terkait | Catatan |
|---|---|---|
| `S2.1-low.txt` | `../screenshots/S2.1-low-01.png` | Injeksi Low: 5 baris hasil terlihat |
| `S2.1-medium.txt` | `../screenshots/S2.1-medium-01.png` | Baseline ID normal; injeksi belum terverifikasi |
| `S2.1-high.txt` | `../screenshots/S2.1-high-01.png` sampai `S2.1-high-05.png` | Navigasi ID normal; injeksi belum terverifikasi |
| `S2.2-low-reflected.txt` | `../screenshots/S2.2-low-reflected.png` | Teks sapaan terlihat; samarkan nama pada screenshot |
| `S2.2-low-stored.txt` | `../screenshots/S2.2-low-stored.png` | Dialog terlihat; screenshot mentah memuat cookie sesi, wajib disamarkan |
| `S2.3-low.txt` | `../screenshots/S2.3-low-01.png` | Ada output tambahan; konteks input belum terlihat |

Log hanya menyatakan hal yang tampak pada bukti. Screenshot baseline tidak
dihitung sebagai bukti eksploit berhasil. Perbarui status hanya setelah
pengujiannya, penyamaran, dan tinjauan buktinya selesai.
