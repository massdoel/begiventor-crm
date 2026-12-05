<p align="center">
  <img src="logo.png" alt="Begiventor" width="320">
</p>

<h1 align="center">Begiventor BD Pipeline</h1>

Aplikasi web untuk tim marketing Begiventor mencatat klien (lead) dan memantau follow-up bersama-sama. Setiap anggota tim masuk dengan akunnya sendiri, dan semua data tersimpan di satu database yang sama.

## Fitur

- Login dan pendaftaran akun tim, dengan persetujuan admin sebelum akun bisa melihat data
- Catat klien: nama bisnis, Instagram, WhatsApp, kategori, kota, status, pemilik, info klien
- 7 status pipeline: Lead baru, Sudah dihubungi, Menunggu balasan, Follow-up, Meeting, Deal, Tidak lanjut
- Riwayat follow-up per klien, tercatat atas nama anggota dan waktunya
- Tanggal follow-up berikutnya, dengan penanda untuk yang terlambat dan yang jatuh hari ini
- Pencarian, filter (kategori, kota, status, pemilik), dan filter "Yang aku pegang saja"
- Tombol cepat: buka WhatsApp, salin Instagram
- Unduh dan impor CSV
- Tema terang dan gelap
- Menu **Anggota** khusus admin untuk menyetujui atau mencabut akses

## Teknologi

