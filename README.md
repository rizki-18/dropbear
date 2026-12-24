# dropbear

`dropbear-2019.78.tar.bz2` adalah tarball asli Dropbear 2019.78.

`dropbear-info-akun.patch` adalah patch Rizki18 untuk `svr-auth.c`: banner gabungan satu pesan. Sesudah password terbukti benar, Dropbear membaca db akun script (`/etc/ssh_expired.db`, `/etc/ssh_trial.db`, `/etc/ssh_max_login.db`) lalu mengirim banner bawaan `/etc/issue.net` dan info akun (username, masa aktif, sisa waktu, batas login) sebagai satu pesan banner, tampil di log aplikasi. Bila db tidak ada atau user tidak ditemukan, hanya banner bawaan yang dikirim; login tidak gagal karenanya. Password salah tidak menerima banner maupun info akun.

Modul `dropbear-custom.sh` (repo modul-private) mengunduh tarball + patch ini, memverifikasi SHA256 keduanya, menerapkan patch, lalu membangun Dropbear di staging sebelum memasangnya.
