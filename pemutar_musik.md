# 🎵 Pemutar Musik (Spotify, YouTube & Party Mode)

Bot secara otomatis mendeteksi voice channel tempat pengguna berada, masuk ke channel tersebut, dan memutar lagu menggunakan node **Lavalink v4** (`shoukaku` & `kazagumo`) sehingga sangat ringan untuk hosting container ber-RAM kecil.

## 🌐 Sumber yang Didukung

- **Spotify:** Link lagu (*track*), album, maupun artis (*artist* akan memuat lagu-lagu teratas artis tersebut).
- **YouTube & YouTube Music:** Link video tunggal maupun playlist (`youtube.com`, `youtu.be`, `music.youtube.com`).
- **Pencarian Judul Lagu:** Cukup ketik judul lagu atau nama penyanyi. Jika hasil langsung cocok, lagu otomatis diputar/masuk antrean; jika hasilnya ambigu, bot akan menampilkan **menu pilihan (dropdown)** berisi 5 hasil teratas.

## 📋 Daftar Command

### Slash Commands (`/music`)

| Command | Fungsi |
| :--- | :--- |
| `/music play query:<link/judul>` | Memutar lagu dari link atau pencarian judul |
| `/music pause` | Menjeda lagu yang sedang diputar |
| `/music resume` | Melanjutkan lagu yang dijeda |
| `/music skip` | Melewati lagu saat ini |
| `/music stop` | Menghentikan musik dan mengosongkan seluruh antrean |
| `/music queue` | Melihat lagu yang sedang diputar dan daftar antrean |
| `/music loop [mode]` | Mengubah mode pengulangan (`off`, `track`, `queue`) |
| `/music shuffle` | Mengacak urutan antrean lagumu |
| `/music clear` | Mengosongkan antrean pribadimu *(atau antrean party jika kamu host)* |

### Prefix Commands (Default: `!`)

- `!play <link/judul>` atau `!p <link/judul>`
- `!pause`, `!resume`, `!skip` (atau `!s`), `!stop`
- `!queue` (atau `!q`), `!loop [off|track|queue]`, `!shuffle`, `!clear`

## 🎛️ Tombol Interaktif (Now Playing)

Setiap kali lagu mulai diputar, bot mengirim embed **🎶 Sedang Diputar** dengan 5 tombol kontrol langsung:
- **⏸️ Pause / ▶️ Resume** — Jeda atau lanjutkan lagu
- **⏭️ Skip** — Lewati ke lagu berikutnya
- **🔁 Loop** — Ganti mode pengulangan (`off` → `track` → `queue`)
- **📜 Queue** — Tampilkan daftar antrean secara privat (*ephemeral*)
- **⏹️ Stop** — Hentikan pemutaran dan bersihkan antrean

## 👥 Antrean Per-User & 🎉 Party Mode

Secara default, antrean lagu **dipisahkan per user** dan diputar secara bergiliran (*round-robin*) agar satu orang yang memasukkan banyak lagu tidak memblokir antrean user lain.

Jika ingin berbagi satu antrean bersama teman tertentu, aktifkan **Party Mode**:

| Slash Command | Prefix Command | Fungsi |
| :--- | :--- | :--- |
| `/music party start` | `!party start` | Mengaktifkan Party Mode *(pemanggil menjadi host)* |
| `/music party add user:<@user>` | `!party add <@user>` | Menambahkan teman ke antrean bersama *(khusus host)* |
| `/music party remove user:<@user>` | `!party remove <@user>` | Mengeluarkan teman dari Party Mode *(khusus host)* |
| `/music party list` | `!party list` | Melihat host dan daftar anggota Party Mode |
| `/music party stop` | `!party stop` | Menghentikan Party Mode dan kembali ke antrean per-user |

## ⚙️ Persyaratan Izin & Konfigurasi Lavalink

- Pastikan bot memiliki izin **Connect**, **Speak**, dan **View Channels** pada voice channel terkait.
- Tambahkan konfigurasi node **Lavalink v4** ke file `.env`:
  ```env
  LAVALINK_HOST=host-lavalink-v4
  LAVALINK_PORT=443
  LAVALINK_PASSWORD=password-node
  LAVALINK_SECURE=true
  ```
- Jika port node tidak menggunakan SSL (misalnya `2333` atau `80`), ubah `LAVALINK_SECURE=false`.
