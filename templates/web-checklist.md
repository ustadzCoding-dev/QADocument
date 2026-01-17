# Web QA Checklist (OWASP ASVS + WCAG 2.1)

## Fungsional & Navigasi
- [ ] Navigasi dapat diakses dari keyboard (WCAG 2.1.1)
- [ ] Form: validasi sisi klien & server, pesan error jelas
- [ ] Link & tombol memiliki label yang bermakna

## Cross-browser & Responsif
- [ ] Cakupan per device-browser (lihat device-browser-matrix.csv)
- [ ] Layout responsif (breakpoints utama), tidak ada content clipping/overflow
- [ ] Favicon, title, meta tags

## Keamanan (ASVS L1 – baseline)
- [ ] Tidak ada data sensitif di URL/query string
- [ ] Session timeout wajar, secure & HTTPOnly cookie
- [ ] CSRF dilindungi pada aksi state-changing
- [ ] Header keamanan: HSTS, CSP, X-Content-Type-Options, X-Frame-Options
- [ ] Input sanitization (XSS/Injection) tervalidasi

## Performa & Stabilitas
- [ ] Halaman utama TTI wajar pada koneksi 3G/4G
- [ ] Tidak ada error JS di console pada jalur utama

## Aksesibilitas (WCAG 2.1 A/AA)
- [ ] Kontras warna memenuhi (1.4.3)
- [ ] Teks alternatif untuk gambar non-dekoratif (1.1.1)
- [ ] Fokus terlihat dan urutan fokus logis (2.4.3/2.4.7)
- [ ] Label form terkait kontrol (1.3.1)
