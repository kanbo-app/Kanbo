# Design

## Context

Motivasinya ada di proposal.md (bagian Why). Kondisi saat ini:

- `PageTransition` (`components/common/page-transition.tsx`) membungkus konten Dashboard, My Tasks, Board, Profile, Edit Profile, dan Theme dengan React `<ViewTransition>`. Nilai `enter="page-enter"` dan `exit="page-exit"` berlaku untuk setiap navigasi. Keduanya diganti `"none"` saat tab tersembunyi atau sidebar mobile terbuka.
- Di `globals.css`, `.page-exit` memudar 120ms. `.page-enter` (fade + rise) baru mulai setelah jeda 120ms, menunggu fade-out selesai. Keduanya mati di bawah `prefers-reduced-motion`.
- `cacheComponents: true` membuat Next menyembunyikan halaman lama dengan `<Activity>` alih-alih meng-unmount-nya, maksimal 3 route. State dan DOM tetap ada, tapi efek dijalankan ulang setiap kali halaman ditampilkan lagi. Route ke-4 membuang yang paling lama, dan route itu dirender dari nol saat dibuka lagi.
- Menu sidebar dirender di `components/common/app-sidebar.tsx` sebagai `<Link>` di dalam `SidebarMenuButton asChild`, dengan daftar menu dari `SIDEBAR_MENU_LIST` di `constants/sidebar-constant.ts`.
- Lint memakai `eslint-plugin-react-hooks` 7.1.1. Aturan `react-hooks/set-state-in-effect` dan `react-hooks/refs` aktif, sehingga `use-mobile.ts` dan `use-hydrated.ts` sengaja memakai `useSyncExternalStore`.
- Dashboard dan My Tasks memasang `PageTransition` di bagian statis halaman. Board memasangnya di dalam `BoardGate`, sebuah server component dinamis (`await connection()`) yang dibungkus `<Suspense fallback={null}>` di `projects/[id]/page.tsx`. Saat dites setelah task 2.2, Dashboard dan My Tasks sudah tidak fade saat dibuka lagi, tapi Board selalu fade.
- Animasi komponen Dashboard yang main ulang setiap kali Dashboard ditampilkan lagi:
  - `ProgressRing2` (`components/common/progress-ring-2.tsx`) memakai recharts `<Pie>`, dengan animasi bawaan aktif.
  - `PeakLineChart` (`components/common/peak-line-chart.tsx`, di kartu Completed tasks) memakai recharts `<Line>`, dengan animasi bawaan aktif.
  - Stagger `motion` di `dashboard-content.tsx`.

  Ketiganya hanya dipakai di Dashboard. Recharts (`onAnimationEnd` di `<Pie>`/`<Line>`) dan motion (`onAnimationComplete`) punya callback yang terpanggil saat animasinya selesai.

## Goals / Non-Goals

**Goals:**
- Menentukan "halaman baru dibuat" per instance halaman, tanpa daftar global route yang sudah dikunjungi. Ini membuat aturannya otomatis mengikuti simpanan Next: terbuang berarti dibuat ulang, berarti animasi lagi.
- Navigasi sidebar dibedakan dari navigasi lain tanpa menebak dari URL.
- Animasi komponen Dashboard memakai satu pola yang sama, ditaruh di satu hook bersama.

**Non-Goals:**
- Tidak menyamakan perilaku untuk route yang dirender ulang tapi datanya masih ada di cache React Query. Route itu tetap dianggap baru dan tetap beranimasi.
- Tidak menghilangkan jeda singkat saat Board dibuka lagi (`BoardGate` dengan `fallback={null}`). Board tetap menunggu pemeriksaan akses dari server, karena menampilkan isi Board sebelum akses dipastikan punya risiko.
- Tidak membuat komponen UI baru.

## Decisions

### 1. Tanda navigasi sidebar lewat `transitionTypes` di `Link`

