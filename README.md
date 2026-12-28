# ChemTrip AI, Tanya Chemi berbasis Gemini

## Deploy
1. Buat API key gratis di https://aistudio.google.com/apikey
2. Unggah folder ini ke repositori GitHub, lalu di Vercel: Add New > Project > impor (Framework: Other, Output Directory: public).
3. Settings > Environment Variables: `GEMINI_API_KEY` (wajib), `GEMINI_MODEL` (opsional).
4. Deploy (ulangi deploy jika variabel diubah). Uji lokal: `npx vercel dev`.

## Berkas
- `public/index.html`: website
- `api/chat.js`: backend, streaming, context injection
- `prompt.js`: system prompt utama, konteks 4 pertemuan dan 5 tahap

## Penyebab gangguan lama
Ada dua chatbot. Dock Pertemuan 1-2 hanya memakai aturan lokal dan menolak pesan di luar tahap tertentu, sementara panel utama disembunyikan selama dock tampil. Kini satu panel; umpan balik otomatis simulasi diteruskan ke panel itu.

## Sudah diuji (simulasi, tanpa AI asli)
Sintaks skrip; konteks p1-p4; teks streaming; kuota habis (429); riwayat kosong (400).

## Belum diuji, cek setelah deploy (Pertemuan 1-4)
[ ] pertanyaan bebas dan lanjutan  [ ] tidak membocorkan jawaban  [ ] koreksi miskonsepsi ("1 mol O2 = 6,02e23 atom?")
[ ] konteks tiap tahap 5E, tidak tercampur  [ ] Minta petunjuk, Dengarkan, Chat baru, Coba lagi (mode offline)
[ ] tampilan ponsel  [ ] simulasi, navigasi, evaluasi tetap normal

## Catatan
- Tier gratis punya batas kuota harian; satu kelas sekaligus bisa melampauinya. Cek batasnya di AI Studio. Google dapat memakai data tier gratis untuk pengembangan produk, jadi murid jangan mengetik data pribadi.
- Endpoint belum punya pembatas laju per pengguna; aktifkan Vercel Firewall bila situs dibuka publik.
- Riwayat tersimpan selama tab terbuka (sessionStorage), per pertemuan.
- Chemi kini juga tampil di tahap Evaluasi (bantuan konsep saja). Sesuaikan teks "tanpa bantuan AI" di materi bila perlu.
