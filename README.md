# EnglishQuest

Aplikasi belajar bahasa Inggris interaktif untuk siswa SMP dan SMA:
Vocabulary, Grammar, Reading, Listening, Challenge, dan My Progress.

Repository ini menyimpan **dua versi** dengan isi yang sama:

| File | Versi | Fungsi |
|---|---|---|
| `index.html` | Situs statis | Versi publik. Dibuka lewat GitHub Pages, tanpa server dan tanpa biaya |
| `app.py` + `requirements.txt` | Python + Gradio | Arsip / versi lokal. Dijalankan di komputer sendiri |

## Membuka versi publik (GitHub Pages)
1. Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)` → **Save**
4. Tunggu 1–2 menit. Alamat: `https://NAMA-GITHUB.github.io/NAMA-REPOSITORY/`

## Menjalankan versi Gradio di komputer
```bash
pip install -r requirements.txt
python app.py
```
Buka http://127.0.0.1:7860

## Catatan
- Progress siswa tersimpan di browser masing-masing (tidak hilang saat halaman di-refresh).
- Jika isi materi diubah, ubah di `app.py` lalu minta versi `index.html` yang baru dibuat ulang,
  agar kedua versi tetap sama.
