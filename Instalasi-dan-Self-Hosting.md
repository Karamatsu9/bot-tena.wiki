# Instalasi & Self-Hosting

Panduan ini menjelaskan langkah menjalankan **TEN A '26 Discord Bot** di server atau komputer lokal kamu.

## 1. Prasyarat
- **Node.js** v18.x atau lebih baru
- Akun **Discord Developer Portal**
- **Google Gemini API Key** *(untuk fitur `/ask`)*

## 2. Konfigurasi Discord Developer Portal
1. Buka [Discord Developer Portal](https://discord.com/developers/applications) dan buat atau pilih aplikasi bot kamu.
2. Masuk ke menu **Bot**:
   - Klik **Reset Token** dan salin token bot (`DISCORD_TOKEN`).
   - Aktifkan **Public Bot** *(jika ingin bot dapat diundang ke berbagai server lain)*.
   - Aktifkan **Privileged Gateway Intents**:
     - ✅ **Message Content Intent** (Wajib untuk auto-respond & prefix command)
     - ✅ **Server Members Intent** (Wajib untuk Auto-Role, Reaction Role & Welcome Message)
   - Klik **Save Changes**.
3. Masuk ke menu **General Information** dan salin **Application ID** (`CLIENT_ID`).
4. Masuk ke menu **OAuth2 → URL Generator** untuk membuat link undangan bot:
   - Centang **Scopes**: `bot` dan `applications.commands`.
   - Centang **Bot Permissions**: `View Channels`, `Send Messages`, `Send Messages in Threads`, `Embed Links`, `Attach Files`, `Read Message History`, `Add Reactions`, `Manage Roles`, `Manage Channels`, dan `Move Members`.

## 3. Clone Repository & Install Dependencies
```bash
git clone https://github.com/Karamatsu9/bot-ten-a-26
cd ten-a-bot-discord
npm install
```

## 4. Konfigurasi Environment (`.env`)
Buat file `.env` di folder utama proyek dan sesuaikan variabel berikut dengan konfigurasi kode kamu:

```env
DISCORD_TOKEN=token_bot_discord_kamu
CLIENT_ID=application_id_bot_kamu
GEMINI_API_KEY=api_key_google_gemini_kamu
```

## 5. Menjalankan Bot
Jalankan bot secara langsung:

```bash
node index.js
```

Atau gunakan **PM2** agar bot tetap aktif di latar belakang dan otomatis menyala ulang jika terjadi *crash*:

```bash
npm install -g pm2
pm2 start index.js --name ten-a-bot
pm2 save
```