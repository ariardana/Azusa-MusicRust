# Azusa Music Rust — Rencana Pembangunan

Aplikasi Android native **full Rust** untuk Azusa Music: rekomendasi personal
dari akun Spotify (termasuk akun gratis, cara plugin Spotube), katalog dan
audio dari YouTube Music, UI bahasa Indonesia.

Versi web yang sudah jalan: https://azusa-music.vercel.app
(repo `ariardana/Azusa-Music`). Repo ini adalah penulisan ulang native-nya,
bukan bungkus WebView.

## Prinsip

1. **Semua logika dan UI ditulis di Rust.** Satu-satunya pengecualian adalah
   shim platform Android yang memang tidak bisa dihindari: Activity host,
   WebView login Spotify, MediaSession/foreground service. Shim itu ditulis
   setipis mungkin (Kotlin/Java beberapa ratus baris) dan tidak mengandung
   logika aplikasi — semua keputusan tetap di Rust lewat JNI.
2. **Tanpa server sendiri.** Aplikasi bicara langsung ke Spotify dan YouTube
   Music dari perangkat, seperti Spotube. Cookie `sp_dc` tidak pernah
   meninggalkan HP.
3. **Spike dulu, bangun kemudian.** Dua hal paling berisiko (ekstraksi stream
   audio YouTube dan login WebView penangkap cookie) dibuktikan jalan di
   fase 0 sebelum UI dibangun serius.

## Pilihan teknologi

### UI: Slint

- Backend Android resmi berbasis `android-activity`, entry `android_main`,
  target `aarch64-linux-android`.
- UI deklaratif di file `.slint` (dikompilasi ke Rust), logika tetap Rust.
- Renderer GPU (FemtoVG/wgpu), animasi dan scrolling halus untuk daftar lagu.
- Lisensi royalty-free untuk aplikasi (atribusi) atau GPL — cocok untuk
  rilis publik nanti.
- Alternatif yang dipertimbangkan dan ditolak untuk sekarang:
  - **Dioxus Native (Blitz)**: renderer WGPU tanpa WebView masih
    eksperimental, CSS belum lengkap.
  - **egui/eframe**: Android didukung, tapi immediate-mode kurang cocok
    untuk UI musik mobile yang polish (list besar, animasi, gesture).
  - **Tauri**: UI-nya web, bukan full Rust — sudah ditolak pemilik.

### Audio: ExoPlayer (Media3) lewat JNI

- Stream YouTube Music format opus/webm dan m4a; decoder murni Rust
  (symphonia + rodio/cpal) belum andal untuk webm/opus dan tidak memberi
  background playback, media session, atau audio focus.
- ExoPlayer menangani buffering, seek, background, notifikasi, dan
  lockscreen control. Rust mengendalikan lewat JNI; shim Kotlin hanya
  membungkus player dan service.
- Keputusan final setelah spike fase 0; rodio tetap opsi cadangan untuk
  file lokal/offline.

### Jaringan: reqwest + tokio

- Klien InnerTube (YouTube Music) ditulis sendiri di Rust: home, search,
  suggest, charts, moods/browse, next/radio, related, lyrics — memporting
  perilaku `server.js` versi web.
- Klien Spotify memporting `spotify.js` versi web: tukar `sp_dc` jadi token
  (TOTP), GraphQL internal `pathfinder` untuk home personal, playlist,
  album, library.
- Parsing JSON defensif dengan `serde_json::Value` untuk respons InnerTube
  yang bentuknya berubah-ubah; model domain bertipe di atasnya.

### Penyimpanan: SQLite (rusqlite, bundled)

- Library lokal: playlist, favorit, saved, riwayat, statistik, antrean.
- Cache metadata dan thumbnail di disk dengan batas ukuran.
- `sp_dc` disimpan terenkripsi dengan kunci Android Keystore (lewat JNI),
  tidak pernah di-log, tidak ikut backup.

### Build & rilis

- `cargo-apk2` atau Gradle + cargo-ndk untuk APK; target utama
  `aarch64-linux-android`, minSdk 26.
- CI GitHub Actions: `cargo test`, clippy, build APK debug tiap push;
  APK release bertanda tangan dari tag.
- Keystore release milik pemilik, disimpan di luar repo; CI memakai secret.

## Arsitektur crate

```
Azusa-MusicRust/
├── Cargo.toml            # workspace
├── crates/
│   ├── azusa-core/       # model domain, antrean, library, rekomendasi
│   ├── azusa-ytm/        # klien InnerTube YouTube Music
│   ├── azusa-spotify/    # sp_dc -> token (TOTP), GraphQL pathfinder
│   ├── azusa-player/     # abstraksi player; impl ExoPlayer via JNI
│   └── azusa-app/        # UI Slint + android_main + shim JNI
├── android/              # manifest, shim Kotlin (Activity, login WebView,
│                         #   MediaSession service), ikon, resource
├── ui/                   # file .slint
└── PLAN.md
```

