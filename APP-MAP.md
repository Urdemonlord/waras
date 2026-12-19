# Peta Aplikasi WARAS

Tanggal: 19 Desember 2026
Basis: `main` `e6be35a` (22 November 2026), diverifikasi ulang terhadap GitHub `main` pada 19 Desember 2026. Saat verifikasi, `main` masih di commit yang sama, jadi tidak ada layar atau route yang ditambahkan sesudah 22 November 2026 dan belum masuk peta ini.

UI adalah halaman HTML statis di crate `waras-web`, ditanam ke biner dengan rust-embed dan disajikan oleh `waras-api`. Setiap layar punya satu file HTML dan satu file JS. Semua layar kecuali Portal Pasien memuat `js/app.js` sebagai kerangka bersama. Markup sidebar tidak dibuat oleh `app.js`: tautan navigasi diduplikasi di 25 file HTML pada tabel berikut, yaitu semua layar selain Masuk (`index.html`), termasuk Portal Pasien. `app.js` hanya mengatur perilaku shell dan menandai tautan aktif. Route halaman didaftarkan di `crates/waras-api/src/lib.rs` dan disajikan oleh `crates/waras-api/src/web.rs`.

| Layar/Route | Seksi/tombol utama | File pemilik |
|---|---|---|
| `/` dan `/index.html` Masuk | Formulir masuk ke WARAS | `crates/waras-web/assets/index.html`, `crates/waras-web/assets/js/login.js` |
| `/dashboard` Dashboard | Kunjungan 7 hari terakhir, tautan cepat | `crates/waras-web/assets/dashboard.html`, `crates/waras-web/assets/js/dashboard.js` |
| `/registrasi` Registrasi dan Antrean | Daftarkan pasien, antrean hari ini, pendaftaran hari ini | `crates/waras-web/assets/registrasi.html`, `crates/waras-web/assets/js/registrasi.js` |
| `/rme` Rekam Medis | Ringkasan pasien, tanda vital FHIR Observation | `crates/waras-web/assets/rme.html`, `crates/waras-web/assets/js/rme.js` |
| `/rawat-jalan` Rawat Jalan | Kunjungan rawat jalan hari ini | `crates/waras-web/assets/rawat_jalan.html`, `crates/waras-web/assets/js/rawat_jalan.js` |
| `/farmasi` Farmasi | Antrean e-resep, stok dan kedaluwarsa, obat racikan dan KFA | `crates/waras-web/assets/farmasi.html`, `crates/waras-web/assets/js/farmasi.js` |
| `/billing` Billing dan Kasir | Tagihan hari ini, pembayaran kasir | `crates/waras-web/assets/billing.html`, `crates/waras-web/assets/js/billing.js` |
| `/satusehat` SATUSEHAT | Resource FHIR prioritas, log validasi, mode offline | `crates/waras-web/assets/satusehat.html`, `crates/waras-web/assets/js/satusehat.js` |
| `/bpjs` BPJS Kesehatan | Terbitkan SEP, SEP hari ini, rujukan dan PCare | `crates/waras-web/assets/bpjs.html`, `crates/waras-web/assets/js/bpjs.js` |
| `/antrean-online` Antrean Online dan Aplicares | Antrean online Mobile JKN, Aplicares tempat tidur, alur antrean | `crates/waras-web/assets/antrean.html`, `crates/waras-web/assets/js/antrean.js` |
| `/igd` Instalasi Gawat Darurat | Triase baru, pasien IGD saat ini, observasi | `crates/waras-web/assets/igd.html`, `crates/waras-web/assets/js/igd.js` |
| `/ranap` Rawat Inap | Peta tempat tidur, ringkasan hunian, admisi baru | `crates/waras-web/assets/ranap.html`, `crates/waras-web/assets/js/ranap.js` |
| `/operasi` Kamar Operasi dan Bersalin | Jadwal baru, jadwal operasi hari ini, kamar bersalin | `crates/waras-web/assets/operasi.html`, `crates/waras-web/assets/js/operasi.js` |
| `/lab` Laboratorium | Permintaan baru, permintaan pemeriksaan hari ini, hasil | `crates/waras-web/assets/lab.html`, `crates/waras-web/assets/js/lab.js` |
| `/radiologi` Radiologi | Permintaan baru, permintaan pemeriksaan, penampil citra | `crates/waras-web/assets/radiologi.html`, `crates/waras-web/assets/js/radiologi.js` |
| `/casemix` Casemix dan Klaim INA-CBG | Grouping baru, berkas klaim, catatan klaim | `crates/waras-web/assets/casemix.html`, `crates/waras-web/assets/js/casemix.js` |
| `/hemodialisa` Hemodialisa | Sesi hari ini, jadwal sesi baru | `crates/waras-web/assets/hemodialisa.html`, `crates/waras-web/assets/js/hemodialisa.js` |
| `/transfusi` Unit Transfusi Darah | Permintaan transfusi, permintaan baru, crossmatch | `crates/waras-web/assets/transfusi.html`, `crates/waras-web/assets/js/transfusi.js` |
| `/gizi` Gizi Klinis | Asesmen gizi baru, diet aktif, diet baru | `crates/waras-web/assets/gizi.html`, `crates/waras-web/assets/js/gizi.js` |
| `/gigi` Rekam Medis Gigi | Odontogram, tindakan hari ini, daftar rekam gigi | `crates/waras-web/assets/gigi.html`, `crates/waras-web/assets/js/gigi.js` |
| `/portal` Portal Pasien | Janji berikutnya, antrean saya | `crates/waras-web/assets/portal.html`, `crates/waras-web/assets/js/portal.js` |
| `/api-publik` API Publik dan Integrasi | Kunci API, batas dan pemakaian, buat kunci baru | `crates/waras-web/assets/api_publik.html`, `crates/waras-web/assets/js/api_publik.js` |
| `/inventori` Inventori | Stok barang medis dan umum, barang baru, mutasi stok | `crates/waras-web/assets/inventori.html`, `crates/waras-web/assets/js/inventori.js` |
| `/kepegawaian` Kepegawaian | Daftar pegawai, pegawai baru, jadwal shift hari ini | `crates/waras-web/assets/kepegawaian.html`, `crates/waras-web/assets/js/kepegawaian.js` |
| `/laporan` Laporan dan SIRS | Kunjungan harian, 10 besar penyakit, SIRS RL1 RL2 RL3 | `crates/waras-web/assets/laporan.html`, `crates/waras-web/assets/js/laporan.js` |
| `/pengaturan` Pengaturan dan Audit Trail | Mode dan instalasi, peran dan hak akses, audit trail | `crates/waras-web/assets/pengaturan.html`, `crates/waras-web/assets/js/pengaturan.js` |
| Kerangka bersama | Perilaku shell dan penanda tautan aktif; bukan pemilik markup sidebar | `crates/waras-web/assets/js/app.js` |

