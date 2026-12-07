# Label State Machine, Protokol Bot, dan Prosedur `gh` CLI

Referensi untuk fase pembuatan issue, penautan sub-issue, serta kontrak komunikasi antara agent, bot GitHub App, dan scheduler pada repositori GitHub mana saja.

## 1. Label State Machine

| Label | Makna | Aturan Transisi |
| :--- | :--- | :--- |
| `agent:ready` | Issue siap diambil oleh autonomous agent atau scheduler. | Pasang hanya untuk mode `autonomous` yang siap langsung jalan. Jangan pasang pada mode `harness`. |
| `agent:in-progress` | Agent sedang mengerjakan issue ini. Scheduler wajib melewati issue ini. | Dipasang agent saat mulai bekerja atau saat resume setelah dijawab manusia. |
| `agent:needs-input` | Agent berhenti menunggu klarifikasi manusia. | Dipasang agent setelah mengirim komentar `<!-- agent:question -->`. Scheduler hanya boleh resume jika komentar terakhir berasal dari manusia (bukan bot dan tidak memuat `<!-- agent:... -->`). |
| `agent:in-review` | Lolos *Pre-Human Review Gate* dan PR sudah dibuka untuk review manusia. | Dipasang agent setelah membuka PR dengan reviewer manusia. |

### Bootstrap Label (Jika Belum Ada di Repo Target)

Jika repo belum memiliki 4 label di atas, jalankan perintah ini (aman dijalankan berulang karena memakai `--force`):

```bash
gh label create "agent:ready" --color "0E8A16" --description "Siap diambil oleh autonomous agent / scheduler" --force
gh label create "agent:in-progress" --color "FBCA04" --description "Sedang dikerjakan oleh agent (scheduler skip)" --force
gh label create "agent:needs-input" --color "D93F0B" --description "Agent berhenti menunggu klarifikasi manusia" --force
gh label create "agent:in-review" --color "5319E7" --description "Lolos Agent Reviewer Gate, PR siap review manusia" --force
```

### Isolasi Kepemilikan Antar Developer (Filter `--assignee`)

Empat label di atas bersifat bersama untuk seluruh repo. Agar scheduler milik satu developer tidak mengambil issue milik developer lain, scheduler wajib menyaring berdasarkan `--assignee`:

```bash
# Ambil antrean baru milik developer terkait
gh issue list --assignee <github_username> --label "agent:ready"

# Cek issue milik developer terkait yang menunggu balasan
gh issue list --assignee <github_username> --label "agent:needs-input"
```

Saat mengambil satu issue, segera ubah label `agent:ready` menjadi `agent:in-progress` sebelum mulai bekerja untuk mencegah tabrakan jika ada lebih dari satu runner aktif.

## 2. Protokol Komentar Bot (Mode `autonomous`)

Saat agent di mode `autonomous` perlu bertanya atau melapor di GitHub:
1. Pakai identitas GitHub App Bot (`gh-bot` atau MCP bot) supaya mention `@<github_username>` memicu notifikasi GitHub native.
2. Taruh marker HTML di baris pertama agar scheduler bisa membedakan komentar agent dan komentar manusia secara pasti:
   - Pertanyaan klarifikasi: `<!-- agent:question -->`
   - Laporan review atau status: `<!-- agent:status -->`

Contoh komentar pertanyaan:
```markdown
<!-- agent:question -->
🤖 **[Agent Question]** @<github_username>

Sebelum melanjutkan implementasi, butuh konfirmasi untuk hal berikut:
1. ...
2. ...

Balas komentar ini untuk melanjutkan eksekusi otomatis.
```

## 3. Prosedur Eksekusi dan Verifikasi via `gh` CLI

Semua perintah `gh api` berikut menggunakan placeholder `{owner}/{repo}` bawaan GitHub CLI yang otomatis mengikuti repositori git aktif.

### A. Buat Issue (Standalone, Parent, atau Sub-Issue)
```bash
gh issue create \
  --title "<type>(<scope>): <judul singkat>" \
  --body-file <path_to_body_md> \
  --label "<label>" \
  --assignee "<assignee_or_@me>"
```
Hilangkan flag `--assignee` jika user memilih kosong, dan ulangi `--label` jika label lebih dari satu. Di PowerShell, bisa juga memakai `--body $body` dengan here-string `@' ... '@`.

### B. Tautkan Sub-Issue ke Parent Issue (GitHub Sub-issues API)
Pakai perintah ini untuk menautkan setiap child baru ke Parent Issue yang baru dibuat, atau menautkan Sub-Issue baru ke Parent Issue yang sudah ada (`#<PARENT_NUM>`):

```bash
# Ambil database ID dari child issue
gh api "repos/{owner}/{repo}/issues/<CHILD_NUM>" --jq .id

# Tautkan ke parent issue
gh api "repos/{owner}/{repo}/issues/<PARENT_NUM>/sub_issues" -X POST -F "sub_issue_id=<CHILD_DB_ID>"
```

### C. Verifikasi Setelah Pembuatan
Pastikan seluruh sub-issue tertaut dan metadata (label serta assignee) sesuai draft:
```bash
gh api "repos/{owner}/{repo}/issues/<PARENT_NUM>/sub_issues" --jq '.[].number'
gh issue view <ISSUE_NUM> --json number,title,labels,assignees
```
