# WhatsApp Community Announcements Bridge

Fitur ini meneruskan pengumuman resmi dari grup **Announcements** di Komunitas WhatsApp ke channel Discord pilihan secara *real-time*, termasuk lampiran dokumen, gambar, audio, dan video hingga **10 MB**.

## Keamanan & Isolasi Multi-Server
- **Isolasi Sesi:** Setiap server Discord memiliki folder sesi sendiri (`wa_auth/<guildId>/`) dan konfigurasi sendiri (`data/waConfig.json`).
- **Filter Ketat:** Bot hanya memproses pesan dari grup dengan atribut `isCommunityAnnounce === true` dan JID yang dipilih administrator, sehingga chat pribadi maupun grup obrolan biasa tidak akan pernah dibaca atau diteruskan.

## Langkah Penyiapan (Moderator / Administrator)
1. Jalankan `/wa-update login` untuk memindai **QR Code** privat di Discord, atau gunakan `/wa-update login nomor_wa:62812xxxx` untuk login menggunakan **Kode Pairing 8 digit**.
2. Setelah terhubung, jalankan `/wa-update set channel:<#channel-discord> jid:<grup-wa>` *(gunakan menu autocomplete pada opsi `jid` untuk memilih grup Announcements)*.
3. Uji pengiriman pesan dengan `/wa-update test`.

## Daftar Command `/wa-update`
- `/wa-update login [nomor_wa]` — Menghubungkan akun WhatsApp server ini
- `/wa-update set channel:<#channel> jid:<grup_wa>` — Mengatur tujuan channel Discord dan sumber grup WA
- `/wa-update status` — Melihat status koneksi dan konfigurasi aktif
- `/wa-update test` — Mengirim pesan uji coba ke channel tujuan
- `/wa-update enable` / `/wa-update disable` — Menjeda atau mengaktifkan kembali penerusan pesan
- `/wa-update logout` — Memutuskan tautan akun WhatsApp dan menghapus kredensial sesi