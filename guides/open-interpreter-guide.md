# 🦜 Open Interpreter — Panduan Lengkap Bahasa Indonesia

## Apa itu Open Interpreter?

Open Interpreter memungkinkan LLM (GPT-4, Claude, Gemini) untuk menjalankan kode di komputer Anda secara lokal. Ketik instruksi dalam bahasa natural, AI tulis dan eksekusi kode.

**Source**: [`azizaeffendi/open-interpreter`](https://github.com/azizaeffendi/open-interpreter)

---

## Instalasi

```bash
# Via pip
pip install open-interpreter

# Jalankan
interpreter

# Dengan model tertentu
interpreter --model gpt-4o
interpreter --model claude-3-5-sonnet-20241022
interpreter --model ollama/llama3  # Local model, GRATIS
```

---

## 50 Use Cases yang Bisa Dilakukan

### 📊 Data & Analytics
```
> Buka file penjualan.xlsx dan buat summary statistik
> Plot grafik revenue per bulan dari data CSV ini
> Analisis kolom mana yang paling berkorelasi
> Bersihkan data: hapus duplikat dan isi missing values
> Export hasil analisis ke PDF report
```

### 🌐 Web & API
```
> Scrape semua harga produk dari website ini dan simpan ke CSV
> Download semua gambar dari halaman ini
> Cek status semua URL di file list.txt
> Fetch data dari API ini dan format ke JSON yang bersih
> Monitor harga website competitor setiap jam
```

### 📁 File Management
```
> Rename semua file foto sesuai tanggal diambil
> Kompres semua gambar di folder ini menjadi < 500KB
> Ubah semua file .docx ke PDF
> Sortir file ke subfolder berdasarkan ekstensi
> Hapus semua file lebih dari 1 tahun dan tidak pernah dibuka
```

### 🎵 Media Processing
```
> Potong video ini dari menit 2:30 ke 5:45
> Gabungkan semua audio di folder ini menjadi satu file
> Tambahkan subtitle ke video ini
> Kompres video tanpa kehilangan kualitas yang terlihat
> Extract semua frame dari video sebagai gambar
```

### 💼 Business Automation
```
> Kirim email ke semua alamat di daftar.csv dengan template ini
> Buat invoice PDF dari data di spreadsheet
> Parse semua PDF laporan dan extract angka key metrics
> Update spreadsheet Google dengan data terbaru dari API
> Generate laporan bulanan dari database
```

---

## Tips & Tricks

### Gunakan Mode Aman
```bash
# Mode aman — tanya konfirmasi sebelum eksekusi kode
interpreter --safe_mode ask

# Mode auto — langsung eksekusi (hati-hati!)
interpreter --safe_mode off
```

### Gunakan Local Model (Gratis!)
```bash
# Install Ollama dulu
curl -fsSL https://ollama.ai/install.sh | sh

# Download model
ollama pull llama3

# Jalankan Open Interpreter dengan model lokal
interpreter --model ollama/llama3
# GRATIS — tidak butuh API key!
```

### Custom System Prompt
```bash
interpreter --system_prompt "Kamu adalah data analyst yang bekerja dengan data bisnis Indonesia. Selalu gunakan Bahasa Indonesia dalam respons. Format output sebagai tabel jika memungkinkan."
```

---

## Integrasi dengan Python

```python
from interpreter import interpreter

interpreter.llm.model = "gpt-4o"
interpreter.auto_run = True

# Jalankan task programatically
interpreter.chat("Analisis file data.csv dan buat 3 visualisasi")

# Streaming
for chunk in interpreter.chat("Buat laporan mingguan", stream=True):
    print(chunk)
```