## Backend/API

Route API `/api/...` didaftarkan di `crates/waras-api/src/lib.rs`. Router API publik `/public/v1/...` didefinisikan di `crates/waras-api/src/public_api.rs` dan di-merge dari `crates/waras-api/src/lib.rs`.

| Bagian | File pemilik |
|---|---|
| Handler inti: pasien, antrean, encounter, resep, obat, dashboard, invoice, audit | `crates/waras-api/src/handlers.rs` |
| Handler jembatan BPJS, SATUSEHAT, SEP, klaim, tempat tidur | `crates/waras-api/src/bridge_handlers.rs` |
| Handler Fase 3: IGD, rawat inap, operasi, lab, radiologi, casemix | `crates/waras-api/src/fase3_handlers.rs` |
| Handler Fase 4: hemodialisa, transfusi, gizi, gigi, inventori, kepegawaian, laporan, pengaturan, rawat jalan | `crates/waras-api/src/fase4_handlers.rs` |
| Portal pasien | `crates/waras-api/src/portal_handlers.rs` |
| API publik | `crates/waras-api/src/public_api.rs` |
| Kunci API | `crates/waras-api/src/api_key_handlers.rs` |
| Autentikasi | `crates/waras-api/src/auth.rs` |
| Penyajian UI statis dan fallback | `crates/waras-api/src/web.rs` |
| Worker latar | `crates/waras-api/src/worker.rs` |
| Klien jembatan BPJS dan SATUSEHAT | `crates/waras-bridge/src/lib.rs` |
| Logika inti: FHIR, casemix, dosis, nutrisi, keamanan, RBAC | `crates/waras-core/src/lib.rs` |
| Akses basis data | `crates/waras-db/src/lib.rs` |
| Penanaman aset UI | `crates/waras-web/src/lib.rs` |
| Titik masuk biner | `crates/waras/src/main.rs` |

Aturan: agent yang mengubah UI wajib memperbarui peta ini di perubahan yang sama.
