# 📘 Panduan Pengembangan & Standar Arsitektur (CLAUDE.md)
## Aplikasi Tryout Pekerjaan di Ketinggian (Kisi-Kisi Ujian Izin Operasional PEK-KET)

Dokumen ini adalah pedoman baku untuk memelihara, memperbarui bank soal, dan mengembangkan aplikasi web statis **Tryout Pekerjaan di Ketinggian** pada proyek `Try_Out`.

---

## 📂 1. Arsitektur Proyek & Lokasi Penyimpanan

### 1.1 Lokasi Penyimpanan & Sinkronisasi GitHub
- **Direktori Lokal (Laragon)**: `C:\laragon\www\Power\Try_Out\`
- **Akses Lokal (Laragon)**: `http://localhost/Power/Try_Out/`
- **Repositori GitHub**: `https://github.com/padejipde-stack/Try_Out.git` (branch utama: `main`)
- **GitHub Pages**: `https://padejipde-stack.github.io/Try_Out/` *(aktif setelah GitHub Pages diarahkan ke branch `main` / root folder)*

### 1.2 Peta File Proyek
```text
C:\laragon\www\Power\Try_Out\
├── index.html      # Aplikasi SPA statis (HTML, CSS, dan logika kuis/penilaian)
├── soal.js         # Bank data soal global (`const SOAL = { A: [...], B: [...], C: [...] }`)
├── 200F14_1.PDF    # Dokumen sumber kisi-kisi soal (200 soal)
├── CLAUDE.md       # Dokumen pedoman proyek ini
└── .git/           # Repositori Git lokal (terhubung ke origin main)
```

### 1.3 Aturan Workspace Bersih & Kompatibilitas Statis
- Proyek ini murni **static frontend** (tanpa backend, tanpa build tool, tanpa bundler/framework eksternal) agar dapat langsung berjalan di **Laragon** maupun **GitHub Pages**.
- Semua referensi file di `index.html` **WAJIB** menggunakan path relatif (misalnya `<script src="soal.js"></script>`), bukan path absolut server (`/Try_Out/soal.js`), agar tidak rusak di GitHub Pages (`https://<user>.github.io/Try_Out/`).
- **DILARANG** meninggalkan skrip uji coba atau file sementara (seperti `temp.html`, `parse.js`, dll.) di root folder.

---

## 📝 2. Struktur Bank Soal (`soal.js`)

Seluruh data soal disimpan dalam konstanta global `SOAL` yang terbagi menjadi tiga bagian:

| Bagian | Kategori | Jumlah Saat Ini | Format Elemen Array |
|:---:|---|:---:|---|
| **`A`** | Benar–Salah | 50 soal | `["pernyataan", true/false]` |
| **`B`** | Pilihan Ganda (1 jawaban) | 100 soal | `["pertanyaan", ["opsi A", ..., "opsi E"], indexJawaban]` |
| **`C`** | Pilihan Ganda (>1 jawaban) | 50 soal | `["pertanyaan", ["opsi A", ..., "opsi E"], [index1, index2, ...]]` |

### 2.1 Aturan Penulisan Soal di `soal.js`
1. **Indeks Jawaban (`0`-based)**: Semua indeks kunci jawaban dimulai dari `0` (`0` = A, `1` = B, `2` = C, `3` = D, `4` = E).
2. **Penambahan Soal**:
   - Soal baru dapat ditambahkan langsung ke array `SOAL.A`, `SOAL.B`, atau `SOAL.C`, atau menggunakan `SOAL.<BAGIAN>.push(...)` seperti bagian lanjutan yang sudah ada.
   - Pastikan setiap string pertanyaan dan opsi di-escape dengan benar jika mengandung tanda kutip.
3. **Validitas Kunci Jawaban**:
   - Bagian `A`: nilai kedua harus boolean (`true` atau `false`).
   - Bagian `B`: nilai ketiga harus integer valid `0 <= index < opsi.length`.
   - Bagian `C`: nilai ketiga harus array berisi minimal satu integer valid (tidak duplikat) dalam rentang `0 <= index < opsi.length`.
4. **Pembaruan tanpa memutus `index.html`**: Jangan mengubah nama konstanta `SOAL` maupun struktur key `A`, `B`, `C` kecuali fungsi `NAMA` dan `norm()` di `index.html` ikut disesuaikan.

---

## 🎨 3. Standar UI, Skema Warna & Logika Aplikasi (`index.html`)

### 3.1 Skema Warna & Tema Otomatis
`index.html` mendukung mode terang dan mode gelap otomatis melalui `@media (prefers-color-scheme: dark)` dengan CSS variables di `:root`:
- `--bg`, `--surface`, `--text`, `--dim`, `--border`, `--hover`
- `--accent` (`#b45309` terang / `#f59e0b` gelap) untuk tombol utama, timer, dan opsi terpilih
- `--green` / `--green-bg` untuk penanda jawaban benar pada halaman review
- `--red` / `--red-bg` untuk penanda jawaban salah pada halaman review

### 3.2 Alur Tampilan (`<main>`)
Aplikasi terdiri dari tiga `<section>` yang dikontrol dengan class `.hide`:
1. **`#home`**: Pilihan bagian soal (`A`, `B`, `C`), opsi acak urutan soal (`#acak`), dan tombol `mulai()`.
2. **`#quiz`**: Topbar progres + stopwatch (`#wkt`), label tipe soal (`#tipe`), teks soal (`#q`), daftar opsi (`#opts`), navigasi Sebelumnya/Berikutnya (`go()`), grid nomor soal (`#nav`), dan tombol `selesai()`.
3. **`#hasil`**: Ringkasan skor (`0–100`), jumlah benar dari total soal, durasi pengerjaan, tombol ulangi, dan daftar pembahasan per soal (`#rev`).

### 3.3 Mekanisme Penilaian
- Penilaian bagian `C` bersifat **exact match** (`same(ans[j], x.a)`): panjang dan seluruh elemen pilihan pengguna harus persis sama dengan kunci jawaban.
- Nilai akhir dihitung dengan `Math.round(benar / L.length * 100)`.

---

## ✅ 4. Checklist Verifikasi & Sinkronisasi Git

Sebelum melakukan `git push` ke GitHub:
- [ ] **Cek Sintaks `soal.js`**: Pastikan tidak ada error sintaks JavaScript dan seluruh indeks kunci jawaban berada dalam batas array opsi.
- [ ] **Cek Path Relatif**: Pastikan `index.html` tetap memuat `soal.js` dengan path relatif agar berjalan normal di Laragon dan GitHub Pages.
- [ ] **Uji Lokal**: Buka `http://localhost/Power/Try_Out/` di browser dan uji mulai tryout, navigasi soal, acak soal, hingga halaman hasil & review.
- [ ] **Git Synchronization**:
  ```powershell
  git status
  git add .
  git commit -m "Deskripsi perubahan"
  git push origin main
  ```
