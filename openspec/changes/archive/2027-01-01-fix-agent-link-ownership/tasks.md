# Tasks

Semua path relatif ke root repo. Commit di akhir tiap grup hanya dilakukan kalau user memintanya, tanpa atribusi AI.

## 1. Migrasi: cabut link saat member keluar, apa pun role-nya

- [x] 1.1 Buat migrasi dengan `supabase migration new revoke_links_on_member_removed`. Isinya: drop dan buat ulang trigger `project_members_revoke_links_on_removed` tanpa `when (old.is_admin)` (fungsi `private.revoke_links_on_admin_lost()` dipakai ulang), lalu drop trigger `project_members_revoke_links_on_demote`. Verifikasi: file migrasi ada dan SQL-nya hanya menyentuh dua trigger itu.
- [x] 1.2 Tambahkan backfill di migrasi yang sama: cabut `agent_links` aktif yang pembuatnya bukan member aktif project, dan hapus `agent_link_codes` belum terpakai yang pembuatnya bukan member aktif. Verifikasi: menjalankan migrasi dua kali tidak mengubah apa pun pada kali kedua (idempoten).
- [x] 1.3 Tambahkan `supabase/tests/database/010_agent_link_member_removal.test.sql` (pola fixture sama dengan `005_agent_link_kinds.test.sql`): member non-admin dihapus → link `revoked_at` terisi dan kode belum terpakai hilang; member non-admin keluar sendiri → link dicabut; link yang sama di project lain tetap aktif; admin di-demote → link tetap aktif. Verifikasi: `supabase test db` lolos untuk 005 dan 010 (kalau Docker tidak tersedia, laporkan tidak dijalankan).
- [x] 1.4 Terapkan ke dev dengan `supabase db push --remote` (cek baris `Target:` menunjuk dev) dan jalankan advisor. Verifikasi: advisor tidak menampilkan peringatan baru, dan trigger demote tidak ada lagi di dev.
- [x] 1.5 Commit grup 1 (hanya atas permintaan user).

## 2. Notifikasi hanya ke link milik member aktif

- [x] 2.1 Di `src/lib/agent/notify.ts` (`sendNotifications`), tambahkan `linked_by` ke select link, ambil `project_members` aktif untuk `linked_by` tersebut di project yang sama, dan buang link yang pembuatnya tidak aktif sebelum mengirim. Verifikasi: `npx tsc --noEmit` dan `npx eslint .` lolos.
- [x] 2.2 Uji manual di dev: buat link chat milik member dummy, ubah status member itu menjadi tidak aktif lewat SQL di dev tanpa mencabut link, lalu buat task di project itu. Verifikasi: `notification_log` tidak mencatat pengiriman ke link itu, sedangkan link milik member aktif tetap menerima.
- [x] 2.3 Commit grup 2 (hanya atas permintaan user).

## 3. Tebus kode tidak menimpa link member lain

- [x] 3.1 Di `src/lib/agent/link-service.ts` (`linkChat`): tambahkan `is_admin` ke query `stillMember` dan `linked_by` ke query link yang ada. Sebelum mencabut apa pun, kalau ada link di project yang sama milik orang lain dan pembuat kode bukan admin, kembalikan `failure(409, "chat_already_linked", ...)` dengan pesan bahwa chat sudah dihubungkan member lain dan harus dicabut dulu. Link milik sendiri tetap boleh diganti. Verifikasi: `npx tsc --noEmit` dan `npx eslint .` lolos.
- [x] 3.2 Sesuaikan komentar di `src/hooks/use-agent-links.ts` yang masih menyebut "admins only" karena semua member sekarang bisa melihat link miliknya. Verifikasi: komentar sesuai dengan perilaku `listAgentLinksAction`.
- [x] 3.3 Uji manual di dev dengan dua akun dummy dan satu chat Telegram uji: member B menebus kode dengan `chatId` milik member A → 409 `chat_already_linked`, link A tetap aktif, kode B tidak bisa dipakai lagi; admin menebus kode dengan `chatId` yang sama → berhasil dan link A dicabut; B menautkan ulang chat miliknya sendiri → berhasil. Verifikasi: hasil tiap langkah sesuai scenario di `specs/agent-links/spec.md`.
- [x] 3.4 Commit grup 3 (hanya atas permintaan user).

## 4. Pemeriksaan akhir

- [x] 4.1 Jalankan `npx tsc --noEmit`, `npx eslint .`, `npm test`, dan `npx next build` di worktree bersih (bukan folder yang dev server-nya sedang jalan). Verifikasi: semuanya lolos dan hasilnya dilaporkan.
- [x] 4.2 Jalankan `openspec validate fix-agent-link-ownership --strict`. Verifikasi: tidak ada error atau warning.
- [x] 4.3 Update task Kanbo terkait (`notification: false`, assign Rafi Novandi, priority medium) dengan ringkasan perubahan. Verifikasi: task tampil di Kanbo dengan deskripsi terbaru.

## Workflow follow-up

- Terapkan migrasi ke prod hanya kalau user memintanya, setelah dev berjalan baik.
- Archive change setelah review selesai, lalu cek `openspec/specs/agent-links/spec.md` terbentuk.
- Tandai temuan `agent-link/removed-nonadmin-member-chat-link-still-notified` dan `agent-link/redeem-replaces-other-members-chat-link` sebagai sudah diperbaiki di audit berikutnya.
