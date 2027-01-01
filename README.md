# Dasbor Game

Satu halaman untuk memantau semua game: status, perjalanan pemain, dan dampak tiap rilis.

- Halaman: `situs/index.html` (satu file, tanpa proses build). Push ke `main` menerbitkan folder `situs/`.
- Statistik: RPC `public.or_terpadu` di Supabase Bintang Amal, migration `20261231000000_game_terpadu.sql` dan `20261231000001_game_lain_statistik.sql`, dan `20270102000000_game_balapan_statistik.sql` (folder 11). Hanya membaca, dan kuncinya sama dengan dasbor Office Rush dan Fight Club.
- Versi dan rilis: riwayat commit publik di GitHub. Commit pada hari yang sama (WIB) dihitung satu rilis. Judul "Tambah petarung X" membuat dasbor menghitung berapa pemain yang memakai X.
- Menambah game: tambahkan ke `GAME`. Isi `s` hanya bila `or_terpadu` sudah membaca statistik game itu. Game yang belum tayang: cukup `id`, `n`, dan `belum:1`.
- Aturan status ada di `status()`, batas minimal pemain di `CUKUP`.
- Game selain Office Rush dan Fight Club mengirim lewat `public.or_rekam` (skema `game_lain`), memakai blok `LACAK` di awal halaman game. Contohnya di Running PNS.
