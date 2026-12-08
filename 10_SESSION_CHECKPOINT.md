# 10 — Session Checkpoint

**Diperbarui:** 8 Desember 2026 (WIB)
**Fungsi:** titik lanjut untuk sesi Claude berikutnya, termasuk di akun Claude yang berbeda. Perbarui file ini setiap selesai satu tahap kerja; jangan menumpuk banyak versi. Versi 24 Nov 2026 (audit TTS Pilot 02) masih ada di riwayat commit.

## Cara melanjutkan (untuk Claude di sesi baru)
1. Baca `README.md`, `00_MASTER_INDEX.md`, `05_AI_WORKING_RULES.md` (termasuk bagian "Alur GitHub"), `08_CLAUDE_PROJECT_SETUP.md`, lalu file ini.
2. Ringkas pemahaman ke pengguna dan ajukan satu pertanyaan terpenting. Jangan mengubah keputusan yang sudah tercatat tanpa konfirmasi.
3. Alur GitHub (ditetapkan pengguna pada Des 2026): perubahan yang pasti dan sudah disetujui langsung ke `main`; tidak ada branch baru untuk setiap revisi. Detail di `05`.
4. Bahasa kerja: Indonesia. Pengguna menyapa dengan "antum/ana". Sampaikan status singkat pada tugas panjang.
5. Alat GitHub (bila tersedia di sesi) bisa membaca dan menulis berkas teks. Tidak bisa mengunggah berkas biner (gambar, audio, font): pengguna mengunggah lewat halaman Upload di GitHub web. Formulir buat/ubah PR dari alat harus di-Submit oleh pengguna, dan PR draf tidak bisa digabung sebelum "Ready for review". Selalu cocokkan sha berkas dengan `git hash-object`.
6. Jangan menyalin ulang berkas besar dari memori. Ambil dari `main`, ubah seminimal mungkin, lalu verifikasi sha.

## Status proyek: Petualangan Cinta Rasul — versi 1 TERBIT (diperiksa 8 Des 2026)
- **Alamat game:** https://khusnajulidar.github.io/cinta-rasul-game/ (GitHub Pages, branch `main`, folder root).
- **Repo game:** `khusnajulidar/cinta-rasul-game` (publik). Akar: `index.html`, `data-tts.js`, `data-bk.js`, `data-bkx.js`, `data-mt.js`, `README.md`, folder `aset/` (peta, 6 ikon, 4 latar, latar pembuka, logo, font Nunito, 2 suara latar).
- Hash `index.html` final: `34f07c9448646c867264c4452b4daecc0651834e` (mode uji `?buka=semua` sudah dimatikan).
- **Fitur:** profil Adik (kelas 1–3) dan Kakak (kelas 4–6); peta 3 wilayah + Bonus; TTS, Berburu Kata, Matching; Misi Khusus Berburu Kata (W2 Adik: Ummahatul Mukminin; W3 Kakak: sepuluh sahabat); Bonus Jejak Para Ulama; efek suara benar/salah dan suara latar (angin padang pasir, plus air dan burung di W2, W3, Bonus) dengan sakelar di jendela Progres (bawaan hidup); keyboard fisik di TTS; font Nunito; aset visual 3D buatan Gemini.
- **Pengujian:** uji otomatis Chromium (ponsel 390 px) dengan data soal asli menyelesaikan semua 6 TTS, 6 Berburu Kata, 6 Matching, 2 Misi Khusus, dan 2 Bonus (profil Adik dan Kakak): masing-masing 9 bintang, nol galat JS, nol 404. Pengguna menguji di ponsel asli dan menyatakan baik. Kenyaringan suara belum bisa dinilai Claude; iPhone belum diuji.
- **Repo lama** `khusnajulidar/pnata-digital-projects`: PR #3 (alat dan data), #4 (game), #5 (perbaikan bank `.md`, README 9 bintang/tujuh ulama) sudah digabung ke `main`. Salinan game lama di `petualangan-cinta-rasul/game/` adalah versi sebelum suara dan keyboard (masih dengan `?buka=semua`); rujukan terbaru ada di repo `cinta-rasul-game`.

## Keputusan pengguna terbaru (5–8 Des 2026)
1. Alur GitHub: perubahan pasti dan disetujui langsung ke `main`, tanpa branch per revisi (dicatat di `05`).
2. Bintang: 9 (satu per permainan utama). Bonus dan Misi Khusus memberi lencana, bukan bintang. Bonus Kakak 7 pasangan, Adik 5.
3. Suara: efek dan latar langsung hidup bawaan; bisa dimatikan di Progres.
4. Font: Nunito saja (Baloo 2 tidak dipakai). Palet disetujui: sand `#F3E4C8`, sandstone `#C98F5A`, oasis `#397A59`, deep palm `#24513F`, sky `#82C5D9`, teal `#347F83`, gold `#E6B957`, ink `#293B37`, ivory `#FFF8EB`. Warna status yang disetujui (benar `#2F6F4E`, salah `#B5482F`, nonaktif `#9A8F7C`, outline `#7A4F2A`) **belum diterapkan di kode** (warna lama tetap).
5. Hosting: GitHub Pages dengan alamat `github.io` (domain sendiri tidak dipakai sekarang). Netlify tidak dipakai: tim P'Nata Digital berstatus operational credits (deploy produksi dijeda).
6. File Townscape PNG dihapus pengguna dari repo lama (di PR #5).
7. Gaya visual: Soft 3D Playful; tanpa manusia, wajah, siluet, hewan, teks, atau kaligrafi pada aset.

## Tindakan tertunda / perlu keputusan pengguna
- `03_DECISION_LOG.md`: keputusan 2–3 Des (branch `catatan/keputusan-cinta-rasul-2026-12-03`) belum digabung ke `main`, dan keputusan 5–8 Des di atas belum dicatat di sana.
- Materi bank soal: nomor hadis/ayat **tidak diverifikasi independen oleh Claude**; disarankan ditinjau ustadz/pakar sebelum diedarkan luas. README repo game masih menyebut bank sebagai draf.
- File bank `.md` yang belum disamakan ejaannya (Abu Bakar, sahabat, Thalib, binti): Matching W1–3, Berburu Kata W3, Bonus, audit gabungan, master index.
- Salinan lama di repo `pnata-digital-projects` (folder game dan Pages) bisa membingungkan; opsi: biarkan, hapus folder, atau jadikan repo private (cek dulu tautan Netlify).
- Branch lama yang sudah digabung bisa dihapus lewat GitHub web (pengguna mengeluh soal banyaknya branch).
- Lisensi: audio Mixkit (boleh di game, dilarang dibagikan berkas sendiri-sendiri); font Nunito (OFL.txt sudah ada di `aset/fonts/`). GitHub Pages tidak boleh dipakai sebagai hosting bisnis/transaksi komersial; jika game dijual, pindah hosting.

## Belum diverifikasi
- Dalil, lafaz Arab, terjemahan, dan nomor hadis/ayat di semua materi.
- Kenyaringan suara dan perilaku audio di iPhone.
- Total 486 commit dan isi branch non-main di repo lain (audit 24 Nov).

## Langkah berikutnya
- Pengguna memulai pembahasan game baru di chat baru. Pola kerja yang sudah terbukti untuk Cinta Rasul: repo publik tersendiri per game, `index.html` di akar, `aset/` lokal, GitHub Pages; aset dibuat dengan Gemini lalu dikonversi (PNG/WebP) dan diperiksa Claude; uji otomatis Playwright sebelum rilis.
