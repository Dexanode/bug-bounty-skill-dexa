---
name: epoch-lock-scoping-audit
description: Use when auditing a lock or escrow patch for scoping bugs.
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Epoch-Lock Scoping Audit

Metode mendeteksi patch lock/hold/escrow yang hanya menutup window degenerat N=1. Worked example: Morpheus SessionRouter stipend day-lock (PR #830/#833, patch Jul 2026).

## 1. Ekstrak invariant dari record insiden (bukan dari kode)
Invariant insiden Juli 2026: "Used consumer stake cannot be recycled inside the same UTC day to draw another stipend against the same MOR."
Patch yang ditulis untuk menegakkan invariant = diukur terhadap invariant YANG SAMA, bukan selera reporter.

## 2. Tes jendela lock: N=1 vs N besar
- Identifikasi variabel durasi N (hari/jam/epoch) dalam target.
- Pertanyaan kunci: "berapa banyak yang ke-lock sebagai fungsi dari N?"
- Red flag: lock konstan terhadap N (misal lock = konsumsi hari terakhir saja) padahal exposure tumbuh dengan N.
- Teknik: cari anchor `max(x, startOfWindow_)` / `min(x, endOfWindow_)` di perhitungan lock duration — anchor seperti ini diam-diam mendefinisikan ulang "periode" menjadi hanya window terakhir. Contoh: `sessionEnd_ - session.openedAt.max(startOfEndDay_)` → duration = dari 00:00 UTC hari terakhir saja (SessionRouter.sol:306).
- Fraksi lolos = (N-1)/N: makin panjang sesi, makin utuh modal bisa didaur ulang. Lock yang tidak skala dengan N = incomplete fix.
- Cek juga lock yang di-capped: `userStake.min(stipendToStake(lock_of_last_day_only))` (SessionRouter.sol:308).

## 3. Tes self-dealing
Eksploit harus bisa dilakukan tanpa counterparty (attacker = consumer + provider sekaligus, bid sendiri). Risk-free + repeatable = kandidat High, bukan teoretis.

## 4. Cek komentar-vs-kode
Komentar yang overclaim cakupan ("the epoch the stipend was drawn against" padahal kode hanya mengunci epoch terakhir) = ciri scoping bug, bukan keputusan desain yang disadari.

## 5. Kriteria putusan bug vs design
- BUG jika: (a) patch gagal menegakkan invariant yang justru ditulis untuk menegakkan; (b) komentar mengklaim lebih luas dari implementasi; (c) dampak tumbuh dengan N dan bisa di-self-deal; (d) tidak ada dokumen pengecualian yang disengaja.
- DESIGN jika: perilaku terdokumentasi eksplisit sebagai trade-off, dan invariant tidak menuntut sebaliknya.
- Kernel kebenaran yang jangan disalahpahami: stake untuk epoch yang SUDAH TUTUP memang boleh dilepas; yang wajib dikunci adalah eksposur epoch yang masih open.
- Gerbang waktu koheren boleh ada: pelepasan penuh jika close terlambat sampai window berganti itu sah (modal tidak bisa menggambar stipend di window yang sudah lewat).

## 6. Dedupe vs bug aslinya
Bug lama = timing pelepasan (late-close full refund). Bug baru = jumlah yang dikunci (lock hanya hari terakhir). Mekanisme berbeda = BUKAN duplicate, tapi WAJIB disebut keduanya di report agar jelas ini residual patch, bukan re-report.

## 7. Quantified impact
Over-issuance ≈ 2x stipend per unit modal per cycle; ceiling network-wide = daily draw budget (Morpheus: ~1% draw ≈ 25k MOR/hari, declining). Selalu kuantifikasi tokens + USD sesuai template program.

## Red flags cheat sheet
- `.max(windowStart)` / `.min(windowEnd)` di dalam perhitungan lock/hold duration
- Lock di-capped oleh nilai window terakhir
- Komentar "only while ... is still open" padahal anchor = end-of-session
- Patch lahir dari insiden kasus degenerat (N=1) lalu digeneralisasi tanpa tes N besar
- Close/reopen dalam 1 tx / 1 UTC day tidak dicek patch

## Output standar
file:line patch + kutip anchor line + fraksi lolos (N-1)/N + exploit path self-deal + invariant dilanggar (kutip verbatim dari incident record) + argumen bug-vs-design (komentar-vs-kode) + PoC shape (fork: open N-day session, claim, close mid-final-day, assert stake ≥ (N-1)/N kembali same-day, reopen).