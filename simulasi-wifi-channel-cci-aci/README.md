# Simulasi Pemilihan Kanal Wi-Fi 2.4 GHz (CCI vs ACI) & Pita 5 GHz

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan mengobrol di kosan: dua orang di ruangan yang sama masih bisa bergantian bicara dengan sopan, sedangkan musik keras yang bocor dari kamar sebelah bikin obrolan pecah karena tidak saling dengar.
- **Masalahnya:** Jika Wi-Fi baru dipasang di kanal yang tumpang tindih sebagian (seperti Kanal 2 atau 4) atau dilebarkan ke 40 MHz, sinyal bertabrakan tanpa aturan giliran dan koneksi jadi penuh noise.
- **Hubungannya dengan Simulasi Ini:** Ruangan sama bergantian = CCI + CSMA/CA (Kanal 6 atau 11), suara bocor kamar sebelah = ACI (Kanal 2 atau 4), dan pindah ke gedung banyak kamar kedap suara = Pita 5 GHz.

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami soal **Pemilihan Kanal Wi-Fi 2.4 GHz di Kos Putri** (CCI vs ACI, CSMA/CA, kanal non-overlapping 1–6–11, risiko 40 MHz & Channel Auto, serta keunggulan pita 5 GHz).

---

## 1. Data Soal

- Jarak pusat antarkanal = **5 MHz** (`Ch 1 = 2412 MHz` s.d. `Ch 11 = 2462 MHz`)
- Lebar sinyal tiap AP = **22 MHz** (±11 MHz dari frekuensi tengah)
- **4 AP Tetangga:**
  - `Kos Melati`: Kanal `1` (22 MHz)
  - `Warung Kopi`: Kanal `3` (22 MHz)
  - `Kos Mawar`: Kanal `6` (22 MHz)
  - `Toko Fotokopi`: Kanal `11` (22 MHz)

---

## 2. Analisis & Kunci Jawaban (6 Pernyataan)

| No | Pernyataan Soal | Status | Alasan Singkat |
| :-: | :--- | :---: | :--- |
| **1** | AP baru di kanal 6 menimbulkan CCI terhadap Kos Mawar | **BENAR ✓** | Sama-sama di Kanal 6 → **CCI** (diatur CSMA/CA). |
| **2** | Kanal 11 lebih baik daripada kanal 4 karena CCI masih diatur CSMA/CA, sedangkan ACI tidak | **BENAR ✓** | Ch 11 hanya CCI dengan Toko Fotokopi (11); Ch 4 memicu ACI parah dengan Ch 1, 3, dan 6. |
| **3** | AP baru di kanal 2 menimbulkan CCI terhadap Kos Melati | **SALAH ✕** | Ch 2 vs Ch 1 berbeda kanal namun tumpang tindih → itu **ACI**, bukan CCI! |
| **4** | Melebarkan kanal ke 40 MHz di 2.4 GHz menaikkan laju tanpa efek bagi AP tetangga | **SALAH ✕** | 40 MHz memakan hampir seluruh pita 2.4 GHz dan menabrak banyak tetangga (ACI berat). |
| **5** | Membiarkan Channel = Auto di multi-AP agar otomatis memilih kanal tidak berdempetan | **SALAH ✕** | Tanpa koordinasi terpusat, mode Auto di 2.4 GHz sering memilih kanal tumpang tindih (2, 4, 8). |
| **6** | Pindah ke 5 GHz memberi lebih banyak kanal 20 MHz yang bebas tumpang tindih | **BENAR ✓** | Spektrum 5 GHz sangat lebar dengan puluhan kanal 20 MHz non-overlapping. |

---

## 3. Konsep Materi, Analogi & Glosarium Singkat

- **Non-Overlapping (1, 6, 11):** Jarak antar pusat harus > 22 MHz → minimal 5 kanal (25 MHz).
- **CCI + CSMA/CA:** Dua AP di kanal sama saling mendengar dan antre bergiliran secara sopan (*dua orang di ruangan sama berbicara bergantian*).
- **ACI:** Dua AP di kanal berbeda yang tumpang tindih tidak saling membaca header CSMA/CA sehingga mengirim serentak dan menimbulkan *noise* (*tetangga kamar sebelah menyetel musik keras menembus dinding*).
- **Pita 5 GHz:** Menyediakan puluhan kanal 20 MHz terpisah (*pindah ke gedung baru dengan puluhan ruangan kedap suara*).

---

## 4. Panduan Menggunakan [`index.html`](./index.html)

1. Buka `index.html` di browser (mendukung mode offline, Clean Bento Grid desktop, dan Portrait-First mobile `≤ 768px`).
2. Gunakan 4 tombol cepat (**Kanal 6, 2, 4, 11**) atau **Slider Kanal 1–11** untuk melihat tumpang tindih kurva spektrum dan analisis CCI/ACI secara *real-time*.
3. Coba toggle **📏 Lebarkan ke 40 MHz** dan **🚀 Lihat Pita 5 GHz** untuk melihat langsung perbedaannya.
4. Aktifkan **💡 Analogi**, buka **📘 Penjelasan Materi Lengkap** + pencarian glosarium, gunakan **🧭 Panduan Penggunaan** (*Spotlight Tour* di desktop / panduan statis di mobile), dan uji pemahaman di menu **📝 Evaluasi**.
