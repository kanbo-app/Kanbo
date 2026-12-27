# Tasks

Catatan commit: setiap task diakhiri titik commit, tapi `git commit` hanya dijalankan kalau user memintanya (aturan `CLAUDE.md`). Tanpa permintaan itu, perubahan dibiarkan uncommitted dan task tetap dicentang setelah verifikasinya lolos.

## 1. Tanda navigasi sidebar

- [x] 1.1 Tambahkan konstanta `SIDEBAR_TRANSITION_TYPE = "sidebar"` di `src/constants/sidebar-constant.ts`, lalu pasang `transitionTypes={[SIDEBAR_TRANSITION_TYPE]}` di `<Link>` menu sidebar pada `src/components/common/app-sidebar.tsx`. Hanya `Link` menu yang diubah, bukan switcher project. Verifikasi: `npx tsc --noEmit` dan `npx eslint src/constants/sidebar-constant.ts src/components/common/app-sidebar.tsx` lolos. Titik commit: "sidebar links carry a transition type".

## 2. Fade sekali per halaman

- [x] 2.1 Tambahkan kelas `::view-transition-new(.page-enter-first)` di `src/app/globals.css`, memakai ulang `kb-page-fade` dan `kb-page-rise` tanpa jeda 120ms, lalu masukkan ke blok `prefers-reduced-motion` yang sudah ada. Verifikasi: kelas dan entri reduced-motion ada di samping `.page-enter`, dan tidak ada keyframes baru. Titik commit: "page-enter-first class".
- [x] 2.2 Ubah `src/components/common/page-transition.tsx`: tambahkan state `shown` (`useState(false)`) yang di-set `true` lewat ref callback di `<div>` pembungkus, lalu pakai peta `enter={{ [SIDEBAR_TRANSITION_TYPE]: shown ? "none" : "page-enter-first", default: "page-enter" }}` dan `exit={{ [SIDEBAR_TRANSITION_TYPE]: "none", default: "page-exit" }}`. Jika `animate` false, keduanya tetap `"none"`. Komentar di atas komponen diperbarui seperlunya, tanpa komentar yang menjelaskan perubahan. Verifikasi: `npx tsc --noEmit` dan `npx eslint src/components/common/page-transition.tsx` lolos, tanpa `eslint-disable`. Titik commit: "fade pages once per instance on sidebar navigation".
- [x] 2.3 Pindahkan `PageTransition` dan `PageHeader` dari `src/app/(dashboard)/projects/[id]/_components/board-gate.tsx` ke `src/app/(dashboard)/projects/[id]/page.tsx`, membungkus `<Suspense fallback={null}><BoardGate /></Suspense>`. `BoardGate` tetap memeriksa akses lalu merender `Board` di dalam `div` kontennya. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk dua file itu lolos. Board yang sudah tersimpan tidak fade lagi saat dibuka dari sidebar, dan project milik orang lain tetap menampilkan halaman 403 di browser. Jika Board masih fade, berhenti dan laporkan (lihat Risks di design.md). Titik commit: "board page transition outside suspense".

## 3. Animasi komponen Dashboard sekali per halaman

