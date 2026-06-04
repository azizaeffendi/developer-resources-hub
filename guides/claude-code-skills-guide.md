# 🤖 Panduan Lengkap: Claude Code Agent Skills

## Apa itu Agent Skills?

Agent Skills adalah instruksi yang bisa diinstall ke AI coding agents (Claude Code, Cursor, Codex, Windsurf) sehingga mereka punya kemampuan spesifik yang terstandarisasi.

Bayangkan seperti "apps" untuk AI agent Anda.

---

## Skills yang Tersedia di Repository Ini

### Marketing Skills
**Source**: [`azizaeffendi/marketingskills`](https://github.com/azizaeffendi/marketingskills)

```bash
# Install
npx skills install marketingskills

# Atau install spesifik skill
npx skills install marketingskills/copywriting
npx skills install marketingskills/seo-audit
```

**Skills yang tersedia:**
```
/copywriting         → Generate copy iklan, landing page, email
/seo-audit           → Audit SEO halaman website
/social-content      → Buat konten sosmed yang optimal
/email-sequence      → Generate email sequence lengkap
/ab-test-setup       → Setup A/B test yang benar
/competitor-analysis → Analisis kompetitor
/pricing-strategy    → Strategi pricing berdasarkan market
/launch-strategy     → Blueprint peluncuran produk
```

---

### Cybersecurity Skills
**Source**: [`azizaeffendi/cybersecurity-skills`](https://github.com/azizaeffendi/cybersecurity-skills)

```bash
npx skills install cybersecurity-skills
```

**Skills yang tersedia:**
```
/security-review     → Code review fokus keamanan
/owasp-check         → Check OWASP Top 10 vulnerabilities
/dep-audit           → Audit dependencies untuk CVE
/pen-test-guide      → Panduan penetration testing
/secure-auth         → Implement secure authentication
```

---

### Vercel Agent Skills
**Source**: [`azizaeffendi/agent-skills`](https://github.com/azizaeffendi/agent-skills)

```bash
npx skills install @vercel/agent-skills
```

**Skills yang tersedia:**
```
/deploy              → Deploy ke Vercel
/preview             → Buat preview deployment
/domains             → Manage domain di Vercel
/env                 → Manage environment variables
/logs                → View deployment logs
```

---

## Cara Install ke Claude Code

### Method 1: npx (Termudah)
```bash
npx skills install marketingskills
```

### Method 2: Clone Manual
```bash
git clone https://github.com/azizaeffendi/marketingskills.git ~/.claude/skills/marketingskills
```

### Method 3: Git Submodule (Untuk Project)
```bash
cd your-project
git submodule add https://github.com/azizaeffendi/marketingskills.git .skills/marketing
```

---

## Cara Buat Skill Sendiri

```markdown
# my-custom-skill.md

## Description
Skill untuk [tujuan spesifik]

## Usage
/my-skill [parameter]

## Instructions
1. Step pertama yang AI lakukan
2. Step kedua
3. Step ketiga

## Output Format
AI akan menghasilkan output dalam format:
[describe expected output]

## Examples
Input: "audit SEO homepage"
Output: [contoh output]
```

Save di `~/.claude/skills/my-custom-skill.md` dan siap digunakan!

---

## Best Practices

```
✅ DO:
- Install hanya skills yang relevan dengan project
- Buat skill yang spesifik dan fokus
- Test skill dengan berbagai input
- Update skills secara berkala

❌ DON'T:
- Install terlalu banyak skills (bisa confuse agent)
- Buat skill yang overlap satu sama lain
- Lupa update skill ketika workflow berubah
```