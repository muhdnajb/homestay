# Imej laman web

Foto asal disimpan dalam folder ini. Laman web menggunakan versi saiz web dalam folder `web/` (format WebP) supaya laman dimuatkan dengan pantas, terutamanya di telefon.

## Saiz yang digunakan

Setiap foto ada tiga saiz dalam `web/`:

- `nama-320.webp`: gambar kecil (thumbnail) di bawah galeri
- `nama-800.webp`: foto utama di telefon
- `nama-1600.webp`: foto utama di desktop dan paparan skrin penuh

Foto utama di bahagian atas laman menggunakan `web/hero-800.webp`, `hero-1280.webp` dan `hero-1920.webp`.

## Tambah atau tukar foto galeri

Senarai foto ada dalam objek `PROPERTIES` dalam `index.html`.

**Cara terbaik (laman lebih pantas):** sediakan tiga saiz di atas dalam folder `web/`, kemudian tambah satu baris:

```js
webPhoto("dfamily-taman", "Taman sisi rumah"),
```

**Cara cepat:** letak foto asal dalam folder ini dan rujuk terus. Foto ini juga berfungsi, cuma saiz fail lebih besar:

```js
{ url: IMG + "dfamily-taman.jpg", caption: "Taman sisi rumah" },
```

Foto pertama dalam senarai menjadi foto utama galeri.
