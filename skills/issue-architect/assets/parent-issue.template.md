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

## Tahapan Pengerjaan (Execution Waves & Sub-Issues)

### Wave 1 *(Paralel / Foundation — tanpa blocker)*
1. `<Judul / ringkasan sub-issue 1>` — Mode: `autonomous` | `harness`
2. `<Judul / ringkasan sub-issue 2>` — Mode: `autonomous` | `harness`

### Wave 2 *(Menunggu Wave 1 selesai)*
3. `<Judul / ringkasan sub-issue 3>` — Mode: `autonomous` | `harness` | Blocked by: `#<num>` *(atau nama sub-issue Wave 1)*

## Kriteria Selesai (Definition of Done)

- Seluruh sub-issue selesai dan di-merge.
- Seluruh *Pre-Human Review Gate* pada tiap sub-issue terpenuhi.
- Seluruh perintah verifikasi repo (test, lint/vet, build) lulus tanpa error.
