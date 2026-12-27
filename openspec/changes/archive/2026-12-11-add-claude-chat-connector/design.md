# Design

## Context

- `/api/agent/mcp` menerima POST JSON-RPC stateless, autentikasi `Authorization: Bearer kbo_...` lewat `authenticate()` di `src/lib/agent/http.ts`, dan membalas GET/DELETE dengan 405. Ini sesuai transport HTTP yang dipakai custom connector Claude.
- Custom connector Claude Chat (claude.ai, Desktop, mobile) mendukung OAuth 2.0 (DCR/CIMD), tanpa auth, dan **request header statis**. Claude mengirim nilai header persis seperti diketik, tanpa menambahkan prefix. Auth tidak bisa diedit setelah connector dibuat. Di paket Team/Enterprise, hanya Owner yang menambahkan connector, dan header-nya berlaku untuk seluruh organisasi.
- Claude menghubungi server dari infrastruktur Anthropic lewat internet publik di port 443.
- `LinkCodeCard` (`src/components/common/link-code-card.tsx`) merender tab Claude Code dan Codex dari array `tabs`. Catatan khusus Codex masih memakai cabang `tab.value === "codex"`. `CopyField` (`src/components/common/copy-field.tsx`) sudah mendukung `label`.
- `rememberClient()` di `src/lib/agent/mcp.ts` menyimpan `clientInfo.title ?? clientInfo.name` mentah ke `agent_links.client_name`. `displayClientName()` (`src/lib/agent/client-name.ts`) memetakan nama apa pun yang mengandung "claude" menjadi "Claude".

## Goals / Non-Goals

**Goals:**
- Claude Chat bisa disambungkan memakai token MCP yang sama, tanpa mengubah backend.
- Struktur tab cukup fleksibel untuk tab yang isinya bukan satu perintah CLI.

**Non-Goals:**
- Komponen UI baru atau dependency baru.
- Membedakan nama Claude Chat dari Claude Code sebelum ada data nyata.

## Decisions

1. **Header statis, bukan OAuth.** Token `kbo_...` dipasang langsung sebagai header `Authorization` di dialog connector Claude.
   - Alternatif OAuth 2.1 (discovery `.well-known`, `/authorize`, `/token`, DCR/CIMD, halaman consent pilih project) memberi identitas per anggota org, tetapi menambah banyak endpoint dan permukaan keamanan.
   - Alternatif token di URL ditolak, karena token akan masuk log dan riwayat.
   - Dampak di Team/Enterprise (token dipakai bersama org) cukup ditangani dengan peringatan di UI, sesuai keputusan user.

2. **Data tab per field, bukan per cabang.** Setiap item di array `tabs` membawa `steps` opsional (daftar langkah, dirender sebelum field), `fields` (daftar `{ label?, value }` untuk `CopyField`), dan `hint` opsional (catatan singkat, dirender sesudah field).
   - Claude Code dan Codex masing-masing punya satu field berisi perintahnya. Catatan Codex dipindah ke `hint`.
   - Claude Chat memakai `steps` untuk tiga langkah menambahkan connector, dua field ("Server URL" dan "Authorization header"), dan `hint` satu paragraf pendek berisi catatan buat ulang connector dan peringatan Team/Enterprise. Langkah ditaruh di atas supaya admin membacanya sebelum menyalin, dan semua teks dibuat singkat supaya modal tidak penuh teks.
   - Teks bersama di bawah tab ("shown only once") juga dipersingkat menjadi satu kalimat untuk semua tab.
   - Cabang `tab.value === "codex"` dihapus. Alternatif menambah cabang `tab.value === "claude-chat"` ditolak karena menduplikasi pola render.

3. **Nilai header ditampilkan lengkap dengan `Bearer `.** Claude tidak menambahkan prefix, jadi nilai yang disalin harus `Bearer kbo_...`. Field "API key / Send as Authorization: Bearer" dijelaskan di `hint` (paste token saja).

4. **Nama klien dibedakan dari sinyal yang dikirim klien.** Uji di production (11 Des 2026) menunjukkan link Claude Code dan link Claude Chat sama-sama tersimpan dengan `client_name` = `Claude Code`. `rememberClient()` menyimpan `clientInfo.title` kalau ada (kalau tidak, `name`), dan `displayClientName()` memetakan semua nama berisi "claude" menjadi "Claude".
   - Spike dulu: di dev, catat sementara `clientInfo` (`name`, `title`, `version`) dan header `User-Agent` dari `initialize`, untuk Claude Code lokal dan Claude Chat lewat tunnel ngrok. Log ini tidak di-commit.
   - Lalu `rememberClient()` menyimpan nilai yang membedakan keduanya ke kolom `client_name` yang sudah ada, tanpa perubahan skema. `displayClientName()` memetakan Claude Code → "Claude Code" dan Claude Chat → "Claude Chat", dengan pola spesifik dicek sebelum pola umum.
   - Link lama memperbarui namanya sendiri pada `initialize` berikutnya, karena `rememberClient()` menimpa nama yang berbeda.
   - Alternatif memilih klien sebelum Generate Command tidak dipakai di awal karena mengubah alur dialog.

5. **Landing page memakai aset yang ada.** `WORKS_WITH` mendapat entri Claude Chat. Tab dan judul slide MCP diubah agar tidak hanya menyebut terminal (misal tab "Claude & Codex", judul "Manage tasks from Claude & Codex"). Footer mendapat link "Claude Chat (MCP)" ke `#integrations-mcp`.
   - Logo memakai `/claudecode.webp` kecuali user menyediakan logo Claude terpisah. Logo Claude adalah aset brand pihak ketiga dan tidak perlu token warna.

Tidak ada dependency baru.

## Risks / Trade-offs

- [Tidak ada sinyal yang membedakan Claude Code dan Claude Chat] → Berhenti setelah spike dan diskusikan dengan user, misalnya memilih klien sebelum Generate Command.

- [Claude Chat menolak `protocolVersion: "2025-03-26"` atau butuh capability lain] → Cek saat uji end-to-end. Kalau gagal, buat change terpisah untuk `mcp.ts`, jangan diubah sebelum terbukti.
- [Uji tidak bisa dari localhost] → Pakai deployment publik dengan `AGENT_ENABLED=true` tanpa Vercel deployment protection, atau tunnel HTTPS. `appUrl` di dialog harus URL publik itu.
- [Team/Enterprise: semua anggota org Claude bertindak sebagai admin pembuat token dan berbagi limit 60 req/menit] → Peringatan di tab. OAuth bisa jadi change lanjutan kalau dibutuhkan.
- [Label dialog connector Claude berbeda antar organisasi ("Request headers", "Add extra header", "API key")] → Langkah ditulis generik, menyebut nama header dan alternatif field API key.
- [Token baru mengharuskan connector dibuat ulang] → Dijelaskan di `hint`.

## Migration Plan

Tidak ada migrasi data. Deploy UI seperti biasa. Rollback dengan revert commit. Link MCP yang sudah dibuat tetap valid dan bisa dicabut dari daftar Connected.

## Open Questions

- Apakah user ingin logo Claude terpisah untuk landing page.
