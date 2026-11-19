# Bug Bounty Skills Dexa

Kumpulan 15 skill untuk membantu riset bug bounty Web3: memilih target, mengaudit Solidity atau Solana, membuat PoC lokal, dan memeriksa laporan. Repo ini **private** dan dibagikan melalui undangan GitHub.

## Akses dan instalasi

1. Terima undangan kolaborator dari GitHub. Pastikan akun GitHub yang dipakai untuk `git clone` adalah akun yang menerima undangan.
2. Clone repo dan salin skill yang dibutuhkan ke direktori skill Codex. Salin **seluruh folder** agar file `references/` tetap terbawa.
3. Mulai chat Codex baru, lalu sebutkan nama skill dan target yang ingin dikerjakan.

```bash
git clone https://github.com/Dexanode/bug-bounty-skill-dexa.git
mkdir -p ~/.codex/skills
cp -R bug-bounty-skill-dexa/skills/bug-bounty-triage ~/.codex/skills/
```

Contoh prompt: `Pakai $bug-bounty-triage untuk cek scope program <URL> dan rangkum peluang auditnya.`

Untuk memasang semua skill sekaligus:

```bash
cp -R bug-bounty-skill-dexa/skills/. ~/.codex/skills/
```

Jika clone meminta login atau menghasilkan `Repository not found`, periksa apakah undangan sudah diterima dan akun GitHub yang aktif punya akses ke repo private ini. Bila `$CODEX_HOME` diatur ke lokasi lain, gunakan `$CODEX_HOME/skills/` sebagai tujuan salin.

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
