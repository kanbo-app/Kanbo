# Proposal

## Why

Security audit run-4 menemukan dua celah confirmed (severity low) pada link agent (Connect Chat dan MCP). Sejak commit `530cbbf`, semua member boleh membuat link, tetapi dua kontrol masih ditulis untuk model lama ketika hanya admin yang bisa membuat link:

- Saat member non-admin keluar atau dihapus dari project, link chat miliknya tidak dicabut dan tetap menerima notifikasi task project lewat Telegram.
- Member non-admin bisa menebus kode miliknya dengan `chatId` yang sudah ditautkan orang lain, sehingga link milik member atau admin itu tercabut dan diganti.

## What Changes

- Link dan kode link yang belum terpakai dicabut ketika pembuatnya keluar atau dihapus dari project, apa pun role-nya (sebelumnya hanya untuk admin).
- Admin yang diturunkan menjadi member biasa tidak lagi kehilangan link-nya. Hak admin di agent tetap dicek ulang di setiap request.
- Data lama dibersihkan sekali: link aktif dan kode belum terpakai milik orang yang sudah bukan member aktif dicabut atau dihapus.
- Notifikasi Telegram hanya dikirim ke link yang pembuatnya masih member aktif project.
- Menebus kode chat untuk chat yang sudah punya link aktif milik member lain di project yang sama ditolak dengan `409 chat_already_linked`, kecuali penebus (pembuat kode) adalah admin. Mengganti link milik sendiri tetap boleh.

## Capabilities

### New Capabilities
- `agent-links`: siapa yang boleh membuat, mengganti, dan mencabut link agent (chat Telegram dan MCP) di sebuah project, serta siapa yang menerima notifikasi lewat link itu.

### Modified Capabilities
- (tidak ada; `openspec/specs/` belum berisi capability apa pun)

## Impact

- Database: migrasi baru di `supabase/migrations/` yang membuat ulang trigger `project_members_revoke_links_on_removed`, menghapus `project_members_revoke_links_on_demote`, dan mem-backfill data. Fungsi `private.revoke_links_on_admin_lost()` dipakai ulang tanpa perubahan. Tidak ada kolom baru, jadi `database.types.ts` tidak berubah.
- Kode: `src/lib/agent/link-service.ts` (`linkChat`) dan `src/lib/agent/notify.ts` (`sendNotifications`).
- API: `POST /api/agent/v1/link` bisa mengembalikan `409 chat_already_linked` dalam kasus baru. Kode yang ditebus tetap terpakai.
- Test: pgTAP baru di `supabase/tests/database/`.
- Tidak ada dependency baru.

## Out of Scope

- Lead needs_validation `invites/resend-path-uncounted-in-daily-cap` (resend undangan di luar batas harian 027).
- Catatan hardening lain dari audit: CSP, pin SHA di CI, verifikasi `telegram_username`, nama project yang di-pin di `get_profile`, kunci rate limit `x-forwarded-for`, race batas 5 link per member.
- Verifikasi `chatId` ke Telegram (bahwa penebus benar-benar anggota chat tersebut).

## Rollback Plan

- Kode: revert commit perubahan `link-service.ts` dan `notify.ts`.
- Database: migrasi rollback baru yang membuat ulang trigger lama persis seperti di `20261107040000_015_agent_tables.sql` (`when (old.is_admin)` untuk delete, dan trigger demote). Link yang sudah dicabut oleh backfill tidak dikembalikan otomatis; member yang terdampak cukup menautkan ulang chat-nya.
