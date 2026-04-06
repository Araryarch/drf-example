# Django REST Framework: Glossary & Istilah Penting

Penjelasan lengkap tentang istilah-istilah penting dalam Django REST Framework dengan contoh praktis.

## Daftar Isi
1. [Serializer](#1-serializer)
2. [ViewSet](#2-viewset)
3. [Router](#3-router)
4. [Queryset](#4-queryset)
5. [Mixin](#5-mixin)
6. [Generic Views](#6-generic-views)
7. [APIView](#7-apiview)
8. [Request & Response](#8-request--response)
9. [Permissions](#9-permissions)
10. [Authentication](#10-authentication)
11. [Pagination](#11-pagination)
12. [Filtering](#12-filtering)
13. [Throttling](#13-throttling)
14. [Versioning](#14-versioning)
15. [Renderer & Parser](#15-renderer--parser)

---

## 1. Serializer

### Apa itu Serializer?

Serializer adalah komponen yang mengubah data kompleks (seperti Django model instances, querysets) menjadi format yang mudah di-render ke JSON/XML (serialization), dan sebaliknya mengubah data dari JSON/XML menjadi Python objects (deserialization).

**Analogi sederhana:**
- Serializer = Penerjemah antara Python objects dan JSON
- Seperti Google Translate untuk data

### Kenapa Butuh Serializer?

```python
# Tanpa serializer (manual)
book = Book.objects.get(id=1)
data = {
    'id': book.id,
    'title': book.title,
    'author': book.author,
    'published_date': book.published_date.isoformat(),  # Manual convert
}
return JsonResponse(data)

# Dengan serializer (otomatis)
book = Book.objects.get(id=1)
serializer = BookSerializer(book)
return Response(serializer.data)  # Otomatis convert!
```


### Jenis-jenis Serializer

#### 1. Serializer (Base Class)

Serializer paling basic, semua field harus didefinisikan manual.

```python
from rest_framework import serializers

class BookSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(max_length=200)
    author = serializers.CharField(max_length=100)
    isbn = serializers.CharField(max_length=13)
    published_date = serializers.DateField()
    pages = serializers.IntegerField()
    
    def create(self, validated_data):
        # Harus implement manual
        return Book.objects.create(**validated_data)
    
    def update(self, instance, validated_data):
        # Harus implement manual
        instance.title = validated_data.get('title', instance.title)
        instance.author = validated_data.get('author', instance.author)
        instance.save()
        return instance
```

**Kapan digunakan:**
- Serializing data yang bukan dari model
- Butuh kontrol penuh atas setiap field
- Complex validation logic

#### 2. ModelSerializer (Paling Umum)

Otomatis generate fields berdasarkan Django model.

```python
from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'  # Atau list specific fields
        # fields = ['id', 'title', 'author']
        # exclude = ['created_at']
        read_only_fields = ['id', 'created_at', 'updated_at']
```

**Keuntungan:**
- Otomatis generate fields dari model
- Otomatis implement create() dan update()
- Otomatis validation dari model constraints
- Paling sering digunakan (90% kasus)

#### 3. HyperlinkedModelSerializer

Seperti ModelSerializer tapi menggunakan URL links untuk relationships.

```python
class BookSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'

# Output:
{
    "url": "http://localhost:8000/api/books/1/",
    "title": "The Great Gatsby",
    "author": "http://localhost:8000/api/authors/1/"  # Link, bukan ID
}
```


### Serializer Fields

```python
from rest_framework import serializers

class BookSerializer(serializers.ModelSerializer):
    # Field types
    title = serializers.CharField(max_length=200, required=True)
    pages = serializers.IntegerField(min_value=1, max_value=10000)
    price = serializers.DecimalField(max_digits=10, decimal_places=2)
    is_available = serializers.BooleanField(default=True)
    published_date = serializers.DateField()
    created_at = serializers.DateTimeField(read_only=True)
    
    # Choices
    STATUS_CHOICES = [('draft', 'Draft'), ('published', 'Published')]
    status = serializers.ChoiceField(choices=STATUS_CHOICES)
    
    # Related fields
    author = serializers.PrimaryKeyRelatedField(queryset=Author.objects.all())
    categories = serializers.StringRelatedField(many=True)
    
    # Custom field (computed)
    full_title = serializers.SerializerMethodField()
    
    def get_full_title(self, obj):
        return f"{obj.title} by {obj.author}"
    
    class Meta:
        model = Book
        fields = '__all__'
```

### Validation di Serializer

```python
class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'
    
    # 1. Field-level validation
    def validate_isbn(self, value):
        if len(value) != 13:
            raise serializers.ValidationError("ISBN must be 13 characters")
        if not value.isdigit():
            raise serializers.ValidationError("ISBN must be numeric")
        return value
    
    # 2. Object-level validation (cross-field)
    def validate(self, data):
        if data['pages'] < 1:
            raise serializers.ValidationError("Pages must be positive")
        
        if data['published_date'] > date.today():
            raise serializers.ValidationError("Published date cannot be in future")
        
        return data
    
    # 3. Custom validation method
    def validate_title(self, value):
        if 'badword' in value.lower():
            raise serializers.ValidationError("Title contains inappropriate content")
        return value
```

### Nested Serializers

```python
class AuthorSerializer(serializers.ModelSerializer):
    class Meta:
        model = Author
        fields = ['id', 'name', 'bio']

class BookSerializer(serializers.ModelSerializer):
    author = AuthorSerializer(read_only=True)  # Nested serializer
    author_id = serializers.IntegerField(write_only=True)  # For writing
    
    class Meta:
        model = Book
        fields = ['id', 'title', 'author', 'author_id']

# Output:
{
    "id": 1,
    "title": "The Great Gatsby",
    "author": {
        "id": 1,
        "name": "F. Scott Fitzgerald",
        "bio": "American novelist"
    }
}
```

---

## 2. ViewSet

### Apa itu ViewSet?

ViewSet adalah class yang menggabungkan logic untuk multiple related views dalam satu class. Satu ViewSet bisa handle list, create, retrieve, update, dan delete.

**Analogi sederhana:**
- ViewSet = Remote control dengan banyak tombol
- Satu remote (ViewSet) untuk semua operasi (list, create, update, delete)


### Jenis-jenis ViewSet

#### 1. ModelViewSet (Full CRUD)

```python
from rest_framework import viewsets

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Otomatis provide:
    # - list()     -> GET /books/
    # - create()   -> POST /books/
    # - retrieve() -> GET /books/{pk}/
    # - update()   -> PUT /books/{pk}/
    # - partial_update() -> PATCH /books/{pk}/
    # - destroy()  -> DELETE /books/{pk}/
```

#### 2. ReadOnlyModelViewSet (Read Only)

```python
class BookViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Hanya provide:
    # - list()     -> GET /books/
    # - retrieve() -> GET /books/{pk}/
```

#### 3. ViewSet (Custom)

```python
from rest_framework import viewsets
from rest_framework.response import Response

class BookViewSet(viewsets.ViewSet):
    # Harus implement manual semua method
    def list(self, request):
        books = Book.objects.all()
        serializer = BookSerializer(books, many=True)
        return Response(serializer.data)
    
    def retrieve(self, request, pk=None):
        book = get_object_or_404(Book, pk=pk)
        serializer = BookSerializer(book)
        return Response(serializer.data)
```

### Custom Actions di ViewSet

```python
from rest_framework.decorators import action
from rest_framework.response import Response

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Custom list action (tidak butuh pk)
    @action(detail=False, methods=['get'])
    def recent(self, request):
        """GET /books/recent/"""
        recent_books = Book.objects.order_by('-created_at')[:10]
        serializer = self.get_serializer(recent_books, many=True)
        return Response(serializer.data)
    
    # Custom detail action (butuh pk)
    @action(detail=True, methods=['post'])
    def publish(self, request, pk=None):
        """POST /books/{pk}/publish/"""
        book = self.get_object()
        book.status = 'published'
        book.save()
        return Response({'status': 'published'})
    
    # Multiple methods
    @action(detail=True, methods=['get', 'post'])
    def reviews(self, request, pk=None):
        """GET/POST /books/{pk}/reviews/"""
        book = self.get_object()
        if request.method == 'GET':
            # Return reviews
            pass
        elif request.method == 'POST':
            # Add review
            pass
```

### Override ViewSet Methods

```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    def list(self, request, *args, **kwargs):
        # Custom list logic
        print("Listing books...")
        return super().list(request, *args, **kwargs)
    
    def create(self, request, *args, **kwargs):
        # Custom create logic
        print("Creating book...")
        return super().create(request, *args, **kwargs)
    
    def get_queryset(self):
        # Dynamic queryset
        queryset = super().get_queryset()
        if self.request.user.is_authenticated:
            return queryset.filter(owner=self.request.user)
        return queryset
    
    def get_serializer_class(self):
        # Different serializer for different actions
        if self.action == 'list':
            return BookListSerializer
        return BookDetailSerializer
```

---

## 3. Router

### Apa itu Router?

Router adalah komponen yang otomatis generate URL patterns untuk ViewSet.

**Analogi sederhana:**
- Router = GPS yang otomatis buat peta jalan
- Tanpa router: bikin jalan manual satu-satu
- Dengan router: otomatis bikin semua jalan


### Jenis-jenis Router

#### 1. DefaultRouter

```python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r'books', BookViewSet)
router.register(r'authors', AuthorViewSet)

urlpatterns = [
    path('api/', include(router.urls)),
]

# Generated URLs:
# GET    /api/books/              -> list
# POST   /api/books/              -> create
# GET    /api/books/{pk}/         -> retrieve
# PUT    /api/books/{pk}/         -> update
# PATCH  /api/books/{pk}/         -> partial_update
# DELETE /api/books/{pk}/         -> destroy
# GET    /api/                    -> API root (bonus!)
```

**Features:**
- API root view (list semua endpoints)
- Format suffix (.json, .api)
- Trailing slash by default

#### 2. SimpleRouter

```python
from rest_framework.routers import SimpleRouter

router = SimpleRouter()
router.register(r'books', BookViewSet)

# Generated URLs:
# GET    /api/books/              -> list
# POST   /api/books/              -> create
# GET    /api/books/{pk}/         -> retrieve
# PUT    /api/books/{pk}/         -> update
# PATCH  /api/books/{pk}/         -> partial_update
# DELETE /api/books/{pk}/         -> destroy
# (No API root view)
```

**Perbedaan dengan DefaultRouter:**
- Tidak ada API root view
- Tidak ada format suffix
- Lebih simple dan lightweight

### Custom Router Configuration

```python
router = DefaultRouter(trailing_slash=False)  # Tanpa trailing slash
router.register(r'books', BookViewSet, basename='book')  # Custom basename

# URLs:
# /api/books  (tanpa slash di akhir)
# URL names: book-list, book-detail
```

### Multiple Routers

```python
# v1 API
router_v1 = DefaultRouter()
router_v1.register(r'books', BookViewSetV1)

# v2 API
router_v2 = DefaultRouter()
router_v2.register(r'books', BookViewSetV2)

urlpatterns = [
    path('api/v1/', include(router_v1.urls)),
    path('api/v2/', include(router_v2.urls)),
]
```

---

## 4. Queryset

### Apa itu Queryset?

Queryset adalah object yang merepresentasikan collection of objects dari database. Seperti SQL query tapi dalam Python.

**Analogi sederhana:**
- Queryset = Daftar belanja yang bisa difilter
- Bisa tambah filter, sort, limit, dll sebelum "checkout" (execute query)

```python
# Queryset (lazy evaluation)
books = Book.objects.all()  # Belum hit database
books = books.filter(author='Fitzgerald')  # Masih belum hit database
books = books.order_by('-published_date')  # Masih belum hit database

# Baru hit database saat:
for book in books:  # Iterasi
    print(book.title)

list(books)  # Convert to list
books.count()  # Count
books[0]  # Index access
```

### Queryset Methods

```python
# Filter
Book.objects.filter(author='Fitzgerald')
Book.objects.filter(pages__gte=200)  # pages >= 200
Book.objects.filter(title__icontains='gatsby')  # Case-insensitive contains

# Exclude
Book.objects.exclude(status='draft')

# Get (single object)
book = Book.objects.get(id=1)  # Raises error if not found or multiple

# Order
Book.objects.order_by('title')  # Ascending
Book.objects.order_by('-published_date')  # Descending

# Limit
Book.objects.all()[:10]  # First 10
Book.objects.all()[10:20]  # Offset 10, limit 10

# Aggregate
from django.db.models import Count, Sum, Avg
Book.objects.aggregate(total=Count('id'))
Book.objects.aggregate(total_pages=Sum('pages'))
Book.objects.aggregate(avg_pages=Avg('pages'))

# Annotate
Book.objects.annotate(review_count=Count('reviews'))

# Select Related (JOIN for ForeignKey)
Book.objects.select_related('author')  # 1 query instead of N+1

# Prefetch Related (JOIN for ManyToMany)
Book.objects.prefetch_related('categories')
```

### Dynamic Queryset di ViewSet

```python
class BookViewSet(viewsets.ModelViewSet):
    serializer_class = BookSerializer
    
    def get_queryset(self):
        queryset = Book.objects.all()
        
        # Filter by query params
        author = self.request.query_params.get('author')
        if author:
            queryset = queryset.filter(author=author)
        
        # Filter by user
        if not self.request.user.is_staff:
            queryset = queryset.filter(status='published')
        
        # Optimize queries
        queryset = queryset.select_related('author')
        queryset = queryset.prefetch_related('categories')
        
        return queryset

# Request: /api/books/?author=Fitzgerald
```

---

## 5. Mixin

### Apa itu Mixin?

Mixin adalah class yang menyediakan satu specific action. Bisa dikombinasikan untuk membuat custom ViewSet.

**Analogi sederhana:**
- Mixin = Lego blocks
- Bisa combine sesuai kebutuhan
- Setiap block punya fungsi spesifik


### Available Mixins

```python
from rest_framework import mixins, viewsets

# 1. ListModelMixin - list()
# 2. CreateModelMixin - create()
# 3. RetrieveModelMixin - retrieve()
# 4. UpdateModelMixin - update() & partial_update()
# 5. DestroyModelMixin - destroy()
```

### Contoh Penggunaan

```python
# List + Create only (no update, no delete)
class BookViewSet(mixins.ListModelMixin,
                  mixins.CreateModelMixin,
                  viewsets.GenericViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Provides:
    # GET  /books/      -> list()
    # POST /books/      -> create()

# Read-only with detail
class BookViewSet(mixins.ListModelMixin,
                  mixins.RetrieveModelMixin,
                  viewsets.GenericViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Provides:
    # GET /books/       -> list()
    # GET /books/{pk}/  -> retrieve()

# Full CRUD (sama dengan ModelViewSet)
class BookViewSet(mixins.ListModelMixin,
                  mixins.CreateModelMixin,
                  mixins.RetrieveModelMixin,
                  mixins.UpdateModelMixin,
                  mixins.DestroyModelMixin,
                  viewsets.GenericViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

### Custom Mixin

```python
class LoggingMixin:
    """Custom mixin for logging"""
    def perform_create(self, serializer):
        print(f"Creating {serializer.validated_data}")
        super().perform_create(serializer)
    
    def perform_update(self, serializer):
        print(f"Updating {serializer.instance}")
        super().perform_update(serializer)

class BookViewSet(LoggingMixin, viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    # Setiap create/update akan log
```

---

## 6. Generic Views

### Apa itu Generic Views?

Generic Views adalah pre-built class-based views yang sudah include mixins tertentu. Lebih simple dari ViewSet tapi tidak pakai Router.

**Analogi sederhana:**
- Generic Views = Paket combo di restoran
- Sudah ada kombinasi tertentu
- Tinggal pilih yang sesuai

### Available Generic Views

```python
from rest_framework import generics

# 1. ListAPIView - GET list only
class BookList(generics.ListAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 2. CreateAPIView - POST only
class BookCreate(generics.CreateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 3. RetrieveAPIView - GET detail only
class BookDetail(generics.RetrieveAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 4. UpdateAPIView - PUT/PATCH only
class BookUpdate(generics.UpdateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 5. DestroyAPIView - DELETE only
class BookDelete(generics.DestroyAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 6. ListCreateAPIView - GET list + POST
class BookList(generics.ListCreateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 7. RetrieveUpdateAPIView - GET detail + PUT/PATCH
class BookDetail(generics.RetrieveUpdateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 8. RetrieveDestroyAPIView - GET detail + DELETE
class BookDetail(generics.RetrieveDestroyAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# 9. RetrieveUpdateDestroyAPIView - GET + PUT/PATCH + DELETE
class BookDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

### URLs untuk Generic Views

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('books/', views.BookList.as_view()),
    path('books/<int:pk>/', views.BookDetail.as_view()),
]
```

---

## 7. APIView

### Apa itu APIView?

APIView adalah base class untuk semua views di DRF. Memberikan kontrol penuh atas request/response handling.

**Analogi sederhana:**
- APIView = Masak dari nol
- Kontrol penuh tapi lebih banyak code
- Untuk logic yang sangat custom


### Contoh APIView

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status

class BookList(APIView):
    def get(self, request):
        books = Book.objects.all()
        serializer = BookSerializer(books, many=True)
        return Response(serializer.data)
    
    def post(self, request):
        serializer = BookSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

class BookDetail(APIView):
    def get_object(self, pk):
        try:
            return Book.objects.get(pk=pk)
        except Book.DoesNotExist:
            raise Http404
    
    def get(self, request, pk):
        book = self.get_object(pk)
        serializer = BookSerializer(book)
        return Response(serializer.data)
    
    def put(self, request, pk):
        book = self.get_object(pk)
        serializer = BookSerializer(book, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    def delete(self, request, pk):
        book = self.get_object(pk)
        book.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

---

## 8. Request & Response

### Request Object

DRF's Request object extends Django's HttpRequest dengan features tambahan.

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(['GET', 'POST'])
def book_list(request):
    # request.data - parsed content (JSON, form data, files)
    print(request.data)  # {'title': 'Book', 'author': 'Author'}
    
    # request.query_params - query string parameters
    print(request.query_params)  # {'search': 'gatsby', 'page': '1'}
    
    # request.method - HTTP method
    print(request.method)  # 'GET', 'POST', 'PUT', etc.
    
    # request.user - authenticated user
    print(request.user)  # User object or AnonymousUser
    
    # request.auth - authentication token
    print(request.auth)  # Token object
    
    # request.content_type - content type
    print(request.content_type)  # 'application/json'
    
    # request.META - HTTP headers
    print(request.META.get('HTTP_AUTHORIZATION'))
```

### Response Object

```python
from rest_framework.response import Response
from rest_framework import status

# Basic response
return Response({'message': 'Success'})

# With status code
return Response({'error': 'Not found'}, status=status.HTTP_404_NOT_FOUND)

# With headers
return Response(
    {'message': 'Created'},
    status=status.HTTP_201_CREATED,
    headers={'X-Custom-Header': 'value'}
)

# Common status codes
status.HTTP_200_OK
status.HTTP_201_CREATED
status.HTTP_204_NO_CONTENT
status.HTTP_400_BAD_REQUEST
status.HTTP_401_UNAUTHORIZED
status.HTTP_403_FORBIDDEN
status.HTTP_404_NOT_FOUND
status.HTTP_500_INTERNAL_SERVER_ERROR
```

---

## 9. Permissions

### Apa itu Permissions?

Permissions menentukan apakah request boleh diakses atau tidak berdasarkan authentication dan authorization.

**Analogi sederhana:**
- Permissions = Security guard di pintu masuk
- Cek apakah boleh masuk atau tidak

### Built-in Permission Classes

```python
from rest_framework.permissions import (
    AllowAny,                    # Semua orang boleh akses
    IsAuthenticated,             # Harus login
    IsAdminUser,                 # Harus admin (is_staff=True)
    IsAuthenticatedOrReadOnly,   # Read: semua, Write: harus login
)

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsAuthenticated]  # Harus login
```

### Custom Permission

```python
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    """
    Custom permission: owner bisa edit, yang lain read-only
    """
    def has_permission(self, request, view):
        # Check untuk list/create
        if request.method in permissions.SAFE_METHODS:
            return True  # GET, HEAD, OPTIONS allowed
        return request.user.is_authenticated
    
    def has_object_permission(self, request, view, obj):
        # Check untuk detail/update/delete
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.owner == request.user

# Usage
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsOwnerOrReadOnly]
```

### Multiple Permissions

```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsAuthenticated, IsOwnerOrReadOnly]
    # Harus pass SEMUA permissions (AND logic)
```

### Per-Action Permissions

```python
from rest_framework.decorators import action

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsAuthenticated]
    
    @action(detail=True, methods=['post'], permission_classes=[IsAdminUser])
    def publish(self, request, pk=None):
        # Hanya admin yang bisa publish
        pass
```

---

## 10. Authentication

### Apa itu Authentication?

Authentication adalah proses verifikasi identitas user (siapa kamu?). Berbeda dengan authorization (boleh apa tidak?).

**Analogi sederhana:**
- Authentication = Tunjukkan KTP
- Authorization = Cek apakah boleh masuk area tertentu


### Built-in Authentication Classes

#### 1. SessionAuthentication

Menggunakan Django's session framework (cookie-based).

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
    ],
}

# Request dengan session cookie (otomatis dari browser)
```

**Kapan digunakan:**
- Web application dengan same-origin
- Browsable API
- CSRF protection enabled

#### 2. TokenAuthentication

Menggunakan simple token-based authentication.

```python
# settings.py
INSTALLED_APPS = [
    'rest_framework.authtoken',
]

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
}

# Generate token
from rest_framework.authtoken.models import Token
token = Token.objects.create(user=user)
print(token.key)  # '9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b'

# Request dengan token
# Header: Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```

**Kapan digunakan:**
- Mobile apps
- Simple API
- Single token per user

#### 3. BasicAuthentication

Menggunakan HTTP Basic Authentication (username:password di header).

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.BasicAuthentication',
    ],
}

# Request dengan basic auth
# Header: Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

**Kapan digunakan:**
- Testing/development
- Internal APIs
- HTTPS only (tidak aman di HTTP)

#### 4. JWT Authentication (Third-party)

Menggunakan JSON Web Tokens.

```bash
uv pip install djangorestframework-simplejwt
```

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ],
}

# urls.py
from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)

urlpatterns = [
    path('api/token/', TokenObtainPairView.as_view()),
    path('api/token/refresh/', TokenRefreshView.as_view()),
]

# Get token
# POST /api/token/
# {"username": "user", "password": "pass"}
# Response: {"access": "...", "refresh": "..."}

# Request dengan JWT
# Header: Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGc...
```

**Kapan digunakan:**
- Modern APIs
- Stateless authentication
- Microservices
- Mobile apps

### Multiple Authentication

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    ],
}
# DRF akan try semua authentication classes (OR logic)
```

---

## 11. Pagination

### Apa itu Pagination?

Pagination membagi data besar menjadi halaman-halaman kecil untuk performa dan UX yang lebih baik.

**Analogi sederhana:**
- Pagination = Buku dengan banyak halaman
- Tidak baca semua sekaligus, baca per halaman

### Built-in Pagination Classes

#### 1. PageNumberPagination

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10
}

# Request: /api/books/?page=2
# Response:
{
    "count": 100,
    "next": "http://localhost:8000/api/books/?page=3",
    "previous": "http://localhost:8000/api/books/?page=1",
    "results": [...]
}
```

#### 2. LimitOffsetPagination

```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.LimitOffsetPagination',
    'PAGE_SIZE': 10
}

# Request: /api/books/?limit=10&offset=20
# Response:
{
    "count": 100,
    "next": "http://localhost:8000/api/books/?limit=10&offset=30",
    "previous": "http://localhost:8000/api/books/?limit=10&offset=10",
    "results": [...]
}
```

#### 3. CursorPagination

```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.CursorPagination',
    'PAGE_SIZE': 10
}

# Request: /api/books/?cursor=cD0yMDIw
# Response:
{
    "next": "http://localhost:8000/api/books/?cursor=cj0xJnA9MjAyMC0w",
    "previous": null,
    "results": [...]
}
```

**Keuntungan:**
- Consistent pagination (tidak ada duplicate/missing items)
- Bagus untuk real-time data
- Tidak bisa jump ke page tertentu

### Custom Pagination

```python
from rest_framework.pagination import PageNumberPagination

class CustomPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100
    page_query_param = 'p'

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    pagination_class = CustomPagination

# Request: /api/books/?p=2&page_size=50
```

---

## 12. Filtering

### Apa itu Filtering?

Filtering memungkinkan client untuk filter data berdasarkan criteria tertentu.

**Analogi sederhana:**
- Filtering = Filter di e-commerce
- Pilih kategori, harga, brand, dll


### DjangoFilterBackend

```bash
uv pip install django-filter
```

```python
# settings.py
INSTALLED_APPS = [
    'django_filters',
]

REST_FRAMEWORK = {
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
    ],
}

# views.py
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filterset_fields = ['author', 'status', 'published_date']

# Request: /api/books/?author=Fitzgerald&status=published
```

### Custom FilterSet

```python
import django_filters

class BookFilter(django_filters.FilterSet):
    title = django_filters.CharFilter(lookup_expr='icontains')
    min_pages = django_filters.NumberFilter(field_name='pages', lookup_expr='gte')
    max_pages = django_filters.NumberFilter(field_name='pages', lookup_expr='lte')
    published_after = django_filters.DateFilter(field_name='published_date', lookup_expr='gte')
    
    class Meta:
        model = Book
        fields = ['author', 'status']

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filterset_class = BookFilter

# Request: /api/books/?title=gatsby&min_pages=100&max_pages=300&published_after=1920-01-01
```

### SearchFilter

```python
from rest_framework import filters

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filter_backends = [filters.SearchFilter]
    search_fields = ['title', 'author', 'isbn']

# Request: /api/books/?search=gatsby
# Searches in title, author, and isbn fields
```

### OrderingFilter

```python
from rest_framework import filters

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filter_backends = [filters.OrderingFilter]
    ordering_fields = ['title', 'published_date', 'pages']
    ordering = ['-published_date']  # Default ordering

# Request: /api/books/?ordering=-published_date
# Request: /api/books/?ordering=title,pages
```

### Kombinasi Filters

```python
from rest_framework import filters
from django_filters.rest_framework import DjangoFilterBackend

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    filterset_fields = ['author', 'status']
    search_fields = ['title', 'author']
    ordering_fields = ['title', 'published_date']

# Request: /api/books/?author=Fitzgerald&search=gatsby&ordering=-published_date
```

---

## 13. Throttling

### Apa itu Throttling?

Throttling membatasi jumlah request yang bisa dilakukan dalam periode waktu tertentu untuk mencegah abuse.

**Analogi sederhana:**
- Throttling = Speed limit di jalan
- Tidak boleh terlalu cepat/banyak request

### Built-in Throttle Classes

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/day',      # Anonymous users: 100 requests per day
        'user': '1000/day',     # Authenticated users: 1000 requests per day
    }
}
```

### Per-View Throttling

```python
from rest_framework.throttling import UserRateThrottle

class BurstRateThrottle(UserRateThrottle):
    scope = 'burst'

class SustainedRateThrottle(UserRateThrottle):
    scope = 'sustained'

# settings.py
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_RATES': {
        'burst': '60/min',      # 60 requests per minute
        'sustained': '1000/day', # 1000 requests per day
    }
}

# views.py
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    throttle_classes = [BurstRateThrottle, SustainedRateThrottle]
```

### Custom Throttle

```python
from rest_framework.throttling import BaseThrottle

class RandomRateThrottle(BaseThrottle):
    def allow_request(self, request, view):
        import random
        return random.choice([True, False])

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    throttle_classes = [RandomRateThrottle]
```

---

## 14. Versioning

### Apa itu Versioning?

Versioning memungkinkan multiple versions of API berjalan bersamaan untuk backward compatibility.

**Analogi sederhana:**
- Versioning = iPhone 14, iPhone 15, iPhone 16
- Semua masih dijual, tapi fitur berbeda

### URL Path Versioning

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.URLPathVersioning',
}

# urls.py
urlpatterns = [
    path('api/v1/', include('books.urls')),
    path('api/v2/', include('books.urls')),
]

# views.py
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    
    def get_serializer_class(self):
        if self.request.version == 'v1':
            return BookSerializerV1
        return BookSerializerV2

# Request: /api/v1/books/
# Request: /api/v2/books/
```

### Query Parameter Versioning

```python
REST_FRAMEWORK = {
    'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.QueryParameterVersioning',
}

# Request: /api/books/?version=v1
# Request: /api/books/?version=v2
```

### Header Versioning

```python
REST_FRAMEWORK = {
    'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.AcceptHeaderVersioning',
}

# Request header: Accept: application/json; version=v1
```

---

## 15. Renderer & Parser

### Renderer

Renderer mengubah data menjadi format output (JSON, XML, HTML, dll).

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
        'rest_framework.renderers.BrowsableAPIRenderer',
    ],
}

# Per-view
from rest_framework.renderers import JSONRenderer, XMLRenderer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    renderer_classes = [JSONRenderer, XMLRenderer]

# Request: /api/books/?format=json
# Request: /api/books/?format=xml
```

### Parser

Parser mengubah request data menjadi Python objects.

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_PARSER_CLASSES': [
        'rest_framework.parsers.JSONParser',
        'rest_framework.parsers.FormParser',
        'rest_framework.parsers.MultiPartParser',
    ],
}

# Per-view
from rest_framework.parsers import JSONParser, FileUploadParser

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    parser_classes = [JSONParser, FileUploadParser]
```

---

## Summary: Hierarchy & Relationships

```
Project
├── settings.py (Configuration)
│   ├── INSTALLED_APPS (rest_framework, apps)
│   ├── REST_FRAMEWORK (global settings)
│   │   ├── DEFAULT_AUTHENTICATION_CLASSES
│   │   ├── DEFAULT_PERMISSION_CLASSES
│   │   ├── DEFAULT_PAGINATION_CLASS
│   │   ├── DEFAULT_FILTER_BACKENDS
│   │   ├── DEFAULT_THROTTLE_CLASSES
│   │   └── DEFAULT_RENDERER_CLASSES
│   └── DATABASES
│
├── models.py (Database Schema)
│   └── Book (Model)
│       ├── Fields (title, author, etc)
│       └── Methods (__str__, etc)
│
├── serializers.py (Data Transformation)
│   └── BookSerializer (Serializer)
│       ├── Fields definition
│       ├── Validation (validate_*)
│       └── Meta (model, fields)
│
├── views.py (Business Logic)
│   └── BookViewSet (ViewSet)
│       ├── queryset (what data)
│       ├── serializer_class (how to transform)
│       ├── permission_classes (who can access)
│       ├── authentication_classes (how to authenticate)
│       ├── pagination_class (how to paginate)
│       ├── filter_backends (how to filter)
│       ├── Actions (list, create, retrieve, update, destroy)
│       └── Custom actions (@action)
│
└── urls.py (Routing)
    └── Router (URL Generator)
        ├── register(r'books', BookViewSet)
        └── Generated URLs
            ├── GET /books/ → list()
            ├── POST /books/ → create()
            ├── GET /books/{pk}/ → retrieve()
            ├── PUT /books/{pk}/ → update()
            ├── PATCH /books/{pk}/ → partial_update()
            └── DELETE /books/{pk}/ → destroy()
```

---

## Quick Reference

| Istilah | Fungsi | Analogi |
|---------|--------|---------|
| Serializer | Convert data Python ↔ JSON | Penerjemah |
| ViewSet | Handle multiple related views | Remote control |
| Router | Generate URL patterns | GPS auto-routing |
| Queryset | Database query builder | Daftar belanja |
| Mixin | Reusable action component | Lego blocks |
| Generic Views | Pre-built view combinations | Paket combo |
| APIView | Base view with full control | Masak dari nol |
| Permissions | Access control | Security guard |
| Authentication | Identity verification | Tunjukkan KTP |
| Pagination | Split data into pages | Buku dengan halaman |
| Filtering | Filter data by criteria | Filter e-commerce |
| Throttling | Rate limiting | Speed limit |
| Versioning | Multiple API versions | iPhone versions |

---

## Referensi

- [DRF Official Documentation](https://www.django-rest-framework.org/)
- [DRF Serializers](https://www.django-rest-framework.org/api-guide/serializers/)
- [DRF ViewSets](https://www.django-rest-framework.org/api-guide/viewsets/)
- [DRF Routers](https://www.django-rest-framework.org/api-guide/routers/)
- [DRF Permissions](https://www.django-rest-framework.org/api-guide/permissions/)
- [DRF Authentication](https://www.django-rest-framework.org/api-guide/authentication/)