- [x] 3.1 Buat `src/hooks/use-play-once.ts`: `useState(false)` yang mengembalikan apakah animasi masih boleh main dan fungsi `markPlayed`. Tanpa `useEffect`. Cari dulu hook serupa di `src/hooks/` sebelum membuatnya. Satu komentar singkat di atas hook. Verifikasi: `npx tsc --noEmit` dan `npx eslint src/hooks/use-play-once.ts` lolos. Titik commit: "usePlayOnce hook".
- [x] 3.2 Pakai hook di `src/components/common/progress-ring-2.tsx` (pada `<Pie>` data, bukan track) dan `src/components/common/peak-line-chart.tsx` (pada `<Line>`): `isAnimationActive={active}` dan `onAnimationEnd={markPlayed}`. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk dua file itu lolos. Titik commit: "chart animations play once".
- [x] 3.3 Pakai hook di `src/app/(dashboard)/dashboard/_components/dashboard-content.tsx`: `initial={active ? "hidden" : false}` dan `onAnimationComplete={markPlayed}` pada `motion.div` induk stagger. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk file itu lolos. Titik commit: "dashboard stagger plays once".
- [x] 3.4 Ubah `src/app/(dashboard)/dashboard/_components/dashboard-greeting.tsx` menjadi client component yang membaca `useAuthStore`:
  - render `DashboardGreetingSkeleton` saat `profile.id` kosong;
  - selain itu render "Hello, {getFirstName(name)}", `formatLongDate(new Date(), timezone)`, dan `children`.

  Lalu hapus `<Suspense>` sapaan di `dashboard.tsx`. Pakai ulang skeleton dan helper yang sudah ada, tanpa membuat komponen baru. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk dua file itu lolos. Titik commit: "dashboard greeting reads the auth store".

## 4. Verifikasi perilaku di browser

- [ ] 4.1 Dengan `next dev` milik user, cek skenario fade sekali di spec `page-transitions`:
  - kunjungan pertama dari sidebar memutar fade;
  - Dashboard, My Tasks, dan Board yang masih tersimpan langsung tampil tanpa fade;
  - setelah membuka lebih dari 3 route, halaman yang terbuang fade lagi;
  - setelah reload, halaman fade lagi;
  - pindah menu sidebar tidak memutar fade-out halaman lama.

  Verifikasi: semua skenario sesuai saat diamati di browser. Titik commit: tidak ada, kecuali ada perbaikan.
- [ ] 4.2 Cek skenario animasi komponen Dashboard di spec:
  - kunjungan pertama menganimasikan circular progress, grafik Completed tasks, dan stagger kartu sampai selesai, tanpa terpotong;
  - kembali ke Dashboard yang tersimpan, lewat sidebar maupun tombol back, menampilkan ketiganya tanpa animasi;
  - Dashboard yang terbuang atau setelah reload beranimasi lagi;
  - sapaan "Hello, {nama}" langsung tampil tanpa skeleton saat Dashboard dibuka lagi, skeleton hanya muncul saat app pertama dimuat, dan nama baru tampil setelah profil diedit.

  Jika stagger masih main ulang, terapkan mitigasi di design.md (render `div` biasa setelah animasinya pernah main). Verifikasi: semua skenario sesuai saat diamati di browser. Titik commit: tidak ada, kecuali ada perbaikan.
- [ ] 4.3 Cek risiko di design.md: tidak ada crossfade root yang terlihat dan tidak ada kedip saat kunjungan ulang. Jika ada, matikan animasi pseudo-element `root` di `globals.css`, lalu ulangi 4.1. Verifikasi: kunjungan ulang dari sidebar tampil tanpa transisi apa pun yang terlihat. Titik commit: "disable root view transition crossfade" (hanya jika diperlukan).
- [ ] 4.4 Cek navigasi non-sidebar dan kondisi tanpa animasi:
  - kartu project di Dashboard dan tombol back browser tetap fade-out lalu fade masuk;
  - reduced motion (diemulasikan lewat DevTools) dan sidebar mobile terbuka tidak menampilkan animasi.

  Verifikasi: semua skenario sesuai spec saat diamati di browser. Titik commit: tidak ada, kecuali ada perbaikan.

## 5. Pengecekan akhir

- [ ] 5.1 Jalankan `npx tsc --noEmit` dan `npx eslint .` di root repo, lalu jalankan `npx next build` di worktree bersih (bukan di folder yang sedang menjalankan `next dev`). Verifikasi: ketiganya lolos dan hasilnya dilaporkan ke user. Titik commit: commit akhir change ini jika user memintanya.

## Workflow follow-up

- Perbarui task Kanbo terkait (assignee Rafi Novandi, `notification: false`) sesuai `CLAUDE.md` di folder induk workspace, jika task-nya dibuat.
- Archive change setelah review selesai, lalu sync spec `page-transitions` ke `openspec/specs/`.
