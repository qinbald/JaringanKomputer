# Simulasi Socket TCP Python — Bug `serverSocket.close()` & Timeout

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan sebuah toko yang memiliki satu Pintu Gerbang Utama untuk menyambut pembeli baru, lalu setiap pembeli yang masuk dilayani di Loket Khusus sampai urusannya selesai.
- **Masalahnya:** Jika setelah melayani Pelanggan A, kasir salah langkah dengan menggembok Pintu Gerbang Utama (bukannya menutup Loket A), maka Pelanggan B yang datang berikutnya tidak bisa masuk sama sekali.
- **Hubungannya dengan Simulasi Ini:** Pintu Gerbang Utama = serverSocket (port 15000), Loket Khusus = connectionSocket, dan bug baris 12 (serverSocket.close()) membuat panggilan accept() kedua untuk Klien B langsung crash!

---

Folder ini berisi aplikasi edukasi interaktif offline [`index.html`](./index.html) dan dokumentasi lengkap untuk menganalisis eksekusi kode **Server TCP Python** (bug penutupan *welcoming socket*, hak akses port 15000, `settimeout(5)` tanpa `try-except`, serta `.decode()`/`.encode()`).

---

## 1. Kode Server TCP Python pada Soal

```python
1  from socket import *
2  serverPort = 15000
3  serverSocket = socket(AF_INET, SOCK_STREAM)
4  serverSocket.bind(('', serverPort))
5  serverSocket.listen(1)
6  while True:
7      connectionSocket, addr = serverSocket.accept()
8      connectionSocket.settimeout(5)
9      sentence = connectionSocket.recv(1024).decode()
10     reply = sentence.upper()
11     connectionSocket.send(reply.encode())
12     serverSocket.close()
```

---

## 2. Bedah Baris demi Baris & Analisis Bug

- **Baris 1–3 (`socket(AF_INET, SOCK_STREAM)`):** Membuat *Welcoming Socket* (`serverSocket`) berbasis IPv4 dan protokol TCP.
- **Baris 4 (`bind(('', 15000))`):** **SUKSES tanpa hak akses root**, karena port `15000` berada di rentang *non-privileged* (`1024–65535`). Hanya *privileged port* (`0–1023`) yang membutuhkan root.
- **Baris 5 (`listen(1)`):** Server mulai menunggu koneksi TCP masuk.
- **Baris 7 (`accept()`):** Membuat socket baru khusus klien (`connectionSocket`). Berhasil pada **Klien A**, tetapi **CRASH (`OSError: Bad file descriptor`)** pada putaran loop ke-2 saat **Klien B** masuk karena `serverSocket` sudah ditutup di Baris 12!
- **Baris 8 (`settimeout(5)`):** Mengatur batas tunggu `recv()` maksimal 5 detik. Karena **tidak dibungkus `try-except`**, jika Klien A diam > 5 detik maka `socket.timeout` (`TimeoutError`) akan langsung menghentikan server.
- **Baris 9–11 (`.decode()` → `.upper()` → `.encode()`):** Di Python 3, data socket bertipe `bytes`. Karena `.decode()` (`bytes → str`) dan `.encode()` (`str → bytes`) sudah benar, **tidak terjadi `TypeError`**, dan Klien A sukses menerima kalimatnya dalam huruf kapital.
- **Baris 12 (`serverSocket.close()` — 🐞 BUG!):** Seharusnya menutup **`connectionSocket.close()`**. Menutup `serverSocket` di dalam `while True` mematikan pintu gerbang utama server dan membiarkan `connectionSocket` terbuka (*socket leak*).

---

## 3. Kunci Jawaban Evaluasi (6 Pernyataan)

| No | Pernyataan Soal | Status | Alasan Singkat |
| :-: | :--- | :---: | :--- |
| **1** | Pemanggilan `bind()` gagal karena port 15000 membutuhkan hak akses root | **SALAH ✕** | Port `15000 > 1023` (non-privileged), tidak butuh root. |
| **2** | Klien A menerima balasan berupa kalimatnya dalam huruf kapital | **BENAR ✓** | Baris 9–11 sukses berjalan sebelum baris 12 dieksekusi. |
| **3** | Kode pada gambar tidak memuat baris `connectionSocket.close()` | **BENAR ✓** | Baris 12 salah tulis `serverSocket.close()`. |
| **4** | Pemanggilan `accept()` kedua gagal karena `serverSocket` sudah ditutup | **BENAR ✓** | Memicu `OSError: Bad file descriptor` saat Klien B datang. |
| **5** | Jika klien pertama diam > 5 detik, eksepsi timeout menghentikan server | **BENAR ✓** | `settimeout(5)` tanpa `try-except` membuat server langsung crash. |
| **6** | Klien B tidak terlayani karena server berhenti akibat `TypeError` pada Klien A | **SALAH ✕** | Tidak ada `TypeError` (`.decode()` & `.encode()` sudah benar); crash disebabkan `OSError` dari `serverSocket.close()`. |

---

## 4. Analogi & Glosarium Singkat

- **Analogi Toko:** `serverSocket` = *Pintu Gerbang Utama Toko*; `connectionSocket` = *Loket Khusus Klien*; `serverSocket.close()` = *Kasir malah mengunci Pintu Gerbang Utama setelah melayani pelanggan pertama!*
- **Welcoming Socket (`serverSocket`):** Socket utama yang mendengarkan dan menerima koneksi baru (harus tetap terbuka).
- **Connection Socket (`connectionSocket`):** Socket khusus per-klien hasil `accept()` yang wajib ditutup setiap selesai melayani klien.
- **Privileged Port (`0–1023`) vs Non-Privileged (`1024–65535`):** Batas hak akses root saat `bind()`.
- **`.decode()` / `.encode()`:** Konversi `bytes ↔ str` pada Python 3 untuk mencegah `TypeError`.

---

## 5. Panduan Menggunakan [`index.html`](./index.html)

1. Buka `index.html` di browser (mendukung mode offline, Clean Bento Grid desktop, dan Portrait-First mobile `≤ 768px`).
2. Jalankan **Skenario 1 (Bug Soal)**, **Skenario 2 (Timeout > 5 detik)**, dan **Skenario 3 (Perbaikan Kode)** menggunakan tombol **Langkah Berikutnya ▶** atau **▶ Putar Otomatis** (kecepatan `0.2x–2x`).
3. Klik **💡 Analogi** untuk perumpamaan sederhana, klik **📘 Penjelasan Materi Lengkap** untuk membuka bedah kode & pencarian glosarium, klik **🧭 Panduan Penggunaan** (*Spotlight Tour* di desktop / panduan statis di mobile), dan uji pemahaman di menu **📝 Evaluasi**.
