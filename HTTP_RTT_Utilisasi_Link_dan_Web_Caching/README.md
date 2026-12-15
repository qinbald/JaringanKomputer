# Soal 2 — Application Layer: HTTP RTT, Utilisasi Link & Web Caching

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan kamu memesan 11 menu makanan lewat telepon—harus tutup-telepon 11 kali vs sekali sambung langsung pesan semua. Di kampus, ratusan mahasiswa juga terus mengambil barang yang sama lewat satu-satunya pintu tol keluar kota.
- **Masalahnya:** Tutup-buka sambungan berulang kali membuang waktu (22 RTT), dan kalau semua orang melewati pintu tol sempit yang sama tanpa stok lokal, jalan langsung macet parah (96% penuh) dan antrean menumpuk.
- **Hubungannya dengan Simulasi Ini:** Di kanvas simulasi, lihat bedanya Non-Persistent vs Persistent HTTP (Tab 1), efek memasang gudang stok lokal/Cache LAN (Tab 2), serta seberapa cepat waktu tunggu rata-rata D_avg (Tab 3).

---

Dokumentasi ini berisi penjelasan konteks materi dan panduan membaca aplikasi simulasi interaktif [`simulasi_http_rtt_utilisasi_web_caching.html`](./simulasi_http_rtt_utilisasi_web_caching.html).

---

## 1. Penjelasan Konteks Materi

### Mengapa Masuk ke Topik *Application Layer* (Lapisan Aplikasi)?
Dalam mata kuliah **Jaringan Komputer**, *Application Layer* tidak membahas pembuatan tampilan website (HTML/CSS), melainkan membahas **protokol komunikasi antar-aplikasi di jaringan**—dalam soal ini adalah protokol **HTTP** (untuk Web) dan mekanisme **Web Caching / Proxy Server**.

Keputusan di level aplikasi (misalnya memilih *Persistent HTTP* atau memasang *Web Cache*) berdampak langsung pada performa jalur fisik jaringan (pipa koneksi Internet kampus).

### Skenario Nyata pada Soal
Bayangkan sebuah **kampus** dengan banyak mahasiswa yang mengakses web secara bersamaan melalui Wi-Fi kampus atau kabel lab (**jaringan LAN lokal**). Seluruh trafik Internet kampus tersebut harus keluar-masuk melewati **satu pipa koneksi (link akses ISP)** berkapasitas **1,00 Mbps**.

Ada **3 masalah utama** yang dianalisis pada soal ini:

1. **Cara Browser Mengambil Halaman Web (HTTP RTT)**
   - Satu halaman web terdiri dari **1 Base HTML** (kerangka halaman) dan **10 objek referensi** (gambar, CSS, JavaScript, dll.) → total **11 objek**.
   - **Non-Persistent HTTP (HTTP/1.0):** Setiap objek membuka koneksi TCP baru (1 RTT) lalu meminta & menerima objek (1 RTT), kemudian ditutup. Total **2 RTT per objek** → $2 \times 11 = \mathbf{22\text{ RTT}}$.
   - **Persistent HTTP (HTTP/1.1):** Koneksi TCP hanya dibuka **1 kali di awal** (1 RTT) dan dibiarkan tetap terbuka untuk mengambil semua 11 objek secara berurutan → $1 + 11 = \mathbf{12\text{ RTT}}$.

2. **Kepadatan Pipa Akses ISP (Utilisasi Link & Antrean)**
   - Dengan laju permintaan $r = 12\text{ req/detik}$ dan ukuran objek $L = 80\text{ kbit}$, total trafik yang masuk adalah $12 \times 80 = 960\text{ kbit/detik}$.
   - Dibandingkan kapasitas pipa $R = 1000\text{ kbit/detik}$ (1 Mbps), utilisasi link tanpa cache mencapai **96%**.
   - Menurut teori antrean (*M/M/1 queueing*), saat utilisasi mendekati **100%**, *delay* antrean melonjak secara eksponensial sehingga **pipa hampir jenuh dan antrean menumpuk**.

3. **Solusi dengan Web Caching (Proxy Server di LAN Lokal Kampus)**
   - Kampus memasang **Cache LAN** di dalam jaringan internal kampus (sebelum keluar ke pipa ISP).
   - **Cache HIT ($h = 50\%$):** Separuh permintaan yang datanya sudah tersimpan di Cache LAN langsung dijawab lewat jaringan lokal kampus ($D_{\text{LAN}} = 0,020\text{ detik}$) **tanpa melewati pipa ISP**.
   - **Cache MISS ($1 - h = 50\%$):** Hanya separuh sisanya yang keluar lewat pipa ISP menuju *Origin Server* ($D_{\text{Internet}} = 1,5\text{ detik}$).
   - **Dampak ganda:**
     - Utilisasi pipa ISP turun dari **96%** menjadi **48%** (antrean kembali lancar).
     - Delay rata-rata ($D_{\text{avg}}$) turun dari **1,52 detik** menjadi **$0,020 + (0,5 \times 1,5) = \mathbf{0,77\text{ detik}}$**.

---

## 2. Ringkasan Jawaban Soal

