# Design

## Context

Lihat proposal.md (Why). Kondisi kode sekarang:

- "Selesai" ditentukan dengan `categories.key = 'done'` di 4 tempat SQL dan 6 tempat frontend:
  - SQL: `private.set_completed_at` (`005_triggers.sql`), `public.dashboard_stats` (`012_rename_preview_to_review.sql`), `public.get_profile` (`007_rpc.sql`, untuk `open_tasks` dan `done` pinned), `public.my_due_notifications` (`013_due_notifications.sql`).
  - Frontend: `board-overview.tsx`, `board-columns.tsx`, `board-card.tsx`, `my-tasks-task-table.tsx`, `use-projects-overview.ts` (`statusRank`), `lib/agent/notify.ts`.
- `tasks.completed_at` sudah diisi trigger saat task masuk ke Done, dan sudah dipakai oleh `lib/profile.ts` (recent completed), `completed_this_year`, serta filter `open`/`done` agent (`lib/agent/task-service.ts`).
- Hak tulis kolom `categories` diatur dengan column grant (`grant update (name, color, position)` di `004_board.sql`) ditambah RLS `categories_update_admin`.
- Board realtime sudah me-refetch seluruh board saat ada perubahan di `categories` (`use-board-realtime.ts`).

## Goals / Non-Goals

**Goals:**
- Satu sumber kebenaran: database. Di SQL, "selesai" berarti `tasks.completed_at is not null`. Di client, "selesai" berarti `category.countsAsDone`.
- Logika "kategori mana yang selesai" dan "baris Tasks by status" di frontend dijadikan helper murni yang dites. Salinan `filter(key === "done")` di `board-overview.tsx` dan `board-columns.tsx` dihapus.

**Non-Goals:**
- Tidak mengubah enum `category_key` atau arti `key` lainnya. `key = 'done'` tetap menandai kolom bawaan yang tidak bisa dihapus.
- Tidak mengubah tampilan board selain dialog kategori dan kartu "Tasks by status".

## Decisions

### 1. Kolom boolean `categories.counts_as_done`
`boolean not null default false`, di-backfill `true` untuk `key = 'done'`, ditambah `check (key is distinct from 'done' or counts_as_done)`.

- Alternatif: enum peran kategori (`normal` / `done` / `excluded`). Ditolak karena opsi "excluded" di luar cakupan. Kalau nanti dibutuhkan, boolean ini bisa dimigrasikan ke enum.
- Alternatif: menyimpan daftar kategori selesai di tabel `projects`. Ditolak karena join dan RLS-nya lebih rumit.

### 2. Kolom Done bawaan dijaga trigger `before insert or update` di `categories`
Untuk `key = 'done'`: saat INSERT, `counts_as_done` dipaksa `true`. Saat UPDATE yang mencoba mematikannya, request ditolak dengan exception `P0001` ("The Done category always counts as done"). Dengan cara ini, `private.on_project_created` tidak perlu didefinisikan ulang, dan CHECK constraint tetap jadi pengaman terakhir.

### 3. `completed_at` tetap jadi penanda selesai di SQL
- `private.set_completed_at` membaca `c.counts_as_done`. Kalau task pindah dari kategori selesai ke kategori selesai lain (contoh Done ke LogBook) dan `old.completed_at` sudah terisi, nilainya dipertahankan, supaya "completed this year" dan recent completed tidak bergeser.
- Trigger baru `after update of counts_as_done on categories` (security definer, hanya jalan kalau nilainya benar-benar berubah) menjalankan `update tasks set completed_at = case when new.counts_as_done then now() else null end where category_id = new.id`. Trigger `set_completed_at` tidak ikut jalan karena hanya terpasang pada `update of category_id`.
- RPC yang membaca status selesai ditulis ulang memakai `completed_at`:
  - `dashboard_stats`: `done = completed_at is not null`. `todo`/`progress`/`review` = per `key` di antara task yang belum selesai. `other` = `key is null` dan belum selesai. Jumlah semua kelompok tetap sama dengan `total`.
  - `get_profile`: `open_tasks` memakai `completed_at is null`, dan `done` pinned memakai `completed_at is not null`.
  - `my_due_notifications`: memakai `t.completed_at is null`. Kolom `status_key` di hasilnya tetap ada.
