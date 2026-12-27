# Proposal

## Why

Semua project memakai URL MCP yang sama (`/api/agent/mcp`), dan project-nya ditentukan dari token. claude.ai mengenali custom connector dari URL-nya, jadi saat user menyambungkan project kedua muncul pesan "You already have a connector with this URL. Use that one instead." Akibatnya Claude Chat hanya bisa tersambung ke satu project.

## What Changes

- Endpoint baru `/api/agent/mcp/<project key>`, dengan `<project key>` berupa 8 karakter pertama id project (misal `/api/agent/mcp/8acd80f2`). Setiap project punya URL yang berbeda, jadi claude.ai bisa menyimpan satu connector per project.
- Project tetap ditentukan oleh token. URL hanya dicek: kalau `<project key>` tidak cocok dengan project milik token, server membalas 401 dengan pesan yang sama seperti token tidak valid.
- `/api/agent/mcp` tanpa project key tetap berjalan seperti sekarang, jadi koneksi Claude Code, Codex, dan Claude Chat yang sudah ada tidak putus.
- Dialog Connect Chat → MCP Client menampilkan URL per project di ketiga tab (Claude Code, Codex, Claude Chat).
- Langkah kedua di tab Claude Chat menyebut nama project, misal "Name it Kanbo - Website Redesign and paste the Server URL", supaya connector mudah dibedakan di Claude.
- Pengecekan "browser membuka endpoint MCP" di `src/proxy.ts` juga berlaku untuk path per project.

## Capabilities

### New Capabilities
- (tidak ada)

### Modified Capabilities
- `mcp-client-setup`: Server URL yang ditampilkan menjadi URL per project, endpoint menolak URL yang tidak cocok dengan project token, dan endpoint lama tetap berjalan.

## Impact

- Kode (`kanbo-app/`): route baru `src/app/api/agent/mcp/[projectKey]/route.ts`, `src/lib/agent/mcp.ts` (`handleMcp` menerima project key opsional), `src/proxy.ts`, `src/components/common/link-code-card.tsx`, dan `src/components/common/connect-chat-dialog.tsx` (mengirim id dan nama project ke `LinkCodeCard`).
- Tes: fungsi murni pencocokan project key dan pembentukan URL dengan tes `node:test`, plus test case manual.
- Tidak ada perubahan database, token, autentikasi, atau dependency.

## Out of Scope

- Token tingkat akun yang bisa membaca semua project (dibahas dan ditunda karena risikonya lebih besar).
- Menghapus endpoint lama `/api/agent/mcp`.
- Mengubah contoh perintah di landing page (`landing-mcp-terminal.tsx`), karena URL lama tetap berjalan.
- Alur Telegram dan skill agent.

## Rollback

Revert commit-nya. Connector yang sudah memakai URL per project akan mendapat 404 sampai diganti ke `/api/agent/mcp`; token dan link di database tetap valid.
