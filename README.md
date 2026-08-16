<div align="center">

# 🌟 Developer Resources Hub

**Koleksi terkurasi tools terbaik untuk developer, AI engineer & marketer — semua dalam satu tempat**

[![Repos](https://img.shields.io/badge/Resources-35+-brightgreen?style=for-the-badge)](https://github.com/azizaeffendi?tab=repositories)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Made in Indonesia](https://img.shields.io/badge/Made%20in-Indonesia-red?style=for-the-badge)](https://github.com/azizaeffendi)
[![AI Powered](https://img.shields.io/badge/AI-Powered-412991?style=for-the-badge&logo=openai)](https://github.com/azizaeffendi)

<br/>

> **Semua resource yang Anda butuhkan sebagai developer modern — AI tools, Claude Code skills, marketing automation, Rails ecosystem, dan lebih banyak lagi. Dikurasi, dijelaskan, dan diorganisir untuk Anda.**

```
┌────────────────────────────────────────────────────────────────────┐
│                    RESOURCE HUB CATEGORIES                         │
├────────────────────────────────────────────────────────────────────┤
│  🤖 AI & Claude Code Skills   (9 resources)                        │
│  ⚡ AI Developer Tools        (8 resources)                        │
│  📱 Frontend & UI             (5 resources)                        │
│  💎 Ruby on Rails Ecosystem   (10 resources)                       │
│  🛠️ Developer Productivity    (3 resources)                        │
│  📊 Business & Marketing      (2 resources)                        │
└────────────────────────────────────────────────────────────────────┘
```

**[🤖 AI & Skills](#-ai--claude-code-skills) · [⚡ AI Tools](#-ai-developer-tools) · [📱 Frontend](#-frontend--ui-components) · [💎 Rails](#-ruby-on-rails-ecosystem) · [🛠️ Productivity](#%EF%B8%8F-developer-productivity)**

</div>

---

## 🤖 AI & Claude Code Skills

> Tools dan skills untuk AI coding agents — Claude Code, Cursor, Codex, dan agentic workflows

### 1. 📊 Marketing Skills for AI Agents
**Repo**: [`azizaeffendi/marketingskills`](https://github.com/azizaeffendi/marketingskills) *(fork dari [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills))*

**Apa ini?** Kumpulan skill untuk Claude Code dan AI agents yang fokus pada marketing — CRO, copywriting, SEO, analitik, dan growth engineering. Agents menggunakan skills ini sebagai instruksi untuk menjalankan task marketing secara otomatis.

**Cara Pakai:**
```bash
# Install via npx
npx skills install marketingskills

# Atau clone langsung
git clone https://github.com/azizaeffendi/marketingskills.git
```

**Use Cases:**
- Generate copy iklan dengan AI agent
- Audit SEO halaman website otomatis
- Buat email sequence dengan satu command
- Analisis kompetitor secara otomatis

---

### 2. 🔒 Cybersecurity Skills for AI Agents
**Repo**: [`azizaeffendi/cybersecurity-skills`](https://github.com/azizaeffendi/cybersecurity-skills) *(fork dari [briiirussell](https://github.com/briiirussell/cybersecurity-skills))*

**Apa ini?** Skills cybersecurity untuk Claude Code, Cursor, dan Codex. Membantu AI agents melakukan security audit, vulnerability scanning, dan best practice implementation.

**Skills yang Termasuk:**
- Security code review
- OWASP top 10 checking
- Dependency vulnerability scan
- Secure coding practices

**Cara Pakai:**
```bash
npx skills install cybersecurity-skills
# Lalu di Claude Code: /security-audit
```

---

### 3. 🎨 Design Plugin for AI Agents
**Repo**: [`azizaeffendi/design-plugin`](https://github.com/azizaeffendi/design-plugin) *(fork dari [0xdesign](https://github.com/0xdesign/design-plugin))*

**Apa ini?** Plugin TypeScript untuk AI coding agents yang membantu dengan keputusan desain — UI patterns, accessibility, dan visual hierarchy.

**Cara Pakai:**
```bash
# Tambahkan ke Claude Code
claude mcp add design-plugin
```

---

### 4. 🔗 Qwoted SEO Backlinks Skill
**Repo**: [`azizaeffendi/qwoted-seo-backlinks-skill`](https://github.com/azizaeffendi/qwoted-seo-backlinks-skill) *(fork dari [Bomx](https://github.com/Bomx/qwoted-seo-backlinks-skill))*

**Apa ini?** Skill Python untuk Claude Code — secara otomatis menemukan peluang backlink di Qwoted dan membangun strategi link building dengan AI.

**Cara Pakai:**
```bash
# Setup credential Qwoted di .env
QWOTED_API_KEY=your_key

# Di Claude Code:
/find-backlink-opportunities --niche "marketing automation"
```

---

### 5. 🤖 Codex Second Opinion Skill
**Repo**: [`azizaeffendi/codex-skill`](https://github.com/azizaeffendi/codex-skill) *(fork dari [cathrynlavery](https://github.com/cathrynlavery/codex-skill))*

**Apa ini?** Shell skill yang memberi Claude Code "second opinion" menggunakan OpenAI Codex — otomatis membuat plan alternatif dan solusi cadangan untuk setiap task.

**Cara Pakai:**
```bash
# Add ke Claude Code skills
# Saat Claude merencanakan task, Codex akan berikan alternatif
/second-opinion "implement user authentication"
```

---

### 6. ✍️ Writing Style Hack
**Repo**: [`azizaeffendi/writing-style-hack`](https://github.com/azizaeffendi/writing-style-hack) *(fork dari [JJenglert1](https://github.com/JJenglert1/writing-style-hack))*

**Apa ini?** Teknik untuk membuat AI menulis dengan gaya yang sangat spesifik dan konsisten — bukan generik. Sangat berguna untuk brand voice dan content marketing.

---

### 7. 🏢 Compound Engineering Plugin
**Repo**: [`azizaeffendi/compound-engineering-plugin`](https://github.com/azizaeffendi/compound-engineering-plugin) *(fork dari [EveryInc](https://github.com/EveryInc/compound-engineering-plugin))*

**Apa ini?** Plugin resmi Compound Engineering untuk Claude Code, Codex, Cursor, dan AI coding agents lainnya. Membantu workflow engineering yang kompleks.

---

### 8. 👔 Hermes Chief of Staff
**Repo**: [`azizaeffendi/hermes-chief-of-staff`](https://github.com/azizaeffendi/hermes-chief-of-staff) *(fork dari [TheCraigHewitt](https://github.com/TheCraigHewitt/hermes-chief-of-staff))*

**Apa ini?** AI Chief of Staff yang membantu mengorganisir, prioritaskan, dan eksekusi task-task penting. Seperti punya asisten pribadi yang berbasis AI.

---

### 9. 🚀 Vercel Agent Skills
**Repo**: [`azizaeffendi/agent-skills`](https://github.com/azizaeffendi/agent-skills) *(fork dari [vercel-labs](https://github.com/vercel-labs/agent-skills))*

**Apa ini?** Koleksi resmi Vercel untuk agent skills — deployment, preview, DNS management, dan Vercel platform operations untuk AI coding agents.

**Cara Pakai:**
```bash
npx skills install @vercel/agent-skills
# Agent bisa langsung deploy: /deploy to vercel
```

---

## ⚡ AI Developer Tools

> Tools AI yang langsung bisa digunakan untuk development dan produktivitas

### 10. 🦜 Open Interpreter
**Repo**: [`azizaeffendi/open-interpreter`](https://github.com/azizaeffendi/open-interpreter) *(fork dari [openinterpreter](https://github.com/openinterpreter/open-interpreter))*

**⭐ 63K+ stars — Salah satu AI tool paling powerful yang tersedia**

**Apa ini?** Interface bahasa natural untuk komputer Anda. Ketik apa yang ingin dilakukan, Open Interpreter akan menulis dan menjalankan kode untuk Anda — Python, JavaScript, Shell, dan lainnya.

**Cara Install:**
```bash
pip install open-interpreter
interpreter
```

**Contoh Penggunaan:**
```
> Analisis file CSV penjualan saya dan buat grafik
> Download semua gambar dari website ini
> Edit semua foto di folder ini menjadi 800x600
> Buat spreadsheet dari data JSON ini
```

**Why It's Amazing:** Bayangkan punya programmer yang bisa mengeksekusi kode apapun di komputer Anda hanya dengan instruksi bahasa natural.

---

### 11. 🦞 OpenClaw — Personal AI Assistant
**Repo**: [`azizaeffendi/openclaw`](https://github.com/azizaeffendi/openclaw) *(fork dari [openclaw](https://github.com/openclaw/openclaw))*

**Apa ini?** AI assistant personal yang berjalan di semua OS dan platform. "The lobster way" — powerful, local-first AI assistant.

---

### 12. ⚡ Claw Code
**Repo**: [`azizaeffendi/claw-code`](https://github.com/azizaeffendi/claw-code) *(fork dari [ultraworkers](https://github.com/ultraworkers/claw-code))*

**Apa ini?** AI coding assistant yang ditulis dengan Rust — blazingly fast performance.

---

### 13. 🗺️ Geo AEO Tracker
**Repo**: [`azizaeffendi/geo-aeo-tracker`](https://github.com/azizaeffendi/geo-aeo-tracker) *(fork dari [danishashko](https://github.com/danishashko/geo-aeo-tracker))*

**Apa ini?** Open-source AI visibility intelligence dashboard. Track visibility AI Anda di berbagai platform dan geolokasi — essential untuk AEO (Answer Engine Optimization).

**Cara Setup:**
```bash
git clone https://github.com/azizaeffendi/geo-aeo-tracker.git
npm install && npm run dev
```

**Use Case:** Monitor seberapa sering brand/bisnis Anda muncul di jawaban AI (ChatGPT, Claude, Perplexity) untuk berbagai pertanyaan.

---

### 14. 💬 NanoChat by Karpathy
**Repo**: [`azizaeffendi/nanochat`](https://github.com/azizaeffendi/nanochat) *(fork dari [karpathy](https://github.com/karpathy/nanochat))*

**Apa ini?** ChatGPT terbaik yang bisa dibuat dengan $100 — oleh Andrej Karpathy (mantan Director of AI Tesla, OpenAI). Minimal, efisien, dan educational.

**Cara Pakai:**
```bash
git clone https://github.com/azizaeffendi/nanochat.git
pip install -r requirements.txt
python chat.py
```

---

### 15. 🎨 JSON Render — Generative UI
**Repo**: [`azizaeffendi/json-render`](https://github.com/azizaeffendi/json-render) *(fork dari [vercel-labs](https://github.com/vercel-labs/json-render))*

**Apa ini?** Framework Generative UI dari Vercel Labs. AI dapat merender UI components secara dinamis berdasarkan JSON output — masa depan dari AI-driven interfaces.

---

### 16. 🔄 Workflow Builder Template
**Repo**: [`azizaeffendi/workflow-builder-template`](https://github.com/azizaeffendi/workflow-builder-template) *(fork dari [vercel-labs](https://github.com/vercel-labs/workflow-builder-template))*

**Apa ini?** Template platform visual AI workflow automation dari Vercel Labs. Build drag-and-drop AI workflow builders.

---

### 17. 🧪 Agent QA
**Repo**: [`vostride/agent-qa`](https://github.com/vostride/agent-qa)

**⭐ 812 stars**

**Apa ini?** Agen QA yang terus belajar untuk menulis dan menjalankan pengujian web/mobile dengan bahasa natural, memori pengujian persisten, selector self-healing, dan bukti kegagalan.

**Cara Pakai:**
```bash
npm install -D agent-qa
npx agent-qa init --platform web
```

**Use Case:** Simpan alur regresi, jalankan ulang setelah perubahan aplikasi, lalu triage hasil melalui CLI, dashboard, atau 33 MCP tools.

**Lisensi:** FSL-1.1-ALv2 (source-available, bukan OSI open source; beralih ke Apache-2.0 dua tahun setelah rilis).

---

## 📱 Frontend & UI Components

> Library komponen dan tools untuk membangun UI yang indah

### 18. 🗺️ MapCN — Beautiful Map Components
**Repo**: [`azizaeffendi/mapcn`](https://github.com/azizaeffendi/mapcn) *(fork dari [AnmolSaini16](https://github.com/AnmolSaini16/mapcn))*

**⭐ 9.6K+ stars**

**Apa ini?** Komponen peta yang indah — 100% gratis, zero config, one command setup. TypeScript, React-ready.

**Cara Install:**
```bash
npx create-mapcn@latest
# Selesai! Map siap dalam 60 detik
```

---

### 19. 📱 Capacitor — Cross-Platform Apps
**Repo**: [`azizaeffendi/capacitor`](https://github.com/azizaeffendi/capacitor) *(fork dari [ionic-team](https://github.com/ionic-team/capacitor))*

**⭐ 15.8K+ stars — By Ionic Team**

**Apa ini?** Build cross-platform Native Progressive Web Apps untuk iOS, Android, dan Web dengan satu codebase. Alternatif React Native yang menggunakan web teknologi.

**Cara Pakai:**
```bash
npm install @capacitor/core @capacitor/cli
npx cap init
npx cap add ios
npx cap add android
```

---

### 20. 🎨 Instruckt Laravel
**Repo**: [`azizaeffendi/instruckt-laravel`](https://github.com/azizaeffendi/instruckt-laravel) *(fork dari [joshcirre](https://github.com/joshcirre/instruckt-laravel))*

**Apa ini?** Visual feedback tool untuk agentic Laravel workflow. Berikan instruksi visual ke AI agent yang bekerja dengan Laravel project Anda.

---

### 21. 🧩 Maquina Components
**Repo**: [`azizaeffendi/maquina_components`](https://github.com/azizaeffendi/maquina_components) *(fork dari [maquina-app](https://github.com/maquina-app/maquina_components))*

**Apa ini?** Modern UI components untuk Ruby on Rails, powered by TailwindCSS dan Stimulus. Copy-paste components untuk Rails developers.

---

### 22. 🎨 TailwindCSS Stimulus Components
**Repo**: [`azizaeffendi/tailwindcss-stimulus-components`](https://github.com/azizaeffendi/tailwindcss-stimulus-components) *(fork dari [excid3](https://github.com/excid3/tailwindcss-stimulus-components))*

**Apa ini?** Set StimulusJS components untuk TailwindCSS apps. Mirip Bootstrap tapi untuk Tailwind + Stimulus.

---

## 💎 Ruby on Rails Ecosystem

> Tools terbaik untuk membangun aplikasi Ruby on Rails

### 23. 💳 Pay — Payments for Rails
**Repo**: [`azizaeffendi/pay`](https://github.com/azizaeffendi/pay) *(fork dari [pay-rails](https://github.com/pay-rails/pay))*

**⭐ 2.2K+ stars**

**Apa ini?** Payments untuk Ruby on Rails apps. Integrasi Stripe, Braintree, Paddle, dan lainnya dengan gem yang sederhana.

**Cara Install:**
```ruby
# Gemfile
gem 'pay'

# Terminal
bundle install
rails pay:install:migrations
rails db:migrate
```

---

### 24. 🗂️ Pagy — Best Pagination Gem
**Repo**: [`azizaeffendi/pagy`](https://github.com/azizaeffendi/pagy) *(fork dari [ddnexus](https://github.com/ddnexus/pagy))*

**⭐ 5K+ stars — 🏆 The Best Pagination Ruby Gem**

**Apa ini?** Pagination gem tercepat dan paling efisien untuk Ruby. 40x lebih cepat dari Kaminari, 36x lebih cepat dari WillPaginate.

---

### 25. 🏠 Madmin — Admin Interface for Rails
**Repo**: [`azizaeffendi/madmin`](https://github.com/azizaeffendi/madmin) *(fork dari [excid3](https://github.com/excid3/madmin))*

**Apa ini?** Robust Admin Interface untuk Ruby on Rails. Alternative yang lebih modern dari ActiveAdmin.

---

### 26. 🚀 GoRails App Template
**Repo**: [`azizaeffendi/gorails-app-template`](https://github.com/azizaeffendi/gorails-app-template) *(fork dari [excid3](https://github.com/excid3/gorails-app-template))*

**Apa ini?** Template Rails application yang langsung siap dengan fitur-fitur penting — dari GoRails.com.

**Cara Pakai:**
```bash
rails new myapp -d postgresql \
  -m https://raw.githubusercontent.com/azizaeffendi/gorails-app-template/master/template.rb
```

---

### 27. ⚡ SpeedRail — Rails 8 Template
**Repo**: [`azizaeffendi/speedrail`](https://github.com/azizaeffendi/speedrail) *(fork dari [ryanckulp](https://github.com/ryanckulp/speedrail))*

**Apa ini?** Rails 8 app template dengan Devise auth, Stripe billing, Tailwind CSS, admin panel. Mulai SaaS dalam hitungan menit.

---

### 28. 🤖 Ruby OpenAI
**Repo**: [`azizaeffendi/ruby-openai`](https://github.com/azizaeffendi/ruby-openai) *(fork dari [alexrudall](https://github.com/alexrudall/ruby-openai))*

**⭐ 3.2K+ stars — GPT-5 & Realtime WebRTC compatible**

**Apa ini?** OpenAI API wrapper untuk Ruby. Integrasi GPT, DALL-E, Whisper, dan semua OpenAI models ke Ruby/Rails app.

```ruby
gem 'ruby-openai'

client = OpenAI::Client.new(access_token: ENV["OPENAI_API_KEY"])
response = client.chat(parameters: {
  model: "gpt-4o",
  messages: [{ role: "user", content: "Hello!" }]
})
```

---

### 29. 🦞 Hotwire Combobox
**Repo**: [`azizaeffendi/hotwire_combobox`](https://github.com/azizaeffendi/hotwire_combobox) *(fork dari [josefarias](https://github.com/josefarias/hotwire_combobox))*

**Apa ini?** Accessible autocomplete/combobox untuk Ruby on Rails — menggunakan Hotwire (Turbo + Stimulus).

---

### 30. 📋 Fizzy — Kanban by Basecamp
**Repo**: [`azizaeffendi/fizzy`](https://github.com/azizaeffendi/fizzy) *(fork dari [basecamp](https://github.com/basecamp/fizzy))*

**⭐ 7.8K+ stars — By Basecamp (creators of Ruby on Rails)**

**Apa ini?** Kanban as it should be — bukan sebagaimana yang selama ini ada. Project management tool open source dari Basecamp.

---

### 31. 🛒 Product Hunt Upvotes Tracker
**Repo**: [`azizaeffendi/product_hunt_upvotes`](https://github.com/azizaeffendi/product_hunt_upvotes) *(fork dari [ryanckulp](https://github.com/ryanckulp/product_hunt_upvotes))*

**Apa ini?** Download CSV upvotes dari Product Hunt — analisis siapa yang upvote produk Anda untuk outreach dan audience building.

---

## 🛠️ Developer Productivity

> Tools yang meningkatkan produktivitas developer sehari-hari

### 32. 📨 TextBelt — Free SMS API
**Repo**: [`azizaeffendi/textbelt`](https://github.com/azizaeffendi/textbelt) *(fork dari [typpo](https://github.com/typpo/textbelt))*

**⭐ 3.3K+ stars**

**Apa ini?** API gratis untuk mengirim SMS keluar. Cocok untuk OTP, notifikasi, dan alerts tanpa biaya tinggi.

**Cara Pakai:**
```bash
# Self-host
git clone https://github.com/azizaeffendi/textbelt.git
npm install

# Via API
curl -X POST https://textbelt.com/text \
  -d phone=08123456789 \
  -d message='Hello from TextBelt!' \
  -d key=textbelt
```

---

### 33. 💬 SLK — Blazingly Fast Slack TUI
**Repo**: [`azizaeffendi/slk`](https://github.com/azizaeffendi/slk) *(fork dari [gammons](https://github.com/gammons/slk))*

**Apa ini?** Terminal UI (TUI) untuk Slack yang ditulis dengan Go. Akses Slack langsung dari terminal tanpa membuka browser/app berat.

```bash
# Install
go install github.com/azizaeffendi/slk@latest
slk
```

---

### 34. ⌨️ Espanso — Cross-Platform Text Expander
**Repo**: [`azizaeffendi/espanso`](https://github.com/azizaeffendi/espanso) *(fork dari [espanso](https://github.com/espanso/espanso))*

**⭐ 13.9K+ stars — Privacy-first, written in Rust**

**Apa ini?** Text expander yang berjalan di semua OS. Ketik shortcut, dapatkan teks panjang. Sangat berguna untuk developer dan marketer.

**Contoh Setup:**
```yaml
# ~/.config/espanso/match/base.yml
matches:
  - trigger: ":email"
    replace: "hello@yourdomain.com"
  
  - trigger: ":addr"
    replace: "Jl. Sudirman No. 1, Jakarta Selatan"
  
  - trigger: ":wa"
    replace: "Halo! Terima kasih sudah menghubungi kami 😊"
  
  - trigger: ":sign"
    replace: |
      Best regards,
      Muhammad Aziz A Effendi
      Full-Stack Developer | AI Marketing Engineer
```

---

## 📊 Business & Marketing Resources

### 35. 🛍️ Awesome Black Friday Deals
**Repo**: [`azizaeffendi/Awesome-Black-Friday-Cyber-Monday`](https://github.com/azizaeffendi/Awesome-Black-Friday-Cyber-Monday) *(fork dari [trungdq88](https://github.com/trungdq88/Awesome-Black-Friday-Cyber-Monday))*

**⭐ 7.5K+ stars**

**Apa ini?** Koleksi deals terbaik app, software, dan SaaS saat Black Friday dan Cyber Monday. Di-maintain setiap tahun oleh komunitas.

**Use Case:** Hemat ribuan dolar untuk tools yang Anda gunakan setiap tahun dengan memanfaatkan diskon ini.

---

## 🗺️ Quick Navigation

| Kategori | Jumlah | Repos |
|----------|--------|-------|
| 🤖 AI & Claude Code Skills | 9 | marketingskills, cybersecurity-skills, design-plugin, qwoted-seo-backlinks-skill, codex-skill, writing-style-hack, compound-engineering-plugin, hermes-chief-of-staff, agent-skills |
| ⚡ AI Developer Tools | 8 | open-interpreter, openclaw, claw-code, geo-aeo-tracker, nanochat, json-render, workflow-builder-template, agent-qa |
| 📱 Frontend & UI | 5 | mapcn, capacitor, instruckt-laravel, maquina_components, tailwindcss-stimulus-components |
| 💎 Ruby on Rails | 10 | pay, pagy, madmin, gorails-app-template, speedrail, ruby-openai, hotwire_combobox, fizzy, product_hunt_upvotes, ruby-openai |
| 🛠️ Productivity | 3 | textbelt, slk, espanso |
| 📊 Business | 1 | Awesome-Black-Friday-Cyber-Monday |

---

## 🔗 Terhubung dengan Saya

Semua resource ini dikurasi dan diorganisir oleh:

<div align="center">

**Muhammad Aziz A Effendi**
*Full-Stack Developer · AI Marketing Engineer · Indonesia*

[![GitHub](https://img.shields.io/badge/GitHub-@azizaeffendi-181717?style=flat-square&logo=github)](https://github.com/azizaeffendi)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail)](mailto:bagijuruss@gmail.com)

*Butuh bantuan implementasi salah satu tool ini? [Hubungi saya →](mailto:bagijuruss@gmail.com)*

</div>

---

## 📜 Lisensi

Semua repository di sini adalah fork dari karya original masing-masing author. Kredit sepenuhnya milik para pencipta aslinya. Panduan dan penjelasan di README ini:

MIT © [azizaeffendi](https://github.com/azizaeffendi)

---

<div align="center">

⭐ **Jika resource hub ini berguna, berikan star!**

*Diupdate secara berkala dengan tools baru yang terbaik.*

</div>
