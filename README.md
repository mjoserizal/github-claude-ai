# Website Builder Skill

## Kapan Skill Ini Digunakan
Gunakan skill ini ketika pengguna meminta:
- Membuat landing page, company profile, atau website bisnis
- Membuat portfolio personal
- Membuat dashboard admin
- Membuat toko online / e-commerce
- Membuat website restoran / kafe / catering
- Permintaan umum "buatkan website", "bikin halaman", "buat UI"

---

## Aturan Wajib (Selalu Ikuti)

1. **Satu file** — semua HTML, CSS, dan JavaScript dalam 1 file `.html`
2. **Responsive** — wajib tampil bagus di HP dan desktop (gunakan media queries)
3. **Tidak ada dependency eksternal** — jangan pakai CDN framework berat; boleh pakai Google Fonts
4. **Data dummy realistis** — isi dengan konten placeholder yang masuk akal (nama, harga, deskripsi nyata)
5. **Animasi halus** — gunakan CSS transition/animation untuk hover, scroll, dan interaksi
6. **Warna konsisten** — gunakan CSS variables untuk warna agar mudah diganti
7. **Komentar kode** — tambahkan komentar singkat di setiap section HTML dan CSS

---

## Template per Tipe Website

### 1. Landing Page Bisnis
**Trigger:** "landing page", "company profile", "website bisnis", "website jasa"

**Struktur wajib:**
- Header sticky: logo teks + navigasi (Home, Tentang, Layanan, Kontak)
- Hero: judul besar + deskripsi + tombol CTA
- Section layanan: 3 kartu (ikon SVG inline, judul, deskripsi)
- Section testimoni: 2-3 kutipan pelanggan
- Footer: info kontak + media sosial

**Default style:**
```css
:root {
  --primary: #2563EB;
  --dark: #1E3A5F;
  --light: #DBEAFE;
  --text: #374151;
  --bg: #FFFFFF;
}
```

---

### 2. Portfolio Personal
**Trigger:** "portfolio", "portofolio", "cv online", "website pribadi"

**Struktur wajib:**
- Navbar sticky + smooth scroll
- Hero: avatar bulat placeholder + nama + tagline + tombol CTA
- About: bio + skill badges atau progress bar
- Portfolio grid: 6 proyek (gambar placeholder, judul, deskripsi, tag teknologi)
- Contact: form (nama, email, pesan) + info kontak
- Footer minimalis

**Default style:**
```css
:root {
  --primary: #7C3AED;
  --dark: #0F172A;
  --accent: #A78BFA;
  --text: #CBD5E1;
  --bg: #0F172A;
}
```

---

### 3. Dashboard Admin
**Trigger:** "dashboard", "admin panel", "panel manajemen", "monitoring"

**Gunakan React** (bukan HTML biasa) karena butuh state management.

**Struktur wajib:**
- Sidebar navigasi: Dashboard, Produk, Pesanan, Pelanggan, Laporan
- Header: search bar + notifikasi + avatar
- Konten utama:
  - 4 kartu statistik (Total Penjualan, Pesanan Baru, Pelanggan, Revenue)
  - Grafik penjualan (gunakan SVG chart buatan sendiri atau recharts)
  - Tabel pesanan terbaru dengan status badge
  - Daftar produk terlaris

**Default style:**
```css
:root {
  --sidebar: #1E293B;
  --primary: #3B82F6;
  --bg: #F8FAFC;
  --card: #FFFFFF;
  --text: #374151;
}
```

---

### 4. Toko Online / E-Commerce
**Trigger:** "toko online", "e-commerce", "katalog produk", "toko"

**Struktur wajib:**
- Header: logo + search bar + keranjang (dengan counter badge)
- Banner promo: slider 3 banner dengan teks + tombol
- Grid produk: 8 produk (foto placeholder, nama, harga, rating bintang, tombol beli)
- Filter sidebar: kategori, rentang harga, rating
- Modal detail produk: gambar besar, deskripsi, pilih varian, tambah ke keranjang
- Footer lengkap

**Fitur interaktif wajib:**
- Counter keranjang bertambah saat klik "Tambah ke Keranjang"
- Filter produk berfungsi
- Modal buka/tutup dengan animasi

**Default style:**
```css
:root {
  --primary: #F97316;
  --dark: #1C1917;
  --light: #FFF7ED;
  --text: #374151;
  --bg: #FFFFFF;
}
```

---

### 5. Website Restoran
**Trigger:** "restoran", "kafe", "cafe", "catering", "rumah makan", "warung"

**Struktur wajib:**
- Hero fullscreen: background gelap + overlay + nama restoran + jam buka
- Menu section: tab kategori (Makanan, Minuman, Dessert) + kartu menu
- About: cerita singkat + foto chef placeholder
- Galeri: grid 6 foto placeholder
- Reservasi: form (nama, tanggal, jam, jumlah tamu)
- Info lokasi: placeholder peta + alamat + telepon
- Footer

**Default style:**
```css
:root {
  --primary: #92400E;
  --accent: #D97706;
  --light: #FEF3C7;
  --text: #1C1917;
  --bg: #FFFBEB;
}
```

---

## Komponen Standar yang Selalu Dipakai

### Navbar Responsive
```html
<!-- Selalu tambahkan hamburger menu untuk mobile -->
<nav class="navbar">
  <div class="logo">NamaBrand</div>
  <ul class="nav-links">...</ul>
  <button class="hamburger" onclick="toggleMenu()">☰</button>
</nav>
```

### Placeholder Gambar
Gunakan warna solid dengan teks daripada URL eksternal:
```html
<div class="img-placeholder" style="background:#E2E8F0; display:flex; align-items:center; justify-content:center; color:#94A3B8;">
  📷 Foto Produk
</div>
```

### Tombol CTA
```html
<a href="#" class="btn-primary">Hubungi Kami</a>
<a href="#" class="btn-secondary">Pelajari Lebih</a>
```
```css
.btn-primary {
  background: var(--primary);
  color: white;
  padding: 12px 28px;
  border-radius: 8px;
  text-decoration: none;
  transition: opacity 0.2s;
}
.btn-primary:hover { opacity: 0.85; }
```

---

## Output Format

Selalu akhiri dengan ringkasan singkat:
```
✅ Selesai! Website [tipe] untuk [nama] sudah dibuat.
Fitur: [list fitur utama]
Untuk kustomisasi: ganti nilai CSS variable di bagian :root {}
```

---

## Catatan Tambahan
- Kalau pengguna tidak menyebut warna, gunakan warna default sesuai tipe di atas
- Kalau pengguna tidak menyebut nama bisnis, gunakan placeholder "[Nama Bisnis]"
- Selalu tambahkan smooth scroll: `html { scroll-behavior: smooth; }`
- Selalu tambahkan `box-sizing: border-box` di CSS reset
