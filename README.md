# dropbear

`dropbear-2019.78.tar.bz2` adalah tarball asli Dropbear 2019.78.

`dropbear-info-akun.patch` adalah patch Rizki18 untuk `svr-auth.c`: banner final satu pesan sesudah password terbukti benar.

Pembagiannya:

- `/etc/issue.net` cukup berisi baris polos yang mudah diedit lewat menu, dihitung per baris: baris pertama jadi judul (bawaan `Premium Servers`), baris-baris tengah jadi Notes (boleh banyak baris, enter berarti baris baru dan baris kosong berarti jarak), dan baris terakhir jadi penutup (bawaan `Thanks For Time`). Jadi kalimatnya boleh diganti siapa pun, tidak harus Premium/Notes/Thanks.
- Patch mengambil ketiga baris itu, lalu menyusunnya rata tengah selebar 44 kolom dengan warna HTML font: garis titik-titik gradasi, judul Premium, Notes, pemisah, INFO AKUN, Thanks, garis titik-titik penutup. Rata tengah dihitung otomatis dari panjang tiap baris, dan ada baris kosong sesudah judul Premium, sesudah Notes, sesudah judul INFO AKUN, dan sesudah Batas login.
- INFO AKUN dibaca dari db akun script (`/etc/ssh_expired.db`, `/etc/ssh_trial.db`, `/etc/ssh_max_login.db`): layanan, username, masa aktif, sisa waktu, dan batas login. Info disisipkan di antara Notes dan Thanks.
- Bila db tidak ada atau user tidak ditemukan, banner tetap tampil tanpa INFO AKUN dan login tidak gagal karenanya. Banner lama yang masih berhiasan HTML/progres juga dibersihkan patch; baris progres lama tidak ikut tampil.
- Password salah tidak menerima banner maupun info akun.

Modul `dropbear-custom.sh` (repo modul-private) mengunduh tarball + patch ini, memverifikasi SHA256 keduanya, menerapkan patch, lalu membangun Dropbear di staging sebelum memasangnya. Modul itu juga memasang `/etc/issue.net` bawaan tiga baris di atas.
