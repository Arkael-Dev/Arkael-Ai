<div align="center">

# Arkael AI

### Chat AI & API AI — 19 model, gratis 100rb token, tanpa daftar.

**Chat AI dan API AI OpenAI-compatible untuk Indonesia** — satu kunci untuk chat di web dan aplikasi kamu. Gratis 100rb token, paket token mulai Rp3.000, bayar QRIS. Token tidak hangus, tanpa langganan.

<br>

<p>
  <a href="https://arkaelai.us.ci/"><img src="https://img.shields.io/website?url=https%3A%2F%2Farkaelai.us.ci%2F&label=arkaelai.us.ci&style=flat-square" alt="Website" height="20"></a>&nbsp;
  <a href="https://github.com/Arkael-Dev/Arkael-Ai/stargazers"><img src="https://img.shields.io/github/stars/Arkael-Dev/Arkael-Ai?style=flat-square" alt="GitHub Stars" height="20"></a>&nbsp;
  <img src="https://img.shields.io/badge/Model-19-blue?style=flat-square" alt="19 Model" height="20">&nbsp;
  <img src="https://img.shields.io/badge/Gratis-100rb%20token-green?style=flat-square" alt="Gratis 100rb token" height="20">
</p>

<br>

<p>
  <a href="https://arkaelai.us.ci/"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://arkaelai.us.ci/#paket"><strong>Paket</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://t.me/arkaelcliper_bot"><strong>Bot Telegram</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://arkaelcliper.us.ci/"><strong>Arkael Clipper</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#api"><strong>API</strong></a>
</p>

</div>

---

## Apa itu Arkael AI

Arkael AI adalah layanan chat AI dan API AI berbahasa Indonesia. Buka [arkaelai.us.ci](https://arkaelai.us.ci/), ketik pertanyaan, AI langsung menjawab. Buat developer, API-nya OpenAI-compatible — cukup ganti base URL dan model, SDK atau tool apa pun yang mendukung OpenAI API bisa langsung dipakai.

- **Gratis 100rb token** dengan kunci publik `ARKAEL-GRATIS` — tanpa daftar, tanpa kartu kredit.
- **19 model** — GPT, Claude, Gemini, dan lainnya, dalam satu API.
- **Harga berbasis token** — bayar sekali, token tidak hangus, tanpa langganan.
- **5 mode (agen)** — Chat Biasa, Trading, Coding, Makalah, dan Bahas Agama.
- **Kunci Pro** — format `arkael-...`, didapat setelah bayar, dikirim lewat DM Telegram dan tampil di web.

## 5 Mode (Agen)

| Mode | Cocok untuk |
| --- | --- |
| Chat Biasa | Tanya apa saja, sehari-hari |
| Agen Trading | Analisis dan riset pasar (crypto, forex, saham, emas) dengan data live — bukan saran keuangan |
| Agen Coding | Tulis, jelaskan, debug, dan perbaiki kode |
| Agen Makalah | Makalah dan tugas kuliah, struktur akademik |
| Bahas Agama | Diskusi agama dan kisah nabi, sahabat, dan orang saleh — semua agama |

## Katalog Model

Kuota berkurang sebesar token asli × multiplier model. Model default `arkael-ai` adalah router otomatis yang memilih model hemat terbaik. Daftar lengkap (19 entri) selalu tersedia di `GET /v1/models`.

**Hemat (1x–2x):** GLM 5.3 Flash (1x), DeepSeek V4.1 Flash (1x), MiniMax M3.1 Flash (1x), MiniMax M2.5 (2x), MiniMax M2.7 (2x), GPT 5.4 Mini (2x), GLM 5.4 (2x).

**Seimbang (3x–13x):** Claude Haiku 5.5 (3x), GPT 5.6 Terra (3x), Gemini 4 Hydrogen (4x), DeepSeek V4 Pro (9x), GLM 5.3 (9x), Mistral Medium 3.5 (10x), GPT-6 Luna (13x), GPT 6.2 Sol (13x).

**Frontier:** Grok 4.7 (27x), Claude Sonnet 5.5 (15x — hanya untuk Paket Spesial Sonnet).

## Paket Token

Sekali bayar, token tidak hangus, tanpa langganan.

| Paket | Harga |
| --- | --- |
| 10 Juta Token | Rp5.000 |
| 20 Juta Token | Rp10.000 |
| 50 Juta Token | Rp18.000 |
| 100 Juta Token | Rp25.000 |
| 200 Juta Token | Rp45.000 |
| 500 Juta Token | Rp105.000 |
| 1 Miliar Token | Rp200.000 |
| 2 Miliar Token | Rp400.000 |

### Paket Spesial

| Paket | Harga | Ketentuan |
| --- | --- | --- |
| Spesial Hemat — 10 Juta Token | Rp3.000 | Berlaku 30 hari, khusus 3 model Hemat (GLM 5.3 Flash, DeepSeek V4.1 Flash, MiniMax M2.5) |
| Spesial Sonnet — 10 Juta Token | Rp30.000 | Berlaku 30 hari, khusus Claude Sonnet 5.5 |

## Cara Beli

1. Buka [arkaelai.us.ci](https://arkaelai.us.ci/) atau chat bot Telegram [@arkaelcliper_bot](https://t.me/arkaelcliper_bot).
2. Pilih paket token, bayar lewat QRIS (GoPay / ShopeePay / semua e-wallet).
3. Kunci Pro (`arkael-...`) dikirim lewat DM Telegram dan tampil di web.
4. Tempel kunci Pro di kolom API key di web — kuota mengikuti paket kamu.

Pembeli yang belum memasukkan kunci Pro di web tetap memakai jatah gratis (100rb token). Pastikan kunci Pro sudah ditempel supaya token paket yang terpakai.

## API

OpenAI-compatible. Base URL:

```
https://arkaelai.us.ci/v1
```

### Chat

```bash
curl https://arkaelai.us.ci/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ARKAEL-GRATIS" \
  -d '{
    "model": "arkael-ai",
    "messages": [{"role": "user", "content": "Halo, apa kabar?"}]
  }'
```

### Daftar Model

```bash
curl https://arkaelai.us.ci/v1/models
```

Ganti `ARKAEL-GRATIS` dengan kunci Pro kamu (`arkael-...`) untuk memakai kuota paket. Tanpa kunci, jatah gratis 100rb token berlaku per IP.

## Struktur Repo

```
Arkael-Ai/
├── index.html      # Halaman web Arkael AI (chat, paket, FAQ, API docs)
├── robots.txt
├── sitemap.xml
└── .github/
    └── workflows/
        └── deploy.yml  # Deploy otomatis ke VPS
```

Repo ini berisi source code halaman web Arkael AI. Layanan berjalan di VPS dan di-deploy otomatis setiap push ke branch `main`.

---

© 2026 Arkael-Dev
