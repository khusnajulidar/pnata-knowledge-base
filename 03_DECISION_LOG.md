# 03 — Decision Log

Keputusan baru yang eksplisit mengalahkan catatan lama yang bertentangan. Jangan simpulkan persetujuan hanya dari file yang ada.

## Brand
- ACTIVE: nama merek P'Nata, jangan tambah “Edu”.
- ACTIVE: Soft 3D Playful, ceria, ramah anak, kaya ilustrasi.
- ACTIVE: gunakan logo asli; jangan gambar ulang/ganti.
- ACTIVE: kode HEX/font belum dikunci.
- ACTIVE: poster dakwah dan faidah ilmu syar'i bagian dari konten akun P'Nata.

## Digital games
- ACTIVE: mockup adalah template visual berkualitas tinggi; pertahankan ilustrasi/identitas; buat konten/interaksi dinamis sesuai kebutuhan.
- ACTIVE: kualitas UI hasil implementasi tidak boleh turun dibanding mockup.
- ACTIVE: reuse template hanya jika cocok secara visual dan pedagogis.
- ACTIVE: jika kebutuhan tidak jelas atau kualitas visual terancam, hentikan dan minta konfirmasi.
- APPROVED: Adab Makan 5 misi/25 aktivitas/5 bintang.
- ACTIVE: aturan makanan terdekat hanya pada makan bersama dari satu wadah.
- APPROVED: Cinta Rasul 3 wilayah, 3 mode, 9 tantangan utama + 1 bonus.
- APPROVED: feedback edukatif setelah setiap jawaban; jawaban salah boleh dicoba lagi.
- ACTIVE: jangan menggambarkan Rasulullah ﷺ atau Shahabat; bonus ulama melalui ilmu/karya, bukan avatar.

### Keputusan yang digantikan
`adab-makan/MOCKUP-INTEGRATION-DECISIONS.md` diberi status DIGANTIKAN.
- SUPERSEDED: mockup harus dipasang utuh; UI hanya hitbox transparan; elemen dinamis dilarang.
- ACTIVE: mockup menjadi template visual; teks, pilihan, tombol, status, feedback dapat dinamis; kualitas harus setara mockup.
- Ketentuan khusus yang tidak bertentangan (mis. Peta Lima Misi, mekanik, materi, audio) tetap berlaku.

## Activity Book Salat
- APPROVED: 10 halaman, kelas 1–2 SD, produk digital.
- ACTIVE: materi agama dan teks Arab/harakat wajib diverifikasi.
- ACTIVE: hasil gambar final tanpa logo/watermark; pengguna menambahkan manual.
- ACTIVE (khusus Salat): A4 portrait, PNG high-quality; target terdahulu 1055×1491 px (verifikasi saat export).
- APPROVED: H1–2; H4 konsep disetujui.
- ACTIVE: Activity Book destination hanya Salat; Wudhu dikeluarkan.
- ACTIVE: source repo dipertahankan sampai migrasi aset diverifikasi.

## Cinta Rasul — keputusan pengguna 2–3 Des 2026
Bila bertentangan dengan Mockup 05 v1.7 (tanpa tombol Bantuan; DEL hanya kotak terpilih; keyboard 7 kolom), keputusan di bawah yang berlaku.
- APPROVED: pola bantuan berbeda per permainan. TTS: tombol 💡 membuka 1 huruf pada kotak yang disorot; huruf terkunci dan tidak bisa diubah atau dihapus. Berburu Kata: dua tingkat (huruf awal dan jumlah huruf, lalu kata penuh; ditandai 💡). Pasangkan Tokoh dan Kisahnya: tanpa bantuan.
- APPROVED: tombol hapus TTS: bila sorotan di kotak kosong, menghapus huruf sebelumnya; kotak terkunci tidak pernah terhapus.
- APPROVED: Matching: ketuk kisah lalu ketuk tokoh. Benar: terkunci, bernomor, penjelasan muncul. Salah: boleh coba lagi tanpa penalti; tombol nama memerah sebentar (tampak tertekan) lalu kembali.
- APPROVED: Matching bergaya ronde (Adik 3+2, Kakak 4+4; Bonus 4+3 atau 3+2), nama pengecoh (Adik 1, Kakak 2 per ronde; Bonus Kakak tanpa pengecoh), dan kepingan gambar yang terbuka tiap pasangan benar.
- APPROVED: bintang satu per permainan selesai (9 bintang utama); bantuan tidak memengaruhi bintang.
- APPROVED: panel PENJELASAN (penjelasan, jenis sumber, rujukan) hanya setelah jawaban benar.
- APPROVED: Bonus Jejak Para Ulama Kakak berisi 7 tokoh; Syaikh Bakr Abu Zayd dikeluarkan.
- APPROVED: papan Berburu Kata Kakak yang besar (12×12, 15×15, 18×18) digulir di ponsel.
- APPROVED: ejaan teks diseragamkan: Abu Bakar, Sahabat, Thalib, binti.
- ACTIVE (asumsi desain, dapat diubah): Misi Khusus Berburu Kata: W2 Adik 11 Ummahatul Mukminin; W3 Kakak sepuluh sahabat yang dikabarkan masuk surga. Muncul setelah Berburu Kata wilayah itu selesai; hadiah lencana terpisah dari 9 bintang. Petunjuk misi masih perlu diaudit.
- ACTIVE: mode uji `?buka=semua` dihapus pada versi final.

