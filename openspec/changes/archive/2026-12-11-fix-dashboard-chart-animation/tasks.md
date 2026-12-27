# Tasks

Catatan commit: setiap task diakhiri titik commit, tapi `git commit` hanya dijalankan kalau user memintanya (aturan `kanbo-app/CLAUDE.md`). Tanpa permintaan itu, perubahan dibiarkan uncommitted dan task tetap dicentang setelah verifikasinya lolos.

## 1. Hook dan pemakaiannya

- [x] 1.1 Ubah `kanbo-app/src/hooks/use-play-once.ts` sesuai Keputusan 1 di design.md: `played` dipasang lewat `setTimeout` di cleanup `useEffect`, hanya jika ref `mounted` masih `false` saat timeout jalan. Hook hanya mengembalikan `active` dan `markPlayed` dihapus. Perbarui komentar hook seperlunya, tanpa komentar yang menjelaskan perubahan. Verifikasi: `npx tsc --noEmit` menunjukkan error di tiga pemakai lama (ditangani 1.2), dan `npx eslint src/hooks/use-play-once.ts` lolos. Titik commit: digabung dengan 1.2.
- [x] 1.2 Sesuaikan pemakai: `kanbo-app/src/components/common/progress-ring-2.tsx` dan `kanbo-app/src/components/common/peak-line-chart.tsx` hanya memakai `isAnimationActive={active}` (hapus `onAnimationEnd`). `kanbo-app/src/app/(dashboard)/dashboard/_components/dashboard-content.tsx` menghapus `onAnimationComplete`. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk keempat file lolos. Titik commit: "dashboard charts animate in full after a refresh".

## 2. Verifikasi

- [x] 2.1 Di Chrome (`next dev`), cek skenario di spec `dashboard-chart-animation`:
  - setelah refresh `/dashboard`, ambil sampel panjang busur ring setiap frame: panjangnya naik bertahap sampai nilai akhir, tanpa loncat;
  - garis Completed tasks tergambar sampai selesai;
  - stagger kartu tetap mulus;
  - pindah ke My Tasks lalu kembali: ring, grafik, dan kartu langsung di keadaan akhir;
  - pindah halaman saat animasi berjalan lalu kembali: tidak diulang.

  Verifikasi: semua skenario sesuai pengamatan dan sampel. Titik commit: tidak ada, kecuali ada perbaikan.
- [x] 2.2 Jalankan `npx tsc --noEmit`, `npx eslint .`, dan `npm test` di `kanbo-app/`. `next build` dijalankan user atau CI, bukan saat `next dev` jalan. Verifikasi: semuanya lolos dan dilaporkan. Titik commit: commit akhir change ini jika user memintanya.

## Workflow follow-up

- Buat task Kanbo (assignee Rafi Novandi, priority low, `notification: false`) sesuai `CLAUDE.md` di root repo.
- Archive change setelah review selesai.
