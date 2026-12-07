---
name: issue-architect
description: >-
  Membuat GitHub Issue (standalone, parent/epic, atau sub-issue) terstruktur di
  repositori mana saja secara interaktif bersama user (interview ringan,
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
5. Scope, kontrak, dan `Development Mode`: tentukan apakah tahap implementasi dikerjakan secara `autonomous` (agent/scheduler) atau `harness` (interaktif di IDE), lalu kunci area/service terdampak, kontrak/edge case, dan base branch PR.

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

### Tahap 3: Susun dan Kirim Draft Issue

1. Ambil template yang sesuai:
   - Parent / Epic Issue: baca [`assets/parent-issue.template.md`](./assets/parent-issue.template.md)
   - Standalone / Sub-Issue: baca [`assets/execution-issue.template.md`](./assets/execution-issue.template.md)
2. Sesuaikan perintah verifikasi dan referensi lokal pada template dengan stack repo target.
3. Kirim draft ke user sebelum menjalankan `gh issue create`. Tampilkan judul, hierarki (`Standalone`, `Parent`, atau `Sub-issue dari #<num>`), assignee, daftar label (termasuk ada atau tidaknya `agent:ready`), link dokumen/tiket, serta isi body draft (atau ringkasan terstruktur plus detail per sub-issue untuk Parent).
4. Tunggu persetujuan atau revisi dari user. Jangan jalankan `gh issue create` sebelum draft disetujui, kecuali user memang meminta langsung dibuat tanpa review draft.

### Tahap 4: Eksekusi dan Verifikasi di GitHub

Setelah draft disetujui, baca [`references/bot-and-labels.md`](./references/bot-and-labels.md) untuk aturan label `agent:*`, protokol komentar bot, dan perintah `gh` CLI:
1. Pastikan label `agent:*` yang dibutuhkan sudah ada di repo target. Jika belum ada, buat lebih dulu lewat `gh label create`.
2. Buat Parent Issue (jika ada), lalu buat semua Sub-Issues memakai `gh issue create`.
3. Tautkan setiap Sub-Issue ke Parent Issue lewat GitHub Sub-issues API (`POST repos/{owner}/{repo}/issues/<PARENT>/sub_issues`).
4. Verifikasi bahwa seluruh sub-issue tertaut dengan label dan assignee yang sesuai draft, lalu kirim semua link issue yang terbentuk ke user.

## Checklist Akhir

- [ ] Semua ambiguitas kontrak dan scope sudah terjawab (khusus `autonomous`: tanpa celah ambigu).
- [ ] Draft issue sudah disetujui user sebelum dipublish ke GitHub.
- [ ] Assignee, hierarki (parent/sub-issue), dan link dokumen/tiket (jika ada) sudah terpasang.
- [ ] Bagian `Agent Metadata` dan `Pre-Human Review Gate` terpasang di setiap issue eksekusi dan sub-issue.
- [ ] Label `agent:ready` hanya dipasang pada issue `autonomous` yang memang siap langsung dijalankan.
- [ ] Penautan Sub-issues API, label, dan assignee sudah diverifikasi lewat `gh`.
