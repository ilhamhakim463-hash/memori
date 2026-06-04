# 📸 MemoriesBox — Album Foto Kenangan

Website album foto dengan tema biru langit, animasi lucu, fitur upload foto, wishlist, dan panel admin lengkap.

---

## 🚀 Cara Pakai

### Buka Website
1. Ekstrak file ZIP ini
2. Buka file `index.html` di browser (Chrome / Firefox / Edge)
3. Website langsung jalan — tidak perlu internet untuk fitur utama!
   *(Hanya butuh internet untuk memuat font Google dan foto dari URL eksternal)*

---

## ✨ Fitur Lengkap

### 🏠 Halaman Beranda
- Grid album yang cantik dengan animasi kartu
- Animasi awan mengambang di background
- Matahari bersinar & bintang berkedip
- Pencarian album real-time
- Sorting: Terbaru / Terlama / Nama A-Z / Terbanyak Foto
- Badge "✨ Baru" untuk album yang baru dibuat
- Badge "🔥 Hot" untuk album dengan banyak foto

### 🖼️ Lihat Album
- Header album dengan sampul dan info lengkap
- Grid foto dengan efek hover
- Lightbox foto: klik foto untuk tampil besar
- Navigasi foto (tombol ‹ › atau keyboard ← →)
- Tekan `Escape` untuk tutup lightbox

### ❤️ Wishlist
- Klik ikon hati di kartu album untuk simpan ke wishlist
- Animasi hati melayang saat ditambahkan
- Badge counter di navbar
- Halaman khusus wishlist

### ⚙️ Panel Admin
**Login:** password default = `admin123`

#### Tab Album:
- Buat album baru dengan nama, emoji ikon, deskripsi
- **Upload gambar sampul** dari device (JPG/PNG/WEBP maks 5MB)
- Atau gunakan URL gambar dari internet
- Hapus album (dengan konfirmasi)

#### Tab Foto:
- **Upload foto dari device** — bisa banyak sekaligus (multi-upload)!
- Drag & drop foto langsung ke area upload
- Tambahkan deskripsi per foto
- Atau pakai URL foto dari internet
- Foto dikompresi otomatis sebelum disimpan
- Tips: gunakan [Unsplash](https://unsplash.com) untuk foto gratis

#### Tab Setelan:
- Ganti password admin (terenkripsi)
- Reset semua data

---

## 🔒 Keamanan
- Password admin dienkripsi dengan Base64 sebelum disimpan
- Semua data tersimpan di `localStorage` browser
- Foto yang diupload dikonversi ke Base64 dan disimpan lokal
- Data tidak dikirim ke server manapun — 100% lokal

---

## 📂 Struktur File

```
memoriesbox/
├── index.html          ← File utama, buka ini di browser
├── css/
│   └── style.css       ← Semua styling & animasi
├── js/
│   ├── data.js         ← Manajemen data & enkripsi
│   ├── app.js          ← Navigasi, render album, lightbox, wishlist
│   ├── admin.js        ← Panel admin & manajemen album/foto
│   └── upload.js       ← Upload & resize gambar
└── README.md           ← File ini
```

---

## 💡 Tips Penggunaan

- **Foto dari internet:** Klik kanan foto di Google/Unsplash → "Salin alamat gambar" → tempel di kolom URL
- **Foto dari HP:** Gunakan fitur upload, bisa pilih banyak foto sekaligus
- **Backup data:** Buka DevTools → Application → localStorage → salin nilai `memoriesbox_v2`
- **Pindah perangkat:** Data hanya ada di browser yang digunakan, belum ada sinkronisasi cloud

---

## 🎨 Kustomisasi

Edit `css/style.css` untuk mengubah:
- Warna tema: ubah nilai di bagian `:root { --sky-... }`
- Font: ganti link Google Fonts di `index.html`
- Ukuran kartu: ubah `minmax(270px, 1fr)` di `.albums-grid`

---

*Dibuat dengan ❤️ — MemoriesBox v1.0*
