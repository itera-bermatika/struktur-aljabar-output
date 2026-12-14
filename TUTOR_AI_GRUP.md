# Tutor AI Struktur Aljabar I — 14 Desember 2026

Seluruh 14 bab Teori Grup mendapat tutor profil group. Pendekatan Socratic adaptif menghubungkan contoh konkret, definisi, contoh/bukan contoh, contoh penyangkal, dan pembuktian. Makna istilah didahulukan; satu celah argumen ditinjau setiap giliran. Tutor tidak menganggap percobaan pada beberapa unsur sebagai bukti universal. Empat pilihan bantuan: Makna Definisi, Contoh & Bukan Contoh, Bukti Bertahap, Cek Langkah.

Antarmuka mengikuti bab aktif, termasuk tautan latihan dan evaluasi; panel tersembunyi pada daftar bahasan. Riwayat terbatas pada sessionStorage terpisah untuk tiap bab dan berbeda dari Fondasi Matematika. Draf dipertahankan ketika berpindah bab; sesi lama dihentikan agar balasan tidak masuk ke bab lain. Pembukaan panel tidak memanggil API. Tutor hanya melihat pesan yang dikirim; isian latihan dan keadaan lab tidak dikirim otomatis.

Worker bersama menyediakan dua profil: foundation tetap untuk Fondasi Matematika dan group untuk Teori Grup. Kunci tetap Cloudflare secret. Model grup memakai Flash dengan penalaran LOW sesuai pengaturan yang telah digunakan untuk topik kompleks; deadline server 25 detik, browser 30 detik. Tidak ada retry otomatis. Kesalahan dan batas penggunaan ditampilkan dengan pilihan coba lagi. Cloudflare versi aktif 064d6673; kode editor diverifikasi sama dengan sumber teruji (normalisasi LF).

Validasi: 19 tes tutor/Worker, tiga tes cakupan dan integrasi konteks, pemeriksaan matematika web Grup (170 contoh siklik dan 1654 homomorfisme sah, koset S3, normalitas dan kuosien), serta manifest aset. Browser Edge lokal: semua Bab 0–13 mengikuti konteks; riwayat Bab 3 pulih setelah perpindahan; tampilan 320px; pengiriman pertanyaan subgrup dan kuosien. Dua balasan berhasil dalam 1930 ms dan 2573 ms, bukan jaminan latensi. Satu uji mencapai rate limit Gemini dan ditampilkan tanpa menyimpan jawaban gagal sebagai riwayat.

Pemeliharaan: sumber web berada di grup/web pada repositori privat struktur-aljabar-source; salin keluaran ke web pada repositori publik struktur-aljabar-output. Edit konteks melalui tutor-topics.json, lalu jalankan node scripts/siapkan_rilis_web.cjs agar konfigurasi tertanam dan query aset diperbarui. Jalankan node scripts/periksa_web_grup.cjs serta node --test scripts/periksa_tutor_grup.cjs. Publikasi web tidak otomatis menerbitkan Worker; perubahan workers/tutor-worker.mjs harus diterbitkan ke Cloudflare tersendiri. Salinan Worker kanonis bersama tetap dipelihara di fondasi-matematika/workers dan disalin ke sumber privat saat perubahan profil.

## Pemulihan kuota 14 Desember 2026

Worker a0007992 kini mencoba Flash Lite satu kali jika Flash menolak karena 429. Profil dan konteks bab dipertahankan, dengan deadline bersama 25 detik. Tidak mengulang model sama atau melakukan retry tanpa batas. Jika cadangan juga mencapai kuota, pengguna memperoleh pesan batas yang lebih jelas. Billing dan secret tidak diubah. Uji publik Grup Bab 3 berhasil.
