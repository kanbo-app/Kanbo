# Tasks

Catatan commit: setiap task diakhiri titik commit, tapi `git commit` hanya dijalankan kalau user memintanya (aturan `CLAUDE.md`). Tanpa permintaan itu, perubahan dibiarkan uncommitted dan task tetap dicentang setelah verifikasinya lolos. Kerjakan di branch baru dari `main` terbaru, karena `main` diproteksi.

## 1. Database

- [x] 1.1 Buat migration dengan `supabase migration new category_counts_as_done` (dari root repo). Isinya: kolom `categories.counts_as_done boolean not null default false`, backfill `true` untuk `key = 'done'`, CHECK `key is distinct from 'done' or counts_as_done`, trigger `before insert or update` penjaga kolom Done (design Keputusan 2), serta `counts_as_done` ditambahkan ke `grant insert (...)` dan `grant update (...)` untuk `authenticated`. Verifikasi: file migration berisi semua bagian ini, dan SQL-nya lolos dibaca saat push di 1.4. Titik commit: digabung dengan 1.4.
- [x] 1.2 Di migration yang sama: definisikan ulang `private.set_completed_at` agar memakai `counts_as_done` dan mempertahankan `completed_at` saat pindah antar kategori selesai. Tambahkan trigger `after update of counts_as_done on categories` yang mengisi atau mengosongkan `completed_at` task di kategori itu (design Keputusan 3). Verifikasi: diuji di 1.5. Titik commit: digabung dengan 1.4.
- [x] 1.3 Di migration yang sama: definisikan ulang `public.dashboard_stats` (salin dari `012_rename_preview_to_review.sql`), `public.get_profile` (dari `007_rpc.sql`), dan `public.my_due_notifications` (dari `013_due_notifications.sql`) agar memakai `completed_at`, sesuai design Keputusan 3. Pertahankan signature, `security`, `search_path`, dan grant masing-masing. Verifikasi: `git diff` terhadap definisi lama hanya berbeda di kondisi selesai. Titik commit: digabung dengan 1.4.
- [x] 1.4 `supabase db push --remote` ke **dev** (cek baris `Target:` menunjuk `<dev-ref>`). Jalankan advisor security dan performance, lalu generate ulang `src/types/database.types.ts`. Verifikasi: push sukses, tidak ada temuan advisor baru, dan `categories.Row` punya `counts_as_done`. Titik commit: "add counts_as_done to categories".
- [ ] 1.5 Tambah pgTAP `supabase/tests/database/009_category_counts_as_done.test.sql` dengan pola `008_task_delete_own.test.sql`. Yang dites:
  - project baru → kolom Done `counts_as_done = true`;
  - mematikan Done bawaan → error;
  - menyalakan kategori custom → `completed_at` task terisi, mematikan → kosong;
  - pindah Done ke kategori selesai lain → `completed_at` tetap;
  - member non-admin tidak bisa mengubah setting;
  - `my_due_notifications` tidak mengembalikan task overdue di kategori selesai;
  - `dashboard_stats` menghitung `done` gabungan dan total kelompok sama dengan `total`.

  Verifikasi: `supabase test db --linked` (dev) lolos semua. Titik commit: "test counts_as_done in the database".

## 2. Helper dan data frontend

- [x] 2.1 Tambah `countsAsDone` ke `BoardCategory` (`src/types/board.d.ts`) dan `ProjectTask.status` (`src/types/project.d.ts`). Select `counts_as_done` di `src/hooks/use-board.ts` dan `src/hooks/use-projects-overview.ts`, lalu map ke `countsAsDone`. `statusRank` memperlakukan `countsAsDone` sebagai `done`. Verifikasi: `npx tsc --noEmit` hanya error di pemakai yang ditangani 2.3 dan 3.x. Titik commit: digabung dengan 2.3.
- [x] 2.2 Buat `src/lib/board-status.ts` (hanya `import type`) berisi `doneCategoryIds` dan `statusRows` (design Keputusan 5), dengan tes di `src/lib/board-status.test.mjs`. Kasus yang dites:
  - tanpa kategori selesai tambahan → hasil sama dengan per kategori;
  - Done + LogBook → satu baris dengan id, nama, dan warna Done bawaan, berisi jumlah gabungan, di posisi Done;
  - Done bawaan sudah diganti nama → nama baru dipakai;
  - kategori kosong tetap tampil.

  Verifikasi: `npm test` lolos. Titik commit: digabung dengan 2.3.
