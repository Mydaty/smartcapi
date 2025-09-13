# SmartCAPI Client

Client untuk wawancara audio dan registrasi petugas enumerator.

## Fitur
- Login & Registrasi enumerator (form + perekaman suara)
- Transkrip & analisis jawaban responden secara realtime
- Autentikasi & pengaturan

## Jalankan
```bash
npm install
npm run dev
```
Pastikan backend SmartCAPI sudah berjalan.

## Integrasi Backend
- Registrasi: POST `/api/register` dengan data form + audio
- Login: POST `/api/login`
- Audio & kuesioner: via WebSocket `/ws/interview`