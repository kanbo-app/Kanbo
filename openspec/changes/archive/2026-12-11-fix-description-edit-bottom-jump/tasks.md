# Tasks

Catatan commit: setiap task diakhiri titik commit, tapi `git commit` hanya dijalankan kalau user memintanya (aturan `kanbo-app/CLAUDE.md`). Tanpa permintaan itu, perubahan dibiarkan uncommitted dan task tetap dicentang setelah verifikasinya lolos.

## 1. Ruang bawah editor

- [x] 1.1 Di `kanbo-app/src/components/common/task-description.tsx`, buat satu konstanta kelas untuk ruang akhir (`min-h-8`) dan pakai di tombol "Add more text". Di cabang `editing`, bungkus `DescriptionEditor` dengan `div` `flex flex-col gap-3` (sama dengan wrapper tampilan baca), lalu tambahkan area akhir `aria-hidden` dengan konstanta itu, hanya saat `!alwaysEditing`. Verifikasi: `npx tsc --noEmit` dan `npx eslint src/components/common/task-description.tsx` lolos. Titik commit: "description editor keeps the read view's bottom space".
- [x] 1.2 Area akhir menaruh caret di akhir teks saat diklik: `onMouseDown` dengan `preventDefault`, lalu `viewRef.current` men-dispatch selection ke `state.doc.length` dan memanggil `focus()`. Pakai `viewRef` yang sudah ada dari `useDescriptionEditing`, tanpa mengubah hook. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk file itu lolos. Titik commit: "clicking below the description editor moves the caret to the end".
- [x] 1.3 Di `kanbo-app/src/components/common/description-editor.tsx`, saat efek pembuat editor di-cleanup dan `view.hasFocus` masih true, simpan `view.state.selection` di ref. Saat editor dibuat ulang dan ref itu terisi, dispatch selection itu, panggil `view.focus()`, lalu kosongkan ref. Tanpa mengubah `useDescriptionEditing`. Verifikasi: `npx tsc --noEmit` dan `npx eslint` untuk file itu lolos, dan di Chrome (`next dev`) klik pertama pada baris deskripsi membuat `.cm-editor` berstatus `cm-focused`. Titik commit: "description editor keeps its focus when it is recreated".

## 2. Verifikasi

- [x] 2.1 Dengan `next dev` milik user, cek skenario di spec `task-description-editing`:
  - modal task dengan deskripsi panjang di-scroll ke paling bawah, lalu baris terakhir diklik: tidak loncat, caret di titik yang diklik;
  - klik baris di tengah tetap tidak loncat;
  - caret langsung terlihat setelah klik pertama, baik di baris terakhir maupun di tengah, pada deskripsi panjang dan pendek;
  - klik area kosong di bawah editor memindahkan caret ke akhir;
  - "Add more text" di tampilan baca tetap berfungsi;
  - dialog Add Task tidak berubah.

  Verifikasi: semua skenario sesuai saat diamati di browser. Titik commit: tidak ada, kecuali ada perbaikan.
- [x] 2.2 Jalankan `npx tsc --noEmit`, `npx eslint .`, dan `npm test` di `kanbo-app/`. `next build` dijalankan lewat CI di PR, bukan saat `next dev` jalan. Verifikasi: semuanya lolos dan dilaporkan ke user. Titik commit: commit akhir change ini jika user memintanya.

## Workflow follow-up

- Buat task Kanbo (assignee Rafi Novandi, priority low, `notification: false`) sesuai `CLAUDE.md` di root repo.
- Archive change setelah review selesai.
