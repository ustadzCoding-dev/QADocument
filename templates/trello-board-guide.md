# Panduan Board Trello – QA Manual (Web, Mobile, API)

Struktur ini menyatukan pengelolaan Test Case dan Defect di satu board. Anda dapat memisahkan menjadi 2 board (Testing & Defects) jika volume tinggi.

## 1) Struktur List yang Direkomendasikan
- Backlog (Test Case)
- Ready for Test
- In Test
- Blocked
- Defects (Intake)
- In Dev (Perbaikan)
- In Review (Code Review)
- Ready for QA (Build Siap)
- Verified (QA Lulus)
- Done (Rilis)

Catatan:
- Defect yang baru dilaporkan masuk ke "Defects (Intake)" lalu bergerak mengikuti workflow di sla-workflow.md.
- WIP disarankan: In Test ≤ 5, In Dev ≤ 5 per tim, untuk menjaga fokus.

## 2) Template Kartu – Test Case
Judul: `TC-<nomor> <judul singkat>`
Deskripsi (ringkas contoh):
```
US/Req: <US-###>
Modul: <nama>
Tipe: Functional/Regression/Negative/Exploratory
Prioritas: High/Medium/Low
Precondition: ...
Steps:
1) ...
2) ...
Expected: ...
Data: ...
Evidence: <path/url>
```
Label: `Domain:Web|Mobile|API`, `Type:*`, `Priority:P0|P1|P2|P3`, `Component:<nama>`
List: Backlog → Ready for Test → In Test → (Passed/Failed/Blocked) → Done/Defects

## 3) Template Kartu – Defect
Judul: `BUG-<nomor> <ringkas>`
Deskripsi:
```
Environment: <QA/UAT/Preprod/Prod> | Device/OS/Browser: <...>
Severity: Blocker/Critical/Major/Minor/Trivial
Priority: P0/P1/P2/P3
Langkah Reproduksi:
1) ...
2) ...
Expected: ...
Actual: ...
Lampiran: <screenshot/log/url>
Versi Perbaikan: <tag/release>
```
Label: `Severity:*`, `Priority:*`, `Domain:*`, `Component:*`
List: Defects (Intake) → In Dev → In Review → Ready for QA → Verified → Done/Closed

## 4) Otomasi Sederhana (Opsional)
- Saat kartu dipindahkan ke "In Test", tambahkan checklist "Eksekusi" berisi langkah dari test case.
- Saat label `Severity:Critical` ditambahkan, mention channel tim dev/lead.
- Saat kartu masuk ke "Ready for QA", tetapkan due date +2 hari (SLA verifikasi).

## 5) Impor CSV
- Jika akun Anda memiliki fitur Import Data (Trello Standard/Premium), gunakan berkas:
  - `trello-test-cases.csv` untuk membuat daftar kartu Test Case awal.
  - `trello-defects.csv` untuk seed contoh Defect.
- Mapping umum: Title → Judul, Description → Deskripsi, Labels → Label, List → List, Due Date → Jatuh Tempo.
- Jika tidak ada fitur Import Data, buat list sesuai di atas lalu copy-paste judul/desk dari CSV, atau gunakan Power-Up impor CSV.
