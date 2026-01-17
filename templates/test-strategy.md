# Test Strategy – <Nama Produk/Proyek> v<versi>
Tanggal: <dd/mmm/yyyy> | Pemilik: <nama>

## 1. Latar Belakang & Tujuan
Ringkas tujuan kualitas, konteks bisnis, dan constraint utama.

## 2. Standar Acuan
- ISO/IEC/IEEE 29119 (Proses & Dokumentasi Uji)
- ISO/IEC 25010 (Atribut Kualitas: Functional suitability, Performance efficiency, Compatibility, Usability, Reliability, Security, Maintainability, Portability)
- OWASP ASVS (Web), OWASP MASVS (Mobile), OWASP API Security Top 10 (API)
- WCAG 2.1 A/AA (Aksesibilitas)

## 3. Lingkup
- In-scope: <modul/fitur>
- Out-of-scope: <pengecualian>

## 4. Level & Jenis Pengujian
- Level: Unit / API / Integration / System / UAT
- Jenis: Fungsional, Regression, Smoke/Sanity, Compatibility (browser/device), Usability & Accessibility, Security (baseline), Performance (smoke), Localization (bila ada)

## 5. Pendekatan & Teknik
- Risk-based testing, Equivalence partitioning, Boundary value analysis, Exploratory testing.
- Regression suite berprioritas (critical path terlebih dahulu).

## 6. Kriteria Entri/Keluar
- Entry: Build stabil, story “Ready”, data & environment siap.
- Exit: TC in-scope dieksekusi, 0 Blocker/Critical terbuka, RTM 100% covered, pass rate ≥ target, risiko residual diterima.

## 7. Environment & Data
- Environment: <QA/UAT/Preprod>, versi build, konfigurasi penting.
- Data: Sumber, masking PII, jadwal refresh, kepemilikan.

## 8. Tools & Integrasi
- Manajemen test/defect: <Jira/Xray/Zephyr/TestRail/…>
- CI/CD & repo: <…>

## 9. Pelaporan
- Daily execution log, triage defect harian, weekly summary, release test summary report.

## 10. Risiko & Mitigasi
- <daftar risiko, likelihood, mitigasi>

## 11. Metrik
- Coverage (req→TC), Pass rate, Defect density/leakage, Reopen rate, MTTR.

## 12. Persetujuan
- <QA Lead>  <PO/PM>  <Engineering Lead>
