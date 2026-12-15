# Simulasi Distance Vector (Bellman-Ford) — Link Next-Hop Putus

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan kamu di titik x ingin cepat sampai ke stasiun y. Kamu bertanya ke 4 teman di persimpangan terdekat (a, b, c, d) berapa sisa waktu tempuh dari tempat mereka ke stasiun.
- **Masalahnya:** Jika jalan menuju teman tercepat pertama (a) tiba-tiba ditutup karena perbaikan, kamu tidak boleh diam—kamu harus segera menghitung ulang rute tercepat kedua dari teman yang tersisa.
- **Hubungannya dengan Simulasi Ini:** Kamu = Router x, 4 Teman = Tetangga (a, b, c, d), penjumlahan jarak ke teman + sisa jarak = persamaan Bellman-Ford c(x,v) + d_v(y), dan saat x—a putus (∞), rute pindah ke b (total 11).

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami soal **Perhitungan Distance Vector (Bellman-Ford) Router `x` menuju `y` saat Link Next-Hop Putus**.

---

## 1. Data Soal

| Tetangga $v$ | Biaya Link $c(x,v)$ | Jarak ke $y$: $d_v(y)$ | Jarak ke $z$: $d_v(z)$ *(Pengecoh)* | Total ke $y$: $c(x,v) + d_v(y)$ |
| :---: | :---: | :---: | :---: | :---: |
| **`c`** | `9` | `3` | `6` | $9 + 3 = \mathbf{12}$ |
| **`b`** | `7` | `4` | `6` | $7 + 4 = \mathbf{11}$ |
| **`d`** | `4` | `8` | `7` | $4 + 8 = \mathbf{12}$ |
| **`a`** | `5` | `5` | `6` | $5 + 5 = \mathbf{10}$ |

---

## 2. Pembahasan Matematis (Bellman-Ford)

Persamaan **Bellman-Ford**:
$$d_x(y) = \min_{v} \{ c(x, v) + d_v(y) \}$$

1. **Kondisi Awal (semua link aktif):**
   $$d_x(y) = \min(12, 11, 12, 10) = \mathbf{10} \quad (\text{Next-Hop: } \mathbf{a})$$
2. **Kondisi Link Next-Hop (`x—a`) Putus ($c(x,a) = \infty$):**
   $$d_x(y) = \min(12, 11, 12) = \mathbf{11} \quad (\text{Next-Hop baru: } \mathbf{b})$$
3. **Catatan Pengecoh:** Kolom $d_v(z)$ tidak dipakai sama sekali karena yang ditanyakan hanya tujuan `y`.

---

## 3. Konsep Inti, Analogi & Glosarium Singkat

- **Distance Vector (RIP / Bellman-Ford) vs Link-State (OSPF / Dijkstra):** Distance Vector bersifat terdistribusi (hanya bertukar vektor jarak dengan tetangga langsung), sedangkan Link-State menyebarkan status link secara global untuk menjalankan Dijkstra.
- **Count-to-Infinity & Poisoned Reverse:** Berita link putus bisa menyebar lambat di Distance Vector hingga membentuk loop routing; *Poisoned Reverse* memitigasi loop 2-node dengan melaporkan jarak $\infty$ kembali ke next-hop asal.
- **Analogi Sederhana:** Kamu di titik `x` bertanya ke 4 teman di persimpangan (`a, b, c, d`) sisa jarak ke `y`. Awalnya lewat `a` tercepat (`10`); saat jalan ke `a` ditutup, kamu langsung memilih jalur tercepat kedua lewat `b` (`11`).

---

## 4. Panduan Menggunakan [`index.html`](./index.html)

1. Buka `index.html` di browser (mendukung mode offline, Clean Bento Grid desktop, dan Portrait-First mobile `≤ 768px`).
2. Klik **1️⃣ Langkah 1: Hitung Bellman-Ford Awal** lalu **✂️ Langkah 2: Putus Link (`x—a`) & Hitung Ulang** untuk melihat animasi pemindaian tiap jalur dan rumus dinamis.
3. Klik chip link (`x—c`, `x—b`, `x—d`, `x—a`) untuk bereksperimen memutus/menyambung link mana saja secara *real-time*.
4. Aktifkan **💡 Analogi**, buka **📘 Penjelasan Materi Lengkap** + pencarian glosarium, gunakan **🧭 Panduan Penggunaan** (*Spotlight Tour* di desktop / panduan statis di mobile), dan uji jawaban angka `11` di menu **📝 Evaluasi**.
