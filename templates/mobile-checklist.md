# Mobile QA Checklist (OWASP MASVS)

## Fungsional & UX
- [ ] Alur kritikal (login, checkout, dsb.) mulus pada perangkat low/mid/high
- [ ] Perilaku saat offline/online, jaringan fluktuatif
- [ ] Transisi foreground/background, rotasi, low memory
- [ ] Izin (camera/location/contacts) diminta just-in-time dan dijelaskan
- [ ] Deep link & push notification (jika ada)

## Keamanan (MASVS – baseline)
- [ ] Tidak menyimpan data sensitif tanpa proteksi (keystore/Keychain)
- [ ] Komunikasi TLS, verifikasi sertifikat, no TLS downgrade
- [ ] Tidak expose rahasia via log/clipboard/screenshot sensitif
- [ ] Deteksi jailbreak/root (opsional kebijakan)

## Kualitas Teknis
- [ ] Crash-free pada alur utama, log error bersih
- [ ] Penggunaan baterai & memori wajar

## Kompatibilitas Perangkat
- [ ] Cakupan perangkat/OS sesuai device-browser-matrix.csv
