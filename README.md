# Bug Bounty Skills Dexa

Kumpulan 15 skill untuk membantu riset bug bounty Web3: memilih target, mengaudit Solidity atau Solana, membuat PoC lokal, dan memeriksa laporan. Repo ini **private** dan dibagikan melalui undangan GitHub.

## Akses repo private

Terima undangan kolaborator GitHub lebih dulu. Gunakan akun yang menerima undangan saat menjalankan `git clone`:

```bash
git clone https://github.com/Dexanode/bug-bounty-skill-dexa.git
cd bug-bounty-skill-dexa
```

Jika muncul `Repository not found`, pastikan undangan sudah diterima dan akun GitHub yang aktif memiliki akses.

## Pakai di Codex

Salin skill yang dibutuhkan ke direktori skill Codex. Salin **seluruh folder** agar file `references/` tetap terbawa, lalu mulai chat baru dan sebutkan nama skill serta targetnya.

```bash
mkdir -p ~/.codex/skills
cp -R skills/bug-bounty-triage ~/.codex/skills/
```

Contoh prompt: `Pakai $bug-bounty-triage untuk cek scope program <URL> dan rangkum peluang auditnya.`

Untuk memasang semua skill sekaligus:

```bash
cp -R skills/. ~/.codex/skills/
```

Bila `$CODEX_HOME` diatur ke lokasi lain, gunakan `$CODEX_HOME/skills/` sebagai tujuan salin.

## Pakai di Muse Code

Panduan ini untuk **Muse Code**, agent coding yang mendukung format `SKILL.md`. Dari folder repo yang sudah di-clone, validasi dan instal skill yang diperlukan:

```bash
muse skills validate ./skills/bug-bounty-triage
muse skills install ./skills/bug-bounty-triage --scope user
muse skills list
muse skills inspect bug-bounty-triage
```

Untuk menginstal semua skill ke akun Muse Code:

```bash
for skill in skills/*; do muse skills validate "$skill" && muse skills install "$skill" --scope user; done
```

Di sesi Muse Code, ketik `/skills` untuk melihat skill yang tersedia, lalu jalankan `/bug-bounty-triage` atau minta Muse memakai skill tersebut dalam prompt. Setelah menambah skill saat sesi sedang berjalan, gunakan `/skills reload` bila belum muncul. Muse Code juga dapat membaca skill pribadi Codex dari `~/.codex/skills/` secara default; jika skill sudah terpasang di sana, cek dengan `muse skills list` sebelum memasang salinan kedua.

## Pilih skill

Mulai dari skill alur kerja, lalu buka skill teknis sesuai permukaan target. Anda tidak perlu memasang semuanya.

### Alur kerja

| Kebutuhan | Skill |
| --- | --- |
| Memilih target, memeriksa scope dan duplikasi | [`bug-bounty-triage`](skills/bug-bounty-triage/SKILL.md) |
| Mengelola alur riset bounty Web3 | [`web3-bounty-ops`](skills/web3-bounty-ops/SKILL.md) |
| Audit umum Web3 dan web/API | [`agent-bug-bounty`](skills/agent-bug-bounty/SKILL.md) |
| Review manual kontrak Solidity | [`solidity-bounty-audit`](skills/solidity-bounty-audit/SKILL.md) |
| Audit Solana/Anchor umum | [`solana-bounty-workflow`](skills/solana-bounty-workflow/SKILL.md) |
| Catatan Solana dengan contoh marginfi-v2 | [`solana-bounty-hunting`](skills/solana-bounty-hunting/SKILL.md) |
| PoC pada fork Foundry | [`foundry-fork-poc`](skills/foundry-fork-poc/SKILL.md) |
| Pengujian invariant Foundry | [`foundry-invariant-harness`](skills/foundry-invariant-harness/SKILL.md) |
| Audit cakupan epoch lock | [`epoch-lock-scoping-audit`](skills/epoch-lock-scoping-audit/SKILL.md) |
| Review draft laporan sebelum dikirim | [`bounty-report-review`](skills/bounty-report-review/SKILL.md) |

### Teknik khusus

| Kebutuhan | Skill |
| --- | --- |
| Pola ekonomi DeFi, oracle, vault, dan bridge | [`defi-attack-patterns`](skills/defi-attack-patterns/SKILL.md) |
| Kelas bug Solidity/EVM dan pembuktian prasyarat | [`smart-contract-vulnerabilities`](skills/smart-contract-vulnerabilities/SKILL.md) |
| Otorisasi API, BOLA/IDOR, dan mass assignment | [`api-authorization-and-bola`](skills/api-authorization-and-bola/SKILL.md) |
| Celah alur bisnis, akuntansi, dan transisi status | [`business-logic-vulnerabilities`](skills/business-logic-vulnerabilities/SKILL.md) |
| Pemetaan endpoint dari SPA, bundle, dan dokumentasi API | [`spa-api-recon`](skills/spa-api-recon/SKILL.md) |

## Contoh penggunaan

- `Pakai $solidity-bounty-audit untuk review repo <URL> pada commit <SHA>. Mulai dari aturan program dan known issues.`
- `Pakai $foundry-fork-poc untuk membuktikan kandidat ini di fork lokal. Jangan kirim transaksi mainnet.`
- `Pakai $bounty-report-review untuk cek scope, bukti, dan langkah reproduksi pada draft ini.`
- `Pakai $spa-api-recon untuk petakan endpoint dari aplikasi <URL>, lalu gunakan $api-authorization-and-bola pada endpoint yang terkonfirmasi.`

## Batas penggunaan

Gunakan hanya pada aset milik sendiri atau program yang mengizinkan pengujian. Verifikasi ulang scope, aturan, versi kode, dan data live sebelum mengikuti catatan teknis di dalam skill. Path lokal, harga, dan temuan program tertentu adalah contoh historis. Siapkan PoC dan laporan secara lokal; publikasi atau pengiriman mengikuti persetujuan pengguna dan aturan program.

## Feedback untuk pengguna yang diundang

Setelah mencoba skill, buka [form feedback](https://github.com/Dexanode/bug-bounty-skill-dexa/issues/new?template=feedback.yml) dan ceritakan skill yang dipakai, tugasnya, apa yang membantu atau membingungkan, serta saran perbaikan. Form ini memakai GitHub Issues di repo private, jadi gunakan akun yang telah menerima undangan. Jangan masukkan kredensial, data pribadi, atau detail temuan bounty yang belum boleh dibagikan.