`Link` sidebar diberi `transitionTypes={[SIDEBAR_TRANSITION_TYPE]}` (prop ini ada sejak Next 16.2, lihat `node_modules/next/dist/docs/01-app/03-api-reference/02-components/link.md`). `ViewTransition` menerima `enter`/`exit` berupa objek yang dikunci per tipe transisi, dengan `default` untuk transisi tanpa tipe (lihat `docs/01-app/02-guides/view-transitions.md`). Nilai tipe (`"sidebar"`) disimpan sebagai konstanta di `constants/sidebar-constant.ts` dan dipakai oleh sidebar maupun `PageTransition`, supaya string-nya tidak diduplikasi.

Alternatif yang ditolak:
- Mendeteksi asal navigasi dari `pathname` atau `onNavigate` lalu menyimpannya di store. Cara ini lebih rumit, rawan balapan dengan navigasi lain, dan tidak bisa memengaruhi `exit` halaman yang ditinggalkan.
- Menerapkan aturan fade "sekali saja" ke semua navigasi. Ditolak karena di luar permintaan user (khusus sidebar).

### 2. "Baru dibuat" = state per instance `PageTransition`

`PageTransition` menyimpan `shown` (`useState(false)`), yang diubah ke `true` lewat ref callback di `<div>` pembungkus setelah commit pertama. Activity mempertahankan state saat halaman disembunyikan dan ditampilkan lagi, jadi `shown` tetap `true` untuk halaman yang tersimpan. Halaman yang terbuang, di-reload, atau di-mount ulang setelah login mulai lagi dari `false`. Memanggil `setShown(true)` ulang saat ref terpasang lagi setelah Activity menampilkan halaman tidak berpengaruh apa-apa.

Alternatif yang ditolak:
- `useEffect`/`useLayoutEffect` + `setState`: dilarang oleh `react-hooks/set-state-in-effect`.
- `useRef` yang dibaca saat render: dilarang oleh `react-hooks/refs`.
- Callback `onEnter` milik `ViewTransition`: tidak terpanggil saat halaman pertama kali muncul tanpa view transition (misalnya pada load awal). Akibatnya halaman itu akan fade satu kali lagi saat kunjungan ulang pertama dari sidebar, sehingga tidak memenuhi spec.
- Set global route yang sudah dikunjungi (`Set` di modul atau zustand): tidak tahu kapan Next membuang route, padahal spec meminta animasi lagi setelah halaman terbuang.

### 3. Peta animasi

```
enter = { [sidebar]: shown ? "none" : "page-enter-first", default: "page-enter" }
exit  = { [sidebar]: "none",                               default: "page-exit"  }
```

Jika `animate` bernilai false (tab tersembunyi atau sidebar mobile terbuka), `enter` dan `exit` tetap `"none"` seperti sekarang. `default="none"` (untuk update) tidak diubah.

Untuk sidebar, `exit` selalu `"none"`, karena halaman yang ditinggalkan dirender dengan props miliknya sendiri dan tidak tahu apakah tujuannya baru atau lama. Tanpa ini, kunjungan ulang tetap memutar fade-out 120ms.

### 4. Kelas CSS `.page-enter-first`

Isinya sama dengan `.page-enter` (keyframes `kb-page-fade` + `kb-page-rise`), tapi tanpa jeda 120ms karena tidak ada fade-out yang ditunggu. Kelas ini ditambahkan ke blok `prefers-reduced-motion` yang sudah ada. Keyframes dipakai ulang, tidak ditulis ulang.

### 5. Board: `PageTransition` keluar dari bagian dinamis

`PageTransition` dan `PageHeader` dipindah dari `BoardGate` ke `projects/[id]/page.tsx`, membungkus `<Suspense fallback={null}><BoardGate /></Suspense>`. Strukturnya jadi sama dengan Dashboard: `PageTransition` ada di bagian statis halaman, sehingga instance-nya (dan `shown`) bertahan walaupun bagian dinamisnya dirender ulang. `BoardGate` tetap memeriksa akses (`notFound()`/`forbidden()`) lalu merender `Board`.

