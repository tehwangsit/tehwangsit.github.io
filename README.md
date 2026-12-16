# Kasir Teh Wangsit

Aplikasi HP pencatat penjualan es teh (PWA).

Alamat: https://tehwangsit.github.io

- **Pegawai**: masuk PIN 6 angka → ketuk TUNAI/QRIS per menu → tercatat. Tetap jalan saat sinyal hilang (tersimpan di HP, terkirim otomatis saat online). Hanya bisa membatalkan transaksi hari ini miliknya.
- **Owner**: masuk email + password → laporan live, salin laporan WA, atur menu/harga, akun & PIN pegawai.

Backend: Supabase (`supabase/schema.sql`). Kunci yang tertulis di `index.html` adalah *publishable key* — aman untuk publik; semua akses dijaga Row Level Security dan fungsi PIN.

Menambah email owner (SQL editor Supabase):
```sql
insert into public.owner_emails(email) values ('email@contoh.com');
```
