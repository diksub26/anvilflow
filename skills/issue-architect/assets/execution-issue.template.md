## Agent Metadata

- **Type:** `feat` | `bug` | `refactor` | `chore` | `docs`
- **Development Mode:** `autonomous` | `harness` *(cara pengerjaan tahap implementasi setelah issue terbit)*
- **Target Scope:** `<service / modul / package / repo>`
- **Execution Skill:** `<nama skill lokal repo jika ada, atau ->`
- **Model Plan:** Plan=`High`, Implement=`Medium`, Review=`High`
- **Reviewer / Owner:** `@<github_username>`

## Ringkasan dan Konteks

<Jelaskan masalah/tujuan secara ringkas. Jika sub-issue, awali dengan: "Bagian dari #<parent_number>.">

## Referensi dan Tiket Terkait

- **Tiket (Asana / Jira / Linear):** <URL tiket atau `-` jika tidak ada>
- **Dokumen / Desain:** <URL dokumen/PRD/Figma/ERD atau `-` jika tidak ada>
- **Konteks Lokal Repo:** Rujuk `AGENTS.md`, `README.md`, atau aturan lokal modul/service terkait sebelum mulai.

## Ruang Lingkup

- <Deliverable / langkah konkret 1>
- <Deliverable / langkah konkret 2>

### Out of Scope
- <Hal yang secara eksplisit tidak dikerjakan pada issue ini>

## Kriteria Selesai (Acceptance Criteria)

- <Kondisi terukur 1>
- <Kondisi terukur 2>

## Pre-Human Review Gate (Wajib Lulus Sebelum PR ke Human)

- [ ] Security check: input/query aman dari injection, auth/otorisasi sesuai aturan repo, dan tidak ada secret atau credential bocor di kode maupun log.
- [ ] Automated test relevan lulus sesuai strategi testing repo (tanpa *false testing*).
- [ ] Repo verify: seluruh perintah verifikasi repo (test, lint/vet/typecheck, build) lulus dan dampak lintas modul/service sudah dicek.
- [ ] Agent PR review: zero blocker sebelum assign reviewer manusia.
