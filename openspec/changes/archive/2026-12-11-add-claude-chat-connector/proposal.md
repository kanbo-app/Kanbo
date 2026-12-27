# Proposal

## Why

Dialog Connect Chat → "MCP Client" sekarang hanya memberi perintah untuk Claude Code dan Codex, jadi pengguna Claude Chat (claude.ai, Claude Desktop, mobile) belum bisa memakai MCP Kanbo. Custom connector Claude Chat sekarang menerima request header statis (`Authorization: Bearer ...`) di semua paket. Endpoint `/api/agent/mcp` yang sudah ada sudah cukup, jadi Kanbo hanya perlu menampilkan cara menyambungkannya.

## What Changes

- Tab baru **Claude Chat** di samping Claude Code dan Codex pada hasil "Generate Command". Isinya:
  - Server URL (`<appUrl>/api/agent/mcp`) dan nilai header `Authorization` (`Bearer kbo_...`), masing-masing dengan tombol salin.
  - Langkah singkat menambahkan custom connector di Claude.
  - Catatan bahwa auth connector tidak bisa diedit, jadi token baru berarti connector harus dihapus lalu ditambah ulang.
  - Peringatan bahwa di paket Claude Team/Enterprise token dipakai bersama seluruh organisasi Claude.
- Subjudul dialog Connect Chat ikut menyebut Claude Chat.
- Landing page: Claude Chat ditambahkan di daftar "Works with" slide MCP, judul dan deskripsi slide disesuaikan, dan footer mendapat link "Claude Chat (MCP)".
- Daftar Connected, toast, dialog revoke, dan label pengirim task menampilkan **Claude Code** atau **Claude Chat** sesuai klien yang tersambung. Saat ini keduanya tersimpan sebagai `Claude Code` dan tampil "Claude", jadi `rememberClient()` dan `displayClientName()` ikut disesuaikan setelah sinyal pembedanya diketahui.
- Test case baru untuk Claude Chat di `test-cases/connect-mcp-one-command.md`.

## Capabilities

### New Capabilities
- `mcp-client-setup`: instruksi yang ditampilkan Kanbo untuk menyambungkan klien MCP (Claude Code, Codex, Claude Chat) ke sebuah project memakai token sekali tampil.

### Modified Capabilities
- (tidak ada)

## Impact

- Kode (`kanbo-app/`): `src/components/common/link-code-card.tsx`, `src/components/common/connect-chat-dialog.tsx`, `src/app/(landing)/_components/landing-integrations.tsx`, `src/app/(landing)/_components/landing-footer.tsx`, `src/lib/agent/mcp.ts` (`rememberClient()`), `src/lib/agent/client-name.ts`, dan tes baru `src/lib/agent/client-name.test.mjs`.
- Dokumen: `test-cases/connect-mcp-one-command.md`.
- Tidak ada perubahan API, skema database, atau dependency. Endpoint `/api/agent/mcp` hanya berubah pada nilai `client_name` yang disimpan saat `initialize`.
- Uji end-to-end butuh URL HTTPS publik (port 443) dengan `AGENT_ENABLED=true`, karena Claude menghubungi server dari infrastruktur Anthropic.

## Out of Scope

- OAuth 2.1 (DCR/CIMD, PKCE, halaman consent) supaya tiap anggota org Claude login sendiri.
- Perubahan pada `src/lib/agent/http.ts`, route MCP, `src/proxy.ts`, atau skema database, termasuk versi protokol. Di `src/lib/agent/mcp.ts` hanya `rememberClient()` yang berubah.
- Animasi terminal di landing (`landing-mcp-terminal.tsx`).
- Listing di direktori connector resmi Anthropic.

## Rollback

Perubahan ada di UI, dokumen, dan pemetaan nama klien, jadi rollback cukup dengan me-revert commit-nya. Nilai `client_name` yang sudah tersimpan tetap terbaca oleh pemetaan lama. Token dan link MCP yang sudah dibuat lewat tab Claude Chat tetap valid sebagai link `kind = 'mcp'` biasa, dan bisa dicabut dari daftar Connected.
