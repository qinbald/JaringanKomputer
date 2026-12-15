# Simulasi Arsitektur Keamanan Jaringan Kantor Notaris

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan menata gedung kantor notaris: tamu luar harus bisa masuk ke lobi untuk melihat brosur dan menitipkan surat, tetapi akta klien yang rahasia wajib disimpan di brankas ruang belakang yang terkunci.
- **Masalahnya:** Jika brankas ditaruh di lobi, kurir luar masuk ke ruang brankas, dokumen dikirim pakai amplop transparan, atau cuma mengandalkan CCTV tanpa satpam di pintu, data penting mudah dicuri.
- **Hubungannya dengan Simulasi Ini:** Di simulasi ini: Lobi = DMZ, Ruang Brankas = LAN Internal, Satpam Pintu = IPS Inline vs CCTV = IDS Pasif, Kotak Besi = IPsec ESP vs Amplop Transparan = IPsec AH, dan gerbang Wi-Fi = WPA3.

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami studi kasus **Rancangan Keamanan Jaringan Kantor Notaris** (DMZ, Firewall, SYN Cookies, VPN IPsec, IDS/IPS, serta WPA3 & TLS 1.3).

---

## 1. Konteks Soal & Studi Kasus Kantor Notaris

Sebuah kantor notaris merancang arsitektur jaringan **3 zona (*Defense in Depth*)** untuk melayani klien dari Internet sekaligus melindungi akta dan data sensitif di jaringan internal:

**Alur Zona:**
`Internet → Firewall luar (stateful) → DMZ → Firewall dalam + IPS → LAN internal`

**Penempatan Perangkat pada Soal:**
- `Web server → DMZ`
- `Mail server → LAN internal` *(bermasalah!)*
- `Database → DMZ` *(berbahaya!)*
- `DNS server → DMZ`

**Kebutuhan Keamanan (K1–K4) dan Keputusan pada Soal:**
- **K1:** Web server tidak dapat diakses karena banjir SYN *half-open* → Keputusan: *Aktifkan SYN Cookies di web server*
- **K2:** Dua cabang bertukar data rahasia lewat Internet publik → Keputusan: *VPN IPsec dengan AH saja antar gateway*
- **K3:** Eksploit SQL Injection menuju server harus diblokir → Keputusan: *IDS pasif pada port mirror*
- **K4:** Password Wi-Fi rawan ditebak *offline* dari handshake → Keputusan: *Pakai WPA3-SAE pada Access Point*

---

## 2. Pembahasan Lengkap & Kunci Jawaban

Dari 6 pernyataan evaluasi pada soal, hanya **2 pernyataan yang BENAR** dan **4 pernyataan lainnya SALAH**:

| No | Pernyataan pada Soal | Status | Analisis & Alasan |
| :---: | :--- | :---: | :--- |
| **1** | Keputusan rancangan untuk kebutuhan **K1** sudah tepat | **BENAR ✓** | **SYN Cookies** mencegah kehabisan memori antrean (*SYN Queue*) akibat serangan SYN Flood *half-open* tanpa memblokir klien asli. |
| **2** | Penempatan **Mail server** di zona LAN internal sudah tepat | **SALAH ✕** | Mail server berkomunikasi langsung dengan server email publik di Internet. Seharusnya ditaruh di **DMZ**, bukan di LAN internal. |
| **3** | **WPA3** pada Access Point mengenkripsi data aplikasi sampai ke web server di DMZ | **SALAH ✕** | WPA3 **hanya mengenkripsi link radio/udara** antara perangkat klien dan Access Point. Untuk mengenkripsi sampai Web Server di DMZ diperlukan **TLS 1.3 (HTTPS)**. |
| **4** | Keputusan rancangan untuk kebutuhan **K2** sudah tepat | **SALAH ✕** | **IPsec AH saja** hanya menjamin autentikasi & integritas (segel anti-ubah), **tidak mengenkripsi isi data**. Untuk data rahasia antar cabang wajib memakai **IPsec ESP Tunnel Mode**. |
| **5** | Penempatan **Web server** di zona DMZ sudah tepat | **BENAR ✓** | Web server adalah layanan publik yang memang tepat ditempatkan di zona penyangga (**DMZ**) agar terisolasi dari LAN internal. |
| **6** | Keputusan rancangan untuk kebutuhan **K3** sudah tepat | **SALAH ✕** | **IDS pasif pada port mirror** hanya menerima salinan trafik dan membunyikan alarm (*deteksi*), tidak bisa menghentikan paket serangan. Untuk memblokir SQL Injection wajib memakai **IPS Inline**. |

*(Catatan tambahan penempatan perangkat: **Database** pada soal juga salah tempat di DMZ karena menyimpan data sensitif; seharusnya berada di **LAN internal** di balik Firewall dalam + IPS. Sedangkan **K4: WPA3-SAE** sudah tepat untuk mencegah offline dictionary attack.)*

---

## 3. Materi Inti, Analogi Sehari-hari & Glosarium Istilah