Aturan dependensi: `azusa-app` bergantung ke semua; crate lain tidak tahu
soal UI/Android kecuali `azusa-player` di balik trait `Player`.

## Fase pembangunan

### Fase 0 — Spike pembuktian (paling penting)

- [ ] Scaffold workspace + Slint hello-world jalan di HP (APK debug).
- [ ] Login Spotify di WebView shim: buka accounts.spotify.com, tangkap
      cookie `sp_dc`/`sp_t` dari CookieManager, serahkan ke Rust.
- [ ] Porting TOTP + tukar token + satu query GraphQL home; tampilkan
      judul rak personal di layar debug.
- [ ] Ekstraksi stream: minta URL audio satu videoId dari InnerTube player
      endpoint (client yang tidak kena signature cipher / PO token),
      putar lewat ExoPlayer dari Rust.
- [ ] Kriteria lulus: lagu dari rekomendasi Spotify bisa diputar sampai
      habis di HP pemilik. Kalau ekstraksi stream langsung gagal total,
      rencana cadangan: aplikasi memakai API server Azusa web yang sudah
      ada (search/home/lyrics) dan stream di-resolve server — keputusan
      diambil di akhir fase ini, bukan di tengah jalan.

### Fase 1 — MVP dengar lagu

- [ ] Beranda: rak Spotify personal + rak YouTube Music.
- [ ] Pencarian dengan saran otomatis; hasil lagu/album/artis/playlist.
- [ ] Player penuh: play/pause, next/prev, seek, shuffle, repeat,
      antrean, radio/autoplay dari lagu berjalan.
- [ ] Pencocokan track Spotify -> YouTube Music (judul+artis+durasi),
      porting dari versi web.
- [ ] Background playback + notifikasi media + audio focus.
- [ ] Bahasa Indonesia default, tema gelap, warna aksen pilihan.

### Fase 2 — Library

- [ ] Playlist lokal (buat, rename, reorder, hapus), favorit, saved,
      riwayat, statistik.
- [ ] Halaman playlist/album Spotify dan YouTube Music; putar semua.
- [ ] Lirik sinkron + mode karaoke.
- [ ] Impor backup library dari Azusa web (format JSON yang sama).
- [ ] Cache offline: unduh lagu untuk didengar tanpa jaringan.

### Fase 3 — Polish & rilis

- [ ] Sleep timer, kecepatan putar, SponsorBlock, share lagu.
- [ ] Recap statistik ala Wrapped yang bisa dibagikan.
- [ ] Ikon, splash, halaman privasi/terms, disclaimer tidak berafiliasi.
- [ ] APK release bertanda tangan + GitHub Release; pertimbangkan
      F-Droid/repo sendiri. Play Store tidak ditargetkan (risiko kebijakan
      soal API tidak resmi).
- [ ] Versi publik aman: hapus cara cookie bila perlu, atau tetap dengan
      peringatan jelas — keputusan pemilik sebelum rilis.

## Risiko yang diketahui

| Risiko | Dampak | Mitigasi |
|---|---|---|
| YouTube mengubah InnerTube / mewajibkan PO token | Stream gagal diputar | Spike fase 0; klien mudah diperbarui; cadangan API server web |
| Spotify mengubah TOTP/GraphQL internal | Rak personal kosong | Nuance TOTP diambil dinamis seperti versi web; error jelas, bukan crash |
| `sp_dc` kedaluwarsa | Login ulang | Deteksi 401 -> minta login WebView lagi, satu klik |
| Slint Android belum sematang Kotlin | Bug UI/IME/gesture | Pin versi Slint; uji di HP asli tiap fase |
| Ketentuan layanan YouTube/Spotify | Takedown repo | Rilis terbatas dulu; privasi/terms; tanpa iklan di awal |
| Shim Kotlin membengkak | "Full Rust" terkikis | Shim hanya host + API platform; review tiap penambahan |

## Cara pemilik memantau progres (cuma pakai HP)

- Checklist fase di file ini dicentang setiap item selesai dan terverifikasi,
  jadi membuka `PLAN.md` di aplikasi GitHub selalu menunjukkan posisi
  terakhir.
- Setiap push memicu GitHub Actions: tes + build APK debug. APK hasil build
  bisa diunduh dari tab Actions (artifact) atau dari Releases untuk versi
  yang ditandai, lalu di-install langsung di HP untuk dicoba.
- Setiap milestone dilaporkan ke pemilik di chat beserta link commit/APK
  dan apa yang perlu dia tes di HP-nya. Pemilik tidak perlu komputer,
  Android Studio, atau toolchain apa pun.

## Keputusan yang sudah diambil

- Full Rust (Slint), bukan Tauri/WebView UI — 2026-12-26.
- Repo baru terpisah `Azusa-MusicRust`; versi web tetap hidup dan jadi
  referensi perilaku.
- Login Spotify cara Spotube (WebView tangkap `sp_dc`) karena akun pemilik
  gratis dan OAuth resmi ditolak 403 oleh Development Mode Spotify.
- Audio dari YouTube Music; Spotify hanya sumber rekomendasi/metadata.
