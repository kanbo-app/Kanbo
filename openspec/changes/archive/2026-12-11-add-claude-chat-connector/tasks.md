# Tasks

Path kode relatif ke `kanbo-app/`. Commit di akhir tiap grup hanya dilakukan kalau user memintanya, tanpa atribusi AI.

## 1. Tab Claude Chat di dialog Connect Chat

- [x] 1.1 Di `src/components/common/link-code-card.tsx`, ubah tiap item `tabs` menjadi `{ value, name, fields: { label?, value }[], hint? }` dan render `fields` dengan `CopyField` serta `hint` sebagai teks catatan. Pindahkan catatan Codex ke `hint` dan hapus cabang `tab.value === "codex"`. Verifikasi: tab Claude Code dan Codex tampil sama seperti sebelumnya, dan `npx tsc --noEmit` lolos.
- [x] 1.2 Tambah tab `claude-chat` ("Claude Chat") dengan urutan dan teks singkat berikut. Tambahkan `steps?` ke tipe item tab, render sebelum `fields`.
  - `steps`: (1) "In Claude, open Plugins > Add > Add custom connector." (2) "Name it Kanbo and paste the Server URL." (3) "Add an Authorization header with the value below. For an API key field, leave out `Bearer `."
  - `fields`: "Server URL" (`${appUrl}/api/agent/mcp`) dan "Authorization header" (`Bearer ${code.value}`).
  - `hint`: "New command? Re-add the connector in Claude. On Team or Enterprise, your whole organization shares this token."
  - Teks bersama di bawah tab untuk semua tab: "The token is shown only once. A new command cancels it if unused."

  Verifikasi: di dev, Generate Command → tab Claude Chat menampilkan langkah di atas kedua kolom, nilai dengan token yang sama seperti tab lain, tombol salin menyalin utuh, dan catatan singkat di bawah kolom. Tab Claude Code dan Codex tetap menampilkan teks bersama yang baru (scenario "Admin membuka pilihan Claude Chat", "Menyalin nilai", "Catatan tampil").
- [x] 1.3 Ubah subjudul di `src/components/common/connect-chat-dialog.tsx` agar menyebut Claude Chat, dan perbarui komentar komponen di `link-code-card.tsx` yang masih hanya menyebut `claude mcp add`. Verifikasi: teks tampil di dialog, dan `npx eslint .` lolos.
- [x] 1.4 Tambah bagian "D. Menyambungkan Claude Chat" di `../test-cases/connect-mcp-one-command.md` dengan format tabel yang sama: tampilan tab, salin, tambah connector di claude.ai, tool muncul, `get_context`/`create_tasks`, baris Connected dan toast, revoke → 401, New command → token lama 401, catatan prasyarat URL publik. TC-D3 menyebut langkah tampil di atas kolom Server URL dan Authorization header, dan TC-A4 tetap cocok dengan teks bersama yang dipersingkat. Verifikasi: semua scenario di `specs/mcp-client-setup/spec.md` punya test case.
- [x] 1.5 Commit grup 1 (hanya atas permintaan user).

## 2. Landing page

- [x] 2.1 Di `src/app/(landing)/_components/landing-integrations.tsx`, tambahkan Claude Chat ke `WORKS_WITH` (logo `/claudecode.webp`, kecuali user memberi logo lain), lalu sesuaikan `tab`, `title`, dan `description` slide `mcp` agar tidak hanya menyebut terminal. Verifikasi: slide MCP di landing menampilkan tiga klien, dan teks tab muat di mobile (lebar 375px).
- [x] 2.2 Di `src/app/(landing)/_components/landing-footer.tsx`, tambah link "Claude Chat (MCP)" ke `#integrations-mcp`. Verifikasi: link tampil di footer dan menggulir ke slide MCP.
- [x] 2.3 Commit grup 2 (hanya atas permintaan user).

## 3. Uji end-to-end dan nama klien

- [x] 3.1 Siapkan URL HTTPS publik dengan `AGENT_ENABLED=true` (deployment tanpa deployment protection, atau tunnel), lalu generate token dari URL itu dan tambahkan connector di claude.ai. Verifikasi: enam tool Kanbo muncul, `get_context` hanya mengembalikan project tersebut, `create_tasks` membuat task di board, dan dialog menampilkan koneksi baru beserta toast. Kalau Claude menolak connect, catat error-nya, cek `protocolVersion`, dan laporkan ke user tanpa mengubah `mcp.ts`.
- [x] 3.2 Spike: di `rememberClient()` (dev saja, tidak di-commit), catat sementara `clientInfo` (`name`, `title`, `version`) dan header `User-Agent` dari `initialize`. Sambungkan Claude Code lokal ke `localhost:3000` dan Claude Chat lewat tunnel ngrok ke dev dengan `AGENT_ENABLED=true`. Verifikasi: nilai mentah kedua klien tercatat di test case D dan log sementara sudah dihapus. Kalau tidak ada nilai yang membedakan, berhenti dan diskusikan dengan user.
- [x] 3.3 Revoke koneksi Claude Chat di Kanbo, lalu panggil tool dari Claude. Ulangi dengan token yang belum dipakai lalu tekan "New command". Verifikasi: keduanya ditolak dengan 401 (scenario "Koneksi dicabut", "Perintah baru sebelum dipakai").
- [x] 3.4 Ubah `rememberClient()` di `src/lib/agent/mcp.ts` agar menyimpan nilai pembeda hasil spike, dan `displayClientName()` di `src/lib/agent/client-name.ts` agar memetakan Claude Code → "Claude Code" dan Claude Chat → "Claude Chat" sebelum pola umum. Tambah `src/lib/agent/client-name.test.mjs` dengan kasus Claude Code, Claude Chat, Codex, nama tak dikenal, dan nama kosong. Verifikasi: `npm test` dan `npx tsc --noEmit` lolos.
- [x] 3.5 Sambungkan Claude Code dan Claude Chat ke project yang sama. Verifikasi: daftar Connected, toast, dan dialog revoke menampilkan "Claude Code" dan "Claude Chat", dan task yang dibuat tiap klien mencatat pengirim yang sesuai (scenario "Nama klien sesuai aplikasinya"). Perbarui TC-D5, TC-B8, dan catatan hasil uji di test case D yang menyebut `client-name.ts` tidak diubah.
- [x] 3.6 Commit grup 3 (hanya atas permintaan user).

## 4. Pemeriksaan akhir

- [x] 4.1 Jalankan `npx tsc --noEmit`, `npx eslint .`, `npm test`, dan `npx next build` di worktree bersih (bukan folder yang dev server-nya sedang jalan). Verifikasi: semuanya lolos dan hasilnya dilaporkan.
- [x] 4.2 Jalankan `openspec validate add-claude-chat-connector --strict`. Verifikasi: tidak ada error atau warning.
- [x] 4.3 Buat atau update task Kanbo "claude chat connector" (assign Rafi Novandi, `notification: false`, priority medium) dengan deskripsi sesuai pekerjaan. Verifikasi: task tampil di Kanbo dengan deskripsi terbaru.
- [x] 4.4 Commit perubahan sisa (hanya atas permintaan user).
