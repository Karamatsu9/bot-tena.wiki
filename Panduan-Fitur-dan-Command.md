# Panduan Fitur & Command

## 1. Asisten Google Gemini AI (`/ask` & `[prefix]ask`)
- Mendukung lampiran file hingga **15 MB** (`PDF`, `TXT`, `MD`, `CSV`, `JSON`, `XML`, `HTML`, `TEX`, `LOG`, gambar, audio, dan video).
- Mendukung pembacaan URL **Google Maps**, **YouTube**, serta **Google Drive/Docs/Sheets/Slides** (akses publik / *Anyone with the link*).
- Pada mode prefix, kamu bisa membalas (*reply*) pesan orang lain yang berisi file lalu mengetik `!ask rangkum file ini`.

## 2. Reminder Otomatis via DM (`/remind` & `[prefix]remind`)
- Menggunakan zona waktu **Jakarta (WIB / UTC+7)**.
- Format waktu yang didukung:
  - Durasi relatif: `30s`, `15m`, `2j`, `1j 30m`, `1d`
  - Jam spesifik: `19:30` atau `19.30`
  - Tanggal lengkap: `DD/MM/YYYY HH:MM` atau `YYYY-MM-DD HH:MM`

## 3. Kotak Saran Privat (`/saran` & `/kotak-saran`)
- Input `/saran` bersifat *ephemeral* sehingga identitas pengirim tetap terjaga.
- Moderator dapat mengaktifkan atau menonaktifkan opsi pengiriman anonim melalui `/kotak-saran set`.

## 4. Auto-Respond Embed (`/autorespond`)
- Membalas otomatis dengan pesan Embed saat kata kunci tertentu diketik di chat (`exact`, `contains`, atau `startswith`).

## 5. Welcome Message (`/welcome`)
- Mendukung placeholder dinamis: `{user}`, `{username}`, `{server}`, `{channel}`, dan `{memberCount}`.

## 6. Private Room System (`/create-private-channel`)
- Membuat channel teks privat sementara dengan role terisolasi (`private-room-[number]`).
- Mendukung undangan member **tanpa batas jumlah** melalui opsi `members` (mention `@user1 @user2 ...` atau ID user sekaligus), dropdown pemilihan member setelah command dijalankan (maksimal 25 per batch, dapat diulang terus), serta tombol **➕ Undang Member** di dalam channel.
- Penghapusan room menggunakan `/delete-private-channel` dilengkapi jeda 10 detik dan tombol pembatalan.
- Pengaturan kategori default private channel dapat diatur oleh Moderator/Admin melalui `/set-private-category`.

## 7. Hybrid Meme Fetcher (`/meme` & `[prefix]meme`)
- Menggabungkan 12 subreddit SFW dengan daftar akun X pilihan di `config/xMemeAccounts.json` (dapat diedit tanpa restart bot).
- Mendukung command spesifik seperti `!meme x`, `!meme @HumansNoContext`, dan `!meme ProgrammerHumor`.