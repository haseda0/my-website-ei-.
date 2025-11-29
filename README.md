# HASEDA AI - Express.js Version

Aplikasi HASEDA AI yang sudah dikonversi ke Node.js/Express dengan struktur yang lebih profesional dan aman.

## 🎯 Perubahan dari Versi HTML Statis

1. **Server-side API** - API key Gemini sekarang disimpan di server (lebih aman)
2. **Struktur Modular** - JavaScript dipisah ke file-file terpisah
3. **Express Backend** - Menggunakan Express.js untuk routing dan API
4. **Environment Variables** - Menggunakan .env untuk konfigurasi

## 📁 Struktur Proyek

```
├── server.js                 # Server Express utama
├── package.json              # Dependencies
├── .env                      # Environment variables (buat sendiri)
├── controllers/              # Controller untuk API
│   ├── geminiController.js   # Controller untuk Gemini API
│   └── dataController.js     # Controller untuk data operations
├── routes/                   # API routes
│   └── api.js               # Route definitions
├── views/                    # HTML templates
│   └── index.html           # Halaman utama
└── public/                   # Static files
    ├── css/
    │   └── style.css        # Stylesheet
    └── js/                   # JavaScript files
        ├── app.js           # Main application logic
        ├── database.js       # Database & API connection
        ├── monitoring.js    # Monitoring functionality
        └── analysis.js      # Data analysis form
```

## 🚀 Setup & Installation

### 1. Install Dependencies

```bash
npm install
```

### 2. Setup Environment Variables

Buat file `.env` di root directory:

```env
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
NODE_ENV=development
```

**Cara mendapatkan API Key:**
1. Kunjungi: https://makersuite.google.com/app/apikey
2. Login dengan akun Google
3. Buat API key baru
4. Copy dan paste ke file `.env`

### 3. Jalankan Server

```bash
# Development mode (dengan auto-reload)
npm run dev

# Production mode
npm start
```

Server akan berjalan di: `http://localhost:3000`

## 🔧 API Endpoints

### Chat Endpoints

- `POST /api/chat` - Chat dengan Gemini AI
  ```json
  {
    "message": "Halo, siapa kamu?",
    "context": { "currentAPIData": [] }
  }
  ```

- `POST /api/chat/analyze` - Analisis data dengan Gemini
  ```json
  {
    "data": [...],
    "analysisType": "summary"
  }
  ```

### Data Endpoints

- `POST /api/data/fetch` - Ambil data dari internet
  ```json
  {
    "url": "https://jsonplaceholder.typicode.com/posts",
    "dataType": "posts"
  }
  ```

- `POST /api/data/summarize` - Ringkas data
  ```json
  {
    "data": [...]
  }
  ```

- `GET /api/data/local` - Ambil data lokal (placeholder)

## 🎨 Fitur

- ✅ Chat dengan Gemini AI via Express API
- ✅ Pengambilan data dari internet via server
- ✅ Analisis data dengan AI
- ✅ Database lokal (IndexedDB di browser)
- ✅ Monitoring real-time
- ✅ UI modern dan responsif

## 🔒 Keamanan

- API key Gemini disimpan di server (tidak ter-expose di client)
- Environment variables untuk konfigurasi sensitif
- CORS enabled untuk development
- Error handling yang proper

## 📝 Development

### Menambah Fitur Baru

1. **API Endpoint Baru:**
   - Tambah route di `routes/api.js`
   - Buat controller di `controllers/`
   - Update frontend di `public/js/`

2. **Frontend Feature:**
   - Buat file JS baru di `public/js/`
   - Include di `views/index.html`
   - Update `app.js` jika perlu

### Debugging

- Server logs: Console output dari Express
- Client logs: Browser Developer Console (F12)
- API errors: Check Network tab di browser

## 🐛 Troubleshooting

### Error: "GEMINI_API_KEY not found"

**Solusi:**
- Pastikan file `.env` ada di root directory
- Pastikan `GEMINI_API_KEY` sudah diisi dengan API key yang valid
- Restart server setelah mengubah `.env`

### Error: "Cannot GET /"

**Solusi:**
- Pastikan server berjalan (`npm start`)
- Pastikan mengakses `http://localhost:3000`
- Check console untuk error messages

### Chat tidak merespons

**Solusi:**
- Check browser console untuk error
- Pastikan server Express berjalan
- Pastikan API key valid dan quota tersedia
- Check Network tab untuk melihat request/response

## 📦 Dependencies

- **express** - Web framework
- **dotenv** - Environment variables
- **cors** - CORS middleware
- **axios** - HTTP client untuk API calls

## 🔄 Migration dari Versi HTML Statis

Jika Anda sudah punya versi HTML statis:

1. Copy file HTML ke `views/index.html`
2. Copy CSS ke `public/css/style.css`
3. Setup `.env` dengan API key
4. Install dependencies: `npm install`
5. Jalankan: `npm start`

## 📄 License

MIT License - untuk keperluan pembelajaran dan demonstrasi.

---

**Dibuat dengan ❤️ untuk HASEDA AI**

