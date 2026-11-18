# Bug Bounty Skills Dexa

Kumpulan 10 skill untuk membantu alur bug bounty Web3, Solidity, Solana, PoC Foundry, dan review laporan. Materi berasal dari arsip ZIP yang diberikan pemilik repo. Banyak catatan teknis memuat contoh program dan kondisi pada waktu tertentu; selalu cek ulang scope, aturan, versi kode, dan data live sebelum dipakai.

## Mulai cepat

1. Clone repo ini.
2. Salin folder skill yang dibutuhkan dari `skills/` ke direktori skill agent Anda (untuk Codex: `$CODEX_HOME/skills/`, biasanya `~/.codex/skills/`). Setiap folder harus tetap berisi `SKILL.md` dan subfolder `references/` bila ada.
3. Mulai chat baru, lalu sebutkan nama skill dan target yang **diizinkan**. Contoh: `Pakai $bug-bounty-triage untuk cek scope program <URL>, lalu rangkum apakah layak diaudit.`

```bash
git clone https://github.com/Dexanode/bug-bounty-skill-dexa.git
cp -R bug-bounty-skill-dexa/skills/bug-bounty-triage ~/.codex/skills/
```

## Pilih skill

| Kebutuhan | Skill |
| --- | --- |
| Memilih target, memeriksa scope dan duplikasi | `bug-bounty-triage` |
| Menjalankan alur operasional bounty Web3 | `web3-bounty-ops` |
| Alur umum audit Web3 dan web/API | `superagent-bug-bounty` |
| Review manual kontrak Solidity | `solidity-bounty-audit` |
| Audit Solana/Anchor umum | `solana-bounty-workflow` |
| Catatan audit Solana dengan contoh marginfi-v2 | `solana-bounty-hunting` |
| PoC pada fork Foundry | `foundry-fork-poc` |
| Pengujian invariant Foundry | `foundry-invariant-harness` |
| Audit bug cakupan epoch lock | `epoch-lock-scoping-audit` |
| Memeriksa draft laporan sebelum dikirim | `bounty-report-review` |

## Contoh permintaan

- `Pakai $solidity-bounty-audit untuk review repo <URL> pada commit <SHA>; mulai dari aturan program dan known issues.`
- `Pakai $foundry-fork-poc untuk buat PoC lokal dari kandidat ini. Jangan kirim transaksi mainnet.`
- `Pakai $bounty-report-review untuk cek draft ini terhadap scope, bukti, dan langkah reproduksi.`

Gunakan hanya pada aset milik sendiri atau program yang memberi izin. Siapkan laporan dan PoC secara lokal terlebih dahulu; publikasi atau pengiriman laporan mengikuti keputusan pengguna dan aturan program. Detail program, harga, path lokal, dan tool dalam skill adalah catatan historis, bukan jaminan masih berlaku.
