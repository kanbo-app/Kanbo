# Spec Delta

## Purpose

Menentukan kategori mana yang dianggap selesai (Counts as Done), siapa yang bisa mengaturnya, dan bagaimana progress, statistik, serta notifikasi overdue menghitung task yang berada di kategori tersebut.

## ADDED Requirements

### Requirement: Kategori punya setting Counts as Done
Setiap kategori SHALL punya setting Counts as Done yang bernilai nyala atau mati. Task di kategori yang setting-nya menyala SHALL dianggap selesai di seluruh aplikasi. Kategori baru SHALL dibuat dengan setting mati, kecuali admin menyalakannya saat membuat kategori.

#### Scenario: Kategori baru default mati
- **WHEN** admin menambah kategori "LogBook" tanpa menyentuh setting Counts as Done
- **THEN** kategori "LogBook" tersimpan dengan Counts as Done mati
- **AND** task yang dipindah ke "LogBook" dianggap belum selesai

#### Scenario: Kategori baru langsung menyala
- **WHEN** admin menambah kategori "Archived" dengan Counts as Done dinyalakan
- **THEN** task yang dipindah ke "Archived" dianggap selesai

### Requirement: Kolom Done bawaan selalu selesai
Kolom Done bawaan project SHALL selalu Counts as Done dan setting-nya tidak bisa dimatikan. Kolom ini SHALL tetap tidak bisa dihapus.

#### Scenario: Toggle Done bawaan terkunci
- **WHEN** admin membuka dialog Edit Category untuk kolom Done bawaan
- **THEN** setting Counts as Done tampil menyala dan tidak bisa diubah

#### Scenario: Request langsung ditolak
- **WHEN** ada request yang mencoba mematikan Counts as Done pada kolom Done bawaan
- **THEN** request ditolak dan setting tetap menyala

### Requirement: Hanya admin yang bisa mengubah setting
Setting Counts as Done SHALL hanya bisa diubah oleh admin project, dengan aturan yang sama seperti mengubah nama dan warna kategori.

#### Scenario: Member biasa
- **WHEN** member yang bukan admin mencoba mengubah Counts as Done sebuah kategori
- **THEN** perubahan ditolak dan setting tidak berubah

### Requirement: Mengubah setting memperbarui waktu selesai task
Saat Counts as Done dinyalakan, semua task di kategori itu SHALL tercatat selesai pada waktu perubahan. Saat dimatikan, semua task di kategori itu SHALL tercatat belum selesai. Memindahkan task ke atau dari kategori Counts as Done SHALL mengisi atau mengosongkan waktu selesainya, sama seperti kolom Done.

#### Scenario: Menyalakan pada kategori berisi task
- **GIVEN** kategori "LogBook" berisi 5 task dan Counts as Done mati
- **WHEN** admin menyalakan Counts as Done di "LogBook"
- **THEN** kelima task tercatat selesai dengan waktu saat setting dinyalakan

#### Scenario: Mematikan kembali
- **GIVEN** kategori "LogBook" dengan Counts as Done menyala berisi 5 task
- **WHEN** admin mematikan Counts as Done
- **THEN** kelima task tercatat belum selesai

#### Scenario: Pindah antar kategori selesai
- **GIVEN** task berada di kolom Done dan "LogBook" menyala Counts as Done
- **WHEN** task dipindah dari Done ke "LogBook"
- **THEN** task tetap dianggap selesai
- **AND** waktu selesainya tetap sama seperti saat pertama masuk Done

### Requirement: Progress menghitung semua kategori selesai
Progress project SHALL menghitung task di semua kategori Counts as Done sebagai selesai. Ini berlaku untuk progress ring di board, progress project di Dashboard dan Projects, serta progress pinned project di profil.

#### Scenario: Pindah ke LogBook tidak menurunkan progress
- **GIVEN** semua 10 task project berada di Done (progress 100%) dan "LogBook" menyala Counts as Done
- **WHEN** 4 task dipindah ke "LogBook"
- **THEN** progress project tetap 100% dan tertulis "10 of 10 tasks done"

### Requirement: Tasks by status menggabung kategori selesai
Kartu "Tasks by status" di board SHALL menampilkan semua kategori Counts as Done sebagai satu baris dengan jumlah gabungan. Baris ini memakai nama dan warna kolom Done bawaan dan berada di posisi kolom tersebut. Kategori lain SHALL tetap tampil per kategori.

#### Scenario: Dua kategori selesai
- **GIVEN** kolom Done berisi 6 task dan "LogBook" (Counts as Done) berisi 4 task
- **WHEN** user melihat kartu "Tasks by status"
- **THEN** tampil satu baris "Done" berjumlah 10
- **AND** tidak ada baris terpisah untuk "LogBook"

### Requirement: Task selesai tidak dianggap overdue
Task di kategori Counts as Done SHALL tidak muncul di notifikasi overdue dan due soon, tidak lolos filter overdue di board, dan tidak dihitung sebagai task terbuka di statistik Dashboard maupun profil.

#### Scenario: Notifikasi overdue
- **GIVEN** task dengan due date kemarin berada di "LogBook" yang menyala Counts as Done
- **WHEN** assignee membuka notifikasi
- **THEN** task tersebut tidak muncul di daftar overdue

#### Scenario: Filter overdue di board
- **GIVEN** task yang sama seperti di atas
- **WHEN** user memfilter board dengan due "Overdue"
- **THEN** task tersebut tidak ikut tampil

### Requirement: Statistik dan agent mengikuti setting
Statistik Dashboard, statistik profil (task terbuka dan selesai tahun ini), tampilan selesai di kartu dan My Tasks, notifikasi agent saat task selesai, serta filter `open`/`done` agent SHALL memakai aturan selesai yang sama.

#### Scenario: Statistik Dashboard
- **GIVEN** project dengan 6 task di Done dan 4 task di "LogBook" (Counts as Done)
- **WHEN** user membuka Dashboard
- **THEN** jumlah Done di statistik adalah 10
- **AND** keempat task "LogBook" tidak ikut dihitung di kelompok status lain

#### Scenario: Notifikasi agent
- **GIVEN** task berada di "In Progress" dan "LogBook" menyala Counts as Done
- **WHEN** task dipindah ke "LogBook"
- **THEN** notifikasi "task selesai" dikirim sama seperti saat task masuk ke Done

#### Scenario: Pindah antar kategori selesai tidak mengirim ulang
- **GIVEN** task sudah berada di kolom Done
- **WHEN** task dipindah ke "LogBook" yang menyala Counts as Done
- **THEN** notifikasi "task selesai" tidak dikirim lagi
