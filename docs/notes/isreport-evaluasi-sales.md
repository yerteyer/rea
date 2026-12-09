# Reverse Engineering Note — ISReport ICM "Evaluasi Sales"

> Dokumentasi hasil bedah (reverse engineering) web internal reporting.
> Target: `https://bekicot.my.id/isreport/evaluasi-sales/`
> Dibuat: 2026-12-09 · Diperbarui otomatis tiap pagi (lihat bagian "Update Harian").

## 1. Ringkasan

Halaman ini adalah **form filter** dari aplikasi pelaporan internal retail bernama
**ISReport ICM (IGR)** — sistem monitoring operasional minimarket
(Indomaret / IGR / OMI / Klik). Halaman awal **bukan** halaman data; ia hanya
kerangka filter yang mengirim parameter ke `report.php`.

## 2. Stack Teknis (hasil observasi)

| Lapisan | Temuan | Bukti (evidence) |
|---|---|---|
| Server | Cloudflare proxy → origin PHP | header `server: cloudflare`, `x-powered-by: PHP/8.2.0` |
| Backend | **PHP 8.2** di atas **XAMPP (Windows)** — instance dev yang di-expose | path pada pesan error: `D:\xampp2\htdocs\isreport\...` |
| Frontend | Bootstrap 3, jQuery, jQuery-UI, bootstrap-datetimepicker | tag `<link>`/`<script>` di `../_/css`, `../_/js` |
| Pola | Tiap menu = folder PHP sendiri (`../sales-today`, dst.); form → `report.php` | href navbar + `action="report.php"` |
| Referensi internal | `http://192.168.235.124:8080/icm/isreport/`, `http://192.168.237.70/download` | link di halaman (akses LAN) |

> Catatan keamanan: instance ini meng-expose pesan `Warning` PHP (path absolut,
> nama variabel, nomor baris file seperti `filter-query.php`). Ini kebocoran
> informasi; idealnya `display_errors` dimatikan di produksi.

## 3. Form "Evaluasi Sales"

- **Method / action:** `GET` → `report.php`
- **Validasi klien:** rentang tanggal **maksimal 2 bulan** (`validateDateRange()`).
- **Tombol "export":** membangun URL `<report-type>.php?<semua-filter>` lalu redirect
  (lihat `getFilters()` + `#export-btn`).
- **Datetimepicker:** `startView:2, minView:2` (pilih bulan), `weekStart:1`.
  **Format tanggal yang BENAR: `YYYYMMDD`** (mis. `20261208`), TANPA strip.
  Format `YYYY-MM-DD` tetap balas 200 tetapi SALAH BACA rentang tanggal
  (periode tampil rusak `2---1-2026`) sehingga data tidak lengkap / salah.
  Selalu pakai `YYYYMMDD`.

### Parameter (query string ke report.php)

Periode: `tanggalMulai`, `tanggalSelesai`
Member: `namaMember`, `kodeMember`, `kodeMonitoringMember`, `jenisMember`,
`jenisMemberKlik`, `jenisTransaksi`, `Struk`
Outlet: `kodeOutlet`, `kodeSubOutlet`
Barang: `namaBarang`, `kodePLU`, `kodePLU1` (keluarkan PLU),
`kodeBarcode`, `kodeMonitoringPLU`, `kodeMonitoringSALESTYPE`,
`kodeDivisi`, `kodeDepartemen`, `kodeKategoriBarang`, `kodeTag`
Supplier: `kodeSupplier`, `namaSupplier`, `kodeMonitoringSupplier`
Lain: `statusTag`, `satuanJual`, `kodeLoyalty`, `kodeUniqueCB`, `kodeRedeem`,
`kodeCB`, `kodeCBUC`, `exportExcel` (On/Off), `jenisLaporan`, `jenisPareto`,
`report-type`

### Nilai enum yang terbaca

- **jenisMember:** `0 Karyawan`, `1 Wholesaler`, `2 Retailer`, `3 Hco`, `4 Omi`,
  `5 Institusi`, `6 Pribadi`, `7 Tmi`
- **Member (kategori):** All Member, All Member (Non Omi), Member Merah,
  Member Merah Only, Member Biru, Member Biru Only
- **Outlet:** Omi, Indomaret, Tmi, Spi, Horeka (+ All Outlet / All Sub Outlet)

## 4. Output `report.php` — "Evaluasi Sales per Tipe Outlet"

Kolom tabel hasil:

```
# | Outlet | Sub Outlet | Sales | Kontribusi (Sales Netto) |
Kode | Nama | Kode | Nama | Hari | Kunjungan | Member | Struk |
Produk | PLU | Qty in pcs | Gross | Netto | Margin (Rph) | Margin (%) | (%) | Grafik
```

Baris ringkasan: **Total** dan **Average**. Catatan kaki aplikasi:
- "Kolom Produk digunakan untuk menghitung produk mix."
- "Kolom PLU merupakan jumlah item produk yang terjual."
- "Laporan ini hanya alat bantu saja. Untuk laporan yang valid gunakan Laporan dari IAS atau EIS."

