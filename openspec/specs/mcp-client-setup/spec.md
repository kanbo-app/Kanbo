# mcp-client-setup Specification

## Purpose

Mengatur instruksi yang ditampilkan Kanbo kepada admin project untuk menyambungkan klien MCP (Claude Code, Codex, Claude Chat) ke project memakai token yang hanya tampil sekali.

## Requirements

### Requirement: Instruksi Claude Chat tersedia setelah generate
Setelah admin membuat token MCP, sistem SHALL menampilkan pilihan Claude Chat bersama Claude Code dan Codex. Pilihan Claude Chat SHALL berisi Server URL endpoint MCP Kanbo untuk project tersebut dan nilai header `Authorization` berupa `Bearer ` diikuti token yang sama, masing-masing bisa disalin utuh.

#### Scenario: Admin membuka pilihan Claude Chat
- **GIVEN** admin project sudah menekan "Generate Command" di Connect Chat → MCP Client
- **WHEN** admin memilih Claude Chat
- **THEN** tampil Server URL `<app URL>/api/agent/mcp/<project key>`, dengan `<project key>` berupa 8 karakter pertama id project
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

### Requirement: URL MCP berbeda untuk setiap project
Sistem SHALL menyediakan endpoint MCP di `/api/agent/mcp/<project key>`, dengan `<project key>` berupa 8 karakter pertama id project, sehingga setiap project punya URL berbeda. Semua perintah dan Server URL di Connect Chat → MCP Client (Claude Code, Codex, Claude Chat) SHALL memakai URL ini, dan langkah Claude Chat SHALL menyarankan nama connector yang memuat nama project.

#### Scenario: Dua project tersambung ke Claude Chat
- **GIVEN** user punya token MCP untuk project A dan project B
- **WHEN** user menambahkan connector Claude Chat untuk A lalu untuk B dengan Server URL masing-masing
- **THEN** URL keduanya berbeda dan claude.ai menerima connector kedua tanpa pesan URL duplikat

#### Scenario: Ketiga tab memakai URL yang sama
- **WHEN** admin membuat token MCP di project A
- **THEN** perintah Claude Code, perintah Codex, dan Server URL Claude Chat memakai `<app URL>/api/agent/mcp/<project key A>`
- **AND** langkah Claude Chat menyarankan nama connector "Kanbo - <nama project A>"

### Requirement: Project key harus cocok dengan token
Endpoint per project SHALL tetap menentukan project dari token. Kalau `<project key>` di URL tidak sama dengan 8 karakter pertama id project milik token, sistem SHALL menolak request dengan 401 dan pesan yang sama seperti token tidak valid, tanpa menjalankan tool apa pun.

#### Scenario: Project key cocok
- **WHEN** klien MCP memanggil `/api/agent/mcp/<project key A>` dengan token project A
- **THEN** request diproses seperti di endpoint lama dan tool hanya mengakses project A

#### Scenario: Project key milik project lain
- **WHEN** klien MCP memanggil `/api/agent/mcp/<project key B>` dengan token project A
- **THEN** sistem membalas 401 dengan pesan "Invalid or revoked token."
- **AND** tidak ada data project A atau B yang dibaca atau diubah

#### Scenario: Project key tidak valid
- **WHEN** klien MCP memanggil endpoint per project dengan project key yang bukan 8 karakter heksadesimal
- **THEN** sistem membalas 401 dengan pesan yang sama

### Requirement: Endpoint lama tetap berjalan
Sistem SHALL tetap melayani `/api/agent/mcp` tanpa project key dengan perilaku yang sama seperti sebelumnya, supaya connector yang sudah terpasang tidak putus.

#### Scenario: Connector lama
- **GIVEN** Claude Code sudah tersambung ke `/api/agent/mcp` dengan token project A
- **WHEN** Claude Code memanggil tool setelah perubahan ini dirilis
- **THEN** tool berjalan seperti sebelumnya untuk project A

#### Scenario: Browser membuka endpoint per project
- **WHEN** seseorang membuka `/api/agent/mcp/<project key>` langsung di browser
- **THEN** ia diarahkan ke halaman 405, sama seperti saat membuka `/api/agent/mcp`