| Poin | Pertanyaan | Rumus / Perhitungan | Hasil |
| :--- | :--- | :--- | :--- |
| **a** | Total RTT Non-Persistent HTTP | $2 \times (1 + 10)$ | **22 RTT** |
| **b** | Total RTT Persistent HTTP | $1 + (1 + 10)$ | **12 RTT** |
| **c** | Utilisasi link akses tanpa cache | $(12 \times 80) / 1000 \times 100\%$ | **96%** |
| **d** | Utilisasi link akses dengan cache | $(1 - 0,50) \times 96\%$ | **48%** |
| **e** | Delay rata-rata ($D_{\text{avg}}$) dengan cache | $0,020 + (1 - 0,50) \times 1,5$ | **0.77 detik** |
| **f** | Kondisi link akses tanpa cache | Utilisasi 96% (mendekati 100%) | **Hampir jenuh, antrean menumpuk** |

---

## 3. Panduan Membaca Aplikasi ([`simulasi_http_rtt_utilisasi_web_caching.html`](./simulasi_http_rtt_utilisasi_web_caching.html))

Buka file `simulasi_http_rtt_utilisasi_web_caching.html` langsung di browser (Chrome/Edge/Firefox — bisa dijalankan *offline*). Ikuti alur membaca berikut agar konsepnya langsung terlihat jelas:

### A. Panel Kiri (Parameter) & 6 Kartu Metrik (Atas)
- **Panel Kiri** berisi slider dan kotak angka untuk seluruh parameter soal ($L, R, r, h, D_{\text{Internet}}, D_{\text{LAN}}, N$).
- **6 Kartu Metrik** di bagian atas menampilkan hasil **Jawaban a sampai f** secara *real-time*.
- Coba geser satu slider (misalnya $h$ atau $r$) dan perhatikan kartu mana yang ikut berubah—ini membantu memahami keterkaitan antar-rumus.
- Klik **Reset ke Nilai Soal** kapan saja untuk mengembalikan semua angka ke nilai asli soal.

### B. Tab 1 — Perbandingan RTT (Non-Persistent vs Persistent HTTP)
- **Jalur Atas (Non-Persistent):** Amati paket **Biru** (TCP Handshake) dan **Hijau** (HTTP Request/Response) selalu muncul bergantian untuk setiap kotak objek (`HTML`, `O1`, `O2`, ...). Satu objek = 2 RTT.
- **Jalur Bawah (Persistent):** Paket **Biru** hanya muncul **1 kali di awal**, lalu koneksi tetap terbuka (garis biru menyala) untuk mengirim semua paket **Hijau** secara berurutan.
- Gunakan tombol **Play / Pause / Reset** dan kecepatan **0.5x / 1x / 2x** untuk mengamati momen ketika jalur bawah selesai lebih dulu di **12 RTT** dibanding jalur atas di **22 RTT**.

### C. Tab 2 — Utilisasi Link & Antrean
- **Saat `Cache LAN: OFF (0%)`:**
  - Semua paket masuk ke **Pipa Link Akses ISP** yang berwarna **merah (96%)**.
  - Perhatikan paket mulai **menumpuk di kotak Buffer Antrean**.
  - Lihat **grafik di sisi kanan**: titik merah berada di area curam (**Zona Kritis**), memvisualisasikan mengapa utilisasi mendekati 100% membuat antrean melonjak tajam.
- **Klik tombol `Cache LAN: ON (50%)`:**
  - Di kotak **Router & Cache LAN**, separuh paket memantul balik dengan efek kilau hijau **HIT!** dan tidak pernah masuk ke pipa ISP.
  - Pipa ISP langsung berubah menjadi **hijau (48%)**, antrean di buffer terkuras lancar, dan titik pada grafik kanan turun ke **Zona Aman**.

### D. Tab 3 — Delay Rata-Rata ($D_{\text{avg}}$) Dengan Cache
- Klik **Mulai Balapan HIT vs MISS** dan perhatikan **Stopwatch Digital** di bagian atas:
  - Kedua paket berangkat bersama dari **Client** ke **Cache LAN** (Jalur 1, dilewati 100% permintaan selama $D_{\text{LAN}} = 0,020\text{ dtk}$).
  - **Paket HIT (Hijau)** langsung berbelok lewat jalur atas dan **selesai di 0,020 detik**.
  - **Paket MISS (Oranye)** harus melanjutkan perjalanan ke **Origin Server** dan kembali lewat jalur bawah hingga **selesai di 1,520 detik**.
- Di bagian bawah kanvas terdapat **batang perbandingan skala waktu** serta **3 kartu langkah perhitungan** yang memperlihatkan bagaimana $D_{\text{avg}} = 0,77\text{ detik}$ terbentuk dari rata-rata tertimbang peluang HIT dan MISS.

---

## 4. Glosarium Singkat

- **RTT (Round-Trip Time):** Waktu tempuh 1 kali perjalanan pulang-pergi paket dari *client* ke *server* dan kembali ke *client*.
- **Base HTML & Objek Referensi:** File HTML utama beserta file pendukungnya (gambar, CSS, JS) yang menyusun satu halaman web utuh.
- **LAN Lokal Kampus:** Jaringan internal kampus (Wi-Fi kampus, kabel Ethernet lab/gedung) sebelum trafik keluar ke jaringan ISP publik.
- **Origin Server:** Server web asli di Internet tempat file halaman web disimpan.
- **Cache HIT / MISS:** *HIT* berarti objek ditemukan di Cache LAN lokal; *MISS* berarti objek tidak ada di cache sehingga harus diambil dari *Origin Server*.
- **Utilisasi Link ($\rho$):** Persentase kapasitas pipa akses yang terpakai oleh laju trafik masuk ($\frac{r \times L}{R}$).
