# NusaKopi & Roastery — Katalog UMKM & Manajemen Pesanan

Aplikasi web interaktif untuk pemesanan produk roastery dan manajemen operasional toko dengan dua peran pengguna (**Mode Pembeli** dan **Mode Admin**). Proyek ini dirancang untuk mensimulasikan alur transaksi UMKM dari pemilihan menu, pembayaran multi-metode, hingga pengelolaan stok secara real-time.

🔗 **Live Demo:** [Tautan GitHub Pages akan ditempel di sini setelah deploy]

---

## Fitur Utama

### 1. Mode Pembeli
- **Katalog & Pencarian Real-Time:** Filter produk berdasarkan kategori (*Semua Menu*, *Biji Kopi*, *Minuman Botol*, *Kudapan*) serta kolom pencarian instan.
- **Keranjang Belanja Dinamis:** Tambah/kurang jumlah item dengan validasi otomatis terhadap sisa stok yang tersedia.
- **Pembayaran Multi-Metode:**
  - **Cash (Tunai):** Pemesanan langsung tercatat dengan status menunggu konfirmasi kasir.
  - **Transfer Bank:** Menampilkan detail rekening tujuan lengkap dengan tombol salin nomor rekening otomatis.
  - **QRIS Instan:** Menampilkan modal kode QRIS beserta hitung mundur waktu pembayaran, animasi garis pemindai, dan simulasi verifikasi pembayaran lunas.
- **Struk & Konfirmasi WhatsApp:** Pembuatan nomor invoice otomatis, ringkasan rincian pesanan, serta tombol kirim format pesanan langsung ke WhatsApp.

### 2. Mode Admin
- **Dashboard Ringkasan Toko:** Memantau total pendapatan aktif, jumlah pesanan masuk, total varian produk, dan indikator peringatan stok menipis (`< 5`).
- **Manajemen Stok & Produk:** Tambah produk baru ke katalog, hapus produk, serta kontrol cepat penambahan atau pengurangan stok (`+1` / `-1`).
- **Manajemen Status Pesanan:** Memperbarui progres pesanan (*Menunggu Konfirmasi*, *Diproses*, *Selesai*, *Dibatalkan*) yang otomatis menyinkronkan status pembayaran.
- **Penyimpanan Lokal (`LocalStorage`):** Perubahan stok, produk baru, dan riwayat pesanan tetap tersimpan meskipun halaman di-refresh, dilengkapi tombol *Reset Data Demo*.

---

## Teknologi yang Digunakan
- **HTML5** — Struktur semantik aplikasi web.
- **Tailwind CSS** — Styling antarmuka responsif dan palet warna bertema roastery.
- **JavaScript (ES6+)** — Logika keranjang belanja, validasi stok, simulasi pembayaran QRIS, dan manajemen state.
- **Web LocalStorage API** — Persistensi data katalog dan transaksi di sisi browser.

---

## Struktur Folder
```text
nusakopi-roastery/
├── index.html      # Kode utama aplikasi (tampilan, gaya, dan logika interaktif)
└── README.md       # Dokumentasi proyek