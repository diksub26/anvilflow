---
name: issue-architect
description: >-
  Membuat GitHub Issue (standalone, parent/epic, atau sub-issue) terstruktur di
  repositori mana saja secara interaktif bersama user (interview ringan, audit
  schema DB lokal/MCP read-only, rekomendasi ERD Mermaid & kontrak API ringkas,
  klasifikasi tugas, penentuan Development Mode untuk tahap implementasi, model
  routing plan, review draft sebelum publish, serta checklist wajib Pre-Human
  Review Gate). Gunakan saat user meminta membuat issue, memecah epic/fitur
  menjadi sub-issue, atau menyiapkan task untuk agent maupun developer. Jangan
  gunakan untuk sekadar membaca/komentar issue atau menulis kode implementasi.
---

# Issue Architect

Proses pembuatan issue selalu berjalan interaktif bersama user: interview singkat, review draft, lalu publish ke GitHub. Field `Development Mode` (`autonomous` atau `harness`) di body issue hanya mengatur cara pengerjaan tahap implementasi setelah issue terbit.

## Prasyarat (Pre-flight Check)

Sebelum masuk ke Tahap 1, jalankan pengecekan cepat berikut:
1. Pastikan GitHub CLI terinstall (`gh --version`) dan sudah login (`gh auth status`).
2. Pastikan repo GitHub target terdeteksi (`gh repo view --json nameWithOwner -q .nameWithOwner`). Jika sedang tidak di dalam repo git atau user ingin membuat issue di repo lain, minta target `<owner>/<repo>` dan gunakan flag `--repo`.

Jika salah satu prasyarat gagal, hentikan alur lebih awal dan beri tahu user langkah perbaikannya (misalnya `gh auth login`). Label `agent:*` dan GitHub App Bot tidak perlu menjadi blocker di tahap ini: label dicek otomatis pada Tahap 4, sedangkan bot hanya dipakai pada tahap implementasi otonom.

## Alur Kerja (4 Tahap)

### Tahap 1: Interview dan Kumpulkan Konteks

Pelajari konteks repo aktif lebih dulu (`AGENTS.md`, `README.md`, `ARCHITECTURE.md`, atau folder aturan/skill lokal jika ada) untuk mendeteksi stack, struktur folder, perintah test/build, dan skill eksekusi yang tersedia. Setelah itu, tanyakan hanya hal yang belum jelas. Baca [`references/interview-guide.md`](./references/interview-guide.md) untuk panduan interview.

Pastikan lima hal ini sudah jelas sebelum menyusun draft:
1. Posisi issue: Standalone, Parent Issue (Epic), atau Sub-Issue (jika sub-issue, catat `#<parent_number>`).
2. Pemecahan sub-issue (khusus Parent): kumpulkan langkah yang diinginkan user, dan ajukan saran pemecahan sub-issue yang logis bila user belum memecahnya.
3. Assignee: default `@me`, username lain, atau kosong.
4. Link dokumen atau tiket: tanyakan apakah ada link Asana, Jira, Linear, PRD, Figma, ERD, atau issue/PR terkait untuk dilampirkan.
5. Scope, kontrak, dan `Development Mode`: tentukan apakah tahap implementasi dikerjakan secara `autonomous` (agent/scheduler) atau `harness` (interaktif di IDE), lalu kunci area/service terdampak, skema data/kontrak/edge case, dan base branch PR.

#### Audit Schema DB, ERD & Kontrak API (Kondisional)

