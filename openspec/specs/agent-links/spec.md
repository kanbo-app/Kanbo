# agent-links Specification

## Purpose

Mengatur siapa yang boleh membuat, mengganti, dan mencabut link agent (chat Telegram dan klien MCP) di sebuah project, serta siapa yang menerima notifikasi task lewat link itu, supaya akses agent selalu mengikuti keanggotaan project yang sedang berlaku.

## Requirements

### Requirement: Link dicabut saat pembuatnya keluar dari project
Sistem SHALL mencabut semua link agent aktif milik seseorang di sebuah project dan menghapus kode link miliknya yang belum terpakai ketika orang itu keluar atau dihapus dari project, apa pun role-nya (admin atau member biasa).

#### Scenario: Member non-admin dihapus admin
- **GIVEN** member non-admin B punya link chat aktif dan satu kode link belum terpakai di project P
- **WHEN** admin menghapus B dari project P
- **THEN** link chat B di project P tercatat sudah dicabut
- **AND** kode link B yang belum terpakai di project P tidak ada lagi

#### Scenario: Member non-admin keluar sendiri
- **GIVEN** member non-admin B punya link MCP aktif di project P
- **WHEN** B keluar dari project P
- **THEN** link MCP B di project P tercatat sudah dicabut

#### Scenario: Admin dihapus
- **GIVEN** admin C (bukan owner) punya link aktif di project P
- **WHEN** C dihapus dari project P
- **THEN** link C di project P tercatat sudah dicabut

#### Scenario: Link di project lain tidak tersentuh
- **GIVEN** B punya link aktif di project P dan di project Q
- **WHEN** B dihapus dari project P
- **THEN** link B di project Q tetap aktif

### Requirement: Demote admin tidak mencabut link
Sistem SHALL membiarkan link agent milik seorang admin tetap aktif ketika admin itu diturunkan menjadi member biasa. Hak yang hanya dimiliki admin, seperti menghapus task orang lain lewat agent, SHALL mengikuti role terbaru di setiap request.

#### Scenario: Admin diturunkan menjadi member
- **GIVEN** admin C punya link chat aktif di project P
- **WHEN** C diturunkan menjadi member biasa di project P
- **THEN** link chat C tetap aktif

#### Scenario: Hak admin hilang setelah demote
- **GIVEN** admin C sudah diturunkan menjadi member biasa dan link-nya masih aktif
- **WHEN** agent lewat link C mencoba menghapus task yang dibuat member lain
- **THEN** permintaan ditolak karena C bukan admin dan bukan pembuat task itu

### Requirement: Data lama dibersihkan
Sistem SHALL mencabut link agent aktif dan menghapus kode link belum terpakai yang pembuatnya sudah bukan member aktif project tersebut pada saat perubahan ini diterapkan.

#### Scenario: Link yatim dari sebelum perbaikan
- **GIVEN** link chat aktif di project P dibuat oleh orang yang sudah bukan member aktif P
- **WHEN** perubahan ini diterapkan ke database
- **THEN** link itu tercatat sudah dicabut

### Requirement: Notifikasi hanya untuk link milik member aktif
Sistem SHALL mengirim notifikasi task project hanya ke link chat yang pembuatnya masih member aktif project itu, walaupun link tersebut belum tercatat dicabut.

#### Scenario: Pembuat link bukan member aktif
- **GIVEN** link chat aktif di project P dengan notifikasi task dinyalakan, dibuat oleh orang yang sudah bukan member aktif P
- **WHEN** task di project P dibuat atau diselesaikan
- **THEN** tidak ada pesan yang dikirim ke chat link itu

#### Scenario: Pembuat link masih member
- **GIVEN** link chat aktif di project P dengan notifikasi task dinyalakan, dibuat oleh member aktif P
- **WHEN** task di project P dibuat
- **THEN** pesan notifikasi dikirim ke chat link itu

### Requirement: Tebus kode tidak boleh menimpa link member lain
Sistem SHALL menolak penebusan kode link chat dengan status 409 dan kode error `chat_already_linked` jika chat yang sama sudah punya link aktif di project yang sama milik orang lain dan pembuat kode bukan admin aktif project itu. Link yang sudah ada SHALL tetap aktif, dan kode yang ditebus tetap dianggap terpakai.

#### Scenario: Member menebus kode untuk chat milik member lain
- **GIVEN** chat X sudah punya link aktif milik member A di project P
- **AND** member non-admin B membuat kode link chat di project P
- **WHEN** kode B ditebus dengan chat X
- **THEN** respons berstatus 409 dengan kode error `chat_already_linked`
- **AND** link A untuk chat X tetap aktif
- **AND** tidak ada link baru milik B
- **AND** kode B tidak bisa dipakai lagi

#### Scenario: Admin menimpa link member
- **GIVEN** chat X sudah punya link aktif milik member A di project P
- **AND** admin C membuat kode link chat di project P
- **WHEN** kode C ditebus dengan chat X
- **THEN** link A untuk chat X dicabut
- **AND** link baru milik C untuk chat X aktif dan tokennya dikembalikan

#### Scenario: Menautkan ulang chat milik sendiri
- **GIVEN** chat X sudah punya link aktif milik member B di project P
- **WHEN** B menebus kode baru miliknya dengan chat X
- **THEN** link lama B dicabut dan link baru B untuk chat X aktif

#### Scenario: Chat yang sama di project lain
- **GIVEN** chat X punya link aktif milik member A di project Q
- **WHEN** member B menebus kode project P dengan chat X
- **THEN** penebusan berhasil dan link A di project Q tetap aktif
