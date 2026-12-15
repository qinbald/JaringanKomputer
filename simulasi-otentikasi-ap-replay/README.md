# Simulasi Protokol Otentikasi (`ap1.0`–`ap4.0`) & *Playback Attack*

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan mengambil paket di pos satpam kantin—mulai dari sekadar menyebut nama, cek KTP, sampai menyebutkan kata sandi suara tertentu agar satpam yakin itu benar kamu.
- **Masalahnya:** Jika pencuri diam-diam merekam suara sandimu pakai tape recorder lalu memutarnya ulang di depan satpam, sistem sandi statis tetap tertipu meski pencuri tidak tahu makna sandinya.
- **Hubungannya dengan Simulasi Ini:** Rekaman ulang = Playback/Replay Attack (9f 3a c1 7e 52 b0) yang menipu ap1.0 & ap3.1, sedangkan satpam memberi tebakan angka acak baru di tempat = Nonce R pada ap4.0 agar rekaman lama gagal!

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami soal **Protokol Otentikasi Jaringan Kantin (`ap1.0`, `ap2.0`, `ap3.1`, `ap4.0`)**, perbedaan **Playback/Replay Attack** vs **IP Spoofing**, serta peran **Nonce** dalam menjamin *freshness*.

---

## 1. Data Soal

- **Alamat IP Aktor:**
  - `Alice = 10.5.0.7` (Pengguna sah)
  - `Bob = 10.0.0.2` (Penerima)
  - `Trudy = 10.5.0.99` (Penyadap / Penyerang)
- **Hasil sadapan Trudy** dari komunikasi Alice → Bob: isi terenkripsi `9f 3a c1 7e 52 b0`
- **Paket yang dikirim Trudy ke Bob:**
  - `Src IP : 10.5.0.99` *(IP asli Trudy → **BUKAN IP Spoofing!**)*
  - `Klaim  : "I am Alice"`
  - `Isi    : 9f 3a c1 7e 52 b0` *(Rekaman ulang sadapan → **Playback / Replay Attack!**)*

---

## 2. Kunci Jawaban & Analisis Tiap Protokol

| Versi | Mekanisme Pemeriksaan Bob | Respons terhadap Paket Trudy | Alasan Singkat |
| :--- | :--- | :---: | :--- |
| **`ap1.0`** | Hanya membaca klaim `"I am Alice"` | **DITERIMA (Tertipu ✕)** | Tidak ada verifikasi apa pun selain ucapan/klaim. |
| **`ap2.0`** | Mengecek kecocokan `Src IP` | **DITOLAK (Aman ✓)** | `10.5.0.99 ≠ 10.5.0.7`. Trudy tidak memalsukan IP (bukan IP spoofing). |
| **`ap3.1`** | Mengecek password terenkripsi | **DITERIMA (Tertipu ✕)** | Ciphertext `9f 3a c1 7e 52 b0` statis; rekaman ulang tetap cocok. |
| **`ap4.0`** | *Challenge-Response* dengan **Nonce $R$** | **DITOLAK (Aman ✓)** | Bob mengirim $R$ baru; Trudy tidak punya kunci $K_{A-B}$ sehingga rekaman lama gagal. |

### Kunci Jawaban 6 Pernyataan Evaluasi
1. `Bob yang memakai ap2.0 menerima paket Trudy sebagai paket Alice` → **SALAH ✕** *(IP Trudy `10.5.0.99 ≠ 10.5.0.7`)*
2. `Serangan pada gambar mencakup IP spoofing` → **SALAH ✕** *(Trudy memakai IP aslinya sendiri)*
3. `Bob yang memakai ap3.1 menerima paket Trudy sebagai paket Alice` → **BENAR ✓** *(tertipu playback attack)*
4. `Bob yang memakai ap1.0 menerima paket Trudy sebagai paket Alice` → **BENAR ✓** *(hanya percaya klaim)*
5. `Serangan pada gambar mencakup playback attack` → **BENAR ✓** *(memutar ulang sadapan `9f 3a c1 7e 52 b0`)*
6. `Bob yang memakai ap4.0 menolak paket Trudy sebagai paket Alice` → **BENAR ✓** *(berkat nonce $R$ sekali pakai)*

---

## 3. Konsep Materi, Analogi & Glosarium Singkat

- **IP Spoofing vs Playback/Replay Attack:** *IP Spoofing* memalsukan `Src IP` pada header; *Playback Attack* merekam pesan sah (meski terenkripsi) lalu mengirimnya ulang tanpa diubah.
- **Nonce (*Number used ONCE*):** Angka acak sekali pakai untuk menjamin *freshness* (pesan dibuat secara *live* saat itu juga, bukan rekaman lama).
- **Analogi Sederhana:**
  - `ap1.0`: Penjaga kantin cuma percaya omongan.
  - `ap2.0`: Penjaga kantin cek KTP/alamat rumah.
  - `ap3.1`: Minta sandi suara, tapi tertipu rekaman *tape recorder*.
  - `ap4.0`: Beri tebakan angka acak baru di tempat sehingga rekaman lama tidak mempan.

---

## 4. Panduan Menggunakan [`index.html`](./index.html)

1. Buka `index.html` di browser (mendukung mode offline, Clean Bento Grid desktop, dan Portrait-First mobile `≤ 768px`).
2. Pilih chip **`ap1.0`**, **`ap2.0`**, **`ap3.1`**, atau **`ap4.0`** dan amati animasi penyadapan, pengiriman ulang, serta respons Bob.
3. Aktifkan **💡 Analogi** untuk perumpamaan sehari-hari, klik **📘 Penjelasan Materi Lengkap** untuk tabel evolusi protokol (`ap1.0–ap5.0`) + pencarian glosarium, klik **🧭 Panduan Penggunaan** (*Spotlight Tour* di desktop / panduan statis di mobile), dan uji pemahaman di menu **📝 Evaluasi**.
