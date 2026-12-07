# Setup GitHub App Bot untuk Autonomous Agent (Gratis)

Saat autonomous agent memakai akun GitHub pribadi Anda sendiri, GitHub mengabaikan *self-mention* (notifikasi tidak masuk jika Anda me-mention username sendiri) dan Anda tidak bisa meng-approve PR buatan akun sendiri.

Solusi gratis dan sesuai standar keamanan GitHub adalah membuat **GitHub App** terpisah. GitHub App tidak memakan seat organisasi dan mengeluarkan *short-lived installation token* (berlaku 1 jam).

## 1. Buat GitHub App

1. Buka **Settings > Developer settings > GitHub Apps > New GitHub App**.
2. Isi informasi dasar:
   - **GitHub App name:** bebas dan unik global (misalnya `my-dev-agent`).
   - **Homepage URL:** URL profil GitHub atau repositori Anda.
   - **Webhook:** matikan centang **Active** (tidak butuh webhook server).
3. Atur **Permissions > Repository permissions**:
   - **Issues:** `Read and write`
   - **Pull requests:** `Read and write`
   - **Contents:** `Read and write` (jika bot juga melakukan `git push`; cukup `Read-only` jika push tetap memakai SSH lokal)
4. Simpan dengan klik **Create GitHub App**.

## 2. Ambil Kredensial dan Install ke Repo

1. Catat **App ID** di halaman **General**.
2. Scroll ke bagian **Private keys**, klik **Generate a private key**. Simpan file `.pem` di folder aman **di luar repositori git** (jangan pernah commit file `.pem`).
3. Jika App dibuat di akun pribadi dan akan dipasang ke organisasi lain, buka menu **Advanced** lalu klik **Make public** terlebih dahulu (ini tidak membuka kode repo maupun mengizinkan orang lain memakai bot tanpa file `.pem` Anda).
4. Buka menu **Install App**, pilih akun atau organisasi target, lalu pilih **Only select repositories** dan pilih repo yang diizinkan.
5. Catat **Installation ID** dari angka terakhir di URL browser (`.../installations/<INSTALLATION_ID>`).

## 3. Gunakan dengan `gh` CLI (`gh-token`)

Install extension `gh-token`:

```bash
gh extension install Link-/gh-token
```

### Contoh Helper di PowerShell (`$PROFILE`)

Simpan 3 variabel permanen di Windows User Environment (hanya sekali):

```powershell
[Environment]::SetEnvironmentVariable("GH_BOT_APP_ID", "<APP_ID>", "User")
[Environment]::SetEnvironmentVariable("GH_BOT_INSTALLATION_ID", "<INSTALLATION_ID>", "User")
[Environment]::SetEnvironmentVariable("GH_BOT_KEY_PATH", "C:\path\to\app.pem", "User")
```

Tambahkan fungsi `gh-bot` ke `$PROFILE`:

```powershell
function gh-bot {
  $env:GH_TOKEN = (gh token generate --app-id $env:GH_BOT_APP_ID --installation-id $env:GH_BOT_INSTALLATION_ID --key $env:GH_BOT_KEY_PATH --token-only)
  try {
    & gh @args
  } finally {
    Remove-Item Env:GH_TOKEN -ErrorAction SilentlyContinue
  }
}
```

### Contoh Helper di Bash / Zsh (`~/.bashrc` atau `~/.zshrc`)

```bash
gh-bot() {
  local token
  token="$(gh token generate --app-id "$GH_BOT_APP_ID" --installation-id "$GH_BOT_INSTALLATION_ID" --key "$GH_BOT_KEY_PATH" --token-only)"
  GH_TOKEN="$token" gh "$@"
}
```

### Verifikasi

```bash
gh-bot api installation/repositories --jq '.repositories[].full_name'
```

Jika nama repositori target muncul, bot siap digunakan untuk komentar klarifikasi (`<!-- agent:question -->`), pembaruan label, dan pembuatan PR.

## 4. Opsi Lanjutan: Tanam di Server + MCP

Jika bot dipakai bersama satu tim atau dijalankan oleh scheduler 24/7, simpan `APP_ID`, `INSTALLATION_ID`, dan file `.pem` di satu server internal lalu bungkus aksi bot (`comment_issue`, `set_labels`, `create_pr`, `read_issue_thread`) sebagai MCP Server dengan cache token maksimal 50 menit di memori. Dengan begitu file `.pem` tidak perlu disebar ke laptop developer.
