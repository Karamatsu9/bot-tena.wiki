# Troubleshooting & FAQ

### 1. Reaction Role tidak memberikan role saat emoji ditekan
- **Periksa posisi role bot:** Pastikan role bot berada di atas role target di **Server Settings → Roles**.
- **Periksa izin bot:** Bot wajib memiliki `Manage Roles`, `View Channels`, dan `Read Message History` di channel tempat pesan berada.
- **Periksa Server Members Intent:** Pastikan **Server Members Intent** aktif di Discord Developer Portal agar bot dapat mengambil data member saat pesan lama (tidak berada di cache) diberi reaksi.

### 2. Bot gagal menambahkan emoji reaksi otomatis saat `/reactionrole add`
- Jika menggunakan *custom emoji*, pastikan emoji tersebut berasal dari server yang sama atau server lain di mana bot ini juga bergabung.
- Pastikan bot memiliki izin **Add Reactions** di channel target.

### 3. Prefix command (`!ask`, `!rr`, `!autorole`) tidak direspons bot
- Aktifkan **Message Content Intent** pada tab **Bot** di Discord Developer Portal, lalu restart bot.
- Cek prefix aktif di server dengan `/help`.

### 4. Koneksi WhatsApp Bridge terputus atau gagal menerima pengumuman
- Jalankan `/wa-update status` untuk memeriksa status sesi.
- Jika sesi kedaluwarsa, jalankan `/wa-update logout` lalu tautkan ulang dengan `/wa-update login`.
- Pastikan grup yang dipilih benar-benar channel **Announcements** dari sebuah **WhatsApp Community**, bukan grup chat biasa.