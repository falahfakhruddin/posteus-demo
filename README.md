# Demo app — Toko Bangunan (Inventori dan Kasir)

Frontend-only interactive dummy of the 11 Dec 2026 design (updated from 5 Dec) (Bahasa Indonesia, example data only).
No backend and no real store data: all state lives in the visitor's browser (localStorage key `posteus-demo-state`).

- **Live:** https://demo-toko-bangunan-inventori-dan-kasir-aplikasi-ny7jf5zhje.openbot.site (openbot.site, expires 4 Jan 2027 unless replaced)
- **Mirror:** https://falahfakhruddin.github.io/posteus-demo/ (public repo `falahfakhruddin/posteus-demo` holds only the built files)
- **Source:** this folder. Not the production `posteus` repo.

## Run, test, deploy
```sh
npm install
npm test          # 35 domain tests (vitest)
npm run dev       # local dev server
npm run build     # static build in dist/
```
Redeploy: copy `dist/` plus an empty `.nojekyll` into a clone of `posteus-demo`, commit, push to `main` (GitHub Pages serves `main` root).

## Layout
- `src/domain/` — pure logic (`domain.ts`), reports (`reports.ts`), Excel layout (`excel.ts`), example seed (`seed.ts`, dates relative to today), tests.
- `src/pages/bo.tsx` back office (Alur 1–4, 6, 7, 9 Retur), `src/pages/reports.tsx` (Alur 5 + report screens of Alur 1–3), `src/pages/pos.tsx` (Alur 8: Staf Depan + Kasir Pembayaran).
- `docs/usecases.md` — use cases the tests were written from.

## Test notes (for QA)
- Login: pick a role card, any password. Role switcher and **Reset data demo** are in the yellow bar at the top. No PIN any more.
- Staf Depan (Rizky): `#/kasir/nota` blank note (auto number, date, customer picker with "Tambah pelanggan baru" without a code,
  Buat Nota Baru / Cari Nota / Ubah Nota / Riwayat Nota). Typing in the item search shows the matching Daftar Barang list right under it (tap to add, Enter adds a single match, **Esc** back to the note); **F2** opens the full list `#/kasir/barang`.
  **F4** prints: "Mau dicetak apa?" Struk 80 mm or Faktur A5/A4 (10 items per page), stamped BELUM DIBAYAR.
  `#/kasir/riwayat` all notes, search by any part of the note number (ending matches first) or customer name, filters Semua hari ini / Belum dibayar / Lunas / Hutang,
  actions Ubah, Cetak ulang, Hapus (unpaid only, no reason). `#/kasir/ubah/<no>`: unpaid = items/qty/delivery editable; paid = items locked, only name/address/phone.
- Kasir Pembayaran (Ida): `#/kasir/bayar` Terima Pembayaran list (unpaid notes + SISA PEMBAYARAN RETUR `RTR-xxxx`), `#/kasir/bayar/<no>`
  left method list Tunai, Transfer Bank, QRIS, Kartu EDC, Deposit (Daftar Deposit picker by code), Hutang (limit panel, blocked above limit), Pisah bayar.
  One button "Terima dan tandai LUNAS" (Hutang: "Catat sebagai HUTANG"). Kasir cannot open note screens.
- Admin: Penjualan > Retur `#/penjualan/retur` (banner, required "Pembeli membawa nota asli", Tukar / Kembalikan, refund Uang tunai or Tambah ke Deposit).
- Other routes (hash): `#/dashboard`, `#/pembelian/po`, `#/pembelian/po/baru`, `#/pembelian/po/<no>`, `#/pembelian/surat-jalan`,
  `#/pembelian/laporan-hutang`, `#/penjualan/faktur`, `#/penjualan/piutang`, `#/penjualan/pembayaran-piutang`, `#/penjualan/deposit`,
  `#/pembayaran/laporan-hutang`, `#/pembayaran/hutang`, `#/pembayaran/laporan`, `#/stok/barang`, `#/stok/penyesuaian`, `#/stok/opname`,
  `#/laporan/pembelian` (tab Kontrol harga), `#/laporan/hutang`, `#/laporan/pembayaran-hutang`, `#/laporan/penjualan-harian`,
  `#/laporan/piutang`, `#/laporan/penjualan-per`, `#/master/{jenis|barang|gudang|supplier|pelanggan|bank}`, `#/akuntansi/coa`, `#/akuntansi/inisial`.
- Seed on load: customers C0001–C0006 with limits (C0005 limit Rp 3.000.000 for the limit-block test) and one counter customer without a code;
  3 unpaid notes + RTR-0002 sisa pembayaran waiting at the Kasir; Hutang notes; 2 returns; 5 POs Menunggu Verifikasi.
- Excel: "Ekspor Excel" on all 12 report screens, Admin only; file follows filters, all rows, header rows, typed numbers/dates, totals; Kontrol Harga = 2 sheets.
  Returns appear in sales reports on the return date (returned goods negative at the price paid, replacements at today's price).
- Inisial Sistem locks a month for the rest of the session (undo with Reset data demo).

## Limitations (dummy)
- Data is per browser; testers do not see each other's changes ("live" Riwayat Nota means live within one browser).
- No accounting journals, no real printing hardware (browser print dialog only), no Excel import, no stock movement history per item, no user management.
- Assumptions applied: Q-Z34 Hutang blocked above the limit; Q-Z35 Kasir cannot create/edit notes; Q-Z36 new counter customers get no code;
  Q-Z37 deleted numbers are not reused and edits/deletes are logged; Q-Z38 returns valued at the price paid; Q-Z39 refund order
  = reduce debt first, then restore deposit, then the rest as cash or deposit; Q-Z44 Kartu EDC kept; Q-Z45 faktur continues on page 2 after 10 items.