Dugaan penyebabnya: bagian dinamis di dalam Suspense dibuat ulang setiap kali Board dibuka, sehingga `PageTransition` di dalamnya ikut baru. Dugaan ini cocok dengan hasil tes (hanya Board yang selalu fade), tapi belum dibuktikan. Karena itu task verifikasinya dipisah.

Alternatif yang ditolak:
- Menyimpan `shown` per `projectId` di store global. Cara ini bertentangan dengan Keputusan 2 dan tidak tahu kapan route terbuang.
- Menghapus `await connection()` atau membuat pemeriksaan akses jadi statis. Ini mengubah perilaku keamanan halaman, di luar cakupan.

### 6. Animasi komponen Dashboard: hook `usePlayOnce`

Hook baru `hooks/use-play-once.ts` berisi `useState(false)`. Hook ini mengembalikan apakah animasi masih boleh main dan fungsi untuk menandai bahwa animasinya sudah main. Fungsi itu dipanggil dari callback selesai animasi:
- `ProgressRing2` dan `PeakLineChart`: `isAnimationActive={active}` dan `onAnimationEnd={markPlayed}` pada `<Pie>`/`<Line>` data. Pie track sudah `isAnimationActive={false}`.
- `dashboard-content.tsx`: `initial={active ? "hidden" : false}` dan `onAnimationComplete={markPlayed}` pada `motion.div` induk stagger.

State ini milik instance komponen, jadi bertahan saat Activity menyembunyikan halaman dan reset saat halaman dibuat ulang. Aturan ini berlaku untuk semua navigasi, karena komponen tidak tahu asal navigasinya.

Alternatif yang ditolak:
- Memakai `shown` dari `PageTransition` lewat context. Data Dashboard sering baru selesai dimuat setelah `shown` bernilai `true`, sehingga animasi kunjungan pertama ikut hilang. Kalau dibaca terus-menerus, animasi juga bisa terpotong di tengah jalan saat `shown` berubah.
- Menandai "sudah main" saat mount (ref callback). Ditolak karena `isAnimationActive` berubah menjadi `false` di tengah animasi, sehingga recharts langsung melompat ke akhir.
- Mematikan animasi komponen sepenuhnya. Ditolak karena spec tetap meminta animasi di kunjungan pertama.

### 7. Sapaan Dashboard membaca `useAuthStore`

`DashboardGreeting` saat ini adalah server component yang memanggil `getCurrentProfile()` (dengan `await connection()`) di balik `<Suspense fallback={<DashboardGreetingSkeleton />}>`. Akibatnya, setiap kali Dashboard dibuka, sapaan menunggu server lagi. Padahal profil yang sama sudah dimuat `AppSidebarLoader` di layout dan disinkronkan ke `useAuthStore` oleh `AuthStoreProvider`. Layout tidak ikut dimuat ulang saat pindah halaman, dan store ini sudah dipakai di `board.tsx`, `board-card.tsx`, dan `my-tasks-project.tsx`.

`DashboardGreeting` diubah menjadi client component:
- Saat `profile.id` masih kosong (`INITIAL_STATE_PROFILE`), komponen merender `DashboardGreetingSkeleton`.
- Saat profil sudah ada, komponen merender "Hello, {getFirstName(name)}" dan `formatLongDate(new Date(), timezone)`.
- `children` (`DashboardSubtitle`) tetap diteruskan seperti sekarang.
- `<Suspense>` sapaan di `dashboard.tsx` dihapus.

Untuk hydration: store di server selalu berisi `INITIAL_STATE_PROFILE`, karena `setProfile` hanya dipanggil di efek client. Jadi HTML awal dan render pertama di client sama-sama menampilkan skeleton. `new Date()` hanya dipanggil di client setelah profil ada, sehingga aturan "jangan memakai waktu saat prerender" tetap terpenuhi. Saat profil diedit, prop `profile` di `AuthStoreProvider` berubah dan store ikut diperbarui, sehingga sapaan menampilkan nama baru.

