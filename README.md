# Keuangan Roadgrills (PWA)

Pembungkus PWA untuk web app Google Apps Script. Hanya berisi file statis; data tetap di Apps Script.

## Hosting di GitHub Pages
1. Buat repo, mis. `roadgrills-keuangan`, lalu unggah isi folder ini (index.html, sw.js, manifest.webmanifest, icons/) ke root repo.
2. Settings -> Pages -> Source: branch `main`, folder `/ (root)`.
3. Buka `https://<user>.github.io/roadgrills-keuangan/`. Semua path relatif, jadi sub-path aman.

## Install di Android
Chrome -> buka alamat di atas -> menu (tiga titik) -> **Install app** / Tambahkan ke layar utama.

## Install di iPhone
Safari -> buka alamat di atas -> **Share** -> **Add to Home Screen**.

## Catatan iOS
Safari memblokir cookie pihak ketiga, jadi iframe Google bisa tampil kosong. Jika itu terjadi, tekan **Buka langsung** (tombol kecil di pojok kanan bawah) untuk membuka aplikasi langsung dari script.google.com. Pastikan sudah login ke akun Google pemilik.

## Memperbarui
Ubah `CACHE` di `sw.js` (mis. `roadgrills-shell-v2`) setiap kali file shell berubah.
