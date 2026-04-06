# Tutorial: Membuat CRUD API dengan Django REST Framework

Tutorial lengkap untuk membuat REST API CRUD dari awal menggunakan Django REST Framework.

## Prasyarat

- Python 3.8 atau lebih tinggi terinstal
- uv package manager terinstal ([Install uv](https://docs.astral.sh/uv/getting-started/installation/))
- Text editor atau IDE

## Langkah 1: Setup Environment

### 1.1 Install uv (jika belum)

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Linux/Mac:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Atau dengan pip:**
```bash
pip install uv
```

### 1.2 Buat Virtual Environment dengan uv

```bash
uv venv
```

Perintah ini akan membuat folder `.venv` secara otomatis.

**Output:**
```
Using Python 3.13.12
Creating virtualenv at: .venv
Activate with: source .venv/bin/activate (Linux/Mac)
Activate with: .venv\Scripts\activate (Windows)
```

### 1.3 Aktifkan Virtual Environment

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```cmd
.venv\Scripts\activate.bat
```

**Linux/Mac:**
```bash
source .venv/bin/activate
```

### 1.4 Install Dependencies dengan uv pip

```bash
uv pip install django djangorestframework
```

**Keuntungan uv pip:**
- 10-100x lebih cepat dari pip biasa
- Dependency resolution lebih baik
- Kompatibel dengan pip (syntax sama)

**Output:**
```
Resolved 5 packages in 438ms
Prepared 3 packages in 5.06s
Installed 5 packages in 3.93s
 + asgiref==3.11.1
 + django==6.0.3
 + djangorestframework==3.17.1
 + sqlparse==0.5.5
 + tzdata==2026.1
```

## Langkah 2: Buat Django Project

### 2.1 Inisialisasi Project

```bash
python -m django startproject myproject .
```

Struktur folder yang terbentuk:
```
.
├── .venv/
├── myproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── manage.py
```

### 2.2 Buat Django App

```bash
python manage.py startapp books
```

Struktur folder setelah membuat app:
```
.
├── .venv/
├── books/
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── myproject/
└── manage.py
```

## Langkah 3: Konfigurasi Settings

### 3.1 Edit `myproject/settings.py`

Tambahkan `rest_framework` dan `books` ke `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',  # Tambahkan ini
    'books',           # Tambahkan ini
]
```

## Langkah 4: Buat Model

### 4.1 Edit `books/models.py`

```python
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=100)
    isbn = models.CharField(max_length=13, unique=True)
    published_date = models.DateField()
    pages = models.IntegerField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.title
```

**Penjelasan field:**
- `title`: Judul buku (maksimal 200 karakter)
- `author`: Nama penulis (maksimal 100 karakter)
- `isbn`: Nomor ISBN unik (13 karakter)
- `published_date`: Tanggal publikasi
- `pages`: Jumlah halaman
- `created_at`: Timestamp otomatis saat dibuat
- `updated_at`: Timestamp otomatis saat diupdate

## Langkah 5: Buat Serializer

### 5.1 Buat file `books/serializers.py`

```python
from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = ['id', 'title', 'author', 'isbn', 'published_date', 'pages', 'created_at', 'updated_at']
        read_only_fields = ['id', 'created_at', 'updated_at']
```

**Penjelasan:**
- `ModelSerializer`: Otomatis membuat serializer berdasarkan model
- `fields`: Field yang akan di-serialize
- `read_only_fields`: Field yang tidak bisa diubah oleh user

## Langkah 6: Buat Views

### 6.1 Edit `books/views.py`

```python
from rest_framework import viewsets
from .models import Book
from .serializers import BookSerializer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

**Penjelasan:**
- `ModelViewSet`: Menyediakan operasi CRUD lengkap secara otomatis
- `queryset`: Data yang akan ditampilkan
- `serializer_class`: Serializer yang digunakan

## Langkah 7: Konfigurasi URLs

### 7.1 Buat file `books/urls.py`

```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BookViewSet

router = DefaultRouter()
router.register(r'books', BookViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

### 7.2 Edit `myproject/urls.py`

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('books.urls')),  # Tambahkan ini
]
```

## Langkah 8: Migrasi Database

### 8.1 Buat Migration Files

```bash
python manage.py makemigrations
```

Output:
```
Migrations for 'books':
  books\migrations\0001_initial.py
    + Create model Book
```

### 8.2 Jalankan Migrasi

```bash
python manage.py migrate
```

Output:
```
Operations to perform:
  Apply all migrations: admin, auth, books, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  ...
  Applying books.0001_initial... OK
```

## Langkah 9: Jalankan Server

```bash
python manage.py runserver
```

Server akan berjalan di: `http://localhost:8000`

## Langkah 10: Test API

### 10.1 Endpoints yang Tersedia

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| GET | `/api/books/` | List semua buku |
| POST | `/api/books/` | Buat buku baru |
| GET | `/api/books/{id}/` | Detail buku |
| PUT | `/api/books/{id}/` | Update buku (full) |
| PATCH | `/api/books/{id}/` | Update buku (partial) |
| DELETE | `/api/books/{id}/` | Hapus buku |

### 10.2 Contoh Request

**Create Book (POST):**
```bash
curl -X POST http://localhost:8000/api/books/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "isbn": "9780743273565",
    "published_date": "1925-04-10",
    "pages": 180
  }'
```

**List Books (GET):**
```bash
curl http://localhost:8000/api/books/
```

**Get Book Detail (GET):**
```bash
curl http://localhost:8000/api/books/1/
```

**Update Book (PUT):**
```bash
curl -X PUT http://localhost:8000/api/books/1/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Great Gatsby - Updated",
    "author": "F. Scott Fitzgerald",
    "isbn": "9780743273565",
    "published_date": "1925-04-10",
    "pages": 200
  }'
```

**Partial Update (PATCH):**
```bash
curl -X PATCH http://localhost:8000/api/books/1/ \
  -H "Content-Type: application/json" \
  -d '{
    "pages": 250
  }'
```

**Delete Book (DELETE):**
```bash
curl -X DELETE http://localhost:8000/api/books/1/
```

## Langkah 11: Setup Bruno API Client

### 11.1 Buat Folder Bruno

```bash
mkdir bruno-docs
```

### 11.2 Buat `bruno-docs/bruno.json`

```json
{
  "version": "1",
  "name": "Books API",
  "type": "collection"
}
```

### 11.3 Buat Request Files

**List Books (`bruno-docs/List Books.bru`):**
```
meta {
  name: List Books
  type: http
  seq: 1
}

get {
  url: http://localhost:8000/api/books/
  body: none
  auth: none
}

docs {
  Get all books from the database.
}
```

**Create Book (`bruno-docs/Create Book.bru`):**
```
meta {
  name: Create Book
  type: http
  seq: 3
}

post {
  url: http://localhost:8000/api/books/
  body: json
  auth: none
}

body:json {
  {
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "isbn": "9780743273565",
    "published_date": "1925-04-10",
    "pages": 180
  }
}
```

**Get Book (`bruno-docs/Get Book.bru`):**
```
meta {
  name: Get Book
  type: http
  seq: 2
}

get {
  url: http://localhost:8000/api/books/1/
  body: none
  auth: none
}
```

**Update Book (`bruno-docs/Update Book.bru`):**
```
meta {
  name: Update Book
  type: http
  seq: 4
}

put {
  url: http://localhost:8000/api/books/1/
  body: json
  auth: none
}

body:json {
  {
    "title": "The Great Gatsby - Updated",
    "author": "F. Scott Fitzgerald",
    "isbn": "9780743273565",
    "published_date": "1925-04-10",
    "pages": 180
  }
}
```

**Partial Update (`bruno-docs/Partial Update Book.bru`):**
```
meta {
  name: Partial Update Book
  type: http
  seq: 5
}

patch {
  url: http://localhost:8000/api/books/1/
  body: json
  auth: none
}

body:json {
  {
    "pages": 200
  }
}
```

**Delete Book (`bruno-docs/Delete Book.bru`):**
```
meta {
  name: Delete Book
  type: http
  seq: 6
}

delete {
  url: http://localhost:8000/api/books/1/
  body: none
  auth: none
}
```

### 11.4 Import ke Bruno

1. Buka Bruno API Client
2. Klik "Open Collection"
3. Pilih folder `bruno-docs`
4. Semua request akan muncul di sidebar

## Struktur Project Final

```
.
├── .venv/
├── books/
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── bruno-docs/
│   ├── bruno.json
│   ├── List Books.bru
│   ├── Get Book.bru
│   ├── Create Book.bru
│   ├── Update Book.bru
│   ├── Partial Update Book.bru
│   └── Delete Book.bru
├── myproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── db.sqlite3
├── manage.py
└── TUTORIAL.md
```

## Tips & Troubleshooting

### Error: "uv: command not found"
**Solusi:** Install uv terlebih dahulu
```bash
# Windows PowerShell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Linux/Mac
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Error: "No module named 'rest_framework'"
**Solusi:** Pastikan sudah install djangorestframework dengan uv pip
```bash
uv pip install djangorestframework
```

### Error: "Table doesn't exist"
**Solusi:** Jalankan migrasi
```bash
python manage.py makemigrations
python manage.py migrate
```

### Port 8000 sudah digunakan
**Solusi:** Gunakan port lain
```bash
python manage.py runserver 8080
```

### CSRF Token Error
**Solusi:** Untuk testing, bisa disable CSRF atau gunakan Django REST Framework browsable API di browser

### Virtual environment tidak aktif
**Solusi:** Pastikan sudah aktivasi venv
```bash
# Windows
.venv\Scripts\Activate.ps1

# Linux/Mac
source .venv/bin/activate
```

### Ingin install package tambahan
**Gunakan uv pip:**
```bash
uv pip install package-name
```

### Ingin lihat package yang terinstall
```bash
uv pip list
```

### Ingin freeze requirements
```bash
uv pip freeze > requirements.txt
```

### Ingin install dari requirements.txt
```bash
uv pip install -r requirements.txt
```

## Pengembangan Selanjutnya

1. **Authentication**: Tambahkan JWT atau Token authentication
2. **Pagination**: Tambahkan pagination untuk list endpoint
3. **Filtering**: Tambahkan filter berdasarkan author, tahun, dll
4. **Search**: Tambahkan search functionality
5. **Validation**: Tambahkan custom validation
6. **Testing**: Buat unit tests dan integration tests
7. **Documentation**: Generate API documentation dengan drf-spectacular

## Referensi

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [Bruno API Client](https://www.usebruno.com/)
