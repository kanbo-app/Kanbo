# dashboard-chart-animation Specification

## Purpose

Mengatur kapan circular progress, grafik Completed tasks, dan stagger kartu di Dashboard beranimasi, supaya halaman yang baru dibuat beranimasi penuh tanpa terpotong, sedangkan halaman yang masih tersimpan langsung tampil.

## Requirements

### Requirement: Animasi Dashboard berjalan penuh saat halaman baru dibuat
Saat Dashboard baru dibuat (refresh, kunjungan pertama, atau setelah terbuang dari simpanan aplikasi), circular progress dan grafik Completed tasks SHALL beranimasi dari awal sampai keadaan akhir tanpa terpotong atau melompat, walaupun bagian lain Dashboard sedang render ulang.

#### Scenario: Refresh Dashboard
- **GIVEN** user berada di Dashboard yang memiliki project dan task
- **WHEN** user me-refresh browser
- **THEN** circular progress mengisi dari 0 sampai keadaan akhirnya secara mulus, tanpa loncat di tengah jalan
- **AND** garis grafik Completed tasks tergambar sampai selesai, tanpa loncat di tengah jalan

#### Scenario: Stagger kartu selesai lebih dulu
- **GIVEN** Dashboard baru dibuat dan kartu-kartunya sedang muncul bertahap
- **WHEN** stagger kartu selesai sebelum animasi circular progress selesai
- **THEN** animasi circular progress tetap berlanjut sampai keadaan akhir

### Requirement: Dashboard yang tersimpan tampil tanpa animasi ulang
Saat user kembali ke Dashboard yang masih tersimpan, circular progress, grafik Completed tasks, dan stagger kartu SHALL langsung tampil di keadaan akhir tanpa animasi.

#### Scenario: Kembali ke Dashboard
- **GIVEN** user sudah membuka Dashboard, lalu pindah ke My Tasks
- **WHEN** user membuka Dashboard lagi, lewat sidebar maupun tombol back
- **THEN** circular progress, grafik Completed tasks, dan kartu langsung tampil di keadaan akhir tanpa animasi

#### Scenario: Pindah halaman saat animasi berjalan
- **GIVEN** animasi Dashboard masih berjalan
- **WHEN** user pindah ke halaman lain lalu kembali ke Dashboard yang masih tersimpan
- **THEN** komponen langsung tampil di keadaan akhir tanpa animasi ulang
