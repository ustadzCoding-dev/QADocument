# SLA & Workflow QA/Defect

Standar operasional untuk respons, perbaikan, dan verifikasi defect; serta alur status test case. Selaras praktik umum industri.

## 1. Definisi Severity & Priority
- Severity:
  - Blocker: Alur utama tidak dapat berjalan, data korup, crash luas.
  - Critical: Fungsi kunci gagal tanpa workaround yang layak.
  - Major: Fungsi penting terganggu, ada workaround.
  - Minor: Masalah kecil, tidak menghambat fungsi.
  - Trivial: Kosmetik/typo.
- Priority:
  - P0: Segera dikerjakan (prioritas tertinggi)
  - P1: Sangat penting, segera setelah P0
  - P2: Penting namun tidak mendesak
  - P3: Nice-to-have/direncanakan

## 2. SLA Tanggapan & Resolusi (Jam Kerja)
- Jam kerja: Senin–Jumat, 09:00–18:00 (WIB). Di luar jam kerja → next business day.

| Severity | Priority | Tanggapan Awal | Triage | Target Perbaikan | QA Verify |
|----------|----------|----------------|--------|------------------|-----------|
| Blocker  | P0       | ≤ 1 jam        | ≤ 2 jam| ≤ 1 hari         | ≤ 4 jam   |
| Critical | P1       | ≤ 2 jam        | ≤ 4 jam| ≤ 2 hari         | ≤ 8 jam   |
| Major    | P2       | ≤ 4 jam        | ≤ 1 hari| ≤ 5 hari        | ≤ 1 hari  |
| Minor    | P3       | ≤ 1 hari       | ≤ 2 hari| Direncanakan     | ≤ 2 hari  |

Catatan: Target perbaikan bersifat indikatif; negosiasi via triage jika kompleksitas tinggi.

## 3. Workflow Defect (Trello)
New → Triage → In Progress → In Review → Ready for QA → Verified → Closed (↺ Reopen)
- New: Laporan awal dengan bukti minimal (langkah, expected vs actual, env, evidence).
- Triage: Tetapkan severity/priority, assignee, target rilis.
- In Progress: Dev mengerjakan perbaikan.
- In Review: Peer review/kode review (opsional di Trello via checklist/PR link).
- Ready for QA: Build siap diverifikasi.
- Verified: QA validasi lulus pada environment target.
- Closed: Ditutup; jika gagal ulang → Reopen.

## 4. Status Test Case
Draft → In Review → Approved → In Test → Blocked/Failed/Passed → Obsolete
- Draft: Ditulis, belum direview.
- In Review: Peer review QA.
- Approved: Siap dieksekusi.
- In Test: Sedang dijalankan.
- Blocked/Failed/Passed: Hasil eksekusi.
- Obsolete: Tidak relevan lagi.

## 5. Cadence & Seremoni
- Standup harian: Laporan eksekusi & blokir.
- Triage defect harian: 10:00 WIB (durasi 15–30 menit).
- Weekly QA sync: Review metrik, risiko, dan prioritas regression.

## 6. Eskalasi
- P0/P1 yang melanggar SLA → eskalasi ke QA Lead → Engineering Lead → PM/PO.
- Komunikasi insiden gunakan kanal khusus (mis. Incident/War room) bila berdampak luas.
