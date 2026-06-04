# ⌨️ Espanso — Setup Produktivitas Maksimal

## Apa itu Espanso?

Text expander cross-platform yang berjalan di Windows, macOS, dan Linux. Ketik shortcut pendek → expand menjadi teks panjang, template, bahkan kode program.

**Source**: [`azizaeffendi/espanso`](https://github.com/azizaeffendi/espanso)

---

## Instalasi

```bash
# macOS
brew install espanso

# Windows (via Chocolatey)
choco install espanso

# Linux
snap install espanso --classic
```

---

## Konfigurasi Siap Pakai

### Untuk Developer
```yaml
# ~/.config/espanso/match/developer.yml
matches:
  # Git shortcuts
  - trigger: ":gco"
    replace: "git checkout -b "
  
  - trigger: ":glog"
    replace: "git log --oneline --graph --all"
  
  - trigger: ":console"
    replace: "console.log($|$);"
    vars:
      - name: "|"
        type: cursor
  
  # Code snippets
  - trigger: ":trycatch"
    replace: |
      try {
        $|$
      } catch (error) {
        console.error(error);
      }
  
  - trigger: ":async"
    replace: "async function $|$() {\n  \n}"
  
  # Environment
  - trigger: ":localhost"
    replace: "http://localhost:3000"
  
  - trigger: ":apikey"
    replace: "{{OUTPUT}}"
    vars:
      - name: OUTPUT
        type: shell
        params:
          cmd: "echo $OPENAI_API_KEY"
```

### Untuk Marketer & Business
```yaml
# ~/.config/espanso/match/marketing.yml
matches:
  # Contact info
  - trigger: ":myemail"
    replace: "bagijuruss@gmail.com"
  
  - trigger: ":myweb"
    replace: "https://github.com/azizaeffendi"
  
  # Common responses (Indonesian)
  - trigger: ":salam"
    replace: |
      Halo! Terima kasih sudah menghubungi saya 😊
      
      Bagaimana saya bisa membantu Anda hari ini?
  
  - trigger: ":followup"
    replace: |
      Halo [Nama],
      
      Sekadar menindaklanjuti pesan saya sebelumnya.
      Apakah Anda sudah sempat melihatnya?
      
      Saya senang sekali bisa mendiskusikan ini lebih lanjut.
      
      Best regards,
      Muhammad Aziz A Effendi
  
  - trigger: ":proposal"
    replace: |
      Terima kasih atas kepercayaan Anda!
      
      Saya akan menyiapkan proposal dalam 24 jam ke depan
      dan mengirimkannya ke email Anda.
      
      Jika ada pertanyaan, jangan ragu untuk menghubungi saya.
  
  # Quick dates
  - trigger: ":today"
    replace: "{{TODAY}}"
    vars:
      - name: TODAY
        type: date
        params:
          format: "%d %B %Y"
  
  - trigger: ":now"
    replace: "{{NOW}}"
    vars:
      - name: NOW
        type: date
        params:
          format: "%H:%M WIB"
```

### Untuk AI & Prompt Engineering
```yaml
# ~/.config/espanso/match/ai-prompts.yml
matches:
  # Quick AI prompts
  - trigger: ":roleai"
    replace: "Kamu adalah [PERAN] yang berpengalaman di [BIDANG]. "
  
  - trigger: ":improve"
    replace: |
      Tolong perbaiki teks berikut agar lebih:
      - Profesional dan persuasif
      - Mudah dipahami
      - Bebas dari grammatical errors
      
      Teks: 
  
  - trigger: ":translate"
    replace: "Terjemahkan teks berikut ke Bahasa Indonesia yang natural:\n\n"
  
  - trigger: ":summarize"
    replace: "Buat ringkasan dari teks berikut dalam 3 poin utama:\n\n"
  
  - trigger: ":seo"
    replace: |
      Buat meta title dan description SEO untuk halaman ini:
      Topik: 
      Keyword utama: 
      Target audience: 
```

---

## Fitur Canggih

### Dynamic Snippets
```yaml
# Input form sebelum expand
- trigger: ":meeting"
  replace: |
    📅 Meeting dengan {{name}}
    Tanggal: {{date}}
    Agenda: {{agenda}}
  vars:
    - name: name
      type: form
      params:
        layout: "Nama peserta: [[name]]"
    - name: date
      type: date
      params:
        format: "%d %B %Y"
    - name: agenda
      type: form
      params:
        layout: "Agenda: [[agenda]]"
```

### Shell Integration
```yaml
# Jalankan command dan insert hasilnya
- trigger: ":ip"
  replace: "{{OUTPUT}}"
  vars:
    - name: OUTPUT
      type: shell
      params:
        cmd: "curl -s ifconfig.me"

- trigger: ":git-branch"
  replace: "{{OUTPUT}}"
  vars:
    - name: OUTPUT
      type: shell
      params:
        cmd: "git branch --show-current"
```