- [x] 2.3 Ganti semua pengecekan `key === "done"` untuk status selesai:
  - `board-columns.tsx` memakai `doneCategoryIds`;
  - `board-card.tsx` memakai `category.countsAsDone`;
  - `my-tasks-task-table.tsx` memakai `task.status.countsAsDone`;
  - `src/lib/agent/notify.ts` select dan bandingkan `counts_as_done` untuk kategori baru dan sebelumnya.

  `board-column-menu.tsx` tetap memakai `key === "done"` karena itu aturan hapus kolom. Verifikasi: `grep -rn 'key === "done"\|key !== "done"' src` hanya menyisakan `board-column-menu.tsx` dan landing demo, dan `npx tsc --noEmit` lolos. Titik commit: "treat every Counts as Done category as done".

## 3. UI

- [ ] 3.1 `board-overview.tsx`: progress ring memakai `doneCategoryIds`, dan "Tasks by status" (bar dan daftar) memakai `statusRows`. Hover dan dim tetap per baris. Verifikasi: di `next dev`, board tanpa kategori selesai tambahan tampil sama seperti sebelumnya, dan board dengan LogBook menyala menampilkan satu baris Done gabungan. Titik commit: digabung dengan 3.2.
- [ ] 3.2 `category-dialog.tsx`: tambah baris "Counts as Done" dengan `components/ui/switch.tsx` di bawah pilihan warna, beserta teks bantuan singkat (Title Case untuk label). Switch disabled dan menyala untuk `key === "done"`. Teruskan nilainya ke `createCategoryAction` dan `updateCategoryAction` (`src/actions/category-action.ts`, tambah parameter `countsAsDone`). Setelah simpan, invalidate `boardKey`, `DASHBOARD_STATS_KEY`, dan `PROJECTS_OVERVIEW_KEY`. Callback `onSave` landing demo tidak berubah. Verifikasi: menyimpan dari dialog mengubah nilai di DB dev, toast error muncul untuk non-admin, dan `npx eslint` untuk file yang berubah lolos. Titik commit: "add Counts as Done setting to categories".

## 4. Verifikasi integrasi

- [ ] 4.1 Di Chrome (`next dev`, DB dev), jalankan skenario spec `category-completion` dengan project berkolom "LogBook":
  - semua task di Done → 100%;
  - pindah 4 task ke LogBook (mati) → progress turun;
  - nyalakan Counts as Done di LogBook → progress kembali 100%, satu baris Done di Tasks by status, task overdue di LogBook hilang dari lonceng dan filter Overdue, angka Dashboard, Projects, My Tasks, dan profil konsisten;
  - matikan lagi → semuanya kembali.

  Verifikasi: semua skenario sesuai. Titik commit: tidak ada, kecuali ada perbaikan.
- [ ] 4.2 Jalankan `npx tsc --noEmit`, `npx eslint .`, dan `npm test` di root repo. `next build` dijalankan di worktree bersih atau oleh CI, bukan saat `next dev` jalan. Verifikasi: semuanya lolos dan dilaporkan. Titik commit: commit akhir change ini jika user memintanya.

## Workflow follow-up

- Update task Kanbo "tambah setting untuk kategori": pindah ke In Progress saat mulai, rapikan deskripsi sesuai keputusan (`notification: false`), lalu pindah ke Done setelah semua task di atas selesai.
- Push migration ke prod hanya atas permintaan user.
- Archive change setelah review selesai.
