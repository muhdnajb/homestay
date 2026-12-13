# Portal admin demo

Portal ini ialah prototaip setempat dalam `index.html`, bukan sistem admin yang selamat untuk kegunaan awam atau data pelanggan sebenar.

- Buka portal melalui butang `Log Masuk Hos` di bahagian bawah (footer) laman.
- Passcode demo: `1111` (tetapan `ADMIN_DEMO_PASSCODE` dalam `index.html`).
- Rekod tempahan dan tetapan resit disimpan dalam `localStorage` pelayar, di bawah kunci `homestay-admin-demo-v1`. Data tidak disegerakkan, disandarkan atau dikongsi antara peranti.
- Portal mempunyai dua modul melalui navigasi admin: `Dashboard Analitik` (rekod tempahan, hasil, penghunian dan carta) dan `E-Receipt PDF Generator` (isi butiran resit secara manual, semak pratonton dan cetak/simpan PDF). Butang `Resit` pada rekod tempahan memuatkan butiran tempahan ke dalam borang resit.
- Apabila homestay dan tarikh dipilih dalam borang tempahan, medan `Jumlah (RM)` diisi secara automatik mengikut harga pakej laman web (tetapan `packages` dan `extraNight` dalam objek `PROPERTIES` dalam `index.html`). Jumlah ini boleh diubah jika harga lain dipersetujui.
- Jangan masukkan nama, nombor telefon atau maklumat pelanggan sebenar. Passcode berada dalam kod JavaScript yang boleh dibaca pengguna.
- Hasil bulanan diagihkan mengikut bilangan malam tempahan yang jatuh dalam bulan itu. Kadar penghunian dikira sebagai malam yang ditempah dibahagi dua unit darab jumlah hari bulan tersebut.
- Resit boleh dicetak atau disimpan sebagai PDF melalui dialog cetak pelayar. Ia bukan resit cukai atau sistem pembayaran.

Untuk penggunaan sebenar, ganti prototaip ini dengan autentikasi sisi pelayan, pangkalan data dan kawalan akses yang sesuai.
