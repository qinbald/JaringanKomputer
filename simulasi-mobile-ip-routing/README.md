# Simulasi Mobile IP — Indirect, Direct & Triangle Routing

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan kamu sedang pindah sementara ke alamat kos baru. Temanmu masih mengirim surat ke rumah lama orang tuamu dulu, baru orang tuamu membungkus ulang dan meneruskannya ke kos barumu.
- **Masalahnya:** Rute memutar lewat rumah orang tua memakan waktu jauh lebih lama (88 ms) dibanding jika temanmu langsung mengirim surat ke alamat kos sementaramu (33 ms).
- **Hubungannya dengan Simulasi Ini:** Rumah Orang Tua = Home Agent, Alamat Kos Sementara = Care-of Address (Visited Network), jalur memutar = Indirect / Triangle Routing (88 ms), dan jalur lurus = Direct Routing (33 ms).

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk memahami soal **Mobile IP: Indirect Routing, Direct Routing, dan Triangle Routing**.

---

## 1. Data Soal

- `Correspondent` ↔ `Home Network / Home Agent`: **35 ms**
- `Home Network / Home Agent` ↔ `Visited Network`: **45 ms**
- `Correspondent` ↔ `Visited Network`: **25 ms**
- `Visited Network` ↔ `Mobile Node`: **8 ms**

---

## 2. Perhitungan & Kunci Jawaban (6 Pernyataan)

- **Indirect Routing:** `35 + 45 + 8 = 88 ms` *(transparan bagi Correspondent; Home Agent meneruskan lewat IP-in-IP Tunnel ke CoA)*
- **Direct Routing:** `25 + 8 = 33 ms` *(paket data langsung ke Visited Network, tidak lewat Home Agent)*
- **Selisih Kecepatan:** `88 − 33 = 55 ms` *(BUKAN 63 ms!)*
- **Triangle Routing (segmen ke Visited Network):** Lewat Home Agent = `35 + 45 = 80 ms` vs jalur langsung `25 ms`.

| No | Pernyataan Soal | Status | Alasan Singkat |
| :-: | :--- | :---: | :--- |
| **1** | Delay satu arah lewat Direct Routing = 33 ms | **BENAR ✓** | `25 + 8 = 33 ms`. |
| **2** | Delay satu arah lewat Indirect Routing = 88 ms | **BENAR ✓** | `35 + 45 + 8 = 88 ms`. |
| **3** | Pada Direct Routing, setiap paket data tetap harus melewati Home Agent | **SALAH ✕** | Paket data langsung dikirim ke Visited Network tanpa lewat Home Agent. |
| **4** | Pada Indirect Routing, Correspondent harus mengetahui Care-of Address sebelum mengirim paket | **SALAH ✕** | Correspondent cukup kirim ke Home Agent; tidak perlu tahu CoA. |
| **5** | Direct Routing lebih cepat 63 ms daripada Indirect Routing | **SALAH ✕** | Selisih yang benar adalah `88 − 33 = 55 ms`. |
| **6** | Pada Triangle Routing, paket ke Visited Network lewat Home Agent 80 ms, padahal link langsung 25 ms | **BENAR ✓** | `35 + 45 = 80 ms` vs `25 ms`. |

---

## 3. Arsitektur Mobile IP, Analogi & Glosarium Singkat

- **Indirect Routing + IP-in-IP Tunneling:** Home Agent membungkus paket asli menuju *Care-of Address (CoA)* di Visited Network. Keunggulan: transparan; kelemahan: *Triangle Routing*.
- **Direct Routing:** Correspondent mengirim langsung ke CoA setelah lookup awal. Keunggulan: bebas *Triangle Routing*; kelemahan: tidak transparan & lebih rumit saat berpindah-pindah.
- **Analogi:** Indirect = *surat ke rumah lama orang tua lalu diteruskan ke kos baru*; Direct = *kirim langsung ke alamat kos baru*; Care-of Address = *alamat kos sementara*.

---

## 4. Panduan Menggunakan [`index.html`](./index.html)

1. Buka `index.html` di browser (offline-ready, Clean Bento Grid desktop, Portrait-First mobile `≤ 768px`).
2. Pilih mode **🏁 Balapan & Triangle Routing**, **🔄 Indirect Routing (88 ms)**, atau **⚡ Direct Routing (33 ms)** dan amati stopwatch digital di atas kanvas.
3. Aktifkan **💡 Analogi**, buka **📘 Penjelasan Materi Lengkap** + pencarian glosarium, gunakan **🧭 Panduan Penggunaan** (*Spotlight Tour* di desktop / panduan statis di mobile), dan uji pemahaman di menu **📝 Evaluasi**.
