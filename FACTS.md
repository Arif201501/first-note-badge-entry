# FIRST NOTE — Fakta on-chain (verifikasi 7 Des 2026 ~12:00 WIB)

Sumber: `~/workspace/makefun/first-note-status.md`,
`~/workspace/makefun/pv_register_firstnote.json`,
`~/workspace/makefun/pv_checkin_firstnote.json`,
`~/workspace/makefun/riset-first-note-badge-20261207.md`.
Tidak ada transaksi yang di-broadcast oleh subagent persiapan ini — hanya
pembacaan file preview yang sudah ada.

## Dompet

- Alamat: `0xEc8D1196EdA3a9e8f0A38c66597f3d2b65a3139E` (Agentic wallet, dipakai Agent Cards)
- Agent ID: `sickboyx` — `handleOf()` di registry SPACE ID Agent ID
  `0x60b9262456de011f7d15a54cdd8c48baaa8b022f` mengembalikan `sickboyx`
- Saldo BNB saat eksekusi: 0.0007329 BNB; gas 0.05 gwei

## register() — PreludeRegistry

- Kontrak: `0xeA2FC84d8B87cB8CbCd27bda65761625BB7dB678` (Sourcify exact match)
- Tx: `0xcca8b300ccd36b972fcc1665eaf7ff40399a8acf02f6cf35645b4470c92234c1`
- Blok: 137894792 — gas dipakai: 107.959
- Hasil: Pass ERC721 **#1048** ke dompet; `isRegistered=1`, `passOf=1048`, `count=1048`
- Cek preview: `pv_register_firstnote.json` — simulationCode `000000000`,
  simulationErrorDetail `null`, riskDetails kosong, balance change +1 ERC721
  tokenId `0x418` (= 1048 desimal, terverifikasi hitung) ke alamat dompet,
  action `0x1aa3a008`, contractAddress cocok dengan PreludeRegistry. ✅ KONSISTEN.

## checkIn() — Soundcheck

- Kontrak: `0xf29BB5C9266e4bD829be23cC9878e241fb85DD71` (Sourcify exact match)
- Tx: `0x9835a87dd79e39656c6a3be33852cff73b8491f4569cbe691d083bfef2a45b1a`
- Blok: 137894859 — gas dipakai: 173.422
- Hasil: Badge NFT **#617** (FIRST NOTE) ke dompet; `streakOf=1`, `hasPass=1`
- Cek preview: `pv_checkin_firstnote.json` — simulationCode `000000000`,
  simulationErrorDetail `null`, riskDetails kosong, balance change +1 ERC721
  tokenId `0x269` (= 617 desimal, terverifikasi hitung) ke alamat dompet,
  action `0x183ff085`, contractAddress cocok dengan Soundcheck. ✅ KONSISTEN.

## Melodi

Dihitung dari resep publik situs (keccak-256 dari 20 byte alamat; skala
C-major pentatonik [C4 D4 E4 G4 A4 C5 D5 E5 G5 A5]):

**A5(1) D5(0.5) C4(1) G4(0.5) G5(0.5) D5(1) G4(0.5) D5(0.5)**

Wajib cocok dengan yang tampil di screenshot passport.

## Biaya

Total gas kedua tx ~0.0000141 BNB (~$0,009). Tidak ada pembelian, tidak ada
KYC. Sale Pass 12 Des (berbayar) TIDAK diikuti.

## Lomba

- Slug: `u-akun-cuan-first-note-badge-presentation-sprint-43a29b52`
- Hadiah: $7,50 (juara 1 $2; 2–5 $1; 6–8 $0,50); 8 tempat bayar; 552 peserta
  (cek live 7 Des 11:47 WIB) → peluang terukur 8/552 ≈ 1,45%
- Tutup: **8 Des 2026 13:00 WIB** (06:00 UTC)
- Kuota 7 Des: sudah 4 terpakai (One Line 07:16, Drop It 13:00, news-image
  16:00, point-click 19:30) — badge ini slot ke-5 kalau submit malam ini;
  kalau screenshot belum masuk, submit besok pagi dengan kuota baru.
