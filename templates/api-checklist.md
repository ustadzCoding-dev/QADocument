# API QA Checklist (OWASP API Security + RFC)

## Kontrak & Validasi
- [ ] Spesifikasi OpenAPI/Swagger mutakhir
- [ ] Validasi tipe & skema (field wajib/opsional, batas nilai)
- [ ] Status code konsisten (2xx/4xx/5xx), header penting (Cache-Control, Content-Type)
- [ ] Idempotency untuk endpoint yang relevan (Idempotency-Key)
- [ ] Pagination, sorting, filtering konsisten

## Keamanan (OWASP API Top 10)
- [ ] AuthN/AuthZ (OAuth2/JWT) benar, token expiry & refresh
- [ ] Broken Object Level Authorization (BOLA) dicegah
- [ ] Input sanitization, no mass assignment
- [ ] Rate limiting/throttling, proteksi brute-force
- [ ] Error message tidak membocorkan detail internal

## Reliabilitas & Performa
- [ ] Timeouts, retries dengan backoff, batas payload
- [ ] SLA latensi pada beban normal

## Observabilitas
- [ ] Correlation-ID/trace ID, logging yang aman (tanpa PII sensitif)
