# Proposal

## Why

Saat ini setiap klik menu di sidebar (Dashboard, Board, My Tasks) selalu memutar fade halaman dari `PageTransition`. Di Dashboard, circular progress, grafik Completed tasks, dan stagger kartu juga ikut main ulang, dan sapaan nama menampilkan skeleton lagi. Ini terjadi walaupun halamannya masih tersimpan di memori: sejak `cacheComponents` aktif, Next menyimpan halaman dengan `<Activity>`. Akibatnya, pindah menu terasa lambat dan berulang, padahal halamannya sudah siap ditampilkan.

## What Changes

- Untuk navigasi lewat menu sidebar, fade masuk hanya diputar oleh halaman yang **baru dibuat**: kunjungan pertama, atau setelah halaman tidak disimpan Next lagi (terbuang karena lebih dari 3 route, reload, atau login ulang).
- Halaman yang masih tersimpan, termasuk Board, langsung tampil tanpa fade saat dibuka lagi dari sidebar.
- Navigasi sidebar tidak lagi memutar fade-out halaman yang ditinggalkan, karena halaman itu tidak tahu apakah tujuannya baru atau lama.
- Fade masuk untuk navigasi sidebar tidak lagi menunggu jeda 120ms, karena tidak ada fade-out yang ditunggu.
- Animasi komponen Dashboard (circular progress, grafik Completed tasks, dan stagger kartu) hanya main sekali per halaman yang baru dibuat. Saat Dashboard yang tersimpan dibuka lagi, komponen langsung tampil di posisi akhir.
- Struktur halaman Board diselaraskan dengan Dashboard dan My Tasks: `PageTransition` dan header berada di luar bagian yang dimuat dinamis.
- Sapaan Dashboard ("Hello, {nama}" dan tanggal) memakai profil yang sudah dimuat sidebar, sehingga tampil tanpa skeleton saat Dashboard dibuka lagi. Skeleton hanya muncul saat app pertama dimuat.
- Navigasi lain tidak berubah: tetap fade-out lalu fade-in seperti sekarang.

## Di Luar Cakupan

- Jeda singkat saat Board dibuka lagi, karena `BoardGate` memeriksa akses ke server setiap kali. Sengaja dibiarkan demi keamanan.
- Skeleton dari React Query (`isLoading`), termasuk pengaturan `gcTime`.
- Animasi komponen di halaman selain Dashboard.
- Animasi `ActivePill` di sidebar.
- Fade halaman untuk navigasi selain menu sidebar: kartu project di dashboard, menu profil, tombol back/forward browser, dan switcher project yang memakai `router.push`.
- Mengubah jumlah route yang disimpan Next (tetap 3).

## Capabilities

### New Capabilities

- `page-transitions`: kapan dan bagaimana animasi perpindahan halaman di area dashboard diputar, termasuk aturan fade sekali per halaman untuk navigasi sidebar animasi komponen Dashboard yang hanya main sekali, serta sapaan Dashboard yang tampil tanpa loading ulang.

### Modified Capabilities

(tidak ada)

## Impact

- `src/components/common/page-transition.tsx`: memutuskan animasi masuk/keluar berdasarkan jenis navigasi dan apakah halaman baru dibuat.
- `src/components/common/app-sidebar.tsx`: `Link` menu sidebar memberi tanda jenis navigasi (`transitionTypes`).
- `src/constants/sidebar-constant.ts`: konstanta nama tanda navigasi sidebar.
- `src/app/globals.css`: kelas fade masuk tanpa jeda dan entri `prefers-reduced-motion`-nya.
- `src/app/(dashboard)/projects/[id]/page.tsx` dan `_components/board-gate.tsx`: `PageTransition` dan `PageHeader` pindah dari `BoardGate` ke `page.tsx`.
- `src/hooks/use-play-once.ts` (baru): penanda "animasi sudah main" per instance komponen.
- `src/components/common/progress-ring-2.tsx`, `src/components/common/peak-line-chart.tsx`, `src/app/(dashboard)/dashboard/_components/dashboard-content.tsx`: animasi hanya main sekali.
- `src/app/(dashboard)/dashboard/_components/dashboard-greeting.tsx` dan `dashboard.tsx`: sapaan membaca profil dari `useAuthStore`, dan `<Suspense>` sapaan dihapus.
- Tidak ada dependency baru, tidak ada perubahan database atau API.

## Rollback

Revert commit perubahan ini. Semua perubahan ada di file-file di atas dan tidak menyentuh data. Setelah di-revert, fade halaman dan animasi komponen Dashboard kembali main di setiap navigasi seperti sebelumnya.