> **PENTING (koreksi):** Tanpa filter member/PLU, laporan mengembalikan Total=0.
> Dengan filter `kodeMember` dan/atau `kodePLU` DAN format tanggal `YYYYMMDD`,
> laporan mengembalikan **angka riil yang sama dengan sistem internal**
> (`192.168.235.124:8080`) — tervalidasi (mis. member KLLBO5 = Rp 6.094.850).
> `kodePLU` = match PLU PERSIS (nol depan diabaikan; potongan kode = 0 hasil).
> `jenisLaporan=2` menampilkan nama member. Gunakan itu untuk peta kode↔nama.

## 5. Peta Menu (modul aplikasi)

- **STORE:** Sales (Today/Yesterday/Per Jam), Evaluasi Sales (H-1, Today, Promo,
  Non-promo, Chart, Online, IGR→OMI, 3 Periode, Isaku), Kunjungan Member, Kasir,
  Mitra & I-Saku.
- **Member:** Master Member, Cek Data Member, Monitoring Checker, Aktivasi Kartu,
  History Transaksi, Poin, Hadiah/Gift.
- **Harga:** Perubahan Harga Pagi, Harga Belum Ada, Promo Lebih Mahal,
  Margin Negatif, Harga Nett.
- **INVENTORY / LPP:** Informasi Produk, Stock All, LPP vs Plano, LPP Saat Ini,
  Stock Harian, SO IC/Harian/Per Produk, Intransit, Transaksi (BO, PB Out vs BTB,
  Sortir vs Perubahan Status).
- **Monitoring:** Service Level, Berita Acara SO, Info PO, Cek PB vs PO, Antrian BPB,
  SLP H-1.
- **OMI & KLIK:** Evaluasi Sales Klik / PB IDM, Service Level PB, Monitoring PB,
  Sales Per Item.
- **OMI / PSP:** Picking, Retur, Faktur Pajak, Daftar Toko/Cluster, Rak DPD.
- **SUPPORT:** Cek Harga, Promo (Instore/Baru/Mati/YAD), Cashback HO, SPB & SLP,
  LPP vs Plano Minus/Plus (Toko/Gudang).
- **Admin:** DSI All Product, History BKL, TAG HANOX.

## 6. Cara menarik laporan (contoh)

```bash
curl -sS -G "https://bekicot.my.id/isreport/evaluasi-sales/report.php" \
  --data-urlencode "tanggalMulai=YYYYMMDD" \
  --data-urlencode "tanggalSelesai=YYYYMMDD" \
  --data-urlencode "kodeOutlet=" \
  --data-urlencode "jenisMember=" \
  --data-urlencode "jenisLaporan=1"
```

## 6B. GRUP ACUAN (reference tetap — dikonfirmasi user "List A")

Grup member & PLU tetap yang jadi acuan pemantauan ke depan. Tarik dengan
`jenisLaporan=2` (per member, ada nama), format tanggal `YYYYMMDD`.

**7 Member:**

| Kode | Nama |
|---|---|
| 952942 | Andi. Sk (tk. Andi Sk) |
| 99861 | Jefri Naldi (tk Allysa Jefri) |
| 951825 | Surya (tk. Surya Indah) |
| JP5563 | Nasril (tk Anas) |
| KLLBO5 | Aman ( Tk Maju Jaya 88 ) |
| GD7492 | Aroli Nazara |
| 955107 | Indra Yadi (tk. Indra Tanjung) |

**7 PLU (List A):** `0357410, 0357420, 1255490, 1600780, 1755330, 1658830, 1972710`

```
kodeMember=952942,99861,GD7492,KLLBO5,951825,JP5563,955107
kodePLU=0357410,0357420,1255490,1600780,1755330,1658830,1972710
```

Validasi (periode 01–08 Des 2026): KLLBO5 (Aman) = Rp 6.094.850, Total grup
Netto = Rp 68.024.550. Cocok dengan sistem internal `192.168.235.124:8080`.

## 7. Update Harian

Dipantau otomatis tiap pagi (scheduled task), periode **bulan berjalan s/d H-1**:
1. Struktur: ambil halaman form, deteksi perubahan menu / parameter / endpoint / versi PHP.
2. Angka grup acuan: query `report.php` `jenisLaporan=2` untuk 7 member + 7 PLU List A
   (format tanggal `YYYYMMDD`), catat Netto per member + Total grup ke log.

### Log Perubahan

| Tanggal | Perubahan terdeteksi |
|---|---|
| 2026-12-09 | Baseline awal dibuat. PHP 8.2 / XAMPP. |
| 2026-12-09 | KOREKSI: format tanggal yang benar `YYYYMMDD` (bukan `YYYY-MM-DD`). Dengan filter member/PLU, data riil keluar & cocok dgn sistem internal. kodePLU = exact match. jenisLaporan=2 = per member (ada nama). |
| 2026-12-09 | Grup acuan ditetapkan (List A): 7 member + 7 PLU. Pemantauan harian beralih ke grup ini, periode bulan berjalan s/d H-1. |
