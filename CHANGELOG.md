# Changelog

Semua perubahan penting pada paket **`smansage/dapodik-sdk`** (PHP & Laravel) akan didokumentasikan di file ini.

Format changelog ini mengacu pada [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/), dan proyek ini mematuhi [Semantic Versioning](https://semver.org/lang/id/).

---

## [1.2.0] - 2026-12-31

### Ditambahkan
- **`postNilaiBatch()`**: Helper pengiriman nilai e-Rapor secara batch/chunked dengan Guzzle keep-alive connection reuse, auto-retry error sementara, dan callback progress.

---

## [1.1.1] - 2026-12-30

### Keamanan (Security)
- **Validasi ketat `$endpoint` pada `DapodikClient::request()`**: Menolak endpoint kosong, `..`, `\`, `://`, `@`, awalan `//`, dan karakter kontrol (`\r`, `\n`, `\0`) untuk mencegah SSRF serta kebocoran header `Authorization: Bearer` akibat resolusi URI absolut di Guzzle.
- **Aktifkan kembali Composer advisory blocking**: Menghapus konfigurasi `policy.advisories.block: false` dari `composer.json`.

### Diubah & Ditingkatkan
- **Pembaruan Dependensi Composer**: Pembaruan lockfile (`guzzlehttp/guzzle` `7.19.2`, `laravel/framework` `12.78.0`, `phpunit/phpunit` `11.5.58`, serta paket `symfony/*` terkait) — **0 security advisories**.
- Penambahan tes regresi `test_rejects_unsafe_endpoints` pada `tests/DapodikClientTest.php` (`12/12` tes lulus).

---

## [1.1.0] - 2026-09-08

### Ditambahkan
- **Dukungan Endpoint Resmi `/getPrasarana`**:
  - Penambahan method `getPrasarana(array $params = []): Collection` dan alias `prasarana()` pada `DapodikClient`.
  - Penambahan PHPDoc facade method pada `Smansage\Dapodik\Laravel\Facades\Dapodik`.
  - Penambahan unit test PHPUnit dengan 100% lulus.

## [1.0.0] - 2026-08-30

### Ditambahkan
- **DapodikClient Core**:
  - HTTP Client berbasis Guzzle dengan penanganan timeout dan normalisasi otomatis data `rows` / `data`.
  - Kembalian otomatis berupa **`Illuminate\Support\Collection`** untuk mempermudah manipulasi data di PHP & Laravel.
- **Integrasi Penuh Laravel**:
  - `DapodikServiceProvider` dengan fitur *Package Auto-Discovery*.
  - `Facades\Dapodik` untuk pemanggilan statis yang elegan di Controller (`Dapodik::pd()`, `Dapodik::sekolah()`, dll.).
  - File konfigurasi otomatis `config/dapodik.php` via `vendor:publish`.
- **Dukungan Endpoint Lengkap**:
  - `getSekolah` / `sekolah`
  - `getPengguna` / `pengguna`
  - `getGtk` / `gtk`
  - `getRombonganBelajar` / `rombel`
  - `getPesertaDidik` / `pd`
  - `getMataPelajaran` / `mataPelajaran`
  - `getMatevNilai` / `matevNilai`
  - `postNilai` & `postMatevRapor`
- **Fitur Auto-Pagination**:
  - `fetchAllPesertaDidik($limit, $delayMs, $onProgress)`
  - `fetchAllGtk($limit, $delayMs, $onProgress)`
- **Hierarki Exception**:
  - `DapodikException`, `DapodikAuthException`, `DapodikConnectionException`, `DapodikHttpException`.
- **10 Unit Tests PHPUnit** dengan 100% kelulusan.
