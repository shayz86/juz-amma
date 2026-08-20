# Juz Amma Gratis

Aplikasi PWA statis untuk Juz 30. Tidak membutuhkan database atau server.

## Fitur
- Daftar surah Juz 30
- Teks Arab
- Terjemahan Indonesia
- Audio per ayat / satu surah
- Pencarian surah
- Tandai ayat favorit (localStorage)
- Mode gelap
- PWA/install ke layar utama

## Sumber data
Teks dan terjemahan diambil saat aplikasi berjalan dari Al Quran Cloud API. Audio menggunakan CDN Islamic Network melalui endpoint Al Quran Cloud.

## Deploy Cloudflare Pages
Hubungkan repository GitHub ini ke Cloudflare Pages.
- Production branch: `main`
- Build command: `exit 0`
- Build output directory: `/` atau folder repository
Pastikan `index.html` berada di root.

## Catatan
Aplikasi ini tidak memiliki akun, database, atau backend. Karena data Al-Qur'an dimuat dari API, pembacaan pertama memerlukan internet. Service worker hanya melakukan cache terhadap shell aplikasi.
