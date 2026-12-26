# STO App — Collaborative Stock Opname

Aplikasi Stock Opname berbasis React/Vite + TypeScript dan Python FastAPI. Database backend tetap menjadi sumber data utama; Google Sheets digunakan sebagai pusat rekap otomatis (Opsi A).

## Paket aplikasi
Paket lengkap versi integrasi Google Sheets disertakan terpisah sebagai ZIP pada percakapan ini: `STO_App_Google_Sheets_Integrated.zip`.

## Arsitektur
- Operator melakukan input melalui aplikasi.
- FastAPI menyimpan transaksi ke database terlebih dahulu.
- Worker backend mengirim salinan transaksi ke Google Sheets.
- Gangguan Google Sheets tidak membatalkan transaksi; transaksi tetap berada dalam antrean dan dicoba ulang.
- ID transaksi unik mencegah penambahan ulang saat retry.

## Google Sheets
Konfigurasi dilakukan di `backend/.env`:
```env
GOOGLE_SHEETS_ENABLED=true
GOOGLE_SHEETS_SPREADSHEET_ID=ID_SPREADSHEET_ANDA
GOOGLE_SHEETS_WORKSHEET=TRANSAKSI_STO
GOOGLE_SERVICE_ACCOUNT_FILE=service-account.json
GOOGLE_SHEETS_POLL_SECONDS=10
```

Aktifkan Google Sheets API dan Google Drive API, buat Service Account, simpan key JSON sebagai `backend/service-account.json`, lalu bagikan spreadsheet ke alamat `client_email` service account sebagai Editor. Jangan pernah commit key JSON ke GitHub.

Tab laporan yang disiapkan otomatis: `TRANSAKSI_STO`, `MASTER_PART`, `REKAP_LINE`, `GAP_STOCK`, dan `DASHBOARD`.

## Endpoint sinkronisasi
- `GET /api/v1/sync/status` — status konfigurasi dan antrean.
- `POST /api/v1/sync/run` — proses antrean secara manual.
- Worker backend juga memproses antrean otomatis.

## Menjalankan aplikasi
Ekstrak ZIP, pastikan Node.js 20+ dan Python 3.11+ tersedia, lalu jalankan `START-STO.bat`. Buka `http://localhost:3000`; API docs di `http://localhost:8000/docs`.

**Uji 5–10 transaksi sampel terlebih dahulu sebelum memasukkan data STO produksi.** Backup database secara berkala. Google Sheets adalah salinan laporan, bukan database utama.
