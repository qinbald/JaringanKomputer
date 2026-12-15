# Simulasi ACL Stateless vs Firewall Stateful & IDS/IPS (Router Studio Foto)

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan satpam studio foto: Satpam A hanya mengecek daftar aturan di kertas tanpa ingat siapa yang tadi masuk, sedangkan Satpam B memegang buku tamu aktif yang mencatat setiap pengunjung sah.
- **Masalahnya:** Penyusup bisa menipu Satpam A dengan pura-pura berkata 'saya tamu lama yang sudah izin' menggunakan nomor tamu mirip (57598 vs 59758), sehingga ia lolos masuk ke studio.
- **Hubungannya dengan Simulasi Ini:** Satpam Kertas = Router ACL Stateless (First-Match), Satpam Buku Tamu = Firewall Stateful (State Table), dan penyusup dengan nomor palsu = serangan ACK Scanning (Paket #2).

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami studi kasus **Router Studio Foto**: perbandingan **ACL Stateless (*First-Match*)**, **Firewall Stateful (*State Table*)**, serangan **ACK Scanning**, serta perbedaan **IDS Pasif** dan **IPS Inline**.

---

## 1. Konteks Soal Studio Foto

Router di sebuah studio foto dikonfigurasi dengan **5 aturan ACL Stateless** (dibaca dari atas ke bawah, *First-Match*):

| # | Aksi | Arah | Src → Dst | Flag |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `ALLOW` | Masuk/Keluar | `any → :8080` | `semua` |
| **2** | `ALLOW` | Masuk | `:8080 → >1023` | `ACK=1` |
| **3** | `DENY` | Masuk | `any → :23` | `semua` |
| **4** | `ALLOW` | Keluar | `any → :443` | `semua` |
| **5** | `DENY` | semua | `default` | `semua` |

Sementara itu, pada **Firewall Stateful**, terdapat 2 sesi aktif di **State Table**:
- `Klien :59758 ↔ Server :8080 | ESTABLISHED`
- `Klien :52535 ↔ Server :8080 | ESTABLISHED`

---

## 2. Tabel Analisis 6 Paket Uji

| Paket | Arah & Detail | Hasil ACL Stateless | Hasil Firewall Stateful | Analisis Singkat |
| :---: | :--- | :---: | :---: | :--- |
| **#1** | `Keluar \| :56403 → :443 \| SYN` | **ALLOW** *(Aturan 4)* | **ALLOW** | Koneksi HTTPS baru keluar diizinkan Aturan 4. |
| **#2 ⚠️** | `Masuk \| :8080 → :57598 \| ACK` | **ALLOW** *(Aturan 2)* | **DENY (Ditolak!)** | **Jebakan ACK Scan!** Stateless meloloskan (`57598 > 1023` & `ACK=1`). Stateful menolak karena **`57598 ≠ 59758`** (tidak ada sesi aktif). |
| **#3** | `Masuk \| :54605 → :23 \| SYN` | **DENY** *(Aturan 3)* | **DENY** | Trafik Telnet (`:23`) masuk diblokir Aturan 3. |
| **#4** | `Masuk \| :57630 → :8080 \| SYN` | **ALLOW** *(Aturan 1)* | **ALLOW** | Langsung cocok di Aturan 1 (*First-Match*). |
| **#5** | `Masuk \| :8080 → :52535 \| ACK` | **ALLOW** *(Aturan 2)* | **ALLOW** | Cocok tepat dengan sesi `Klien :52535 ↔ Server :8080 ESTABLISHED`. |
| **#6** | `Masuk \| :57892 → :1433 \| SYN` | **DENY** *(Aturan 5)* | **DENY** | Port MS SQL (`:1433`) tidak cocok aturan 1–4 → jatuh ke *Default Deny*. |

---

## 3. Kunci Jawaban & Alasan Evaluasi (6 Pernyataan)

1. **Paket #1 diizinkan oleh ACL stateless berdasarkan Aturan 4** → **BENAR ✓**
2. **Paket #2 lolos di ACL stateless, tetapi ditolak firewall stateful** → **BENAR ✓** *(karena angka port `57598 ≠ 59758` tidak ada di state table)*
3. **Paket #3 (`:23`) dan Paket #6 (`:1433`) sama-sama ditolak router** → **BENAR ✓** *(Aturan 3 dan Default Deny Aturan 5)*
4. **Paket #5 ditolak firewall stateful karena ber-flag ACK** → **SALAH ✕** *(justru ALLOW karena port `:52535` terdaftar `ESTABLISHED`)*
5. **IDS pasif pada port mirror otomatis men-drop paket serangan** → **SALAH ✕** *(IDS pasif hanya menyalin paket dan mengirim alert ke SIEM; yang men-drop paket adalah **IPS Inline**)*
6. **Paket #4 langsung cocok di Aturan 1 (First-Match) sehingga aturan 2–5 tidak diperiksa** → **BENAR ✓**

---

## 4. Konsep Materi & Glosarium Singkat

- **ACL Stateless (*First-Match*):** Memeriksa paket satu per satu dari baris teratas tanpa mengingat riwayat koneksi. Baris terakhir adalah *Implicit/Default Deny*.
- **Firewall Stateful (*State Table*):** Mencatat sesi aktif (`SYN_SENT`, `ESTABLISHED`, `FIN`) sehingga mampu menggagalkan **ACK Scanning** (paket `ACK` palsu seperti Paket #2).
- **IDS Pasif vs IPS Inline:** IDS pasif berdiri di *port mirror* (hanya memantau & kirim *alert* ke **SIEM**); IPS inline berdiri di tengah jalur utama sehingga bisa langsung men-**DROP** paket jahat.
- **Port Penting:** `:23` (Telnet), `:443` (HTTPS), `:1433` (MS SQL), `:8080` (HTTP Alt), `>1023` (*Ephemeral/Client Port*).
- **Analogi Cepat:** Stateless = *Satpam daftar kertas*; Stateful = *Satpam buku tamu aktif*; ACK Scan = *Penyusup mengaku sudah izin dengan nomor tamu palsu*; IDS vs IPS = *CCTV ke pos keamanan vs Satpam gerbang*.

---

## 5. Panduan Langkah demi Langkah Menggunakan `index.html`

1. Buka [`index.html`](./index.html) di browser (mendukung mode *offline*, desktop, dan mobile portrait).
2. **Uji Paket #1 → #3 → #6** untuk memahami evaluasi *First-Match* dan *Default Deny*.
3. **Bandingkan Paket #5 vs Paket #2** untuk melihat sorotan perbandingan digit **`57598 ≠ 59758`** yang membuktikan keunggulan Firewall Stateful.
4. Coba **Mini Simulasi IDS Pasif vs IPS Inline** di bawahnya dan klik **💡 Analogi** di navbar.
5. Klik tombol **📘 Penjelasan Materi Lengkap** di navbar (untuk membuka materi & pencarian glosarium di bawah ilustrasi) lalu uji pemahaman Anda di menu **📝 Evaluasi**.