Alternatif yang ditolak:
- Cache server (`'use cache'` per user). Navigasi tetap meminta bagian dinamis ke server setiap kali halaman dibuka, jadi jedanya tidak hilang. Cara ini juga butuh kunci per user dan pembersihan cache saat profil diedit.
- `experimental.staleTimes.dynamic`. Berlaku global untuk semua halaman dinamis, berbatas waktu, dan masih eksperimental.

Tidak ada dependency baru.

## Risks / Trade-offs

- [Tombol back/forward browser tidak memutar transisi, karena React merender navigasi secara sinkron selama event `popstate` ditangani.] → Diterima. Halaman langsung tampil dan browser memulihkan posisi scroll. Memaksa transisi butuh kode tambahan di luar router.
- [Sapaan bergantung pada sidebar yang memuat profil. Saat app pertama dimuat, skeleton sapaan bisa tampil sedikit lebih lama, sampai sidebar selesai dan efek `AuthStoreProvider` berjalan.] → Diterima, karena hanya terjadi sekali per load. Sebelumnya sapaan juga menunggu profil dari server.
- [Jika `AuthStoreProvider` mengosongkan store saat keluar dari area dashboard (sign out), sapaan kembali ke skeleton.] → Sesuai harapan, karena saat itu user memang keluar.

- [Snapshot root (`::view-transition-old(root)`/`new(root)`) memakai crossfade bawaan browser. Saat `exit` bernilai `none`, halaman lama bisa terlihat memudar lewat snapshot root.] → Cek di browser. Jika terlihat, matikan animasi root di `globals.css` (`animation: none` untuk pseudo-element `root`), lalu pastikan navigasi non-sidebar tetap terlihat sama.
- [React mungkin tetap memulai view transition walau semua boundary bernilai `none` saat kunjungan ulang, sehingga muncul kedip kecil atau jeda satu frame.] → Cek di browser. Mitigasinya sama dengan poin di atas.
- [`setShown(true)` di ref callback memicu satu render ulang tepat setelah halaman muncul.] → Render ulang itu hanya mengganti props `ViewTransition` yang sudah tidak berpengaruh (animasi `enter` sudah dipilih saat commit pertama) dan tidak mengubah DOM.
- [Dugaan penyebab Board (Keputusan 5) belum terbukti. Board bisa tetap fade setelah dipindah, misalnya kalau Next membuat ulang seluruh segmen `projects/[id]` di setiap navigasi.] → Jika masih fade setelah task 2.3, berhenti dan telusuri cara Next menyimpan segmen dinamis sebelum mengubah rancangan.
- [Pemindahan ke `page.tsx` membuat header Board tampil sebelum pemeriksaan akses selesai, sementara isi Board masih kosong (`fallback={null}`).] → Halaman 403/404 tetap menggantikan seluruh segmen saat `forbidden()`/`notFound()` dipanggil. Cek bahwa project milik orang lain tetap menampilkan halaman 403.
- [Motion mungkin tetap memutar stagger saat Activity menampilkan halaman lagi walau `initial` sudah `false`.] → Terbukti di browser: opacity pembungkus daftar main ulang, sedangkan kartunya tidak. Varian pembungkus di `dashboard-content.tsx` tidak lagi memakai opacity, jadi hanya kartu yang beranimasi. Mengganti ke `div` biasa ditolak karena grafik di dalamnya ikut dibuat ulang.
- [Jika user pindah halaman sebelum animasi komponen selesai, callback selesai tidak terpanggil dan animasinya main lagi di kunjungan berikutnya.] → Diterima. Kejadian ini jarang (animasinya di bawah 1,5 detik) dan tetap hanya sampai animasi itu selesai sekali.
- [Saat data Dashboard berubah setelah animasi pertama (misalnya refetch), ring dan grafik berganti nilai tanpa animasi.] → Diterima, karena konsisten dengan tujuan "halaman yang tersimpan diam".

## Migration Plan

Tidak ada migrasi data. Deploy seperti biasa. Untuk rollback, revert commit-nya (lihat proposal.md, bagian Rollback).
