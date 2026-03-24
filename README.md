# 🖥️ Praktikum RPL - Django

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

> Praktikum Mata Kuliah Rekayasa Perangkat Lunak — Aplikasi manajemen data mahasiswa berbasis Django dengan fitur autentikasi login dan CRUD data mahasiswa.

---

## 📋 Deskripsi Proyek

Aplikasi web berbasis **Django 5.2** untuk mengelola data mahasiswa. Sistem ini dilengkapi dengan fitur login/logout, daftar mahasiswa, tambah, edit, dan hapus data mahasiswa.

---

## ✨ Fitur Utama

- 🔐 **Login & Logout** — Autentikasi pengguna dengan username dan password
- 📋 **Daftar Mahasiswa** — Menampilkan seluruh data mahasiswa dalam bentuk tabel
- ➕ **Tambah Mahasiswa** — Form untuk menambahkan data mahasiswa baru (NIM, Nama Lengkap, Program Studi, Angkatan)
- ✏️ **Edit Mahasiswa** — Form untuk memperbarui data mahasiswa yang sudah ada
- 🗑️ **Hapus Mahasiswa** — Menghapus data mahasiswa dari database

---

## 🖥️ Tampilan Aplikasi

### Halaman Login — `/accounts/login/`
Form login dengan field Username dan Password, tombol **Masuk**.
<img width="1920" height="1080" alt="Screenshot (478)" src="https://github.com/user-attachments/assets/918c037f-a3a7-431d-ad7d-0b68a071ba9e" />

### Halaman Daftar Mahasiswa — `/mahasiswa/daftar/`
Tabel data mahasiswa dengan kolom: NIM, Nama, Program Studi, Angkatan, dan Aksi (Edit / Hapus). Dilengkapi tombol **+ Tambah Mahasiswa** dan info user yang sedang login.
<img width="1920" height="1080" alt="Screenshot (479)" src="https://github.com/user-attachments/assets/edc663b7-d3dc-4dff-8427-0bdec6096042" />

### Halaman Tambah Mahasiswa — `/mahasiswa/tambah/`
Form tambah data dengan field: NIM, Nama Lengkap, Program Studi, Angkatan. Tombol **Simpan Data** dan **Kembali ke Daftar**.
<img width="1920" height="1080" alt="Screenshot (480)" src="https://github.com/user-attachments/assets/53038843-382a-40ad-8906-ccf18ae1697a" />

### Halaman Edit Mahasiswa — `/mahasiswa/edit/<id>/`
Form edit data mahasiswa yang sudah terisi dengan data lama. Tombol **Perbarui Data**, **Kembali ke Daftar**, dan **Hapus Data**.
<img width="1920" height="1080" alt="Screenshot (481)" src="https://github.com/user-attachments/assets/0e3df6bf-23ab-4bfa-a73d-f9f92c16161f" />

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Versi | Keterangan |
|-----------|-------|------------|
| Python | 3.13.12 | Bahasa pemrograman utama |
| Django | 5.2.6 | Web framework utama |
| SQLite | 3.50.4 | Database bawaan Django |
| Gunicorn | 23.0.0 | WSGI HTTP Server |
| Whitenoise | 6.11.0 | Serving static files |
| psycopg2-binary | 2.9.11 | Adapter PostgreSQL (opsional) |
| dj-database-url | 3.0.1 | Konfigurasi database via URL |

---

## 🗂️ Struktur Direktori

```
rpl_project/
├── accounts/               # App autentikasi (login & logout)
│   └── urls.py
├── mahasiswa/              # App manajemen data mahasiswa
│   └── urls.py
├── rpl_project/            # Konfigurasi utama project Django
│   └── urls.py
├── venv/                   # Virtual environment (tidak di-upload)
├── db.sqlite3              # Database SQLite
├── manage.py               # CLI management Django
├── Procfile                # Konfigurasi deployment (Heroku/Railway)
├── requirements.txt        # Daftar dependensi Python
└── README.md               # Dokumentasi proyek
```

---

## 🔗 URL Routing

### Project URLs — `rpl_project/urls.py`
| URL | Diarahkan ke | Keterangan |
|-----|-------------|------------|
| `/admin/` | Django Admin | Panel admin bawaan Django |
| `/mahasiswa/` | mahasiswa.urls | App data mahasiswa |
| `/accounts/` | accounts.urls | App autentikasi |
| `/` | Redirect → `/mahasiswa/` | Redirect ke halaman utama |

### Accounts URLs — `accounts/urls.py`
| URL | View | Keterangan |
|-----|------|------------|
| `/accounts/login/` | login_view | Halaman login |
| `/accounts/logout/` | logout_view | Proses logout |

### Mahasiswa URLs — `mahasiswa/urls.py`
| URL | View | Keterangan |
|-----|------|------------|
| `/mahasiswa/` | Redirect → `daftar/` | Redirect ke daftar |
| `/mahasiswa/daftar/` | daftar_mahasiswa | Daftar semua mahasiswa |
| `/mahasiswa/tambah/` | tambah_mahasiswa | Form tambah mahasiswa |
| `/mahasiswa/edit/<id>/` | edit_mahasiswa | Form edit mahasiswa |
| `/mahasiswa/hapus/<id>/` | hapus_mahasiswa | Hapus mahasiswa |

---

## ⚙️ Cara Instalasi & Menjalankan

### Prasyarat
Pastikan sudah menginstall:
- [Python 3.13](https://www.python.org/downloads/)
- pip (sudah termasuk dalam Python)

### Langkah Instalasi

**1. Clone repositori ini**
```bash
git clone https://github.com/mohirsannurkhayan/rpl-django.git
cd rpl-django
```

**2. Buat virtual environment**
```bash
python -m venv venv
```

**3. Aktifkan virtual environment**

Windows:
```bash
venv\Scripts\activate
```

Mac/Linux:
```bash
source venv/bin/activate
```

**4. Install semua dependensi**
```bash
pip install -r requirements.txt
```

**5. Jalankan migrasi database**
```bash
python manage.py migrate
```

**6. Buat superuser (opsional, untuk akses admin)**
```bash
python manage.py createsuperuser
```

**7. Jalankan server**
```bash
python manage.py runserver
```

Buka browser dan akses: `http://127.0.0.1:8000`

---

## 🔑 Akun Default

| Username | Password |
|----------|----------|
| mink     | qwerty   |

---

## 📦 Dependensi (`requirements.txt`)

```
asgiref==3.9.2
dj-database-url==3.0.1
Django==5.2.6
gunicorn==23.0.0
packaging==25.0
psycopg2-binary==2.9.11
sqlparse==0.5.3
tzdata==2025.2
whitenoise==6.11.0
```

---

## 👨‍💻 Informasi Pengembang

| | |
|--|--|
| **Nama** | Moh Irsan Nur Khayan |
| **NIM** | G.211.23.0026 |
| **Mata Kuliah** | Rekayasa Perangkat Lunak (RPL) |
| **Universitas** | Universitas Semarang |
| **Semester** | 5 |

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan tugas mata kuliah Rekayasa Perangkat Lunak. Bebas digunakan sebagai referensi belajar.

---

> ⭐ Jika repositori ini bermanfaat, jangan lupa beri bintang!
