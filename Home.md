# Selamat Datang di Wiki TEN A '26 Discord Bot 🤖

**TEN A '26 Discord Bot** adalah bot Discord multi-server berbasis **Node.js** dan **Discord.js v14** dengan isolasi konfigurasi per server (*per-guild*). Awalnya dibuat untuk kebutuhan akademik dan komunitas kelas **TEN A '26 (Teknik Konversi Energi)**, bot ini dirancang modular sehingga mudah di-*self-host* dan digunakan di server Discord mana pun.

## 🗺️ Navigasi Dokumentasi

- **[Instalasi & Self-Hosting](Instalasi-dan-Self-Hosting)** — Langkah menyiapkan aplikasi di Discord Developer Portal, konfigurasi `.env`, dan menjalankan bot.
- **[Manajemen Role (Auto-Role & Reaction Role)](Manajemen-Role)** — Panduan pemberian role otomatis saat member bergabung maupun melalui *emoji reaction*.
- **[WhatsApp Community Bridge](WhatsApp-Community-Bridge)** — Cara menautkan akun WhatsApp per server untuk meneruskan pengumuman resmi komunitas ke Discord.
- **[Pemutar Musik (Spotify, YouTube & Party Mode)](Pemutar-Musik)** — Panduan memutar musik dari link Spotify/YouTube/YouTube Music, pencarian judul, antrean per-user, dan Party Mode.
- **[Panduan Fitur & Command](Panduan-Fitur-dan-Command)** — Dokumentasi lengkap asisten Google Gemini AI, Reminder WIB, Kotak Saran Privat, Auto-Respond, Welcome Message, Private Room, TempVoice, dan Hybrid Meme Fetcher.
- **[Troubleshooting & FAQ](Troubleshooting-dan-FAQ)** — Penyelesaian masalah umum terkait permission, hierarki role, Gateway Intents, dan koneksi.

## 🗂️ Struktur Penyimpanan Data

Seluruh konfigurasi server disimpan secara lokal dalam format JSON agar tetap persisten saat bot di-restart:

| Path | Fungsi |
| :--- | :--- |
| `data/autoroles.json` | Daftar role otomatis per server |
| `data/reactionroles.json` | Pemetaan pesan, emoji, dan role untuk Reaction Role per server |
| `data/reminders.json` | Daftar pengingat pribadi user (zona waktu UTC+7) |
| `data/waConfig.json` | Konfigurasi channel Discord & JID grup Announcements WA per server |
| `wa_auth/<guildId>/` | Kredensial sesi login WhatsApp terisolasi per server |
| `data/saranConfig.json` | Pengaturan channel dan mode anonim Kotak Saran Privat |
| `data/tempvoice.json` | Konfigurasi Voice Hub & daftar TempVoice aktif per server |
| `config/xMemeAccounts.json` | Daftar akun X (Twitter) pilihan untuk fitur Hybrid Meme Fetcher |