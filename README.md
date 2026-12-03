# animekit-config

Berkas konfigurasi jauh untuk aplikasi Animekit.

## Isi

- `server.json` — daftar sumber, alamat cermin konfigurasi, setelan Telegram
  (`telegramToken`, `telegramChannel`, `ujiTelegramSaja`).

## Cara kerja

Aplikasi membaca `server.json` dari cermin, yang pertama:

1. `https://raw.githubusercontent.com/xhinn/animekit-config/main/server.json`
2. Hugging Face (`Adityaan/fxymph9nl8qv`, folder `konfigurasi`)
3. GitLab (`adiyth-projects-group/animeid-pintu`)

Ubah setelan di sini, aplikasi ikut berubah tanpa build baru.

## Keamanan token

Token bot Telegram ada di dalam `server.json`, jadi siapa pun yang membaca
berkas ini bisa mengirim pesan ke channel. Kalau token bocor, cabut lewat
BotFather (`/revoke`), lalu ganti token di sini dan di secret GitHub
`BOT_TOKEN`. Tidak perlu build baru.
