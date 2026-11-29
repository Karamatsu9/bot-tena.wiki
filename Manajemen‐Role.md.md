# Manajemen Role: Auto-Role & Reaction Role

Bot menyediakan dua sistem otomasi role multi-server yang terisolasi per server dan dilengkapi validasi hierarki posisi role.

---

## 1. Syarat Wajib Sebelum Menggunakan Fitur Role

1. **Privileged Gateway Intent:** Aktifkan **Server Members Intent** di Discord Developer Portal (wajib untuk Auto-Role dan fetch member pada Reaction Role).
2. **Permission Bot:** Pastikan bot memiliki izin:
   - `Manage Roles`
   - `Add Reactions` *(khusus Reaction Role)*
   - `View Channels` & `Read Message History`
3. **Hierarki Role:** Di **Server Settings → Roles**, geser role milik bot agar berada **di atas** semua role yang akan dibagikan. Bot tidak dapat membagikan role yang posisinya sejajar atau lebih tinggi darinya, maupun role bawaan integrasi/bot lain.

---

## 2. Auto-Role System

Memberikan satu atau beberapa role secara otomatis begitu anggota baru masuk ke server.

### Slash Commands
- `/autorole set role:<@role>` — Menetapkan satu role utama (menggantikan daftar sebelumnya).
- `/autorole add role:<@role>` — Menambahkan role tambahan ke daftar Auto-Role.
- `/autorole remove role:<@role>` — Menghapus salah satu role dari daftar.
- `/autorole status` — Menampilkan status aktif dan daftar role yang terpasang.
- `/autorole enable` / `/autorole disable` — Mengaktifkan atau menjeda Auto-Role sementara.
- `/autorole clear` — Menghapus seluruh daftar Auto-Role di server.

### Prefix Commands
Gunakan `[prefix]autorole <subcommand>` (contoh: `!autorole add @Mahasiswa`, `!autorole status`).

---

## 3. Reaction Role System

Memberikan role saat user menekan *emoji reaction* pada pesan tertentu, dan otomatis mencabut role tersebut saat user melepas *reaction*-nya.

### Format Input yang Didukung
- **Target Pesan:** Bisa berupa **Message ID** (`123456789012345678`) atau **Link Pesan Discord** (`https://discord.com/channels/...`). Jika menggunakan link pesan, bot otomatis mendeteksi channel asal pesan tersebut.
- **Format Emoji:** Mendukung emoji Unicode standar (`🎉`, `1️⃣`) maupun *custom emoji* server (`<:nama:id>`, `<a:nama:id>`, `:nama:`, atau ID emoji).

### Slash Commands (`/reactionrole`)
- `/reactionrole add message_id:<id/link> emoji:<emoji> role:<@role> [channel:<#channel>]`
- `/reactionrole remove message_id:<id/link> emoji:<emoji> [channel:<#channel>]`
- `/reactionrole list [message_id:<id/link>]`
- `/reactionrole clear [message_id:<id/link>] [semua:<True/False>]`

### Prefix Commands (`[prefix]reactionrole` atau `[prefix]rr`)
Prefix command mendukung **Mode Reply Langsung** agar moderator tidak perlu menyalin Message ID:

| Aksi | Cara Reply Pesan Target | Cara Menggunakan ID / Link Pesan |
| :--- | :--- | :--- |
| **Tambah** | `!rr add 🎮 @Gamer` | `!rr add <message_id/link> 🎮 @Gamer [#channel]` |
| **Hapus 1 Emoji** | `!rr remove 🎮` | `!rr remove <message_id/link> 🎮 [#channel]` |
| **Lihat Daftar** | `!rr list` *(filter pesan itu)* | `!rr list [message_id/link]` |
| **Hapus Semua di Pesan** | `!rr clear` | `!rr clear <message_id/link>` |
| **Hapus Semua di Server** | — | `!rr clear all` |