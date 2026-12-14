# CYCLEA — Your Cycle, Your Body, Your Care

Prototipe website edukasi kesehatan menstruasi dengan antarmuka berbahasa Indonesia. Nama brand dan tagline tetap menggunakan bahasa Inggris sebagai identitas CYCLEA.

## Menjalankan website
1. Ekstrak file `CYCLEA.zip`.
2. Buka folder `CYCLEA` di Visual Studio Code.
3. Pasang ekstensi **Live Server** (Ritwick Dey), jika belum tersedia.
4. Klik kanan `index.html` → **Open with Live Server**.
5. Pilih **Mulai** lalu buat akun demo.

## Isi prototipe
Beranda, masuk/daftar mode demo, dashboard, pelacak siklus dan kalender, jurnal suasana hati, catatan gejala, edukasi empat fase siklus, 15 kartu mitos atau fakta, panduan perawatan menstruasi, hal yang dianjurkan dan dihindari, panduan nutrisi, pusat informasi kesehatan, perawatan diri harian, jurnal pribadi, kuis 15 soal, profil, dan penghapusan catatan lokal.

## Penting: mode demo
- Akun dan catatan disimpan di `localStorage` browser/perangkat yang digunakan.
- Ini **bukan** autentikasi sungguhan, bukan database daring, dan belum aman untuk menyimpan data kesehatan pribadi.
- Jangan gunakan kata sandi penting atau mengisi informasi sangat sensitif.
- Fitur pemulihan kata sandi belum mengirim email sungguhan.
- Prediksi siklus hanyalah estimasi, tidak mengonfirmasi ovulasi dan tidak dapat digunakan untuk mencegah kehamilan.

## Supabase
Supabase belum diaktifkan agar prototipe dapat langsung dijalankan tanpa kredensial. Untuk penggunaan nyata, integrasikan Supabase Auth dan database, aktifkan RLS pada seluruh tabel berdasarkan `auth.uid()`, dan jangan pernah menaruh `service_role` key di browser. Jangan klaim aplikasi siap produksi sebelum pengujian keamanan, privasi, aksesibilitas, dan validasi medis.

## Referensi edukasi
- https://www.who.int/
- https://www.nhs.uk/
- https://www.cdc.gov/
- https://womenshealth.gov/
- https://kemkes.go.id/

CYCLEA adalah platform edukasi, bukan pengganti saran, diagnosis, atau perawatan medis profesional.
