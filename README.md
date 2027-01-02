# Keuangan PMR

Aplikasi web pencatat keuangan organisasi PMR yang ringan, responsif untuk HP maupun desktop, dan mendukung mode gelap otomatis.

**Demo / Web Publik:** https://ledzi77.github.io/keuangan-pmr/

## Fitur Utama

- **Multi-Project** — Pisahkan kas berdasarkan kegiatan (mis. *Kas Utama PMR*, *Event / Lomba*, *Bakti Sosial*).
- **Catat Transaksi** — Uang masuk/keluar, nominal otomatis berformat Rupiah, catatan opsional, waktu kustom, riwayat perubahan, serta arsip/hapus dengan konfirmasi 2-klik.
- **Rekap & Laporan** — Rekap mingguan, bulanan, atau semua waktu; transaksi dengan nama sama otomatis digabung dengan rincian ke-1/ke-2 dan totalnya (tersedia toggle *Gabung* / *Satuan*); salin teks rekap, ekspor **PDF tabel** (`jspdf-autotable`), dan ekspor **CSV** (siap dibuka di Excel/Google Sheets).
- **Asisten Rekap** — Jawab cepat pertanyaan seputar saldo, daftar pembayar, pengeluaran, rekap periode, maupun total transaksi **khusus satu nama** (mis. *"Budi udah transaksi berapa?"*), lengkap dengan tombol **Bersihkan** untuk mengosongkan riwayat chat.
- **Kode Akses & Berbagi Real-Time** — Saat pertama kali membuka web, buat **Kode Akses** acak otomatis (mis. `PMR-8K4X92`) atau langsung **Masukkan Kode Akses** dari HP lain. Pengguna yang masuk dengan kode yang sama bisa ikut melihat, menambah, mengubah, dan menghapus transaksi secara real-time, lengkap dengan riwayat kode dan tombol **Kembali ke Data Saya**.
- **Kunci Sandi Lokal per HP** — Setiap kali web dibuka, diminta sandi lokal perangkat terlebih dahulu (disimpan sebagai hash SHA-256 + salt di browser). Dilengkapi fitur **Ubah Sandi**, **Kunci Sekarang**, dan **Lupa Sandi** (reset kunci lokal tanpa menghapus data cloud).
- **Backup & Restore JSON** — Unduh seluruh data akun aktif sebagai cadangan JSON dan pulihkan kapan saja dengan opsi *Gabungkan (Merge)* atau *Ganti Semua (Replace)*.
- **Sinkronisasi Cloud Otomatis (Firebase Firestore)** — Sudah terhubung ke project Firebase bawaan (`keuangan-pmr`) dengan Anonymous Authentication sehingga HP kedua cukup memasukkan kode akses tanpa setup manual.

## Cara Berbagi Akses Antar HP

1. **HP 1 (Pembuat):** Buka link web → pilih **Buat Kode Baru** → atur **nama akun** (opsional) dan **sandi kunci web** → tekan **Buat & Masuk**. *(Data lokal lama di HP otomatis dipindahkan ke cloud kode baru tersebut.)*
2. Untuk melihat/membagikan kode, tekan ikon **Kunci** (atau badge status di bawah judul) → **Salin kode** atau **Bagikan**.
3. **HP 2 (Teman / Bendahara lain):**
   - Jika belum pernah membuka web: pilih **Masukkan Kode Akses** → tempel kode dari HP 1 → buat sandi lokal untuk HP 2 → **Masuk ke Akun**.
   - Jika sudah punya akun sendiri: buka ikon **Kunci** → bagian **Masuk ke Kode Akses Lain** → tempel kode HP 1 → **Masuk**. Untuk balik ke data sendiri, tekan tombol **Kembali** pada banner kuning atau di **Riwayat Kode**.

## Cara Menggunakan Backup & Restore JSON

1. Tekan ikon **Data** (tabung database) di pojok kanan atas.
2. Pilih **Backup JSON** untuk menyimpan file `keuangan-pmr-backup-YYYY-MM-DD.json`.
3. Untuk memulihkan, tekan **Restore JSON**, pilih file backup, lalu pilih:
   - **Gabungkan**: menambahkan/memperbarui data dari backup tanpa menghapus data lama.
   - **Ganti Semua**: mengganti seluruh data saat ini dengan isi backup.

## Pengaturan Firebase Firestore (Untuk Admin / Project Sendiri)

1. Di Firebase Console, aktifkan **Authentication → Sign-in method → Anonymous**.
2. Di **Firestore Database → Rules**, gunakan aturan berikut agar daftar seluruh kode akses tidak bisa dilihat sembarang orang:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /kas_org/{roomId} {
      allow list: if false;
      allow get: if request.auth != null;
      allow create, update: if request.auth != null;
      allow delete: if false;

      match /items/{itemId} {
        allow read, write: if request.auth != null;
      }
    }
  }
}
```

> **Catatan:** Sandi kunci web hanya disimpan secara lokal di masing-masing HP untuk mengunci layar browser. Untuk keamanan organisasi yang lebih ketat, gunakan kode akses acak dan bagikan hanya kepada pengurus resmi.
