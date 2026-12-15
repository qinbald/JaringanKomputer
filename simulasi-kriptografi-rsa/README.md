# Simulasi Interaktif Kriptografi RSA (Keamanan Jaringan)

## 🎬 Konteks Awal (Cerita Sehari-hari)

- **Bayangkan Situasi Ini:** Bayangkan kamu ingin mengirim kotak berisi pesan rahasia lewat kurir umum di pelabuhan, padahal kamu dan penerima belum pernah bertemu untuk bertukar kunci sebelumnya.
- **Masalahnya:** Jika pesan dikirim polos atau kuncinya ikut dikirim lewat kurir yang sama, penyadap di tengah jalan bisa langsung mencuri kunci dan membaca isi pesan rahasia tersebut.
- **Hubungannya dengan Simulasi Ini:** Penerima membagikan gembok terbuka (Kunci Publik e, n) untuk mengunci kotak (Enkripsi), sementara hanya anak kunci rahasia miliknya (Kunci Privat d, n) yang bisa membukanya (Dekripsi via Square-and-Multiply).

---

Folder ini berisi aplikasi simulasi offline [`index.html`](./index.html) dan panduan belajar lengkap untuk memahami **Kriptografi Kunci Publik RSA** melalui studi kasus soal dekripsi pesan di pelabuhan.

---

## 1. Konteks Masalah & Soal

Sebuah pesan penting di pelabuhan dikirim melalui jaringan publik dan dienkripsi menggunakan **RSA mainan (*Toy RSA*)** agar tidak terbaca jika disadap di tengah jalan.

**Parameter milik penerima:**
- Bilangan prima pertama: $p = 3$
- Bilangan prima kedua: $q = 19$
- Kunci publik: $e = 11$

**Ciphertext yang diterima:**
- $c = 22$

**Tujuan:** Menemukan kunci privat $d$, lalu mendekripsi $c = 22$ menjadi **plaintext asli ($m$)** menggunakan algoritma *Square-and-Multiply* tanpa membuat angka perhitungan meluap (*overflow*).

---

## 2. Konsep Dasar Kriptografi RSA

### Analogi Gembok Pelabuhan (Kriptografi Asimetris)
RSA adalah kriptografi **asimetris** (menggunakan dua kunci berbeda: kunci publik dan kunci privat):
- **Kunci Publik $(e, n)$ = Gembok Terbuka:** Penerima membagikan gembok miliknya ke seluruh pelabuhan. Siapa saja boleh memasukkan pesan ke dalam peti dan menguncinya dengan gembok tersebut (**Enkripsi**).
- **Kunci Privat $(d, n)$ = Anak Kunci Asli:** Hanya penerima yang memegang anak kuncinya. Begitu peti terkunci, bahkan pengirim maupun penyadap tidak bisa membukanya lagi—hanya penerima dengan kunci privat yang bisa membuka (**Dekripsi**).

### Analogi Jam Dinding (Aritmetika Modulo)
Operasi $\bmod n$ bekerja persis seperti **jam dinding**:
- Di jam 12, angka `14 mod 12 = 2` (setelah melewati 12, jarum kembali berputar ke awal).
- Pada soal ini, ukuran "jam dinding"-nya adalah $n = 57$, sehingga semua hasil perhitungan selalu berada di rentang $0$ sampai $56$.

### Glosarium Istilah Penting

| Istilah | Makna |
| :--- | :--- |
| **Plaintext ($m$)** | Pesan asli yang bisa dibaca sebelum dienkripsi (pada soal: $m = 34$). |
| **Ciphertext ($c$)** | Pesan acak/terkunci hasil enkripsi yang aman dikirim di jaringan publik ($c = 22$). |
| **Public Key $(e, n)$** | Kunci publik yang boleh dibagikan untuk mengenkripsi pesan ($e = 11, n = 57$). |
| **Private Key $(d, n)$** | Kunci rahasia milik penerima untuk mendekripsi pesan ($d = 23, n = 57$). |
| **Totient Euler ($z$ atau $\phi(n)$)** | Jumlah bilangan yang koprima dengan $n$, dihitung dengan $z = (p-1)(q-1) = 36$. |
| **Square-and-Multiply** | Teknik menghitung pangkat besar ($c^d \bmod n$) dengan memecah pangkat ke biner, mengkuadratkan berulang, dan langsung mengambil $\bmod n$ tiap langkah agar tidak *overflow*. |
| **Toy RSA vs RSA Dunia Nyata** | *Toy RSA* memakai prima kecil (seperti 3 dan 19) agar mudah dihitung manual saat kuliah. RSA dunia nyata (HTTPS/TLS) memakai prima raksasa (2048–4096 bit / ratusan digit) sehingga mustahil difaktorkan oleh komputer modern. |

---

## 3. Pembahasan Matematis Lengkap

### Langkah 1: Hitung Modulus ($n$) dan Totient Euler ($z$)
$$n = p \times q = 3 \times 19 = 57$$
$$z = (p - 1)(q - 1) = (3 - 1)(19 - 1) = 2 \times 18 = 36$$

### Langkah 2: Cari Kunci Privat ($d$)
Syarat kunci privat adalah $e \cdot d \equiv 1 \pmod{z}$, atau ditulis:
$$d = \frac{1 + k \cdot z}{e} = \frac{1 + 36k}{11}$$

Coba nilai $k = 1, 2, 3, \dots$ hingga menghasilkan **bilangan bulat**:
- $k = 1 \rightarrow 37 / 11 = 3{,}36$ (desimal)
- $k = 2 \rightarrow 73 / 11 = 6{,}64$ (desimal)
- $k = 3 \rightarrow 109 / 11 = 9{,}91$ (desimal)
- $k = 4 \rightarrow 145 / 11 = 13{,}18$ (desimal)
- $k = 5 \rightarrow 181 / 11 = 16{,}45$ (desimal)
- $k = 6 \rightarrow 217 / 11 = 19{,}73$ (desimal)
- **$k = 7 \rightarrow 253 / 11 = \mathbf{23}$ (BULAT!)** → Diperoleh **$d = 23$**.

