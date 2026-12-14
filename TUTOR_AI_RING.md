# Tutor Struktur Aljabar II — 14 Desember 2026

Tutor ring tersedia pada 13 bab Gelanggang dan Lapangan dengan empat bantuan: Makna Definisi, Contoh & Bukan Contoh, Bukti Bertahap, Cek Langkah. Pedagogi Socratic adaptif dipertahankan: contoh konkret dihubungkan ke definisi dan alasan, satu pertanyaan spesifik, bantuan baru ketika bingung.

Konvensi mengikuti buku: ring umum tidak wajib satuan; subring dapat mempunyai satuan internal berbeda; homomorfisme umum tidak wajib unital. Ideal dua sisi, well-definedness kuosien, pembagi nol, syarat koefisien, uji ketaktereduksian, dimensi ekstensi, lapangan hingga dan batas kode paritas mendapat penegasan khusus. Tidak memuat satuan induk saja tidak meniadakan satuan internal. Untuk 2Z, satuan e akan memberi 2e=2 sehingga e=1 di Z, yang bukan anggota 2Z.

Konteks dan sessionStorage dipisahkan per bab serta dari jilid Grup/Fondasi. Panel muncul pada bab dan tautan latihan/evaluasi, tersembunyi pada katalog. Tutor tidak menerima isian latihan atau posisi lab otomatis. Pesan dikirim ke Gemini melalui Cloudflare hanya saat pengguna mengirim. Secret tidak dimasukkan ke sumber.

Worker bersama mendukung foundation, group dan ring. Versi Cloudflare efc56808; kode editor diverifikasi terhadap sumber. Deadline server 25 detik/browser 30 detik, tanpa retry otomatis. Respons tetap tunduk pada kuota Gemini yang sama.

Validasi: 20 tes tutor/Worker dan tiga tes cakupan/konfigurasi/manifest Ring; perhitungan 34 kasus ring, 1573 homomorfisme, 3600 Euclid, 992 pembagian polinomial, aksioma F4 dan 512 pola paritas. Browser Edge memeriksa konteks seluruh Bab 1–13, pemulihan riwayat Bab 1, katalog tanpa tutor, tampilan 320px dan balasan konsep ring tanpa satuan. Notasi memakai MathJax lokal yang sama dengan bacaan.

Pemeliharaan: edit ring/web/tutor-topics.json di repositori sumber privat. Jalankan node scripts/siapkan_rilis_ring.cjs untuk menanam konfigurasi, menyelaraskan query aset dan manifest, serta menyalin keluaran ke publikasi/github-output/web-ring. Jalankan node scripts/periksa_web_ring.cjs dan node --test scripts/periksa_tutor_ring.cjs. Perubahan Worker harus diterbitkan ke Cloudflare tersendiri; GitHub Pages hanya menerbitkan frontend. Worker kanonis dipelihara bersama di fondasi-matematika/workers dan disalin ke sumber privat.

## Pemulihan kuota 14 Desember 2026

Worker a0007992 kini mencoba Flash Lite satu kali jika Flash menolak karena 429. Profil dan konteks bab dipertahankan, dengan deadline bersama 25 detik. Tidak mengulang model sama atau melakukan retry tanpa batas. Jika cadangan juga mencapai kuota, pengguna memperoleh pesan batas yang lebih jelas. Billing dan secret tidak diubah. Uji publik Grup Bab 3 berhasil.
