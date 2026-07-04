# Dashboard Sentimen MyPertamina — Panduan Hosting

Project ini sudah ditest dan berjalan normal secara lokal (akurasi model 90.98%,
semua endpoint `/api/*` mengembalikan data dengan benar).

**Catatan penting:** model `svm_model.pkl` dan `tfidf_vectorizer.pkl` dibuat dengan
`scikit-learn==1.8.0` dan `numpy>=2`. Versi ini SUDAH diset di `requirements.txt`.
Jangan ubah versi scikit-learn/numpy kecuali kamu re-train ulang modelnya, karena
versi yang beda bisa bikin error `NotFittedError` saat load pickle.

## Struktur folder (sudah benar, jangan diubah)
```
mypertamina-dashboard/
├── app.py
├── requirements.txt
├── Procfile
├── mypertamina_clean.csv
├── svm_model.pkl
├── tfidf_vectorizer.pkl
├── templates/
│   └── index.html
└── static/
    ├── css/style.css
    └── js/main.js
```

## Opsi 1 — Render.com (disarankan, gratis, paling gampang)

1. Buat akun di https://render.com (bisa login pakai GitHub)
2. Upload folder ini ke repo GitHub baru (lewat GitHub Desktop atau `git push`)
3. Di Render: **New +** → **Web Service** → hubungkan repo tadi
4. Isi konfigurasi:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
   - **Instance Type:** Free
5. Klik **Create Web Service** → tunggu build selesai (~2-3 menit)
6. Dapat URL publik seperti `https://mypertamina-dashboard.onrender.com`

Catatan: paket gratis Render akan "tidur" kalau tidak diakses ~15 menit, jadi
load pertama setelah idle agak lambat (~30 detik). Cukup untuk demo sidang skripsi.

## Opsi 2 — PythonAnywhere (gratis, tanpa perlu GitHub)

1. Daftar di https://www.pythonanywhere.com (paket Free/Beginner)
2. Buka tab **Files** → upload semua file lewat drag & drop / zip lalu extract
3. Buka tab **Consoles** → Bash console, jalankan:
   ```
   cd mypertamina-dashboard
   pip install --user -r requirements.txt
   ```
4. Buka tab **Web** → **Add a new web app** → pilih **Flask**, Python 3.10
5. Edit bagian **WSGI configuration file**, arahkan ke `app.py` kamu
   (ganti bagian `project_home` dan import `app` dari `app.py`)
6. Set **Source code** dan **Working directory** ke folder project ini
7. Klik **Reload**, akses URL `namakamu.pythonanywhere.com`

## Opsi 3 — Railway.app (gratis dengan limit jam, mirip Render)

Sama seperti Render: hubungkan repo GitHub, Railway otomatis mendeteksi
`Procfile` dan `requirements.txt`, tinggal klik Deploy.

## Menjalankan secara lokal (untuk testing dulu)

```bash
pip install -r requirements.txt
python app.py
```
Buka `http://localhost:5000` di browser.
