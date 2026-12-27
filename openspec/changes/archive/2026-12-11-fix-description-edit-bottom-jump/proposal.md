# Proposal

## Why

Di modal detail task, saat deskripsi di-scroll sampai paling bawah lalu baris terakhirnya diklik, isi modal loncat ketika tampilan baca berganti ke editor. Penyebabnya: di bawah baris terakhir tampilan baca ada jarak 12px dan tombol "Add more text" setinggi 32px, sedangkan editor tidak punya ruang itu. Konten jadi 44px lebih pendek dan browser memotong posisi scroll. Perbaikan sebelumnya (commit `6518622`) yang menjaga posisi caret tidak bisa bekerja di dasar scroll.

Selain itu, caret tidak terlihat setelah klik pertama, di baris mana pun, sehingga user harus klik dua kali. Editor sempat difokuskan, lalu dihancurkan dan dibuat ulang: oleh React StrictMode di dev, dan saat Next menyembunyikan lalu menampilkan halaman. Editor baru tidak fokus, sehingga focus-trap dialog memindahkan fokus ke kontainer dialog.

## What Changes

- Editor deskripsi di modal task mendapat ruang bawah yang sama persis dengan tampilan baca: jarak 12px dan area 32px di bawah teks.
- Ukuran ruang itu diambil dari satu konstanta yang juga dipakai tombol "Add more text", supaya tinggi kedua mode tidak bisa berbeda lagi.
- Klik di area kosong di bawah editor menaruh caret di akhir teks, sama seperti tombol "Add more text" di tampilan baca.
- Saat editor dihancurkan dalam keadaan fokus lalu dibuat ulang, editor baru mengembalikan selection dan fokusnya, sehingga caret langsung terlihat setelah klik pertama.

## Di Luar Cakupan

- Dialog Add Task, yang editornya selalu terbuka (`alwaysEditing`): tidak berubah.
- Selisih tinggi di tengah deskripsi, misalnya antara code block di tampilan baca dan di editor. Selisih itu sudah ditangani penjaga posisi caret dari `6518622`.
- Mengubah `useDescriptionEditing` atau logika penjaga scroll.

## Capabilities

### New Capabilities

- `task-description-editing`: perilaku deskripsi task saat berpindah dari tampilan baca ke editor, termasuk posisi caret dan posisi scroll yang harus tetap.

### Modified Capabilities

(tidak ada)

## Impact

- `kanbo-app/src/components/common/task-description.tsx`: wrapper dan area akhir di bawah editor, dan konstanta kelas yang dipakai bersama dengan tombol "Add more text".
- `kanbo-app/src/components/common/description-editor.tsx`: menyimpan selection saat editor yang fokus dihancurkan, lalu mengembalikannya beserta fokus saat editor dibuat ulang.
- Tidak ada dependency baru, tidak ada perubahan database atau API.

## Rollback

Revert commit perubahan ini. Hanya dua file yang berubah dan tidak menyentuh data. Setelah di-revert, loncatan di dasar scroll dan caret yang hilang di klik pertama muncul lagi.
