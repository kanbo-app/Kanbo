# page-transitions Specification

## Purpose

Mengatur kapan animasi perpindahan halaman, animasi komponen, dan loading ulang di area dashboard terjadi. Tujuannya agar halaman baru terasa hidup, sementara halaman yang sudah siap langsung tampil tanpa animasi berulang.

## Requirements

### Requirement: Fade masuk sekali per halaman untuk navigasi sidebar
Saat user membuka halaman lewat menu sidebar, sistem SHALL memutar fade masuk hanya jika halaman itu baru dibuat. Artinya halaman belum pernah dibuka, atau sudah tidak disimpan aplikasi lagi. Halaman yang masih tersimpan SHALL tampil langsung tanpa fade masuk.

#### Scenario: Kunjungan pertama dari sidebar
- **GIVEN** user belum membuka My Tasks sejak halaman aplikasi dimuat
- **WHEN** user mengklik menu My Tasks di sidebar
- **THEN** halaman My Tasks tampil dengan fade masuk

#### Scenario: Kembali ke halaman yang masih tersimpan
- **GIVEN** user sudah membuka Dashboard, lalu pindah ke My Tasks lewat sidebar
- **WHEN** user mengklik menu Dashboard di sidebar
- **THEN** Dashboard langsung tampil tanpa fade masuk

#### Scenario: Kembali ke Board yang masih tersimpan
- **GIVEN** user sudah membuka Board sebuah project lewat sidebar, lalu pindah ke Dashboard lewat sidebar
- **WHEN** user mengklik menu Board di sidebar
- **THEN** Board project yang sama langsung tampil tanpa fade masuk

#### Scenario: Halaman sudah terbuang dari simpanan
- **GIVEN** user membuka Dashboard, lalu membuka tiga halaman lain sehingga Dashboard tidak lagi disimpan
- **WHEN** user mengklik menu Dashboard di sidebar
- **THEN** Dashboard tampil dengan fade masuk

#### Scenario: Setelah reload
- **GIVEN** user sudah membuka Dashboard dan My Tasks, lalu me-reload browser di halaman Dashboard
- **WHEN** user mengklik menu My Tasks di sidebar
- **THEN** halaman My Tasks tampil dengan fade masuk

### Requirement: Navigasi sidebar tanpa fade-out halaman lama
Saat user berpindah halaman lewat menu sidebar, halaman yang ditinggalkan SHALL langsung hilang tanpa fade-out. Fade masuk halaman baru, jika ada, SHALL mulai tanpa menunggu fade-out.

#### Scenario: Pindah menu sidebar
- **GIVEN** user sedang di Dashboard
- **WHEN** user mengklik menu My Tasks di sidebar
- **THEN** Dashboard tidak memutar fade-out
- **AND** jika My Tasks memutar fade masuk, fade itu mulai tanpa jeda menunggu halaman lama

### Requirement: Animasi komponen Dashboard sekali per halaman
Circular progress, grafik Completed tasks, dan kemunculan bertahap kartu di Dashboard SHALL beranimasi hanya sekali, saat komponennya pertama kali tampil di halaman Dashboard yang baru dibuat. Saat Dashboard yang masih tersimpan dibuka lagi lewat navigasi apa pun, komponen itu SHALL langsung tampil di keadaan akhirnya.

#### Scenario: Kunjungan pertama ke Dashboard
- **GIVEN** user belum membuka Dashboard sejak halaman aplikasi dimuat
- **WHEN** user membuka Dashboard dan datanya selesai dimuat
- **THEN** kartu muncul bertahap, circular progress beranimasi mengisi, dan grafik Completed tasks beranimasi menggambar garis

#### Scenario: Kembali ke Dashboard yang masih tersimpan
- **GIVEN** user sudah membuka Dashboard sampai animasinya selesai, lalu pindah ke My Tasks
- **WHEN** user membuka Dashboard lagi, lewat sidebar maupun tombol back
- **THEN** kartu, circular progress, dan grafik Completed tasks langsung tampil tanpa animasi

#### Scenario: Dashboard sudah terbuang dari simpanan
- **GIVEN** Dashboard sudah tidak disimpan lagi karena user membuka lebih dari tiga halaman lain, atau karena reload
- **WHEN** user membuka Dashboard lagi
- **THEN** kartu, circular progress, dan grafik Completed tasks beranimasi lagi seperti kunjungan pertama

### Requirement: Sapaan Dashboard tanpa loading ulang
Sapaan Dashboard (nama depan user dan tanggal hari ini di zona waktu profilnya) SHALL memakai profil yang sudah dimuat aplikasi. Selama profil itu tersedia, membuka Dashboard SHALL langsung menampilkan sapaan tanpa skeleton. Skeleton hanya boleh muncul saat profil belum tersedia.

#### Scenario: App pertama dimuat
- **GIVEN** user baru saja membuka aplikasi dan profilnya belum selesai dimuat
- **WHEN** Dashboard tampil
- **THEN** skeleton sapaan tampil sampai profil tersedia, lalu diganti "Hello, {nama depan}" dan tanggal hari ini

#### Scenario: Dashboard dibuka lagi
- **GIVEN** user sudah melihat sapaan di Dashboard, lalu pindah ke halaman lain
- **WHEN** user membuka Dashboard lagi
- **THEN** sapaan langsung tampil tanpa skeleton

#### Scenario: Setelah profil diedit
- **GIVEN** user mengganti namanya di halaman Edit Profile
- **WHEN** user membuka Dashboard
- **THEN** sapaan menampilkan nama yang baru

### Requirement: Navigasi selain sidebar tidak berubah
Navigasi yang tidak berasal dari menu sidebar SHALL tetap memutar fade-out halaman lama lalu fade masuk halaman baru, apa pun status simpanan halamannya, kecuali tombol back/forward browser yang SHALL langsung menampilkan halaman tanpa transisi. Aturan animasi komponen Dashboard di atas tetap berlaku untuk navigasi ini.

#### Scenario: Membuka board dari kartu project di dashboard
- **GIVEN** user sudah pernah membuka board project A dan board itu masih tersimpan
- **WHEN** user mengklik kartu project A di Dashboard
- **THEN** Dashboard memutar fade-out dan board project A memutar fade masuk

#### Scenario: Tombol back browser
- **GIVEN** user berpindah dari Dashboard ke My Tasks
- **WHEN** user menekan tombol back browser
- **THEN** Dashboard langsung tampil tanpa fade-out dan fade masuk

### Requirement: Kondisi tanpa animasi tetap berlaku
Sistem SHALL tidak memutar animasi perpindahan halaman, baik dari sidebar maupun dari tempat lain, saat user memilih reduced motion, saat tab browser tersembunyi, atau saat sidebar mobile sedang terbuka.

#### Scenario: Reduced motion
- **GIVEN** sistem operasi user diatur ke reduced motion
- **WHEN** user membuka halaman baru lewat menu sidebar
- **THEN** halaman tampil tanpa fade

#### Scenario: Sidebar mobile terbuka
- **GIVEN** user di layar mobile dengan sidebar terbuka
- **WHEN** user mengklik menu di sidebar untuk halaman yang belum pernah dibuka
- **THEN** halaman tampil tanpa fade
