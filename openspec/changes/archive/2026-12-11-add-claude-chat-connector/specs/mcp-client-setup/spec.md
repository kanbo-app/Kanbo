# Spec Delta

## Purpose

Mengatur instruksi yang ditampilkan Kanbo kepada admin project untuk menyambungkan klien MCP (Claude Code, Codex, Claude Chat) ke project memakai token yang hanya tampil sekali.

## ADDED Requirements

### Requirement: Instruksi Claude Chat tersedia setelah generate
Setelah admin membuat token MCP, sistem SHALL menampilkan pilihan Claude Chat bersama Claude Code dan Codex. Pilihan Claude Chat SHALL berisi Server URL endpoint MCP Kanbo dan nilai header `Authorization` berupa `Bearer ` diikuti token yang sama, masing-masing bisa disalin utuh.

#### Scenario: Admin membuka pilihan Claude Chat
- **GIVEN** admin project sudah menekan "Generate Command" di Connect Chat → MCP Client
- **WHEN** admin memilih Claude Chat
- **THEN** tampil Server URL `<app URL>/api/agent/mcp`
- **AND** tampil nilai header `Bearer kbo_...` dengan token yang sama seperti di pilihan Claude Code dan Codex

#### Scenario: Menyalin nilai
- **WHEN** admin menekan tombol salin pada Server URL atau nilai header
- **THEN** seluruh nilainya tersalin tanpa terpotong

### Requirement: Langkah dan catatan Claude Chat
Pilihan Claude Chat SHALL menampilkan langkah singkat menambahkan custom connector di Claude, termasuk alternatif untuk field "API key", di atas kolom Server URL dan Authorization header. Di bawah kolom, catatan singkat SHALL menyebut bahwa perintah baru mengharuskan connector ditambah ulang dan bahwa di paket Claude Team/Enterprise token dipakai bersama seluruh organisasi Claude.

#### Scenario: Catatan tampil
- **WHEN** admin memilih Claude Chat
- **THEN** tampil langkah menambahkan custom connector beserta nama header `Authorization`
- **AND** daftar langkah tampil di atas kolom Server URL dan Authorization header
- **AND** tampil catatan untuk field API key (paste token tanpa `Bearer `)
- **AND** tampil catatan bahwa membuat perintah baru mengharuskan connector di Claude dihapus lalu ditambah ulang
- **AND** tampil peringatan bahwa di Team/Enterprise semua anggota organisasi Claude memakai token yang sama

### Requirement: Nama klien sesuai aplikasinya
Sistem SHALL menampilkan nama klien MCP sesuai aplikasi yang tersambung: "Claude Code" untuk Claude Code, "Claude Chat" untuk Claude Chat, dan "Codex" untuk Codex. Nama yang sama SHALL dipakai di daftar Connected, toast saat tersambung, dialog revoke, dan label pengirim task. Klien yang tidak dikenal tampil dengan nama yang dikirimnya, atau "MCP client" kalau tidak mengirim nama.

#### Scenario: Claude Code tersambung
- **WHEN** Claude Code memakai token MCP sebuah project
- **THEN** baris koneksinya di daftar Connected bernama "Claude Code"

#### Scenario: Claude Chat tersambung
- **WHEN** Claude Chat memakai token MCP sebuah project
- **THEN** baris koneksinya di daftar Connected bernama "Claude Chat"
- **AND** task yang dibuat lewat koneksi itu mencatat pengirim "Claude Chat"

#### Scenario: Keduanya di project yang sama
- **GIVEN** Claude Code dan Claude Chat masing-masing tersambung dengan tokennya sendiri ke project P
- **WHEN** admin membuka Connect Chat di project P
- **THEN** daftar Connected memuat satu baris "Claude Code" dan satu baris "Claude Chat"

#### Scenario: Klien tidak dikenal
- **WHEN** klien MCP lain mengirim nama yang tidak dikenali
- **THEN** baris koneksinya memakai nama yang dikirim klien itu
- **AND** kalau klien tidak mengirim nama, barisnya bernama "MCP client"

### Requirement: Token Claude Chat berperilaku seperti token MCP lain
Token yang dipakai lewat Claude Chat SHALL tunduk pada aturan yang sama dengan token MCP lain: hanya tampil sekali, batal kalau belum dipakai saat perintah baru dibuat, bisa dicabut, dan hanya mengakses project tempat token dibuat.

#### Scenario: Connector Claude Chat tersambung
- **GIVEN** admin menambahkan custom connector di Claude Chat dengan Server URL dan header dari Kanbo
- **WHEN** Claude Chat memanggil endpoint MCP Kanbo
- **THEN** keenam tool Kanbo tersedia dan hanya membaca atau mengubah data project tersebut
- **AND** dialog Connect Chat menampilkan koneksi baru di daftar Connected

#### Scenario: Koneksi dicabut
- **GIVEN** connector Claude Chat sudah tersambung
- **WHEN** admin mencabut koneksi itu di Kanbo
- **THEN** panggilan tool berikutnya dari Claude Chat ditolak dengan 401

#### Scenario: Perintah baru sebelum dipakai
- **GIVEN** admin membuat token tetapi belum menambahkannya ke Claude Chat
- **WHEN** admin menekan "New command"
- **THEN** token lama ditolak dengan 401 dan hanya token baru yang valid