- **Audit Schema DB & Rekomendasi ERD (khusus task yang mengakses/mengubah database langsung — lewati untuk repo FE yang hanya mengonsumsi API):**
  1. **Audit repo lokal terlebih dahulu:** cari definisi schema di repo (`agent-rules/database.md`, `migrations/`, `sql/`, `prisma/`, `queries/`, `repo/`, atau struct/model) untuk mengenali konvensi penamaan, driver DB, dan tabel eksisting terkait.
  2. **Audit via MCP database (opsional, jika tersedia):**
     - Jika tersedia **> 1 MCP database**, **wajib tanya user** MCP mana yang ingin digunakan sebelum menjalankan query (jangan asal query tanpa izin, terutama jika ada koneksi production vs staging).
     - Jika tersedia **tepat 1 MCP database**, lakukan inspeksi **read-only** (`SELECT` / `INFORMATION_SCHEMA` / katalog schema; **dilarang** menjalankan DDL atau mutasi data) untuk memverifikasi kolom, tipe data, PK/FK, dan constraint aktual pada tabel terkait.
     - Jika **tidak ada MCP database**, andalkan hasil audit repo lokal; minta DDL/daftar kolom atau link ERD/governance ke user hanya bila masih ada informasi yang belum tercatat di repo.
  3. **Proaktif rekomendasikan ERD:** dari hasil audit, ajukan rekomendasi rancangan **ERD (Mermaid `erDiagram`)** bila ada tabel/kolom/relasi baru (atau relasi lintas tabel yang perlu kejelasan) agar user tinggal meninjau dan mengoreksi di Tahap 3. Jika repo memiliki tools database governance terpisah, cantumkan catatan bahwa ERD di issue adalah rancangan diskusi yang tetap diselaraskan ke tools governance tersebut.
- **Kontrak API Ringkas (khusus task yang membuat, mengubah, atau mengonsumsi API):**
  - Jika membuat/mengubah API (atau kerja paralel FE sebelum API BE jadi), susun tabel **Kontrak API Ringkas** untuk disepakati di Tahap 3.
  - Jika kontrak API sudah dibuat oleh BE duluan (OpenAPI/Scalar, Postman, file lokal, atau issue/PR BE):
    - **Ekstrak & sematkan langsung di body issue** khusus untuk endpoint yang relevan (method, path, auth, request/response inti, error utama) **terutama bila sumber spec berada di `localhost`, jaringan intranet/VPN, file lokal, atau `Development Mode` adalah `autonomous`** (karena agent eksekusi di cloud/remote tidak dapat mengakses endpoint lokal).
    - Jika sumber spec sudah ada di repo yang sama atau issue/PR GitHub yang pasti bisa diakses agent eksekusi, cukup tautkan referensinya (atau tetap ekstrak ringkas bila ingin issue sepenuhnya *self-contained*).

Jika semua poin di atas sudah tercantum di prompt user, langsung masuk ke Tahap 2.

### Tahap 2: Klasifikasi dan Model Routing Plan

| Type (Prefix Judul) | Label GitHub Umum | Fokus Pekerjaan |
| :--- | :--- | :--- |
| `feat(<scope>)` | `enhancement` | Fitur, endpoint, modul, atau job baru |
| `bug(<scope>)` / `fix(<scope>)` | `bug` | Bug, error, regression, atau test gagal |
| `refactor(<scope>)` | `enhancement` | Restructure kode tanpa ubah kontrak eksternal |
| `docs(<scope>)` | `documentation` | Dokumentasi, arsitektur, atau panduan repo |
| `chore(<scope>)` | `enhancement` / `documentation` | Konfigurasi, CI/CD, bootstrap, atau hygiene repo |

Cocokkan `Execution Skill` dengan skill yang tersedia di repo target (jika ada). Tentukan Model Plan sesuai tingkat kompleksitas task:
- Rendah (CRUD standar, docs, bug jelas): `Plan=Medium, Implement=Medium, Review=Medium/High`
- Menengah (multi-layer, migrasi modul, bug lintas layer): `Plan=High, Implement=Medium, Review=High`
- Tinggi (arsitektur baru, auth/security kritikal, kontrak lintas service): `Plan=High, Implement=High, Review=High`

### Tahap 3: Susun dan Review Draft Issue (1 per 1)

