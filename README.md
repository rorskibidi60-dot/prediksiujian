# Prediksi Ujian

Web latihan soal: unggah materi (PDF/DOCX/TXT) atau ketik, atur jumlah & tipe soal, kerjakan, lihat nilai, review, dan pembahasan.

## Deploy ke Vercel
1. Upload folder ini ke GitHub (atau jalankan `npx vercel` di folder ini).
2. Di Vercel: Project, Settings, Environment Variables, tambahkan:
   - `ANTHROPIC_API_KEY` (wajib), API key dari console.anthropic.com
   - `ACCESS_CODE` (opsional), kalau diisi, pengguna harus memasukkan kode ini sebelum bisa generate. Berguna agar kuota API tidak dipakai orang lain.
   - `CLAUDE_MODEL` (opsional), default `claude-sonnet-5-5`
3. Redeploy. Selesai.

Jangan taruh API key di index.html. Key hanya dipakai di `api/generate.js` (server).
