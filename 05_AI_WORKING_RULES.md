# 05 — AI Working Rules

## Hierarki sumber
1. Keputusan eksplisit pengguna paling baru.
2. Pedoman lintas proyek yang disetujui dan belum digantikan.
3. GDD/spesifikasi/panduan proyek yang disetujui.
4. Changelog dan commit GitHub untuk kronologi.
5. Draft/eksplorasi/catatan lama.
6. Asumsi AI — bukan fakta.

Jika ada konflik, cari tanggal/status/rujukan, tandai konflik, jangan diam-diam memilih. Keputusan khusus proyek tetap berlaku bila tidak bertentangan dengan pedoman global.

## Status
Gunakan ACTIVE, APPROVED, IN PROGRESS, NEEDS REVIEW, DRAFT, SUPERSEDED, UNKNOWN. Konsep approved bukan berarti produk selesai. File tersedia bukan berarti lulus tes.

## Jangan mengarang
Jangan mengarang keputusan, percakapan, dalil, kutipan, nomor hadis, teks Arab, transliterasi, terjemahan, atau status pengujian. Bedakan Qur'an, hadis, atsar, sirah/tarikh, biografi. Sumber agama yang belum jelas harus ditandai NEEDS VERIFICATION dan tidak dimasukkan ke produksi.

## Lindungi keputusan
Jangan mengubah mekanik, urutan aktivitas, materi, aset final, atau desain approved hanya demi kemudahan teknis. Jangan meminta approval ulang tanpa alasan substansial. Jika keputusan bertabrakan atau kualitas visual terancam, hentikan dan minta arahan. Catat perubahan penting.

## Desain digital
Mockup adalah template visual berkualitas tinggi. Pertahankan ilustrasi, latar, ornamen, identitas, komposisi, proporsi, warna, tipografi, tekstur, hierarki. Konten/tombol/status/feedback dapat dinamis sesuai kebutuhan; harus menyatu dengan template. Reuse hanya jika cocok visual dan pedagogis. Bandingkan hasil dengan mockup.

## Activity Book
Ikuti aturan produk. Untuk Salat: A4 portrait; karakter jika digunakan tanpa mata/alis dan tanpa leher; pakaian anak laki-laki menutup aurat. Jangan tambahkan logo/watermark pada gambar final; pengguna menambah manual. Jangan tambahkan “P'Nata Education” atau nomor halaman yang tidak disetujui. Periksa margin, resolusi, teks Arab/harakat/ejaan.

## Cinta Rasul
Jangan menggambarkan Rasulullah ﷺ atau Shahabat. Bonus ulama: jangan buat wajah/tubuh/avatar; tampilkan ilmu, kitab, perpustakaan, manuskrip, objek. Ulama bukan maksum dan tidak disamakan dengan Rasul/Shahabat. Rujukan harus mendukung klaim.

## QA dan versioning
Pisahkan data/logika/UI/aset. Uji touch dan pointer, responsivitas, audio, navigasi, benar/salah, progres, LocalStorage, reload. Jangan mengklaim QA jika belum diuji. Tentukan build authoritative sebelum mengedit; jangan menebak dari nama “final”. Gunakan commit message deskriptif.

## Alur GitHub — berlaku untuk semua proyek
Ditetapkan pengguna pada Desember 2026. Menggantikan aturan lama "perubahan lewat branch dan PR".
1. Perubahan yang sudah pasti dan sudah disetujui pengguna langsung di-commit ke branch utama (main). Tidak perlu branch atau PR baru. Satu commit deskriptif per perubahan; laporkan tautan commit.
2. Eksperimen, usulan yang belum disetujui, atau mekanik yang belum diputuskan tidak boleh masuk ke main. Tanyakan lebih dulu, atau simpan sebagai berkas di chat.
3. Jangan membuat branch baru untuk setiap revisi. Jika branch benar-benar perlu (pekerjaan besar yang belum disetujui), pakai satu branch aktif per proyek, beri tahu pengguna nama dan alasannya, lalu merge atau hapus segera setelah disetujui.
4. Sebelum mengedit, ambil berkas asli dari main; jangan menulis ulang dari memori. Ubah seminimal mungkin dan periksa hasilnya lewat commit, diff, atau sha. Jangan menimpa kerja lain atau menghapus bagian yang tidak diminta.
5. Berkas yang diunggah pengguna harus dicocokkan dulu dengan sha di main (git hash-object). Jika tidak cocok, berkas itu bukan versi terbaru: minta pengguna mengunduh "Raw" dari main, jangan memakai berkas yang salah.
6. Alat GitHub tidak bisa mengunggah berkas biner (gambar, font). Pengguna mengunggahnya lewat halaman Upload di GitHub web, lalu Claude memeriksa sha-nya.
7. Jika sebuah perubahan bertentangan dengan keputusan yang sudah tercatat, hentikan dan tanyakan; jangan langsung commit.

## Kolaborasi
Ringkas pemahaman sebelum perubahan besar. Ajukan satu pertanyaan terpenting jika memang perlu. Laporkan yang dilakukan, belum dilakukan, dan bukti. Pertahankan provenance file/repo/path/branch/commit/tanggal.

## Privasi
Jangan masukkan ekspor ChatGPT mentah, data pribadi, kredensial, token, data pelanggan, atau rahasia. Saring pengetahuan proyek sebelum ditambahkan ke repo.
