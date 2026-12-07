# Interview dan Klarifikasi

Pakai panduan ini ketika permintaan user masih punya bagian yang belum jelas sebelum menyusun draft issue. Lewati topik yang sudah terjawab di prompt user atau sudah terlihat di codebase.

## Prinsip Interview

1. Cek codebase lebih dulu sebelum bertanya. Periksa `AGENTS.md`, `README.md`, `ARCHITECTURE.md`, kode terkait, serta folder aturan lokal repo. Fakta yang sudah ada di repo seperti tech stack, database, struktur folder, atau middleware eksisting tidak perlu ditanyakan lagi.
2. Berikan 2 sampai 3 pilihan konkret beserta 1 opsi `(Rekomendasi)` dan alasannya, supaya user tinggal memilih.
3. Batasi 3 sampai 5 pertanyaan paling penting per putaran. Fokus ke keputusan yang mengubah scope, hierarki, kontrak API/data, atau cara implementasi. Ajukan pertanyaan lanjutan hanya jika jawaban user membuka keputusan baru.
4. Sesuaikan ketatnya klarifikasi dengan `Development Mode` pada tahap implementasi:
   - `autonomous`: pastikan tidak ada celah ambigu dan *Acceptance Criteria* bisa diverifikasi, supaya agent tidak langsung berhenti di `agent:needs-input`.
   - `harness`: cukup kunci scope dan tujuan utama karena detail teknis masih bisa dibahas saat ngoding bersama.

## Checklist Topik Interview

### 1. Hierarki dan Struktur Issue

- Posisi issue: Standalone Issue, Parent Issue (Epic), atau Sub-Issue.
  - Jika Sub-Issue, minta nomor `#<parent_number>` untuk ditautkan lewat GitHub Sub-issues API.
  - Jika Parent Issue, kumpulkan daftar langkah yang ingin dipecah menjadi sub-issue. Jika user belum memecahnya, ajukan saran pemecahan yang dikelompokkan ke dalam **Wave** (`Wave 1`, `Wave 2`, dst.) berdasarkan dependency: sub-issue dalam Wave yang sama dapat dikerjakan paralel, sedangkan Wave berikutnya bergantung pada (`blocked by`) sub-issue tertentu di Wave sebelumnya.

### 2. Assignee dan Referensi Eksternal

- Assignee: tawarkan `@me` sebagai default, username lain, atau dibiarkan kosong.
- Link dokumen atau tiket: tanyakan apakah ada tautan yang perlu dilampirkan, seperti tiket Asana, Jira, Linear, PRD, Figma, Google Docs, Notion, ERD, atau issue/PR GitHub terkait.

### 3. Scope, Skema Data, Kontrak, dan Edge Case

- Scope dan dampak lintas modul/service: pastikan area mana saja yang tersentuh, apa yang masuk *out of scope*, serta apakah consumer terdampak ikut diubah di issue ini atau dipisah ke sub-issue lain.
- **Skema Data / ERD (hanya bila task/repo mengakses atau mengubah database langsung — lewati untuk repo FE yang hanya mengonsumsi API):**
  - Audit repo lokal lebih dulu (`agent-rules/database.md`, `migrations/`, `prisma/`, `queries/`, `repo/`, model/struct).
  - Jika tersedia MCP database: **wajib tanya user** MCP mana yang dipilih bila ada **> 1 MCP database**; jika hanya 1 MCP, gunakan secara **read-only** (`INFORMATION_SCHEMA` / katalog schema, tanpa DDL/mutasi) untuk verifikasi tabel eksisting. Jika **tidak ada MCP**, andalkan hasil audit repo lokal dan minta DDL/referensi tambahan ke user hanya jika info repo belum lengkap.
  - Konfirmasi apakah fitur memakai tabel eksisting saja atau butuh tabel/kolom/relasi baru, lalu proaktif tawarkan rekomendasi rancangan ERD (Mermaid `erDiagram`) beserta constraint/index penting. Khusus `autonomous`, pastikan status skema sudah final (atau tercatat perlu diselaraskan ke tools database governance repo).
- Untuk `feat` dan `refactor`: kunci kontrak antarmuka ringkas (method + path, event, CLI, atau UI), kebutuhan auth/otorisasi, field input/output inti, aturan validasi bisnis, serta penanganan error utama (duplikat, not found, retry/idempotency). Khusus task FE yang mengonsumsi API BE yang sudah ada, minta sumber spec BE (URL OpenAPI/Scalar, file Postman, atau issue/PR BE): jika sumbernya berada di `localhost`/intranet/file lokal atau untuk mode `autonomous` (agent cloud tidak bisa akses lokal), **ekstrak kontrak ringkas khusus endpoint yang relevan** dan masukkan ke body issue.
- Untuk `bug`: pastikan langkah reproduksi atau input pemicu, perilaku aktual dibanding ekspektasi, dan apakah kontrak existing harus tetap kompatibel.

### 4. Kontrol Tahap Develop dan Branching

- `Development Mode` (tahap implementasi): `autonomous` (dikerjakan agent/scheduler, tanyakan apakah langsung diberi label `agent:ready`) atau `harness` (dikerjakan interaktif di IDE).
- Model Plan: konfirmasi rekomendasi tier model jika task punya risiko tinggi.
- Target base branch PR: default branch repo (`main`/`develop`) atau epic branch tertentu.
