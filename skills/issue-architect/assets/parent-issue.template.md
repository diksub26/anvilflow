## Ringkasan

<Jelaskan tujuan utama dan ruang lingkup epic/parent issue secara ringkas.>

## Latar Belakang

- <Alasan bisnis / teknis utama>

## Referensi dan Tiket Terkait

- **Tiket (Asana / Jira / Linear):** <URL tiket atau `-` jika tidak ada>
- **Dokumen / Desain:** <URL dokumen/PRD/Figma/ERD atau `-` jika tidak ada>
- **Issue / PR Terkait:** <`#<num>` atau `-`>

## Strategi Branching dan PR

- **Base Branch:** `<default_branch_atau_epic_branch>`
- **Aturan PR:** Setiap sub-issue dikerjakan di branch terpisah dan membuka PR ke base branch di atas.

## Tahapan Pengerjaan (Sub-Issues)

1. `<Judul / ringkasan sub-issue 1>` (Development Mode: `autonomous` | `harness`)
2. `<Judul / ringkasan sub-issue 2>` (Development Mode: `autonomous` | `harness`)

## Kriteria Selesai (Definition of Done)

- Seluruh sub-issue selesai dan di-merge.
- Seluruh *Pre-Human Review Gate* pada tiap sub-issue terpenuhi.
- Seluruh perintah verifikasi repo (test, lint/vet, build) lulus tanpa error.
