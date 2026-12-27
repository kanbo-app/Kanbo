# task-description-editing Specification

## Purpose

Mengatur perilaku deskripsi task di modal detail saat berpindah dari tampilan baca ke editor, supaya teks yang diklik tetap di posisinya dan modal tidak loncat.

## Requirements

### Requirement: Mulai mengedit di dasar scroll tanpa loncatan
Saat user mengklik teks deskripsi di modal task untuk mulai mengedit, isi modal SHALL tidak bergeser, termasuk ketika modal sudah di-scroll sampai paling bawah. Tinggi ruang di bawah teks SHALL sama di tampilan baca dan di editor.

#### Scenario: Klik baris terakhir di dasar scroll
- **GIVEN** deskripsi task cukup panjang dan modal sudah di-scroll sampai paling bawah
- **WHEN** user mengklik baris terakhir deskripsi
- **THEN** editor terbuka dengan caret di titik yang diklik
- **AND** baris itu tetap di posisi yang sama di layar, tanpa loncatan

#### Scenario: Klik baris di tengah
- **GIVEN** deskripsi task cukup panjang dan modal di-scroll ke tengah
- **WHEN** user mengklik sebuah baris di tengah deskripsi
- **THEN** editor terbuka dengan caret di titik yang diklik dan baris itu tetap di posisinya di layar

#### Scenario: Caret langsung terlihat setelah klik pertama
- **GIVEN** deskripsi task sedang dalam tampilan baca, panjang atau pendek
- **WHEN** user mengklik sebuah baris satu kali
- **THEN** editor fokus dan caret langsung terlihat di titik yang diklik, tanpa perlu klik kedua

### Requirement: Area kosong di bawah editor menaruh caret di akhir
Di modal task, area kosong di bawah editor deskripsi SHALL menaruh caret di akhir teks saat diklik, sama seperti "Add more text" di tampilan baca.

#### Scenario: Klik area kosong di bawah editor
- **GIVEN** user sedang mengedit deskripsi di modal task
- **WHEN** user mengklik area kosong di bawah teks
- **THEN** caret pindah ke akhir teks dan editor tetap fokus

#### Scenario: Dialog Add Task tidak berubah
- **GIVEN** user membuka dialog Add Task
- **WHEN** dialog tampil
- **THEN** editor deskripsi tampil seperti sebelumnya, tanpa area tambahan di bawahnya
