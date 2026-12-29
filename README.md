# Keuangan PMR

Aplikasi web pencatat keuangan organisasi PMR yang ringan, responsif untuk HP maupun desktop, dan mendukung mode gelap otomatis.

**Demo / Web Publik:** https://ledzi77.github.io/keuangan-pmr/

## Fitur Utama

- **Multi-Project** — Pisahkan kas berdasarkan kegiatan (mis. *Kas Utama PMR*, *Event / Lomba*, *Bakti Sosial*).
- **Catat Transaksi** — Uang masuk/keluar, nominal otomatis berformat Rupiah, catatan opsional, waktu kustom, riwayat perubahan, serta arsip/hapus dengan konfirmasi 2-klik.
- **Rekap & Laporan** — Rekap mingguan, bulanan, atau semua waktu; transaksi dengan nama sama otomatis digabung dengan rincian ke-1/ke-2 dan totalnya (tersedia toggle *Gabung* / *Satuan*); salin teks rekap, ekspor **PDF tabel** (`jspdf-autotable`), dan ekspor **CSV** (siap dibuka di Excel/Google Sheets).
- **Asisten Rekap** — Jawab cepat pertanyaan seputar saldo, daftar pembayar, pengeluaran, rekap periode, maupun total transaksi **khusus satu nama** (mis. *"Budi udah transaksi berapa?"*), lengkap dengan tombol **Bersihkan** untuk mengosongkan riwayat chat.
- **Backup & Restore JSON** — Unduh seluruh data sebagai cadangan JSON dan pulihkan kapan saja dengan opsi *Gabungkan (Merge)* atau *Ganti Semua (Replace)*.
- **Sinkronisasi Cloud (Opsional — Firebase Firestore)** — Hubungkan project Firebase sendiri agar data tersinkron real-time antar HP bendahara.

## Cara Menggunakan Backup & Restore JSON

1. Tekan ikon **Data** (tabung database) di pojok kanan atas.
2. Pilih **Unduh Backup JSON** untuk menyimpan file `keuangan-pmr-backup-YYYY-MM-DD.json`.
3. Untuk memulihkan, tekan **Restore JSON**, pilih file backup, lalu pilih:
   - **Gabungkan**: menambahkan/memperbarui data dari backup tanpa menghapus data lama.
   - **Ganti Semua**: mengganti seluruh data saat ini dengan isi backup.

## Cara Mengaktifkan Sinkronisasi Cloud (Firebase Firestore)

Secara bawaan aplikasi menyimpan data di browser masing-masing perangkat (`localStorage`). Agar data tersinkron antar HP/laptop:

1. Buka [Firebase Console](https://console.firebase.google.com/) dan buat project baru (gratis).
2. Buka menu **Build → Firestore Database → Create database**.
3. Masuk ke **Project Settings → Your apps → Web (`</>`)**, lalu salin objek `firebaseConfig`.
4. Di aplikasi **Keuangan PMR**, tekan ikon **Data** di kanan atas.
5. Isi **Kode ruang organisasi** (mis. `pmr-utama`) dan tempel `firebaseConfig` (format JSON atau snippet JS), lalu tekan **Hubungkan Cloud**.
6. Bagikan kode ruang & konfigurasi yang sama secara privat kepada bendahara lain yang perlu mengakses data.

### Contoh Firestore Security Rules

Saat memulai uji coba terbatas, sesuaikan aturan di tab **Firestore Database → Rules** sesuai kebutuhan keamanan organisasi Anda. Untuk produksi, sangat disarankan menambahkan **Firebase Authentication** (mis. login email/Google) sehingga hanya pengurus resmi yang dapat membaca/menulis:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /kas_org/{roomId}/items/{itemId} {
      // Ganti dengan pemeriksaan auth (request.auth != null) untuk penggunaan produksi
      allow read, write: if true;
    }
  }
}
```

> **Catatan keamanan:** Jangan pernah membagikan `firebaseConfig` dengan rules terbuka (`allow read, write: if true`) ke grup publik. Konfigurasi Firebase hanya disimpan di `localStorage` browser perangkat Anda dan tidak pernah ditanam di repositori ini.