1. Ambil template yang sesuai:
   - Parent / Epic Issue: baca [`assets/parent-issue.template.md`](./assets/parent-issue.template.md)
   - Standalone / Sub-Issue: baca [`assets/execution-issue.template.md`](./assets/execution-issue.template.md)
2. Sesuaikan perintah verifikasi dan referensi lokal pada template dengan stack repo target. Sertakan hanya sub-bagian opsional yang relevan (**Skema Data / ERD** hanya bila mengakses/mengubah DB langsung; **Kontrak API Ringkas** diisi atau diekstrak dari spec BE bila endpoint spec berada di lokal/intranet atau untuk mode `autonomous`), lalu hapus bagian opsional yang tidak relevan.
3. Kirim draft ke user sebelum menjalankan `gh issue create`:
   - **Standalone / Sub-Issue tunggal:** tampilkan 1 draft utuh (judul, hierarki, assignee, daftar label termasuk ada/tidaknya `agent:ready`, link dokumen/tiket, serta isi body), lalu tunggu persetujuan atau revisi.
   - **Parent + Sub-Issues (multi-issue):**
     - Jika daftar pemecahan sub-issue belum dikunci di Tahap 1, tampilkan dulu peta singkat urutan judul (Parent + Sub-issue 1..N) untuk konfirmasi struktur.
     - **Tampilkan draft secara bertahap 1 per 1** dengan penanda progres (mis. `[Draft 1/4 — Parent Issue]`, lalu `[Draft 2/4 — Sub-issue 1]`, dst.). Setiap giliran cukup kirim **1 draft penuh** (metadata + isi body) lalu berhenti dan tunggu konfirmasi user (**setuju / revisi / skip**) sebelum menampilkan draft berikutnya.
     - **Dilarang** menumpuk seluruh body Parent dan semua Sub-Issue dalam satu pesan sekaligus, kecuali user secara eksplisit meminta *"tampilkan semua sekaligus"* atau *"langsung buat tanpa review per satu"*.
4. **Kapan publish dijalankan:** secara default, tunggu hingga **seluruh draft disetujui** baru jalankan `gh issue create` di Tahap 4 (agar revisi di sub-issue terakhir masih bisa diselaraskan ke Parent sebelum terpublish). Jika user secara eksplisit meminta *"publish tiap kali approve"*, jalankan `gh issue create` satu per satu segera setelah tiap draft disetujui.

### Tahap 4: Eksekusi dan Verifikasi di GitHub

Setelah draft disetujui, baca [`references/bot-and-labels.md`](./references/bot-and-labels.md) untuk aturan label `agent:*`, protokol komentar bot, dan perintah `gh` CLI:
1. Pastikan label `agent:*` yang dibutuhkan sudah ada di repo target. Jika belum ada, buat lebih dulu lewat `gh label create`.
2. Buat Parent Issue (jika ada), lalu buat semua Sub-Issues memakai `gh issue create`.
3. Tautkan setiap Sub-Issue ke Parent Issue lewat GitHub Sub-issues API (`POST repos/{owner}/{repo}/issues/<PARENT>/sub_issues`).
4. Verifikasi bahwa seluruh sub-issue tertaut dengan label dan assignee yang sesuai draft, lalu kirim semua link issue yang terbentuk ke user.

## Checklist Akhir

- [ ] Semua ambiguitas kontrak, skema data/ERD (bila menyentuh DB/API), dan scope sudah terjawab (khusus `autonomous`: tanpa celah ambigu).
- [ ] Draft issue sudah disetujui user sebelum dipublish ke GitHub.
- [ ] Assignee, hierarki (parent/sub-issue), dan link dokumen/tiket (jika ada) sudah terpasang.
- [ ] Bagian `Agent Metadata` dan `Pre-Human Review Gate` terpasang di setiap issue eksekusi dan sub-issue.
- [ ] Label `agent:ready` hanya dipasang pada issue `autonomous` yang memang siap langsung dijalankan.
- [ ] Penautan Sub-issues API, label, dan assignee sudah diverifikasi lewat `gh`.
