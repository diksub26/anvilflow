# Anvilflow

Kumpulan agent skills untuk workflow Software Development Life Cycle (SDLC): mulai dari perancangan issue, implementasi (otonom maupun interaktif), review, sampai rilis.

Seluruh skill di repositori ini mengikuti standar terbuka [Agent Skills (`agentskills.io`)](https://agentskills.io) sehingga bisa dipakai lintas AI IDE dan agent CLI (Antigravity, Cursor, Claude Code, Codex, dan lainnya).

## Katalog Skill

| Skill | Fungsi | Path |
| :--- | :--- | :--- |
| **`issue-architect`** | Membuat GitHub Issue (standalone, parent/epic, atau sub-issue) secara interaktif melalui interview singkat, review draft sebelum publish, penentuan `Development Mode` (`autonomous` vs `harness`), model routing plan, dan checklist wajib *Pre-Human Review Gate*. | [`skills/issue-architect/`](./skills/issue-architect/SKILL.md) |

## Instalasi

Install satu skill secara global (direkomendasikan agar bisa dipakai di semua project):

```bash
npx skills add diksub26/anvilflow@issue-architect -g
```

Atau install seluruh skill di repositori ini:

```bash
npx skills add diksub26/anvilflow -g
```

## Prasyarat (`issue-architect`)

### Wajib
1. **GitHub CLI (`gh`)** terinstall dan sudah login (`gh auth login`) dengan akses tulis ke repositori target.
2. **4 label state machine** di repositori target (`agent:ready`, `agent:in-progress`, `agent:needs-input`, `agent:in-review`). Skill `issue-architect` dapat membuatkan label ini otomatis jika belum tersedia.

### Opsional (Untuk Mode `autonomous` dengan Notifikasi Native GitHub)
Jika nanti Anda menjalankan autonomous agent atau scheduler yang perlu bertanya lewat komentar GitHub dan memicu notifikasi saat me-mention akun Anda sendiri, gunakan **GitHub App Bot** gratis. Panduan lengkapnya ada di [`docs/github-app-bot-setup.md`](./docs/github-app-bot-setup.md).

## Struktur Repositori

```text
anvilflow/
├── README.md                          # Dokumentasi utama untuk manusia
├── LICENSE                            # MIT License
├── docs/
│   └── github-app-bot-setup.md        # Panduan setup GitHub App Bot (opsional)
└── skills/
    └── issue-architect/
        ├── SKILL.md                   # Alur kerja inti untuk agent
        ├── references/                # Referensi on-demand (interview, label, bot, gh CLI)
        └── assets/                    # Template Parent Issue & Execution Issue
```

## Lisensi

[MIT](./LICENSE)