| Istilah Teknis | Analogi Sehari-hari | Penjelasan Materi |
| :--- | :--- | :--- |
| **DMZ vs LAN Internal** | **Lobi Kantor vs Ruang Brankas Notaris** | **DMZ** (*Demilitarized Zone*) adalah zona penyangga bagi layanan publik (Web, DNS, Mail) yang boleh diakses dari luar. **LAN Internal** adalah zona privat tempat penyimpanan aset rahasia (**Database**) di balik lapisan proteksi kedua. |
| **Stateful Firewall** | **Penjaga Gerbang yang Mencatat Tamu** | Firewall yang tidak hanya mengecek alamat IP/port, tetapi juga mengingat status (*state*) koneksi aktif sehingga hanya balasan dari koneksi yang sah yang boleh lewat. |
| **SYN Flood & SYN Cookies** | **Buku Reservasi Penuh vs Tiket Kertas Restoran** | Pada *SYN Flood*, penyerang mengirim banyak `SYN` tanpa membalas `ACK` agar memori antrean (*SYN Queue*) penuh. **SYN Cookies** menyandikan informasi koneksi ke nomor urut `SYN-ACK` (seperti tiket kertas berkode) sehingga server tidak membuang memori sebelum klien asli membalas `ACK`. |
| **IPsec AH vs ESP (Tunnel Mode)** | **Amplop Transparan Bersegel vs Kotak Besi Terkunci** | **AH** (*Authentication Header*) hanya menjamin paket tidak diubah di jalan, tetapi isinya masih *plaintext*. **ESP** (*Encapsulating Security Payload*) dalam **Tunnel Mode** mengenkripsi seluruh paket antar-gateway VPN sehingga penyadap di Internet hanya melihat kode acak. |
| **IDS Pasif (Port Mirror) vs IPS Inline** | **CCTV Pengawas vs Satpam di Pintu Masuk** | **IDS Pasif** dipasang di samping (*port mirror*), hanya mengamati salinan trafik dan memberi peringatan—paket jahat tetap lolos ke server. **IPS Inline** berdiri tepat di jalur utama sehingga mampu memblokir/menghancurkan (*drop*) paket serangan secara langsung. |
| **SQL Injection** | **Menyelipkan Perintah Palsu di Formulir** | Serangan yang menyisipkan perintah SQL berbahaya (seperti `' OR 1=1 --`) ke input aplikasi web untuk mencuri atau merusak isi database. |
| **WPA3-SAE** | **Jabat Tangan Rahasia Anti-Tebak** | Standar keamanan Wi-Fi modern dengan *Simultaneous Authentication of Equals (SAE)* yang tahan terhadap *offline dictionary attack* (penyerang tidak bisa menyadap handshake lalu menebak password secara offline). |
| **Cakupan WPA3 vs TLS 1.3** | **Pengawalan sampai Gerbang vs sampai Ruang Tujuan** | Enkripsi **WPA3** berhenti di Access Point (hanya melindungi udara Wi-Fi). **TLS 1.3 (HTTPS)** melindungi data secara *end-to-end* dari browser di Laptop hingga sampai ke Web Server di DMZ. |

---

## 4. Panduan Langkah demi Langkah Memahami Ilustrasi (`index.html`)

Buka file [`index.html`](./index.html) langsung di browser (Chrome, Edge, atau Firefox — berjalan 100% *offline*).

### Step 1 — Kenali Toggle Global di Header (*Teknis vs Analogi Sehari-hari*)
- Di bagian kanan atas terdapat tombol **🔧 Teknis | 💡 Analogi Sehari-hari** serta menu navigasi **🎮 Simulasi | 📘 Materi & Konteks | 🧭 Panduan**.
- Cobalah mengaktifkan **💡 Analogi Sehari-hari** terlebih dahulu agar seluruh label di kanvas berubah menjadi perumpamaan sederhana dan kotak **💡 Analogi** muncul di bawah setiap simulasi. Setelah paham, kembalikan ke **🔧 Teknis** untuk menguasai istilah ujian.

### Step 2 — Eksplorasi Tab 1 (*Arsitektur Zona: DMZ vs LAN Internal*)
1. Pada tampilan awal (**❌ Rancangan Soal**), amati dua kotak berwarna merah: **Database** (berbahaya terekspos di DMZ) dan **Mail Server** (salah ditaruh di LAN Internal).
2. Klik masing-masing perangkat (Web, DNS, Mail, Database) untuk membaca kartu penjelasan di bawah diagram.
3. Klik tombol **✅ Rancangan Benar (Best Practice)** dan amati perpindahan posisi **Mail Server → DMZ** serta **Database → LAN Internal**.

### Step 3 — Eksplorasi Tab 2 (*Simulasi Animasi 4 Kasus K1–K4 + Cakupan WPA3*)
1. Klik bergantian 4 kartu kasus di bagian atas (**K1**, **K2**, **K3**, **K4**).
2. Pada setiap kasus, gunakan tombol pembanding di atas kanvas untuk membandingkan langsung **Keputusan di Soal** vs **Solusi Ideal**:
   - **K1:** Lihat bar *SYN Queue* penuh memerah saat tanpa SYN Cookies, lalu langsung 0% (aman) saat SYN Cookies aktif.
   - **K2:** Lihat penyadap bisa membaca teks `AKTA_01` saat memakai IPsec AH saja, lalu gagal membaca saat beralih ke IPsec ESP Tunnel Mode.
   - **K3:** Lihat paket `' OR 1=1 --` lolos menghantam server saat memakai IDS Pasif, lalu langsung `BLOCKED/DROPPED` saat memakai IPS Inline.
   - **K4:** Perhatikan kotak biru WPA3 berhenti di Access Point; lalu klik **🔒 Aktifkan TLS 1.3 (HTTPS)** untuk memunculkan perisai hijau ujung-ke-ujung hingga Web Server di DMZ.

### Step 4 — Uji Pemahaman di Tab 3 (*Evaluasi 6 Pernyataan Soal*)
1. Centang pernyataan yang menurut Anda benar sesuai materi yang baru saja dipelajari.
2. Klik **✅ Periksa Jawaban** untuk langsung melihat skor serta alasan Benar/Salah pada masing-masing pernyataan.
