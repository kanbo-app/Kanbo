# Proposal

## Why

Setelah Dashboard di-refresh, animasi circular progress (Overall progress) dan grafik Completed tasks terpotong. Contohnya, ring bergerak dari 0 ke sekitar 40% lalu langsung loncat ke 100%. Penyebabnya ada di hook `usePlayOnce` dari PR #23, yang menandai animasi "sudah main" lewat `onAnimationEnd` milik recharts. Recharts 3.8 juga memanggil `onAnimationEnd` saat animasi diinterupsi, yaitu di cleanup effect `JavascriptAnimate`. Interupsi ini terjadi saat React StrictMode menjalankan ulang effect di dev, dan saat Dashboard re-render sehingga `markPlayed` menjadi fungsi baru. Begitu tanda itu terpasang, `isAnimationActive` menjadi `false` dan recharts melompat ke posisi akhir. Pengukuran di Chrome setelah reload: busur ring sudah di panjang akhir sejak sampel pertama, padahal kartu-kartunya masih memudar masuk.

## What Changes

- Tanda "sudah main" di `usePlayOnce` tidak lagi bergantung pada callback "animasi selesai". Tanda dipasang saat instance halaman pertama kali disembunyikan Next (Activity), atau saat komponennya di-unmount. Effect yang dijalankan ulang langsung oleh StrictMode diabaikan.
- Setelah refresh atau saat halaman baru dibuat, circular progress, grafik Completed tasks, dan stagger kartu beranimasi penuh dan mulus sampai selesai.
- Kembali ke Dashboard yang masih tersimpan tetap menampilkan keadaan akhir tanpa animasi, sama seperti sekarang.
- `ProgressRing2` dan `PeakLineChart` tidak lagi mengirim `onAnimationEnd`. Stagger di `dashboard-content.tsx` tidak lagi memakai `onAnimationComplete`.
- Perubahan perilaku kecil: kalau user pindah halaman saat animasi masih berjalan, animasi itu tidak diulang saat kembali.

## Di Luar Cakupan

- Durasi, easing, atau gaya animasi. Semuanya tetap memakai bawaan recharts dan konstanta motion yang ada.
- Fade halaman (`PageTransition`) dan sapaan Dashboard.
- Animasi di halaman lain, misalnya grafik di Board.

## Capabilities

### New Capabilities

- `dashboard-chart-animation`: kapan circular progress, grafik Completed tasks, dan stagger kartu Dashboard beranimasi, dan bahwa animasinya berjalan penuh tanpa terpotong.

### Modified Capabilities

(tidak ada)

## Impact

- `kanbo-app/src/hooks/use-play-once.ts`: penanda "sudah main" berbasis cleanup effect, dan `markPlayed` dihapus.
- `kanbo-app/src/components/common/progress-ring-2.tsx` dan `kanbo-app/src/components/common/peak-line-chart.tsx`: hanya `isAnimationActive={active}`, tanpa `onAnimationEnd`.
- `kanbo-app/src/app/(dashboard)/dashboard/_components/dashboard-content.tsx`: tanpa `onAnimationComplete`.
- Tidak ada dependency baru, tidak ada perubahan database atau API.

## Rollback

Revert commit perubahan ini. Hanya empat file frontend yang berubah dan tidak menyentuh data. Setelah di-revert, animasi kembali terpotong seperti sekarang.