## Cinta Rasul — keputusan pengguna 5–8 Des 2026 dan status terbit
- ACTIVE: Cinta Rasul versi 1 TERBIT di https://khusnajulidar.github.io/cinta-rasul-game/ (repo publik `khusnajulidar/cinta-rasul-game`, GitHub Pages). Mode uji `?buka=semua` sudah dihapus dari versi terbit.
- APPROVED: bintang tetap 9; Wilayah Bonus dan Misi Khusus memberi lencana, bukan bintang. Bonus Kakak 7 pasangan, Adik 5. README disesuaikan.
- APPROVED: efek suara benar/salah dan suara latar (angin padang pasir; air dan burung di W2, W3, Bonus) menyala bawaan dan dapat dimatikan di jendela Progres. Keyboard fisik berlaku di TTS.
- APPROVED: HEX dan font Cinta Rasul dikunci. Palet: sand `#F3E4C8`, sandstone `#C98F5A`, oasis `#397A59`, deep palm `#24513F`, sky `#82C5D9`, teal `#347F83`, gold `#E6B957`, ink `#293B37`, ivory `#FFF8EB`. Font: Nunito (Baloo 2 tidak dipakai).
- APPROVED: warna status yang diusulkan (benar `#2F6F4E`, salah `#B5482F`, nonaktif `#9A8F7C`, outline `#7A4F2A`) tidak diterapkan; warna status yang sudah berjalan di game dipertahankan.
- APPROVED: hosting GitHub Pages dengan alamat github.io, satu repo publik per game. Netlify tidak dipakai (deploy produksi dijeda). Domain sendiri tidak dipakai sekarang.
- APPROVED: alur GitHub: perubahan pasti dan disetujui langsung ke main, tanpa branch per revisi (lihat 05_AI_WORKING_RULES.md).
- ACTIVE: salinan game lama di `pnata-digital-projects` dihapus (8 Des 2026); game baru dibuat di repo tersendiri.

## Perbedaan standar visual
Panduan source Salat lebih ketat: bila karakter manusia digunakan, tanpa mata/alis, tanpa leher, anak laki-laki memakai gamis/thobe panjang menutup aurat. Panduan induk Activity Book memperbolehkan karakter tanpa mata/alis bila diperlukan, hewan bukan standar dan perlu keputusan khusus. Untuk produk Salat, ikuti panduan khusus Salat.

## Butir yang perlu verifikasi
- RESOLVED 3 Des 2026: bonus Kakak 7 tokoh (Syaikh Bakr Abu Zayd dikeluarkan). README Cinta Rasul sudah disesuaikan dari "delapan ulama" (PR #5, 8 Des 2026).
- Status final bank 126 butir versus proofreading/sumber yang masih terbuka; nomor hadis/ayat belum diverifikasi independen dan disarankan ditinjau ustadz/pakar sebelum diedarkan luas.
- File HTML authoritative Hijaiyah.
- Status implementasi/testing terbaru Adab Makan. Cinta Rasul: terbit dan lolos uji otomatis serta uji ponsel pengguna (8 Des 2026); kenyaringan suara dan iPhone belum diuji.
