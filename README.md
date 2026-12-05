E-Ujian

Aplikasi ujian online berbasis web (Python Flask + SQLite) untuk guru dan murid. Guru membuat ujian dan soal, murid masuk dengan nama dan kode 6 digit yang berganti otomatis, lalu nilai dihitung secara otomatis.

🚀 Fitur Utama
👨‍🏫 Login Guru dengan password dan halaman dashboard
📝 Kelola Ujian & Soal: pilihan ganda dan isian singkat, bobot poin per soal
🔐 Kode Masuk 6 Digit berbasis HMAC yang berganti otomatis (default 15 menit)
🔓 Buka/Tutup Ujian dengan satu tombol
⏳ Timer Hitung Mundur yang divalidasi di server (tidak bisa dicurangi lewat browser)
💾 Autosave Jawaban dan heartbeat, jawaban aman walau browser tertutup
🔀 Acak Urutan Soal & Opsi berbeda untuk tiap murid (ACAK_SOAL, ACAK_OPSI)
🕵️ Deteksi Pindah Tab dan jumlahnya tampil di tabel nilai guru
📊 Penilaian Otomatis (skala 0-100)
📥 Unduh Rekap Nilai ke CSV/Excel
📱 Responsif: bisa dibuka dari laptop, Android, maupun iPhone lewat browser
🛠️ Cara Menjalankan Aplikasi
Pastikan Python 3 sudah terpasang.
Install pustaka:
pip install flask
Jalankan program:
python E-UJIAN.py
Buka http://localhost:5000/guru dan login sebagai guru.
Agar murid bisa masuk, hubungkan laptop dan perangkat murid ke WiFi yang sama, lalu buka http://IP-LAPTOP:5000 (cek IP dengan ipconfig).

Database ujian.db terbentuk otomatis saat pertama kali dijalankan.

⚙️ Pengaturan (bagian atas file)
Variabel	Fungsi
PASS_GURU	Password login guru (wajib diganti)
SECRET dan app.secret_key	Kunci rahasia kode dan session (wajib diganti)
WINDOW	Lama kode berlaku dalam detik (900 = 15 menit)
ACAK_SOAL	True untuk mengacak urutan soal
ACAK_OPSI	True untuk mengacak urutan opsi pilihan ganda
📊 Standar Penilaian
Nilai = (poin benar ÷ total poin) × 100
Pilihan ganda dicocokkan dengan teks opsi kunci
Isian singkat tidak membedakan huruf besar/kecil; beberapa jawaban benar dipisah | (contoh: jakarta|dki jakarta)
Pindah Tab berwarna merah bila murid pernah meninggalkan halaman ujian (petunjuk, bukan bukti mutlak)
✅ Skenario Pengujian Akhir (Checklist Demo)
Tes Alur Normal: Login guru, buat ujian, tambah soal, catat kode. Masuk sebagai murid, kerjakan, kirim, lalu cek nilai di Lihat nilai murid.
Tes Acak Soal: Masuk sebagai dua murid berbeda (satu jendela Incognito). Urutan soal berbeda, dan tetap sama saat di-refresh.
Tes Pindah Tab: Pindah tab beberapa kali saat mengerjakan, lalu refresh halaman nilai guru. Kolom Pindah tab bertambah.
Tes Autosave: Pilih jawaban, tutup browser, masuk lagi dengan nama sama. Jawaban sebelumnya muncul kembali.
Tes Unduh: Klik Unduh nilai (Excel/CSV) dan buka file di Excel.
Tes Kode Berganti: Ubah WINDOW ke 30, amati kode di halaman guru berganti, lalu kembalikan nilainya.
Tes Penanganan Kesalahan: Masukkan kode salah atau nama yang sudah selesai. Pesan error tampil jelas tanpa aplikasi berhenti.
🔒 Catatan Keamanan Sebelum Dipakai Murid
Ganti PASS_GURU, SECRET, dan app.secret_key dengan nilai acak.
Ubah debug=True menjadi debug=False.
Hapus tautan "Login guru" dari halaman murid.
Cadangkan ujian.db setelah ujian.
🧰 Teknologi

Python 3, Flask, SQLite, HTML/CSS/JavaScrip
