# Design

## Flow

```mermaid
flowchart TD
  A[Klien MCP: POST /api/agent/mcp/8acd80f2] --> B[route mcp/projectKey]
  L[Klien lama: POST /api/agent/mcp] --> C[route mcp]
  B --> H[handleMcp request, projectKey]
  C --> H2[handleMcp request]
  H --> AU[authenticate token]
  H2 --> AU
  AU -->|token tidak valid| E401[401 Invalid or revoked token]
  AU -->|token valid, ada projectKey| M{matchesProjectKey?}
  M -->|tidak| E401
  M -->|ya| RPC[JSON-RPC seperti sekarang]
  AU -->|token valid, tanpa projectKey| RPC
  D[Connect Chat - LinkCodeCard] --> U[mcpEndpoint appUrl, projectId]
  U --> T[Tab Claude Code, Codex, Claude Chat]

  classDef create fill:#d9f2e3,stroke:#2e7d4f
  classDef modify fill:#fff1cc,stroke:#a77b00
  class B,U create
  class H,D,T modify
```

Legenda: hijau = baru, kuning = diubah, tanpa warna = tidak berubah. Tidak ada yang dihapus.

## File changes

| Path (relatif ke `kanbo-app/`) | Action | Owner agent | Why |
|---|---|---|---|
| `src/lib/agent/project-key.ts` | create | backend-engineer | Fungsi murni `projectKeyOf()`, `matchesProjectKey()`, `mcpEndpoint()` yang dipakai server dan UI |
| `src/app/api/agent/mcp/[projectKey]/route.ts` | create | backend-engineer | Endpoint per project; POST memanggil `handleMcp(request, projectKey)`, GET/DELETE 405 |
| `src/lib/agent/mcp.ts` | modify | backend-engineer | `handleMcp` menerima project key opsional dan menolak yang tidak cocok dengan 401 |
| `src/proxy.ts` | modify | backend-engineer | Browser yang membuka `/api/agent/mcp/<key>` juga diarahkan ke halaman 405 |
| `src/components/common/link-code-card.tsx` | modify | frontend-engineer | Endpoint per project di ketiga tab, langkah 2 Claude Chat menyebut nama project |
| `src/components/common/connect-chat-dialog.tsx` | modify | frontend-engineer | Mengirim `project.id` dan `project.name` ke `LinkCodeCard` |
| `src/lib/agent/project-key.test.mjs` | create | test-engineer | Tes untuk ketiga fungsi project key |
| `../test-cases/connect-mcp-one-command.md` | modify | test-engineer | Test case URL per project, 401 saat tidak cocok, endpoint lama |

## Context

- `authenticate()` di `src/lib/agent/http.ts` menentukan project dari hash token di `agent_links` dan mengembalikan `ctx.projectId`. Semua tool membaca project dari `ctx`, bukan dari request.
- `src/app/api/agent/mcp/route.ts` hanya meneruskan POST ke `handleMcp(request)`, dan GET/DELETE dijawab 405.
- `src/proxy.ts` mengarahkan browser yang membuka `/api/agent/mcp` (non-POST, `Accept: text/html`) ke halaman 405 dengan pencocokan path persis.
- `LinkCodeCard` membentuk endpoint sendiri dari `appUrl` (`${appUrl}/api/agent/mcp`) dan belum menerima data project.
- Next 16: route handler menerima `params` sebagai promise (`RouteContext<'/api/agent/mcp/[projectKey]'>`), lihat `node_modules/next/dist/docs/01-app/03-api-reference/03-file-conventions/route.md`.

## Goals / Non-Goals

**Goals:**
- Setiap project punya URL MCP sendiri yang pendek dan stabil, tanpa perubahan database.
- Pencocokan project key dan pembentukan URL ada di satu tempat yang bisa dites.

**Non-Goals:**
- Project key tidak dipakai untuk mencari project, dan tidak menggantikan token.
- Tidak ada perubahan tampilan selain URL dan teks langkah 2.

## Decisions

1. **Project key = 8 karakter pertama id project.** Id project adalah UUID, jadi 8 karakter pertamanya heksadesimal tanpa tanda hubung (misal `8acd80f2`).
   - Alternatif slug dari nama project ditolak: berubah saat project di-rename, perlu kolom unik, dan memperlihatkan nama project di URL.
   - Alternatif kode acak per project ditolak: perlu kolom dan backfill untuk hasil yang sama.
   - Tabrakan prefix di antara project milik satu user sangat kecil kemungkinannya, dan akibatnya hanya claude.ai menganggap URL duplikat; akses tetap ditentukan token.

2. **Token tetap menentukan project; key hanya dicek.** `handleMcp` menjalankan `authenticate()` dulu, lalu kalau ada project key, membandingkannya dengan `ctx.projectId` lewat `matchesProjectKey()`. Ketidakcocokan dibalas 401 dengan pesan yang sama seperti token tidak valid, sehingga URL tidak bisa dipakai untuk menebak project mana yang ada. Pengecekan dilakukan setelah autentikasi supaya request tanpa token tetap 401 tanpa membocorkan apa pun.

3. **Fungsi murni di `src/lib/agent/project-key.ts`.** `projectKeyOf(projectId)`, `matchesProjectKey(key, projectId)` (hanya menerima `/^[0-9a-f]{8}$/i`), dan `mcpEndpoint(appUrl, projectId)`. File ini tidak mengimpor apa pun dari `@/`, sehingga bisa dipakai di route server, di `LinkCodeCard` (client), dan dites dengan `node:test`.

4. **Endpoint lama tidak diubah.** `/api/agent/mcp` tetap memanggil `handleMcp(request)` tanpa key. UI hanya menampilkan URL baru.

5. **Ketiga tab memakai URL per project.** Tampilan konsisten dan URL-nya sendiri menunjukkan project. Langkah 2 Claude Chat menjadi "Name it Kanbo - <nama project> and paste the Server URL."

Tidak ada dependency baru.

## Risks / Trade-offs

- [Connector yang dibuat dengan URL per project mendapat 404 kalau perubahan ini di-revert] → Rollback disertai catatan untuk mengganti URL connector ke `/api/agent/mcp`.
- [Rate limit tetap terhitung untuk request yang ditolak karena key tidak cocok, karena autentikasi berjalan lebih dulu] → Wajar: request itu memakai token yang valid.
- [Nama project panjang membuat nama connector panjang] → Hanya saran di teks langkah; user bebas mengubahnya di claude.ai.

## Migration Plan

Tidak ada migrasi data. Deploy seperti biasa lewat PR ke `main`. Connector lama tetap berjalan; user yang ingin menyambungkan project kedua di Claude Chat memakai URL baru dari dialog.