### Langkah 3: Dekripsi $m = 22^{23} \bmod 57$ (Square-and-Multiply)
Ubah pangkat $d = 23$ ke bentuk biner:
$$23_{10} = 10111_2 = 16 + 4 + 2 + 1$$

**Tahap A — Squaring (kuadrat berulang + reduksi $\bmod 57$ tiap langkah):**
- $22^1 \bmod 57 = \mathbf{22}$
- $22^2 \bmod 57 = 484 \bmod 57 = \mathbf{28}$
- $22^4 \bmod 57 = 28^2 \bmod 57 = 784 \bmod 57 = \mathbf{43}$
- $22^8 \bmod 57 = 43^2 \bmod 57 = 1849 \bmod 57 = \mathbf{25}$
- $22^{16} \bmod 57 = 25^2 \bmod 57 = 625 \bmod 57 = \mathbf{55}$

**Tahap B — Multiplying (kalikan pangkat yang bit-nya bernilai 1: $16, 4, 2, 1$):**
1. $55 \times 43 \bmod 57 = 2365 \bmod 57 = \mathbf{28}$
2. $28 \times 28 \bmod 57 = 784 \bmod 57 = \mathbf{43}$
3. $43 \times 22 \bmod 57 = 946 \bmod 57 = \mathbf{34}$

**Hasil akhir:** Plaintext **$m = 34$**.  
*(Uji balik enkripsi: $34^{11} \bmod 57 = 22$, cocok dengan ciphertext soal!)*

---

## 4. Panduan Langkah demi Langkah Memahami Ilustrasi (`index.html`)

Buka file [`index.html`](./index.html) langsung di browser (Chrome, Edge, atau Firefox — berjalan 100% *offline*). Ikuti urutan berikut:

### Step 1 — Mulai di Tab 1 (*Pembuatan Kunci*)
1. Perhatikan **5 kotak diagram alur** di bagian atas untuk melihat urutan pembuatan kunci dari $p, q \rightarrow n \rightarrow z \rightarrow e \rightarrow d$.
2. Klik tombol **▶ Animasi Cari k**. Perhatikan tabel pencarian yang mengecek $k = 1$ sampai $k = 6$ berwarna **merah** (masih desimal), lalu berhenti dengan sorotan **hijau** di $k = 7$ ($d = 23$).
3. Bandingkan dua kartu di sebelah kanan: **🔓 Kunci Publik `(11, 57)`** yang boleh dibagikan vs **🔐 Kunci Privat `(23, 57)`** yang wajib dirahasiakan.

### Step 2 — Pindah ke Tab 2 (*Enkripsi & Dekripsi — Gembok Pelabuhan*)
1. Pada mode default (**1. Mode Dekripsi**), klik **▶ Play Simulasi**. Amati peti terkunci `c = 22` melintasi jalur publik, melewati **Penyadap** (yang hanya bisa melihat angka `22`), lalu dibuka oleh Penerima dengan Kunci Privat `(23, 57)` hingga berubah menjadi `m = 34`.
2. Selanjutnya, klik **2. Mode Uji Balik (Enkripsi → Dekripsi)** lalu klik **▶ Play Simulasi**. Perhatikan alur utuhnya: Pengirim mengunci `m = 34` dengan Gembok Publik `(11, 57)` menjadi `c = 22`, lalu Penerima membukanya kembali menjadi `m = 34`.

### Step 3 — Pindah ke Tab 3 (*Mesin Step-by-Step Square-and-Multiply*)
1. Lihat kotak **Konversi Biner** di bagian atas (`23 = 10111₂ = 16 + 4 + 2 + 1`). Kotak berwarna **hijau** adalah pangkat yang akan dipakai pada Tahap Multiplying, sedangkan `8` (bit 0) dilewati.
2. Klik **Langkah Berikutnya ▶** satu per satu (atau klik **▶ Putar Otomatis**).
3. Di setiap langkah, baca **kotak penjelasan kuning** di bawahnya: perhatikan bagaimana angka ratusan/ribuan langsung dipotong kembali ke bawah 57 dengan $\bmod 57$ sehingga komputer tidak perlu menghitung angka raksasa $22^{23} \approx 7{,}05 \times 10^{30}$.

---

## 5. Ide Eksperimen Mandiri

Anda dapat mengganti angka `p`, `q`, `e`, dan `c` di panel atas aplikasi untuk menguji kasus lain (jika ingin kembali ke soal asli, cukup klik **Reset ke Nilai Soal**):

1. **Eksperimen 1 (Cepat & Mudah Dicek Manual):**
   - `p = 3`, `q = 11`, `e = 7`, `c = 29`
   - Hasil yang akan muncul: $n = 33$, $z = 20$, $d = 3$ (ketemu di $k = 1$), dan plaintext **$m = 2$**.
2. **Eksperimen 2 (Pencarian $d$ Lebih Panjang):**
   - `p = 5`, `q = 11`, `e = 3`, `c = 23`
   - Hasil yang akan muncul: $n = 55$, $z = 40$, $d = 27$ (ketemu di $k = 2$), dan plaintext **$m = 12$**.
3. **Eksperimen 3 (Pangkat Biner Lebih Banyak):**
   - `p = 7`, `q = 11`, `e = 13`, `c = 26`
   - Hasil yang akan muncul: $n = 77$, $z = 60$, $d = 37$ (ketemu di $k = 8$), dan plaintext **$m = 5$**.
