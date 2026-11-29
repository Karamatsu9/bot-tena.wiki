# Instalasi & Self-Hosting

Panduan ini menjelaskan langkah menjalankan **TEN A '26 Discord Bot** di server atau komputer lokal kamu.

## 1. Prasyarat
- **Node.js** v18.x atau lebih baru
- Akun **Discord Developer Portal**
- **Google Gemini API Key** *(untuk fitur `/ask`)*

## 2. Konfigurasi Discord Developer Portal
1. Buka [Discord Developer Portal](https://discord.com/developers/applications) dan buat aplikasi baru.
2. Pada tab **Bot**:
   - Salin **Bot Token** (`DISCORD_TOKEN`).
   - Aktifkan **Message Content Intent** (wajib untuk prefix command dan auto-respond).
   - Aktifkan **Server Members Intent** (wajib untuk Auto-Role, Reaction Role, dan Welcome Message).
3. Pada tab **General Information**, salin **Application ID** (`CLIENT_ID`).
4. Pada tab **OAuth2 → URL Generator**:
   - Centang scopes: `bot` dan `applications.commands`.
   - Centang permissions: `View Channels`, `Send Messages`, `Send Messages in Threads`, `Embed Links`, `Attach Files`, `Read Message History`, `Add Reactions`, `Manage Roles`, dan `Manage Channels`.

## 3. Instalasi Proyek
```bash
git clone https://github.com/Karamatsu9/bot-ten-a-26
cd ten-a-bot-discord
npm install