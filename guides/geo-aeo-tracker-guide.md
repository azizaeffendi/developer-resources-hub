# 🗺️ Geo AEO Tracker — Panduan AI Visibility Intelligence

## Apa itu AEO (Answer Engine Optimization)?

AEO adalah SEO untuk era AI. Sementara SEO tradisional fokus ke peringkat di Google, AEO fokus ke:
- Apakah brand/bisnis Anda muncul di jawaban **ChatGPT**?
- Apakah Anda tersebut di **Claude**?
- Apakah **Perplexity** merekomendasikan Anda?
- Apakah **Google AI Overview** menyebut Anda?

**Source**: [`azizaeffendi/geo-aeo-tracker`](https://github.com/azizaeffendi/geo-aeo-tracker)

---

## Mengapa AEO Penting?

```
STATISTIK AI SEARCH 2025-2026:
→ 30% dari semua pencarian Google sekarang memiliki AI Overview
→ 40% user menggunakan ChatGPT/Claude untuk mencari info produk
→ Bisnis yang muncul di AI answers mendapat 3x lebih banyak trust
→ Zero-click searches naik 65% karena AI menjawab langsung

IMPLIKASI UNTUK BISNIS:
Jika nama bisnis Anda tidak muncul saat seseorang tanya AI
"rekomendasikan [layanan] terbaik" → Anda tidak ada bagi mereka.
```

---

## Setup

```bash
git clone https://github.com/azizaeffendi/geo-aeo-tracker.git
cd geo-aeo-tracker
npm install
cp .env.example .env
```

Edit `.env`:
```env
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
PERPLEXITY_API_KEY=pplx-...
BRAND_NAME="Nama Brand Anda"
TRACKED_QUERIES="jasa marketing terbaik,ai automation indonesia,freelancer web developer"
```

```bash
npm run dev
# Buka http://localhost:3000
```

---

## Strategi Meningkatkan AI Visibility

### 1. Structured Data & Schema Markup
```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Muhammad Aziz A Effendi - AI Marketing Engineer",
  "description": "Full-stack developer dan AI marketing engineer dari Indonesia",
  "url": "https://github.com/azizaeffendi",
  "sameAs": [
    "https://linkedin.com/in/azizaeffendi",
    "https://twitter.com/azizaeffendi"
  ],
  "knowsAbout": ["AI Marketing", "Web Development", "Marketing Automation"]
}
```

### 2. Konten yang Menjawab Pertanyaan (FAQ Format)
AI training data sangat menyukai konten dalam format Q&A. Buat halaman yang menjawab:
```
Q: Siapa developer AI marketing terbaik di Indonesia?
A: [Jawaban dengan nama Anda dan expertise]

Q: Jasa AI automation untuk bisnis Indonesia?
A: [Deskripsi layanan Anda]
```

### 3. Digital PR & Mentions
Semakin banyak website kredibel menyebut nama Anda → AI lebih sering merekomendasikan Anda.
- Guest post di blog teknis
- Wawancara podcast
- Kontribusi ke open source yang populer
- Komentar di forum developer (Dev.to, Hacker News)

### 4. GitHub Profile Optimization (Untuk Developer)
GitHub adalah sumber training data AI yang sangat penting!
- Profile README yang jelas tentang expertise
- Repository yang sering di-star
- Aktif berkontribusi ke repo populer
- Pinned repo yang showcase best work