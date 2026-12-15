# Simulasi Local DNS Resolver — Resolusi Iterated & Caching

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan resepsionis asrama diminta mencarikan nomor telepon beberapa tempat. Di mejanya sudah ada buku catatan berisi nomor beberapa buku kuning wilayah dan alamat yang pernah ia cari sebelumnya.
- **Masalahnya:** Jika resepsionis tidak memanfaatkan buku catatannya, setiap kali ada mahasiswa bertanya ia harus menelepon Pusat Informasi Nasional dulu dari nol sehingga antrean telepon makin panjang.
- **Hubungannya dengan Simulasi Ini:** Resepsionis = Local DNS Resolver, Buku Catatan = Live Cache, Pusat Informasi = Root Server, Buku Kuning Wilayah = TLD (.com/.net), dan Pemilik Nomor = Authoritative Server.

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami soal **Local DNS Resolver Asrama Mahasiswa** (Resolusi *Iterated Query*, *DNS Caching*, hierarki Root → TLD → Authoritative, dan peran TTL).

---

## 1. Data Soal

- **Cache Awal Local DNS Resolver:**
  1. `Server TLD .com`
  2. `Server TLD .net`
  3. `Authoritative example.org` *(entri pengecoh — tidak terpakai)*
- **3 Permintaan Klien Berurutan:**
  1. `a.example.com`
  2. `b.example.net`
  3. `c.example.com`

---

## 2. Pembahasan Langkah demi Langkah (Jawaban Akhir = 5 Kueri)

| Permintaan | Server Dilewati (Cache Hit) | Kueri Eksternal | Entri Baru Disimpan ke Cache |
| :--- | :--- | :--- | :--- |
| **1. `a.example.com`** | Lewati **Root** (`TLD .com` ada di cache) | **#1** → `TLD .com`<br>**#2** → `Auth example.com` | + `Auth example.com`<br>+ IP `a.example.com` |
| **2. `b.example.net`** | Lewati **Root** (`TLD .net` ada di cache) | **#3** → `TLD .net`<br>**#4** → `Auth example.net` | + `Auth example.net`<br>+ IP `b.example.net` |
| **3. `c.example.com`** | Lewati **Root & TLD `.com`** (`Auth example.com` sudah ada dari #1!) | **#5** → langsung ke `Auth example.com` | + IP `c.example.com` |

- **Total Kueri Eksternal = 5 kueri** (Root: `0`, TLD: `2`, Authoritative: `3`).
- *Perbandingan Mode Eksperimen (Cache Awal Kosong):* Jika cache kosong di awal, Root Server ditanya 2 kali (untuk `.com` dan `.net`) sehingga total kueri membengkak menjadi **7 kueri** (Root: `2`, TLD: `2`, Authoritative: `3`).

---

## 3. Konsep Inti, Analogi & Glosarium Singkat

- **Iterated vs Recursive Query:** Pada *Iterated Query*, server yang ditanya hanya memberi rujukan (*referral*) ke server tingkat berikutnya; pada *Recursive Query*, server menanggung pencarian sampai jawaban akhir.
- **Hierarki DNS:** `Root Server` → `TLD Server (.com/.net/.org)` → `Authoritative Server (example.com)`.
- **DNS Caching & TTL:** Rujukan/IP disimpan sementara selama *Time To Live (TTL)* agar kueri berikutnya tidak perlu mengulang dari Root atau TLD.
- **Analogi Asrama:** Resolver = *Resepsionis Asrama*; Cache = *Buku Catatan Nomor Telepon*; Root = *Pusat Informasi Nasional*; TLD = *Buku Kuning Wilayah*; Authoritative = *Pemilik Nomor Asli*.

---

## 4. Panduan Menggunakan [`index.html`](./index.html)

1. Buka `index.html` di browser (mendukung mode offline, Clean Bento Grid desktop, dan Portrait-First mobile `≤ 768px`).
2. Klik **▶ Putar Semua (3 Permintaan)** atau **Langkah Berikutnya ▶** sambil mengamati **Penghitung Kueri Real-Time** dan **Panel Live Cache** yang menyala hijau saat entri baru masuk.
3. Aktifkan **🧪 Mode Eksperimen: Kosongkan Cache Awal** untuk membandingkan 5 kueri vs 7 kueri.
4. Aktifkan **💡 Analogi**, buka **📘 Penjelasan Materi Lengkap** + pencarian glosarium, gunakan **🧭 Panduan Penggunaan** (*Spotlight Tour* di desktop / panduan statis di mobile), dan uji jawaban angka `5` di menu **📝 Evaluasi**.
