# Mengurus ulasan tetamu

Edit [`reviews.json`](./reviews.json) untuk menambah rating dan ulasan. Fail ini tidak memerlukan Google Maps API key. Kad Google Maps pada laman kekal sebagai pautan ke listing, bukan sumber data ulasan yang disegerakkan.

Setiap objek penginapan menggunakan:

- `id`: ID yang sepadan dengan kad dalam `index.html` (`dfamily-homestay` atau `dzehra-homestay`).
- `rating`: rating keseluruhan pilihan, antara `0` hingga `5`; gunakan `null` untuk mengira purata daripada rating ulasan.
- `reviews`: array maklum balas. Setiap ulasan memerlukan `rating` antara `1` hingga `5` dan teks ulasan. Guna `author` dan `text`; format `name` dan `comment` juga disokong. `date`, `source` dan `authorUrl` adalah pilihan.

Contoh ulasan (gantikan dengan maklum balas sebenar sebelum diterbitkan):

```json
{
  "author": "Nama tetamu",
  "rating": 5,
  "text": "Tulis ulasan sebenar di sini.",
  "date": "2026-10-10",
  "source": "Google Maps",
  "authorUrl": "https://www.google.com/maps/"
}
```

Ulasan yang dipaparkan secara manual tidak disahkan secara automatik oleh Google. Gunakan label sumber yang tepat dan kebenaran yang sesuai apabila menyiarkannya. Untuk muatkan fail JSON, jalankan laman melalui pelayan tempatan atau hos web; `fetch()` tidak boleh membaca fail setempat apabila `index.html` dibuka terus melalui `file://`.

Jika kad memaparkan mesej sekatan `file://`, buka folder projek menggunakan pelayan tempatan (contohnya sambungan Live Server dalam VS Code), kemudian akses laman melalui alamat `http://localhost/...`.

Jika satu penginapan mempunyai beberapa ulasan, ulasan akan bertukar secara automatik setiap 6.5 saat dan boleh dikawal dengan butang sebelumnya/seterusnya. Laraskan sela masa melalui `REVIEW_AUTOPLAY_INTERVAL` dalam `index.html`.