| Bagian | Yang dipakai |
| --- | --- |
| Tampilan | Satu file `index.html` (HTML, CSS, dan JavaScript tanpa framework) |
| Database dan login | [Supabase](https://supabase.com) (PostgreSQL, Auth, Row Level Security) |
| Hosting | [Vercel](https://vercel.com), otomatis deploy dari GitHub |

## Struktur repository

```
begiventor-crm/
├── index.html   # seluruh aplikasi, termasuk logo
├── logo.png     # logo untuk README
└── README.md
```

## Cara pasang dari awal

### 1. Siapkan Supabase

1. Buat project di [supabase.com](https://supabase.com). Pilih region **Southeast Asia (Singapore)**.
2. Buka **SQL Editor → New query**, tempel skrip di bawah, lalu klik **Run**. Skrip ini aman dijalankan berulang.

```sql
-- Tabel klien
create table if not exists leads (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  ig text, wa text, cat text, city text,
  status text default 'Lead baru',
  owner text, info text, next date,
  logs jsonb default '[]',
  created_at timestamptz default now()
);
alter table leads enable row level security;

-- Tabel anggota tim
create table if not exists members (
  user_id uuid primary key references auth.users(id) on delete cascade,
  email text, name text,
  role text default 'member',
  approved boolean default false,
  created_at timestamptz default now()
);
alter table members enable row level security;

-- Fungsi pengecekan hak akses
create or replace function is_approved() returns boolean
language sql security definer set search_path = public stable as $$
  select exists(select 1 from members where user_id = auth.uid() and approved)
$$;

create or replace function is_admin() returns boolean
language sql security definer set search_path = public stable as $$
  select exists(select 1 from members
    where user_id = auth.uid() and approved and role = 'admin')
$$;

-- Setiap akun baru otomatis masuk ke daftar anggota (belum disetujui)
create or replace function handle_new_user() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  insert into members(user_id, email, name)
  values (new.id, new.email,
    coalesce(new.raw_user_meta_data->>'name', split_part(new.email,'@',1)));
  return new;
end $$;

drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function handle_new_user();

-- Aturan akses tabel members
drop policy if exists "baca diri sendiri atau admin" on members;
drop policy if exists "admin ubah anggota" on members;
drop policy if exists "admin hapus anggota" on members;
create policy "baca diri sendiri atau admin" on members
  for select to authenticated using (user_id = auth.uid() or is_admin());
create policy "admin ubah anggota" on members
  for update to authenticated using (is_admin()) with check (is_admin());
create policy "admin hapus anggota" on members
  for delete to authenticated using (is_admin());

-- Aturan akses tabel leads: hanya anggota yang sudah disetujui
drop policy if exists "anggota disetujui baca" on leads;
drop policy if exists "anggota disetujui tulis" on leads;
create policy "anggota disetujui baca" on leads
  for select to authenticated using (is_approved());
create policy "anggota disetujui tulis" on leads
  for all to authenticated using (is_approved()) with check (is_approved());

-- Izin dasar untuk akun yang sudah login
grant usage on schema public to anon, authenticated;
grant select, insert, update, delete on public.leads to authenticated;
grant select, update, delete on public.members to authenticated;
grant execute on function public.is_approved() to authenticated;
grant execute on function public.is_admin() to authenticated;
```

3. Buka **Authentication → Sign In / Providers → Email**:
   - Biarkan **Allow new users to sign up** menyala.
   - Matikan **Confirm email**, supaya pendaftaran tidak tersendat oleh batas pengiriman email.
4. Buka tombol **Connect** (atau **Project Settings → API Keys**), lalu salin **Project URL** dan **anon / publishable key**.

> Hanya pakai key **anon / publishable**. Jangan pernah memasukkan **service_role key** atau password database ke kode.

### 2. Isi konfigurasi di `index.html`

Cari dua baris ini di bagian atas script, lalu ganti dengan nilai dari project Supabase kamu:

```js
const SUPABASE_URL='https://xxxxxxxx.supabase.co';
const SUPABASE_KEY='isi-publishable-key-di-sini';
```

### 3. Deploy ke Vercel

1. Unggah `index.html` dan `README.md` ke repository GitHub ini.
2. Di [vercel.com](https://vercel.com), pilih **Add New → Project**, impor repository ini, biarkan semua pengaturan default, lalu klik **Deploy**.
3. Setiap kali `index.html` diubah di GitHub, Vercel memperbarui situsnya otomatis dalam sekitar satu menit.

### 4. Jadikan akun pertama sebagai admin

1. Buka situs, klik **Belum punya akun? Daftar**, lalu daftar dengan emailmu.
2. Di Supabase **SQL Editor**, jalankan ini dengan emailmu:

```sql
update members set approved = true, role = 'admin'
where email = 'emailkamu@contoh.com';
```

3. Muat ulang situs (Ctrl+F5) dan klik **Cek lagi**. Tombol **Anggota** akan muncul di header.

## Cara pakai tim

1. Kirim alamat situs ke anggota tim.
2. Mereka mendaftar sendiri dan melihat layar "Menunggu persetujuan".
3. Admin membuka **Anggota** lalu klik **Setujui**.
4. Untuk mencabut akses, klik **Cabut akses** di menu yang sama.

Data diperbarui otomatis tiap 30 detik, dan langsung setelah seseorang menyimpan perubahan.

## Keamanan

- Akses data dijaga di database lewat Row Level Security, bukan hanya di tampilan. Akun yang belum disetujui admin tidak bisa membaca atau mengubah data klien.
- Key yang ada di `index.html` adalah key publik (anon/publishable) yang memang dirancang terlihat di browser.
- Disarankan repository dibuat **Private** karena berisi alamat project Supabase.
- Jangan menyimpan data yang sangat sensitif di aplikasi ini.

## Cadangan data

Klik **Unduh CSV** di aplikasi secara berkala. File CSV bisa dipulihkan lewat tombol **Impor CSV**. Supabase paket gratis tidak menyediakan backup otomatis.

## Pemecahan masalah

| Gejala | Penyebab dan solusi |
| --- | --- |
| "Belum tersambung" | `SUPABASE_KEY` belum diisi atau file belum diunggah ulang. Muat ulang dengan Ctrl+F5. |
| Layar "Menunggu persetujuan" padahal sudah admin | Cek tabel `members` di Supabase: `approved` harus `true`. Lalu **Keluar** dan masuk lagi. |
| Error 403 di Console | Jalankan bagian `grant` dari skrip SQL di atas. |
| Gagal daftar atau minta konfirmasi email | Matikan **Confirm email** di pengaturan Auth Supabase. |
| Situs masih versi lama | Cek **Deployments** di Vercel sampai berstatus Ready, lalu Ctrl+F5. |

## Batasan yang diketahui

- Jika dua orang menyimpan perubahan pada klien yang sama di detik yang hampir bersamaan, catatan follow-up salah satunya bisa tertimpa.
- Data diperbarui tiap 30 detik, bukan seketika.
- Pemilik klien adalah teks nama, bukan relasi ke akun. Jika nama anggota diubah, data lama tidak ikut berubah.
