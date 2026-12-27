# Proposal

## Why

Sekarang sebuah task hanya dianggap selesai kalau berada di kolom bawaan Done (`categories.key = 'done'`). Ini tidak cocok untuk alur seperti project Seeds. Di sana, task yang sudah Done dipindah ke kolom **LogBook** sebagai tanda sudah masuk laporan. Begitu dipindah, progress project turun dari 100% dan task yang lewat due date muncul lagi di notifikasi overdue, padahal pekerjaannya sudah selesai.

## What Changes

- Setiap kategori punya setting baru **Counts as Done**. Task di kategori dengan setting ini dianggap selesai, sama seperti task di kolom Done.
- Kolom Done bawaan selalu Counts as Done (tidak bisa dimatikan) dan tetap tidak bisa dihapus.
- Setting diatur di dialog Add/Edit Category, hanya oleh admin project (sama seperti mengubah nama dan warna).
- Saat setting dinyalakan untuk kategori yang sudah berisi task, semua task di situ langsung tercatat selesai (`completed_at` diisi waktu sekarang). Saat dimatikan, `completed_at` dikosongkan.
- Semua tempat yang menghitung "selesai" mengikuti setting ini: progress ring dan "Tasks by status" di board, filter overdue di board, tampilan selesai di kartu, My Tasks, Projects, statistik Dashboard, statistik dan pinned project di profil, notifikasi overdue (lonceng), notifikasi agent saat task selesai, dan filter `open`/`done` agent.
- Di "Tasks by status", semua kategori Counts as Done digabung menjadi satu baris **Done**.

## Di Luar Cakupan

- Opsi "tidak dihitung di progress" (kategori yang dikeluarkan dari total). Bisa ditambah di change terpisah kalau nanti dibutuhkan.
- Mengubah urutan kolom, warna, atau cara menambah dan menghapus kategori.
- Pengaturan per user. Setting berlaku untuk seluruh project.
- Mengubah kolom bawaan lain (To Do, In Progress, Review).

## Capabilities

### New Capabilities

- `category-completion`: kategori mana yang dianggap selesai, bagaimana setting Counts as Done diatur dan memengaruhi `completed_at`, serta bagaimana progress, statistik, dan notifikasi overdue menghitung task selesai.

### Modified Capabilities

(tidak ada)

## Impact

- Database: kolom baru `categories.counts_as_done`, trigger `completed_at` diganti, trigger baru saat setting berubah, dan RPC `dashboard_stats`, `get_profile`, `my_due_notifications` didefinisikan ulang. Semuanya lewat migration baru. Types di `database.types.ts` di-generate ulang.
- Frontend: `category-dialog.tsx`, `category-action.ts`, validasi kategori, `board-overview.tsx`, `board-columns.tsx`, `board-card.tsx`, `use-board.ts`, `use-projects-overview.ts`, `my-tasks-task-table.tsx`, dan helper baru di `lib/board.ts`.
- Agent: `lib/agent/notify.ts`.
- Tidak ada dependency baru. Toggle memakai `components/ui/switch.tsx` yang sudah terpasang.

## Rollback

- Kode: revert commit change ini.
- Database: migration rollback mengembalikan `set_completed_at` dan ketiga RPC ke definisi sebelumnya, menghapus trigger baru, lalu menghapus kolom `counts_as_done`. Setelah itu, `completed_at` untuk task di kolom non-Done dikosongkan supaya kembali konsisten dengan aturan lama.
- Rollback dijalankan di dev dulu. Prod hanya atas permintaan user.
