# Tasks

Path kode relatif ke `kanbo-app/`. Kerjakan di branch baru dari `origin/main`. Commit hanya dilakukan kalau user memintanya, tanpa atribusi AI.

## 1. Endpoint per project

- [x] 1.1 [backend-engineer] Buat `src/lib/agent/project-key.ts` berisi `projectKeyOf(projectId)` (8 karakter pertama, huruf kecil), `matchesProjectKey(key, projectId)` (hanya menerima `/^[0-9a-f]{8}$/i`, tidak peka huruf besar-kecil), dan `mcpEndpoint(appUrl, projectId)` (`${appUrl}/api/agent/mcp/${projectKeyOf(projectId)}`). File ini tidak mengimpor dari `@/`. Verifikasi: `npx tsc --noEmit` lolos.
- [x] 1.2 [backend-engineer] Ubah `handleMcp(request, projectKey?)` di `src/lib/agent/mcp.ts`: setelah `authenticate()` berhasil, kalau `projectKey` ada dan `matchesProjectKey()` gagal, balas `reply(failure(401, "unauthorized", "Invalid or revoked token."))` tanpa membaca body. Tanpa `projectKey`, perilakunya tetap sama. Verifikasi: `npx tsc --noEmit` dan `npx eslint src/lib/agent` lolos.
- [x] 1.3 [backend-engineer] Buat `src/app/api/agent/mcp/[projectKey]/route.ts`: POST memanggil `handleMcp(request, projectKey)` dengan `params` dari `RouteContext<'/api/agent/mcp/[projectKey]'>` (baca dulu `node_modules/next/dist/docs/01-app/03-api-reference/03-file-conventions/route.md`), GET dan DELETE dibalas 405 dengan header `Allow: POST` seperti route lama. Verifikasi: di dev server yang sudah jalan, `curl -X POST <dev>/api/agent/mcp/8acd80f2` tanpa token → 401, dan `curl -X GET` → 405.
- [x] 1.4 [backend-engineer] Di `src/proxy.ts`, `isBrowserOpeningMcpEndpoint` juga cocok untuk path yang diawali `/api/agent/mcp/`. Verifikasi: `curl -H "Accept: text/html" <dev>/api/agent/mcp/8acd80f2` → 303 ke `/405`, sedangkan GET tanpa `text/html` tetap 405.
- [x] 1.5 Commit grup 1 (hanya atas permintaan user).

## 2. URL per project di dialog

- [x] 2.1 [frontend-engineer] `connect-chat-dialog.tsx` mengirim `projectId={project.id}` dan `projectName={project.name}` ke `LinkCodeCard`. Di `link-code-card.tsx`, endpoint diambil dari `mcpEndpoint(appUrl, projectId)` untuk ketiga tab, dan langkah 2 Claude Chat menjadi "Name it Kanbo - {projectName} and paste the Server URL." Verifikasi: `npx tsc --noEmit` dan `npx eslint` pada kedua file lolos, lalu di dev, Generate Command menampilkan URL `/api/agent/mcp/<8 karakter>` di ketiga tab dan nama project di langkah 2 (dicek oleh agent utama di browser).
- [x] 2.2 Commit grup 2 (hanya atas permintaan user).

## 3. Tes

- [x] 3.1 [test-engineer] Buat `src/lib/agent/project-key.test.mjs`: key dari UUID, key cocok (huruf besar dan kecil), key milik project lain, key bukan heksadesimal atau panjangnya salah, dan bentuk URL dari `mcpEndpoint`. Buktikan setiap assertion bisa gagal dengan satu mutasi sementara. Verifikasi: `npm test` lolos.
- [x] 3.2 [test-engineer] Tambah bagian "E. URL per project" di `../test-cases/connect-mcp-one-command.md`: URL di ketiga tab, dua project tersambung ke Claude Chat tanpa pesan duplikat, key project lain → 401, key tidak valid → 401, endpoint lama tetap berjalan, browser membuka URL per project → halaman 405, dan toast "… connected" terlihat saat connector baru ditambahkan. Verifikasi: setiap scenario di `specs/mcp-client-setup/spec.md` change ini punya test case.
- [x] 3.3 Commit grup 3 (hanya atas permintaan user).

## 4. Uji dan review

- [x] 4.1 Uji lokal (agent utama): token project testing di dev → POST `initialize` ke `/api/agent/mcp/<key testing>` berhasil, ke `/api/agent/mcp/<key project lain>` 401, ke `/api/agent/mcp` berhasil. Verifikasi: hasil ketiganya dicatat di test case E.
- [x] 4.2 [qa-engineer] Review change ini terhadap specs dan tabel File changes di design.md, jalankan pemeriksaan di `kanbo-app/`. Verifikasi: laporan berakhir dengan `VERDICT: SHIP`, atau perbaikannya dikembalikan ke agent pemilik.
- [x] 4.3 Jalankan `npx next build` di salinan bersih (bukan folder yang dev server-nya jalan) dan `openspec validate per-project-mcp-url --strict`. Verifikasi: keduanya lolos.
- [x] 4.4 Setelah deploy: tambahkan connector Claude Chat untuk dua project berbeda di production. Verifikasi: claude.ai menerima keduanya dan `get_context` di masing-masing connector mengembalikan project yang benar.
- [x] 4.5 Buat atau perbarui task Kanbo untuk change ini (assign Rafi Novandi, `notification: false`, priority medium). Verifikasi: task tampil di Kanbo dengan deskripsi sesuai pekerjaan.
- [x] 4.6 Commit, push, dan PR (hanya atas permintaan user).