- Alternatif: join ke `categories.counts_as_done` di setiap RPC. Ditolak karena `completed_at` sudah ada, sudah terindeks oleh pemakaian yang ada, dan agent sudah memakainya.

### 4. Hak akses
`counts_as_done` ditambahkan ke `grant insert (...)` dan `grant update (...)` untuk `authenticated`. Policy RLS admin yang sudah ada otomatis membatasi siapa yang bisa mengubahnya. Server action `createCategoryAction` dan `updateCategoryAction` menerima parameter `countsAsDone`, dan validasinya tetap di `validations/category.ts`.

### 5. Frontend memakai helper di `lib/board-status.ts`
File baru, karena `lib/board.ts` meng-import nilai dari `@/constants/board-constant`, sehingga tidak bisa dites langsung dengan `node --test`. File baru ini hanya memakai `import type`, dan dites di `lib/board-status.test.mjs`.

- `doneCategoryIds(categories)` → `Set<string>` dari kategori `countsAsDone`. Dipakai oleh `board-overview.tsx` dan `board-columns.tsx` (sebagai `doneIds` untuk `applyBoardView`). `board-card.tsx` langsung memakai `category.countsAsDone`.
- `statusRows(categories, tasks)` → baris "Tasks by status". Semua kategori `countsAsDone` digabung menjadi satu baris yang memakai `id`, nama, dan warna kolom Done bawaan (default "Done"), diletakkan di posisi kolom Done bawaan. Kategori lain tetap satu baris per kategori sesuai urutan board.
- `BoardCategory` dan `ProjectTask.status` mendapat field `countsAsDone`, yang di-select dari `counts_as_done`. `statusRank` di `use-projects-overview.ts` memperlakukan `countsAsDone` sebagai `done`.
- `lib/agent/notify.ts` memakai `counts_as_done` untuk kategori baru dan kategori sebelumnya, jadi notifikasi hanya terkirim saat task berpindah dari belum selesai ke selesai.

### 6. UI toggle
Satu baris "Counts as Done" dengan `components/ui/switch.tsx` (sudah terpasang) di `category-dialog.tsx`, di bawah pilihan warna, dengan teks bantuan singkat. Untuk kolom Done bawaan, switch tampil menyala dan `disabled`. Callback `onSave` milik landing demo tidak berubah.

Tidak ada dependency baru.

## Risks / Trade-offs

- [Menyalakan toggle pada kategori dengan banyak task memicu banyak event realtime `tasks`] → Board sudah me-refetch penuh pada event `categories` dan event dibatch lewat `schedule()`. Jumlah task per kategori juga kecil.
- [Mematikan toggle menghapus `completed_at`, sehingga riwayat "completed this year" untuk task itu hilang] → Ini sesuai keputusan user (spec: mematikan berarti belum selesai). Menyalakan lagi akan mengisi waktu baru.
- [Client lama (tab yang belum di-refresh) masih memakai `key === "done"`] → Hanya tampilan yang berbeda sampai halaman dimuat ulang. Data tetap benar karena dihitung di database.
- [`dashboard_stats` berubah arti: kelompok status sekarang tidak menghitung task yang selesai] → Untuk project tanpa kategori selesai tambahan, hasilnya sama persis dengan sekarang.

## Migration Plan

1. `supabase migration new category_counts_as_done`, yang berisi: kolom, backfill, CHECK, trigger penjaga Done, `set_completed_at` baru, trigger toggle, grant kolom, dan 3 RPC yang didefinisikan ulang.
2. `supabase db push --remote` ke **dev**, jalankan advisor (security dan performance), lalu generate ulang `database.types.ts`.
3. Deploy frontend lewat PR seperti biasa.
4. Prod (`supabase db push --remote=<prod-ref>`) hanya atas permintaan user, setelah dev terverifikasi.

Rollback: migration baru yang mengembalikan definisi `set_completed_at`, `dashboard_stats`, `get_profile`, dan `my_due_notifications` dari migration sebelumnya, menghapus kedua trigger baru, mencabut grant, menghapus kolom, lalu `update tasks set completed_at = null` untuk task yang kategorinya bukan `key = 'done'`.
