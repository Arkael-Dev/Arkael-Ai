# Arkael AI

Web AI kedua dari Arkael — chat AI dan API AI OpenAI-compatible, dengan harga
berbasis token mulai Rp3.000 dan pembayaran QRIS.

- **Domain:** https://arkaelai.us.ci
- **Repo:** Arkael-Dev/Arkael-Ai (branch `main`)
- **Status:** halaman awal, belum dipublikasikan (menunggu review desain)

## Apa itu Arkael AI

Arkael AI adalah web kedua setelah [Arkael Clipper](https://arkaelcliper.us.ci).
Bedanya, web ini fokus ke AI saja: pengunjung bisa chat langsung dengan model
`arkael-ai` di halaman, atau memakai API-nya di aplikasi sendiri.

- **Chat di web:** gratis **100rb token** dengan kunci publik `ARKAEL-GRATIS`
  (tanpa daftar).
- **Harga berbasis token:** tidak ada paket tanpa batas — token upstream berbayar,
  jadi semua harga dihitung per token. Token tidak hangus dan tanpa langganan.
- **Kunci Pro:** format `arkael-<32 hex>`, didapat setelah bayar. Saldo token
  masuk ke kunci; tiap panggilan memotong token sesuai pemakaian × multiplier
  model yang dipakai.
- **Cara beli:** chat bot Telegram [@arkaelcliper_bot](https://t.me/arkaelcliper_bot)
  atau lewat website Arkael Clipper, bayar QRIS (GoPay/ShopeePay). Kunci Pro
  dikirim lewat DM Telegram dan tampil di web.

## Paket token (sekali bayar, token tidak hangus)

| Paket | Harga |
|---|---|
| 10 Juta Token | Rp5.000 |
| 20 Juta Token | Rp10.000 |
| 50 Juta Token | Rp18.000 |
| 100 Juta Token | Rp25.000 |
| 200 Juta Token | Rp45.000 |
| 500 Juta Token | Rp105.000 |
| 1 Miliar Token | Rp200.000 |
| 2 Miliar Token | Rp400.000 |

Kuota berkurang sebesar token × multiplier model.

## Paket Spesial (termurah, cara KamiHub)

| Paket | Harga | Ketentuan |
|---|---|---|
| Spesial Hemat — 10 Juta Token | Rp3.000 | Berlaku 30 hari, khusus 3 model Hemat (GLM 5.3 Flash, DeepSeek V4.1 Flash, MiniMax M2.5) |

## Katalog model (contoh)

Multiplier menunjukkan berapa kali lipat token yang dipotong per token asli.
Multiplier dihitung dari harga input per 1 juta token relatif ke model
termurah (GLM 5.3 Flash = 1x).

**Hemat (1x–2x):** GLM 5.3 Flash (1x), DeepSeek V4.1 Flash (1x),
MiniMax M2.5 (2x).

**Seimbang (9x–10x):** DeepSeek V4 Pro (9x), GLM 5.3 (9x),
Mistral Medium 3.5 (10x).

**Frontier (27x):** Grok 4.7 (27x).

**Premium (harga terpisah):** Claude Sonnet 5.5 (Anthropic, via Antigravity)
— dijual terpisah dari paket token standar, chat bot untuk harga paket Sonnet.

Model-model ini memakai kredit provider (AtmoRouter) — aktif setelah kredit
diisi.

## Arsitektur

Satu router, dua web. Web ini hanya **frontend statis** — tidak ada server
sendiri dan tidak ada backend baru.

```
Pengunjung ──► arkaelai.us.ci (halaman statis, Cloudflare Pages)
                    │
                    │  POST /v1/chat/completions
                    ▼
             arkaelcliper.us.ci/v1  (ArkaelRouter, sudah ada di VPS)
                    │
                    ▼
             Gemini → OpenRouter (gratis) → Pollinations → OpenAI
```

- Frontend: `index.html` — satu file mandiri (CSS + JS inline, tanpa build step).
  Chat memanggil `POST https://arkaelcliper.us.ci/v1/chat/completions` dengan
  model `arkael-ai` dan header `Authorization: Bearer <key>`.
- Logo robot: `logo.png` (512px, dipakai di header/footer/avatar chat/favicon).
- Router: sudah berjalan di server Arkael Clipper (`/v1`, model `arkael-ai`).
  Daftar model: `GET /v1/models`.
- Kunci API pengguna disimpan di `localStorage` browser (`arkaelai.key`) —
  tidak pernah dikirim ke mana pun selain router Arkael.

## Struktur repo

```
Arkael-Ai/
├── index.html   # Halaman web (chat, katalog model, paket token, cara beli, FAQ)
├── logo.png     # Logo robot Arkael AI
└── README.md    # File ini
```

## Cara deploy (Cloudflare Pages)

1. Di dashboard Cloudflare, buka **Workers & Pages** → **Create** → **Pages** →
   **Connect to Git**.
2. Pilih repo **Arkael-Dev/Arkael-Ai**, branch `main`.
3. Framework preset: **None**. Build command: *(kosongkan)*. Output directory: `/`
   (atau `.` — file `index.html` ada di root repo).
4. Deploy. Setelah itu, di pengaturan Pages → **Custom domains** → tambah
   `arkaelai.us.ci`.
5. Domain `arkaelai.us.ci` sudah aktif di Cloudflare (Free plan, nameserver
   sudah diarahkan), jadi custom domain langsung jalan setelah ditambahkan.

Tidak perlu build, tidak perlu variabel environment, tidak perlu server baru.

## Catatan

- Jangan pernah menulis kunci API rahasia di repo ini. Satu-satunya key yang
  tertulis di halaman adalah `ARKAEL-GRATIS` — itu memang kunci publik.
- Halaman ini memanggil domain lain (`arkaelcliper.us.ci`) dari browser.
  Kalau nanti request diblokir CORS, perbaikannya ada di sisi server router,
  bukan di file ini.
- Batas gratis 100rb token dan pemotongan token × multiplier ditegakkan di
  sisi server router, bukan di file ini. Kunci gratis di server saat ini masih
  dibatasi tiga kali per hari per IP — untuk benar-benar jadi 100rb token
  perlu perubahan server (pelacakan pemakaian).
