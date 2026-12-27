# Design

## Context

Lihat proposal.md (Why) dan `specs/agent-links/spec.md` untuk perilaku yang diharapkan. Kondisi source saat ini:

- `supabase/migrations/20261107040000_015_agent_tables.sql` membuat dua trigger pada `project_members` yang menjalankan `private.revoke_links_on_admin_lost()`. Trigger `project_members_revoke_links_on_removed` (after delete) punya syarat `when (old.is_admin)`. Trigger `project_members_revoke_links_on_demote` (after update of is_admin) jalan saat admin diturunkan.
- `supabase/migrations/20261108060000_021_agent_link_kinds.sql` sudah menulis ulang fungsi itu supaya mencabut berdasarkan `linked_by` dan menghapus kode belum terpakai berdasarkan `created_by`. Fungsi itu juga sudah aman untuk baris undangan pending (`old.user_id is null`).
- `src/lib/agent/http.ts` (`authenticate`) sudah mengecek ulang keanggotaan aktif dan `is_admin` di setiap request API/MCP. Jadi token mantan member sudah ditolak; yang bocor hanya jalur notifikasi.
- `src/lib/agent/notify.ts` (`sendNotifications`) memilih link hanya berdasarkan `project_id`, `kind = 'chat'`, flag notifikasi, dan `revoked_at is null`.
- `src/lib/agent/link-service.ts` (`linkChat`) mengonsumsi kode secara atomik, mengecek pembuat kode masih member, lalu mencabut semua link aktif dengan `chat_id` yang sama di project itu sebelum insert link baru. Error `409 chat_already_linked` sudah ada di file itu untuk kasus unique violation.
- Agent tables tidak punya policy RLS untuk client; semua akses lewat service role.

## Goals / Non-Goals

**Goals:**
- Pencabutan link mengikuti keanggotaan, bukan role, di level database supaya semua jalur (UI, API, keluar sendiri) tercakup.
- Jalur notifikasi tetap aman walaupun ada link yang terlewat dicabut.
- Aturan "member hanya mengelola link sendiri, admin mengelola semua" berlaku juga di jalur tebus kode.

**Non-Goals:**
- Mengubah alur pembuatan kode, batas 5 link per member, atau UI Connect Chat.
- Memverifikasi kepemilikan `chatId` ke Telegram.

## Decisions

1. **Pakai ulang fungsi trigger yang ada, hanya ubah trigger-nya.** Migrasi baru men-drop dan membuat ulang `project_members_revoke_links_on_removed` tanpa `when (old.is_admin)`. Fungsi `private.revoke_links_on_admin_lost()` tidak diubah, jadi grant dan `search_path` tetap. Alternatif: menulis fungsi baru bernama lebih umum. Ditolak karena menambah objek tanpa mengubah perilaku; nama fungsi lama cukup dijelaskan dengan satu komentar singkat.

2. **Hapus trigger demote.** Member sekarang boleh punya link, jadi mencabut link saat demote tidak lagi melindungi apa pun. Hak admin lewat agent sudah mengikuti role terbaru karena `authenticate()` membaca ulang `is_admin` setiap request. Alternatif: pertahankan trigger demote. Ditolak atas keputusan user; perilakunya membingungkan (admin yang diturunkan kehilangan link, member biasa tidak).

3. **Backfill di migrasi yang sama.** `update agent_links set revoked_at = now()` untuk link aktif yang `(project_id, linked_by)` tidak punya baris `project_members` berstatus `active`, lalu `delete from agent_link_codes` yang belum terpakai dengan syarat yang sama pada `created_by`. Idempoten, jadi aman dijalankan di dev lalu prod.

4. **Filter notifikasi di aplikasi dengan query kedua.** Setelah query link, ambil `linked_by` juga, lalu satu query `project_members` (`project_id`, `user_id in (...)`, `status = 'active'`) dan buang link yang pembuatnya tidak ada di hasil. Alternatif: embed PostgREST lewat relasi. Ditolak karena tidak ada foreign key langsung dari `agent_links (project_id, linked_by)` ke `project_members`, jadi embed tidak bisa dipakai tanpa menambah view.

5. **Cek kepemilikan di `linkChat` sebelum mencabut.** Query link yang ada menambah `linked_by`. Query `stillMember` menambah `is_admin`. Kalau ada link di project yang sama dengan `linked_by` berbeda dari pembuat kode dan pembuat kode bukan admin, kembalikan `failure(409, "chat_already_linked", ...)` dengan pesan yang menyebut chat sudah dihubungkan member lain dan harus dicabut dulu. Pemeriksaan ini dilakukan sebelum update apa pun.

6. **Kode tetap terpakai saat ditolak.** Kode dikonsumsi lebih dulu karena dari situlah project dan pembuatnya diketahui. Mengembalikan `used_at` ke null membuka kembali kode yang sudah terlihat di chat, jadi tidak dilakukan. Pengguna cukup membuat kode baru.

## Risks / Trade-offs

- [Backfill mencabut link yang sebenarnya masih diharapkan] → Hanya link yang pembuatnya sudah bukan member aktif; link seperti itu sudah ditolak di API, jadi yang hilang hanya notifikasi ke orang yang tidak berhak.
- [Member yang diundang ulang setelah keluar tidak mendapat link lamanya kembali] → Disengaja; ia membuat link baru.
- [Query tambahan di setiap notifikasi] → Satu query kecil per event, hanya saat ada link yang cocok.
- [Ada race antara cek kepemilikan dan insert di `linkChat`] → Indeks unik `(channel, chat_id, project_id)` untuk link aktif tetap menolak insert ganda dengan 409 yang sudah ditangani.
- [Migrasi diterapkan di dev tapi belum di prod] → Ikuti alur dev dulu, prod hanya atas permintaan user.

## Migration Plan

1. Buat migrasi dengan `supabase migration new revoke_links_on_member_removed`.
2. Terapkan ke dev dengan `supabase db push --remote`, cek baris `Target:`, jalankan advisor.
3. Deploy kode `link-service.ts` dan `notify.ts`.
4. Prod hanya lewat `supabase db push --remote=<prod-ref>` setelah dev berjalan baik dan atas permintaan user.
5. Rollback: migrasi baru yang membuat ulang dua trigger lama persis seperti di migrasi 015, lalu revert kode. Link yang sudah dicabut backfill tidak dikembalikan.
