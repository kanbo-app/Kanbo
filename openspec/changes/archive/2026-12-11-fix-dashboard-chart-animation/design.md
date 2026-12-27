# Design

## Context

Motivasinya ada di proposal.md (bagian Why). Kondisi saat ini:

- `hooks/use-play-once.ts` mengembalikan `{ active, markPlayed }`. `markPlayed` adalah fungsi baru di setiap render.
- `ProgressRing2` (`<Pie>` data) dan `PeakLineChart` (`<Line>`) memakai `isAnimationActive={active}` dan `onAnimationEnd={markPlayed}`. `dashboard-content.tsx` memakai `initial={active ? "hidden" : false}` dan `onAnimationComplete={markPlayed}` pada stagger motion.
- Recharts 3.8 (`es6/animation/JavascriptAnimate.js`) memanggil `onAnimationEnd()` di cleanup effect animasinya. Effect itu bergantung pada `onAnimationEnd`, dan `Pie` membungkusnya dengan `useCallback([onAnimationEnd])`. Akibatnya, setiap re-render dengan `markPlayed` baru, atau effect ganda StrictMode di dev, menghentikan animasi dan memanggil `markPlayed`.
- Saat Next menyembunyikan halaman (Activity), semua effect di halaman itu di-cleanup. Saat halaman ditampilkan lagi, effect dipasang ulang. State komponen tetap bertahan.
- Lint aktif: `react-hooks/set-state-in-effect` (tidak boleh `setState` sinkron di effect) dan `react-hooks/refs` (tidak boleh membaca ref saat render).

## Goals / Non-Goals

**Goals:**
- Tanda "sudah main" tidak bisa terpasang selama halaman masih terlihat pertama kali, sehingga animasi tidak pernah terpotong.
- Satu hook yang sama untuk ketiga animasi, tanpa callback dari library animasi.

**Non-Goals:**
- Mengubah durasi atau easing animasi.
- Membuat recharts berhenti memanggil `onAnimationEnd` saat cleanup. Itu perilaku library yang tidak diubah.

## Decisions

### 1. "Sudah main" = instance pernah disembunyikan atau di-unmount

`usePlayOnce` menyimpan `played` (`useState(false)`) dan sebuah ref `mounted`. Di `useEffect`, setup mengisi `mounted.current = true`. Cleanup mengisi `mounted.current = false` lalu menjadwalkan `setTimeout(() => { if (!mounted.current) setPlayed(true); })`. Hook hanya mengembalikan `active = !played`.

- **StrictMode dev:** cleanup langsung diikuti setup ulang di tick yang sama, jadi saat timeout jalan `mounted.current` sudah `true` lagi dan tanda tidak dipasang. Animasi berjalan penuh.
- **Activity hide (pindah halaman):** cleanup tanpa setup ulang, jadi tanda dipasang. Saat halaman ditampilkan lagi, `active` bernilai `false` dan komponen langsung di keadaan akhir.
- **Unmount, refresh, atau route terbuang:** instance baru mulai lagi dari `played = false`.
- `setPlayed` dipanggil di dalam callback timeout, bukan sinkron di effect, sehingga lolos `react-hooks/set-state-in-effect`. Ref hanya dibaca di effect dan timeout, bukan saat render.

Alternatif yang ditolak:
- Tetap memakai `onAnimationEnd`, tapi dengan `markPlayed` stabil (`useCallback`). Ini menghilangkan interupsi karena re-render, tapi effect ganda StrictMode tetap memanggil `onAnimationEnd` di awal, sehingga di dev animasi langsung loncat ke akhir.
- Mengabaikan `onAnimationEnd` yang datang lebih cepat dari durasi animasi. Cara ini bergantung pada durasi bawaan recharts (`animationBegin` + `animationDuration`) yang harus disalin ke kode, sehingga rapuh.
- `useLayoutEffect` sebagai pengganti `useEffect`. Tidak ada keuntungan, karena tanda baru dibutuhkan saat halaman ditampilkan lagi, bukan sebelum paint.

### 2. Komponen hanya membaca `active`

- `ProgressRing2` dan `PeakLineChart`: `isAnimationActive={active}`, prop `onAnimationEnd` dihapus. Tanpa callback yang berubah-ubah, effect animasi recharts tidak di-restart saat komponen re-render.
- `dashboard-content.tsx`: `initial={active ? "hidden" : false}` tetap dipakai, `onAnimationComplete` dihapus.

Tidak ada dependency baru.

## Risks / Trade-offs

- [Jika user pindah halaman saat animasi masih berjalan, animasi tidak diulang saat kembali.] → Diterima. Sesuai tujuan bahwa halaman yang tersimpan langsung tampil.
- [`setPlayed` setelah unmount (route terbuang) memicu setState pada komponen yang sudah dilepas.] → React 18+ mengabaikannya tanpa warning, dan instance itu memang tidak dipakai lagi.
- [Motion mungkin tetap memutar ulang stagger saat Activity menampilkan halaman lagi, walau `initial` sudah `false`.] → Perilakunya sama seperti sekarang (`initial` sudah bergantung pada `active`). Dicek lagi di Chrome saat verifikasi.

## Migration Plan

Tidak ada migrasi data. Deploy seperti biasa. Untuk rollback, revert commit-nya (lihat proposal.md, bagian Rollback).
