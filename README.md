# Dav Music — GitHub Pages

Portal musik publik, tanpa iklan. Dibuat terpisah dari Dav Music privat; tidak berisi koleksi, akun, atau token privat.

## Publikasikan
1. Buat repository **dav-music** di GitHub (Public). Upload isi folder ini, bukan file ZIP-nya.
2. Pastikan file `index.html`, `catalog.json`, `_config.yml`, dan folder `music` berada di root repository.
3. Di Settings → Pages, pilih Deploy from a branch, branch main, folder /(root), lalu Save. Gunakan Jekyll bawaan; jangan buat file .nojekyll.
4. Setelah build berhasil, buka alamat Pages yang ditampilkan GitHub.

## Tambah lagu
- Masuk ke folder `music` di repository dan pilih Add file → Upload files.
- Upload hanya file audio yang kamu miliki hak untuk mempublikasikan. File yang diunggah ke repo publik dapat diakses atau diunduh siapa pun.
- Gunakan nama file `Nama Artis - Judul Lagu.mp3`. Format: MP3, M4A, WAV, OGG, AAC, FLAC, OPUS, WEBM (dukungan putar tergantung browser).
- Commit. GitHub Pages membangun katalog otomatis. Tidak perlu edit JSON atau kode saat menambah lagu.
- Hapus file audio untuk menghapusnya dari katalog. Penghapusan tidak menarik kembali salinan yang sudah diunduh orang lain atau riwayat Git.
- Favorit dan volume pengunjung tersimpan pada browser masing-masing, bukan sinkronisasi cloud.

Untuk distribusi besar, perhatikan batas GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
