# Django Native vs Django REST Framework: Perbandingan Lengkap

## Daftar Isi
1. [Routing (URL Configuration)](#1-routing-url-configuration)
2. [Perbandingan Detail](#2-perbandingan-detail)
3. [Router Deep Dive](#3-router-deep-dive)
4. [Perbandingan ViewSets](#4-perbandingan-viewsets)
5. [Manual Routing (Tanpa Router)](#5-manual-routing-tanpa-router)
6. [Function-Based Views di DRF](#6-function-based-views-di-drf)
7. [Mixins dan Generic Views](#7-mixins-dan-generic-views)
8. [Permissions dan Authentication](#8-permissions-dan-authentication)
9. [Pagination, Filtering, Searching](#9-pagination-filtering-searching)
10. [Kapan Menggunakan Apa?](#10-kapan-menggunakan-apa)
11. [Contoh Kombinasi](#11-contoh-kombinasi)
12. [Summary](#12-summary)

---

## 1. Routing (URL Configuration)

### Django Native (Function-Based Views)

```python
# books/views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.http import HttpResponse
from .models import Book

def book_list(request):
    books = Book.objects.all()
    return render(request, 'books/list.html', {'books': books})

def book_detail(request, pk):
    book = get_object_or_404(Book, pk=pk)
    return render(request, 'books/detail.html', {'book': book})

def book_create(request):
    if request.method == 'POST':
        # Process form data
        title = request.POST.get('title')
        author = request.POST.get('author')
        # ... create book
        return redirect('book_list')
    return render(request, 'books/create.html')

def book_update(request, pk):
    book = get_object_or_404(Book, pk=pk)
    if request.method == 'POST':
        # Update book
        return redirect('book_detail', pk=pk)
    return render(request, 'books/update.html', {'book': book})

def book_delete(request, pk):
    book = get_object_or_404(Book, pk=pk)
    if request.method == 'POST':
        book.delete()
        return redirect('book_list')
    return render(request, 'books/delete.html', {'book': book})
```

```python
# books/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('books/', views.book_list, name='book_list'),
    path('books/<int:pk>/', views.book_detail, name='book_detail'),
    path('books/create/', views.book_create, name='book_create'),
    path('books/<int:pk>/update/', views.book_update, name='book_update'),
    path('books/<int:pk>/delete/', views.book_delete, name='book_delete'),
]
```

**Karakteristik:**
- Setiap operasi CRUD butuh function terpisah
- Manual handling untuk GET/POST methods
- Return HTML templates
- URL pattern harus didefinisikan satu per satu
- Total: 5 functions + 5 URL patterns

---

### Django Native (Class-Based Views)

```python
# books/views.py
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from .models import Book

class BookListView(ListView):
    model = Book
    template_name = 'books/list.html'
    context_object_name = 'books'

class BookDetailView(DetailView):
    model = Book
    template_name = 'books/detail.html'

class BookCreateView(CreateView):
    model = Book
    template_name = 'books/create.html'
    fields = ['title', 'author', 'isbn', 'published_date', 'pages']
    success_url = reverse_lazy('book_list')

class BookUpdateView(UpdateView):
    model = Book
    template_name = 'books/update.html'
    fields = ['title', 'author', 'isbn', 'published_date', 'pages']
    success_url = reverse_lazy('book_list')

class BookDeleteView(DeleteView):
    model = Book
    template_name = 'books/delete.html'
    success_url = reverse_lazy('book_list')
```

```python
# books/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('books/', views.BookListView.as_view(), name='book_list'),
    path('books/<int:pk>/', views.BookDetailView.as_view(), name='book_detail'),
    path('books/create/', views.BookCreateView.as_view(), name='book_create'),
    path('books/<int:pk>/update/', views.BookUpdateView.as_view(), name='book_update'),
    path('books/<int:pk>/delete/', views.BookDeleteView.as_view(), name='book_delete'),
]
```

**Karakteristik:**
- Lebih terstruktur dengan class-based views
- Built-in handling untuk GET/POST
- Masih return HTML templates
- URL pattern tetap harus didefinisikan satu per satu
- Total: 5 classes + 5 URL patterns

---

### Django REST Framework (ViewSets + Router)

```python
# books/serializers.py
from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'
```

```python
# books/views.py
from rest_framework import viewsets
from .models import Book
from .serializers import BookSerializer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

```python
# books/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BookViewSet

router = DefaultRouter()
router.register(r'books', BookViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

**Karakteristik:**
- Hanya 1 ViewSet untuk semua operasi CRUD
- Router otomatis generate semua URL patterns
- Return JSON (API response)
- Automatic HTTP method handling (GET, POST, PUT, PATCH, DELETE)
- Total: 1 ViewSet + 1 router registration

**URL yang di-generate otomatis:**
```
GET     /books/          -> list()
POST    /books/          -> create()
GET     /books/{pk}/     -> retrieve()
PUT     /books/{pk}/     -> update()
PATCH   /books/{pk}/     -> partial_update()
DELETE  /books/{pk}/     -> destroy()
```

---

## 2. Perbandingan Detail

### Request/Response Handling

**Django Native:**
```python
# Manual parsing request data
def book_create(request):
    if request.method == 'POST':
        title = request.POST.get('title')
        author = request.POST.get('author')
        isbn = request.POST.get('isbn')
        
        # Manual validation
        if not title or not author:
            return render(request, 'books/create.html', {
                'error': 'Title and author are required'
            })
        
        # Manual save
        book = Book.objects.create(
            title=title,
            author=author,
            isbn=isbn
        )
        return redirect('book_detail', pk=book.pk)
```

**Django REST Framework:**
```python
# Automatic parsing, validation, and saving
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    # DRF handles everything automatically!
```

---

### Data Serialization

**Django Native:**
```python
# Manual JSON serialization
from django.http import JsonResponse

def book_list_api(request):
    books = Book.objects.all()
    data = []
    for book in books:
        data.append({
            'id': book.id,
            'title': book.title,
            'author': book.author,
            'isbn': book.isbn,
            'published_date': book.published_date.isoformat(),
            'pages': book.pages,
        })
    return JsonResponse(data, safe=False)
```

**Django REST Framework:**
```python
# Automatic serialization
class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'
# DRF handles JSON conversion automatically!
```

---

### Validation

**Django Native:**
```python
def book_create(request):
    if request.method == 'POST':
        title = request.POST.get('title')
        
        # Manual validation
        if not title:
            return JsonResponse({'error': 'Title is required'}, status=400)
        
        if len(title) > 200:
            return JsonResponse({'error': 'Title too long'}, status=400)
        
        # Check unique ISBN
        isbn = request.POST.get('isbn')
        if Book.objects.filter(isbn=isbn).exists():
            return JsonResponse({'error': 'ISBN already exists'}, status=400)
```

**Django REST Framework:**
```python
class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'
    
    # Custom validation (optional)
    def validate_title(self, value):
        if len(value) < 3:
            raise serializers.ValidationError("Title too short")
        return value
# Model constraints (unique, max_length) validated automatically!
```

---

### HTTP Methods

**Django Native:**
```python
def book_detail(request, pk):
    book = get_object_or_404(Book, pk=pk)
    
    if request.method == 'GET':
        # Return book data
        return JsonResponse({
            'id': book.id,
            'title': book.title,
            # ...
        })
    
    elif request.method == 'PUT':
        # Update book
        data = json.loads(request.body)
        book.title = data.get('title', book.title)
        book.save()
        return JsonResponse({'status': 'updated'})
    
    elif request.method == 'DELETE':
        # Delete book
        book.delete()
        return JsonResponse({'status': 'deleted'})
```

**Django REST Framework:**
```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    # GET, POST, PUT, PATCH, DELETE handled automatically!
```

---

## 3. Router Deep Dive

### DefaultRouter

```python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r'books', BookViewSet)
```

**Generated URLs:**
```
^books/$ 
    name: book-list
    methods: GET (list), POST (create)

^books/(?P<pk>[^/.]+)/$ 
    name: book-detail
    methods: GET (retrieve), PUT (update), PATCH (partial_update), DELETE (destroy)

^books/(?P<pk>[^/.]+)\.(?P<format>[a-z0-9]+)/?$
    name: book-detail
    (format suffix support)

^$ 
    name: api-root
    (API root view)
```

### SimpleRouter

```python
from rest_framework.routers import SimpleRouter

router = SimpleRouter()
router.register(r'books', BookViewSet)
```

**Generated URLs:**
```
^books/$ 
    name: book-list

^books/(?P<pk>[^/.]+)/$ 
    name: book-detail

# No API root view
# No format suffix
```

### Custom Actions

```python
from rest_framework.decorators import action
from rest_framework.response import Response

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Custom list action
    @action(detail=False, methods=['get'])
    def recent(self, request):
        recent_books = Book.objects.order_by('-created_at')[:5]
        serializer = self.get_serializer(recent_books, many=True)
        return Response(serializer.data)
    
    # Custom detail action
    @action(detail=True, methods=['post'])
    def publish(self, request, pk=None):
        book = self.get_object()
        book.is_published = True
        book.save()
        return Response({'status': 'published'})
```

**Generated URLs:**
```
GET  /books/recent/          -> recent()
POST /books/{pk}/publish/    -> publish()
```

---

## 4. Perbandingan ViewSets

### ModelViewSet (Full CRUD)

```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

**Provides:**
- list() - GET /books/
- create() - POST /books/
- retrieve() - GET /books/{pk}/
- update() - PUT /books/{pk}/
- partial_update() - PATCH /books/{pk}/
- destroy() - DELETE /books/{pk}/

### ReadOnlyModelViewSet (Read Only)

```python
class BookViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

**Provides:**
- list() - GET /books/
- retrieve() - GET /books/{pk}/

### Custom ViewSet

```python
from rest_framework import viewsets, mixins

class BookViewSet(mixins.ListModelMixin,
                  mixins.RetrieveModelMixin,
                  mixins.CreateModelMixin,
                  viewsets.GenericViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

**Provides:**
- list() - GET /books/
- retrieve() - GET /books/{pk}/
- create() - POST /books/

---

## 5. Manual Routing (Tanpa Router)

### DRF dengan APIView

```python
# books/views.py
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
    def get(self, request, pk):
        book = get_object_or_404(Book, pk=pk)
        serializer = BookSerializer(book)
        return Response(serializer.data)
    
    def put(self, request, pk):
        book = get_object_or_404(Book, pk=pk)
        serializer = BookSerializer(book, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    def delete(self, request, pk):
        book = get_object_or_404(Book, pk=pk)
        book.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

```python
# books/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('books/', views.BookList.as_view()),
    path('books/<int:pk>/', views.BookDetail.as_view()),
]
```

### DRF dengan Generic Views

```python
# books/views.py
from rest_framework import generics

class BookList(generics.ListCreateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

class BookDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

```python
# books/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('books/', views.BookList.as_view()),
    path('books/<int:pk>/', views.BookDetail.as_view()),
]
```

---

## 6. Function-Based Views di DRF

DRF juga mendukung function-based views dengan decorator `@api_view`.

### Basic Function-Based View

```python
# books/views.py
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status
from django.shortcuts import get_object_or_404
from .models import Book
from .serializers import BookSerializer

@api_view(['GET', 'POST'])
def book_list(request):
    if request.method == 'GET':
        books = Book.objects.all()
        serializer = BookSerializer(books, many=True)
        return Response(serializer.data)
    
    elif request.method == 'POST':
        serializer = BookSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

@api_view(['GET', 'PUT', 'PATCH', 'DELETE'])
def book_detail(request, pk):
    book = get_object_or_404(Book, pk=pk)
    
    if request.method == 'GET':
        serializer = BookSerializer(book)
        return Response(serializer.data)
    
    elif request.method == 'PUT':
        serializer = BookSerializer(book, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    elif request.method == 'PATCH':
        serializer = BookSerializer(book, data=request.data, partial=True)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    elif request.method == 'DELETE':
        book.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

```python
# books/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('books/', views.book_list),
    path('books/<int:pk>/', views.book_detail),
]
```

**Keuntungan:**
- Lebih familiar untuk yang terbiasa dengan Django native
- Lebih eksplisit dan mudah dibaca
- Cocok untuk endpoint sederhana

**Kekurangan:**
- Lebih banyak boilerplate code
- Tidak otomatis seperti ViewSet

---

## 7. Mixins dan Generic Views

### Mixins

Mixins adalah class yang menyediakan action tertentu. Bisa dikombinasikan sesuai kebutuhan.

**Available Mixins:**
- `ListModelMixin` - list()
- `CreateModelMixin` - create()
- `RetrieveModelMixin` - retrieve()
- `UpdateModelMixin` - update()
- `DestroyModelMixin` - destroy()

```python
from rest_framework import mixins, viewsets

# Custom ViewSet dengan mixins
class BookViewSet(mixins.ListModelMixin,
                  mixins.CreateModelMixin,
                  mixins.RetrieveModelMixin,
                  viewsets.GenericViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    # Hanya support: list, create, retrieve
    # Tidak support: update, partial_update, destroy
```

### Generic Views

Generic views adalah class-based views yang sudah include mixins tertentu.

**Available Generic Views:**

```python
from rest_framework import generics

# List + Create
class BookList(generics.ListCreateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Retrieve + Update + Delete
class BookDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# List only
class BookList(generics.ListAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Create only
class BookCreate(generics.CreateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Retrieve only
class BookDetail(generics.RetrieveAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Update only
class BookUpdate(generics.UpdateAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Delete only
class BookDelete(generics.DestroyAPIView):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

**Perbandingan:**

| Generic View | Mixins | Methods | Use Case |
|--------------|--------|---------|----------|
| `ListAPIView` | List | GET | Read-only list |
| `CreateAPIView` | Create | POST | Create only |
| `RetrieveAPIView` | Retrieve | GET | Read-only detail |
| `UpdateAPIView` | Update | PUT, PATCH | Update only |
| `DestroyAPIView` | Destroy | DELETE | Delete only |
| `ListCreateAPIView` | List, Create | GET, POST | List + Create |
| `RetrieveUpdateAPIView` | Retrieve, Update | GET, PUT, PATCH | Detail + Update |
| `RetrieveDestroyAPIView` | Retrieve, Destroy | GET, DELETE | Detail + Delete |
| `RetrieveUpdateDestroyAPIView` | Retrieve, Update, Destroy | GET, PUT, PATCH, DELETE | Full detail operations |

---

## 8. Permissions dan Authentication

### Django Native

```python
from django.contrib.auth.decorators import login_required
from django.contrib.auth.mixins import LoginRequiredMixin

# Function-based view
@login_required
def book_list(request):
    books = Book.objects.all()
    return render(request, 'books/list.html', {'books': books})

# Class-based view
class BookListView(LoginRequiredMixin, ListView):
    model = Book
    template_name = 'books/list.html'
```

### DRF - Permission Classes

```python
from rest_framework import viewsets
from rest_framework.permissions import IsAuthenticated, IsAuthenticatedOrReadOnly, AllowAny
from rest_framework.decorators import api_view, permission_classes

# ViewSet
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsAuthenticated]  # Harus login

# Function-based view
@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticatedOrReadOnly])
def book_list(request):
    # GET: semua orang bisa
    # POST: harus login
    pass
```

**Built-in Permission Classes:**

```python
from rest_framework.permissions import (
    AllowAny,              # Semua orang bisa akses
    IsAuthenticated,       # Harus login
    IsAdminUser,          # Harus admin
    IsAuthenticatedOrReadOnly,  # Read: semua, Write: harus login
)
```

**Custom Permission:**

```python
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    def has_object_permission(self, request, view, obj):
        # Read permissions untuk semua
        if request.method in permissions.SAFE_METHODS:
            return True
        
        # Write permissions hanya untuk owner
        return obj.owner == request.user

# Penggunaan
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    permission_classes = [IsOwnerOrReadOnly]
```

### Authentication

**Token Authentication:**

```python
# settings.py
INSTALLED_APPS = [
    # ...
    'rest_framework',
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
print(token.key)

# Request dengan token
# Header: Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```

**Session Authentication:**

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
    ],
}
```

**JWT Authentication (dengan djangorestframework-simplejwt):**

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
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path('api/token/', TokenObtainPairView.as_view()),
    path('api/token/refresh/', TokenRefreshView.as_view()),
]
```

---

## 9. Pagination, Filtering, Searching

### Pagination

**Django Native:**
```python
from django.core.paginator import Paginator

def book_list(request):
    books = Book.objects.all()
    paginator = Paginator(books, 10)  # 10 items per page
    page_number = request.GET.get('page')
    page_obj = paginator.get_page(page_number)
    return render(request, 'books/list.html', {'page_obj': page_obj})
```

**DRF - Global Pagination:**

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10
}
```

**DRF - Per-View Pagination:**

```python
from rest_framework.pagination import PageNumberPagination, LimitOffsetPagination

class BookPagination(PageNumberPagination):
    page_size = 10
    page_size_query_param = 'page_size'
    max_page_size = 100

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    pagination_class = BookPagination
```

**Response dengan pagination:**
```json
{
    "count": 100,
    "next": "http://localhost:8000/api/books/?page=2",
    "previous": null,
    "results": [
        {"id": 1, "title": "Book 1"},
        {"id": 2, "title": "Book 2"}
    ]
}
```

### Filtering

**DRF dengan django-filter:**

```bash
uv pip install django-filter
```

```python
# settings.py
INSTALLED_APPS = [
    # ...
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
    filterset_fields = ['author', 'published_date']

# Request: /api/books/?author=F.%20Scott%20Fitzgerald
```

**Custom FilterSet:**

```python
import django_filters

class BookFilter(django_filters.FilterSet):
    title = django_filters.CharFilter(lookup_expr='icontains')
    min_pages = django_filters.NumberFilter(field_name='pages', lookup_expr='gte')
    max_pages = django_filters.NumberFilter(field_name='pages', lookup_expr='lte')
    
    class Meta:
        model = Book
        fields = ['author', 'published_date']

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filterset_class = BookFilter

# Request: /api/books/?title=gatsby&min_pages=100&max_pages=300
```

### Searching

```python
from rest_framework import filters

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filter_backends = [filters.SearchFilter]
    search_fields = ['title', 'author', 'isbn']

# Request: /api/books/?search=gatsby
```

### Ordering

```python
from rest_framework import filters

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filter_backends = [filters.OrderingFilter]
    ordering_fields = ['title', 'published_date', 'pages']
    ordering = ['title']  # default ordering

# Request: /api/books/?ordering=-published_date
# Request: /api/books/?ordering=title,pages
```

### Kombinasi Semua

```python
from rest_framework import viewsets, filters
from django_filters.rest_framework import DjangoFilterBackend

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    filterset_fields = ['author']
    search_fields = ['title', 'author']
    ordering_fields = ['title', 'published_date']
    ordering = ['-published_date']

# Request: /api/books/?author=Fitzgerald&search=gatsby&ordering=-pages
```

---

## 10. Kapan Menggunakan Apa?

### Gunakan Django Native ketika:
- Membuat web application dengan HTML templates
- Butuh server-side rendering (SSR)
- Tidak butuh API
- Membuat admin panel atau dashboard internal
- SEO penting (server-rendered HTML)

### Gunakan DRF dengan ViewSet + Router ketika:
- Membuat REST API standar dengan CRUD lengkap
- Ingin development sangat cepat
- API untuk mobile apps atau SPA (React, Vue, Angular)
- Butuh API yang konsisten dan predictable
- Tim kecil dengan deadline ketat

### Gunakan DRF dengan Generic Views ketika:
- Butuh kontrol lebih dari ViewSet tapi tidak mau terlalu manual
- Tidak semua endpoints butuh full CRUD
- Ingin mix and match operations (misal: list + create saja)
- URL patterns tidak follow standard REST

### Gunakan DRF dengan APIView ketika:
- Logic sangat custom dan kompleks
- Tidak fit dengan pattern CRUD
- Butuh kontrol penuh atas request/response
- Endpoint untuk operasi khusus (payment, export, analytics)

### Gunakan DRF Function-Based Views ketika:
- Endpoint sangat sederhana
- Lebih nyaman dengan function daripada class
- Quick prototyping
- Background dari Django native FBV

---

## 11. Contoh Kombinasi

```python
# books/views.py
from rest_framework import viewsets
from rest_framework.views import APIView
from rest_framework.decorators import api_view, action
from rest_framework.response import Response
from django.db.models import Sum, Count, Avg
from .models import Book
from .serializers import BookSerializer

# 1. Standard CRUD dengan ViewSet + Router
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    # Custom action di dalam ViewSet
    @action(detail=False, methods=['get'])
    def recent(self, request):
        """Get 10 most recent books"""
        recent_books = Book.objects.order_by('-created_at')[:10]
        serializer = self.get_serializer(recent_books, many=True)
        return Response(serializer.data)
    
    @action(detail=True, methods=['post'])
    def mark_as_read(self, request, pk=None):
        """Mark a book as read"""
        book = self.get_object()
        # Custom logic here
        return Response({'status': 'marked as read'})

# 2. Custom endpoint dengan APIView
class BookStatistics(APIView):
    """Complex statistics endpoint"""
    def get(self, request):
        stats = {
            'total_books': Book.objects.count(),
            'total_pages': Book.objects.aggregate(Sum('pages'))['pages__sum'],
            'avg_pages': Book.objects.aggregate(Avg('pages'))['pages__avg'],
            'books_by_author': Book.objects.values('author').annotate(count=Count('id')),
        }
        return Response(stats)

# 3. Simple endpoint dengan function-based view
@api_view(['GET'])
def health_check(request):
    """Simple health check endpoint"""
    return Response({'status': 'ok'})

@api_view(['POST'])
def bulk_import(request):
    """Bulk import books from CSV"""
    # Custom bulk import logic
    return Response({'imported': 100})
```

```python
# books/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

# Router untuk ViewSet
router = DefaultRouter()
router.register(r'books', views.BookViewSet)

urlpatterns = [
    # ViewSet routes (automatic)
    path('', include(router.urls)),
    
    # Custom APIView routes (manual)
    path('statistics/', views.BookStatistics.as_view(), name='book-statistics'),
    
    # Function-based view routes (manual)
    path('health/', views.health_check, name='health-check'),
    path('bulk-import/', views.bulk_import, name='bulk-import'),
]
```

**Generated URLs:**
```
# Dari ViewSet + Router
GET     /books/                    -> BookViewSet.list()
POST    /books/                    -> BookViewSet.create()
GET     /books/{pk}/               -> BookViewSet.retrieve()
PUT     /books/{pk}/               -> BookViewSet.update()
PATCH   /books/{pk}/               -> BookViewSet.partial_update()
DELETE  /books/{pk}/               -> BookViewSet.destroy()
GET     /books/recent/             -> BookViewSet.recent()
POST    /books/{pk}/mark_as_read/  -> BookViewSet.mark_as_read()

# Dari APIView (manual)
GET     /statistics/               -> BookStatistics.get()

# Dari function-based view (manual)
GET     /health/                   -> health_check()
POST    /bulk-import/              -> bulk_import()
```

---

## 12. Summary

| Aspek | Django Native | DRF dengan Router | DRF tanpa Router |
|-------|---------------|-------------------|------------------|
| **Code Lines** | Banyak | Minimal | Sedang |
| **Flexibility** | Tinggi | Rendah | Tinggi |
| **Speed Development** | Lambat | Cepat | Sedang |
| **Learning Curve** | Mudah | Mudah | Sedang |
| **Use Case** | Web Apps | Standard REST API | Custom API |
| **URL Management** | Manual | Automatic | Manual |
| **Boilerplate** | Banyak | Minimal | Sedang |

**Rekomendasi:**
- Pemula: Mulai dengan DRF + Router (paling simple)
- Intermediate: Kombinasi Router + Custom Views
- Advanced: Mix sesuai kebutuhan project


### Tabel Perbandingan Lengkap

| Aspek | Django Native FBV | Django Native CBV | DRF ViewSet + Router | DRF Generic Views | DRF APIView | DRF FBV |
|-------|-------------------|-------------------|----------------------|-------------------|-------------|---------|
| **Code Lines** | Banyak | Sedang | Minimal | Sedang | Banyak | Sedang |
| **Flexibility** | Tinggi | Sedang | Rendah | Sedang | Tinggi | Tinggi |
| **Speed Development** | Lambat | Sedang | Sangat Cepat | Cepat | Lambat | Sedang |
| **Learning Curve** | Mudah | Sedang | Mudah | Sedang | Sedang | Mudah |
| **Boilerplate** | Banyak | Sedang | Minimal | Sedikit | Sedang | Sedang |
| **URL Management** | Manual | Manual | Automatic | Manual | Manual | Manual |
| **Return Type** | HTML | HTML | JSON | JSON | JSON | JSON |
| **Use Case** | Web Apps | Web Apps | Standard REST API | Custom REST API | Complex API | Simple API |
| **CRUD Support** | Manual | Built-in | Automatic | Mix & Match | Manual | Manual |

### Hierarchy of Abstraction (Dari Paling Abstract ke Paling Manual)

```
Paling Abstract (Paling Sedikit Code)
    ↓
1. ViewSet + Router
   - ModelViewSet (full CRUD)
   - ReadOnlyModelViewSet (read only)
    ↓
2. Generic Views
   - ListCreateAPIView
   - RetrieveUpdateDestroyAPIView
   - dll
    ↓
3. Mixins + GenericViewSet
   - Custom combination
    ↓
4. APIView
   - Full control
    ↓
5. Function-Based View (@api_view)
   - Procedural style
    ↓
Paling Manual (Paling Banyak Code)
```

### Decision Tree

```
Butuh API?
├─ Tidak → Django Native (FBV/CBV)
└─ Ya → DRF
    │
    ├─ Standard CRUD?
    │  ├─ Ya → ViewSet + Router
    │  └─ Tidak → Lanjut
    │
    ├─ Partial CRUD?
    │  ├─ Ya → Generic Views atau Mixins
    │  └─ Tidak → Lanjut
    │
    ├─ Complex Logic?
    │  ├─ Ya → APIView
    │  └─ Tidak → Lanjut
    │
    └─ Simple Endpoint?
       └─ Ya → Function-Based View
```

### Best Practices

**1. Mulai dengan yang paling simple:**
```python
# Start with ViewSet
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

**2. Override method jika butuh custom logic:**
```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    def create(self, request, *args, **kwargs):
        # Custom create logic
        return super().create(request, *args, **kwargs)
    
    def get_queryset(self):
        # Custom queryset filtering
        queryset = super().get_queryset()
        if self.request.user.is_authenticated:
            return queryset.filter(owner=self.request.user)
        return queryset
```

**3. Gunakan custom actions untuk operasi khusus:**
```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    @action(detail=True, methods=['post'])
    def borrow(self, request, pk=None):
        # Custom borrow logic
        pass
```

**4. Kombinasikan dengan APIView untuk endpoint yang sangat berbeda:**
```python
# Standard CRUD
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Complex analytics
class BookAnalytics(APIView):
    def get(self, request):
        # Complex analytics logic
        pass
```

**5. Gunakan serializer untuk validation:**
```python
class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'
    
    def validate_isbn(self, value):
        if len(value) != 13:
            raise serializers.ValidationError("ISBN must be 13 characters")
        return value
    
    def validate(self, data):
        # Cross-field validation
        if data['pages'] < 1:
            raise serializers.ValidationError("Pages must be positive")
        return data
```

### Common Mistakes

**❌ Salah:**
```python
# Menggunakan ViewSet tapi override semua method
class BookViewSet(viewsets.ModelViewSet):
    def list(self, request):
        # Custom logic yang sangat berbeda
        pass
    
    def create(self, request):
        # Custom logic yang sangat berbeda
        pass
    # ... override semua method

# Lebih baik pakai APIView!
```

**✅ Benar:**
```python
# Kalau logic sangat custom, pakai APIView
class BookList(APIView):
    def get(self, request):
        # Custom logic
        pass
    
    def post(self, request):
        # Custom logic
        pass
```

**❌ Salah:**
```python
# Manual routing untuk standard CRUD
urlpatterns = [
    path('books/', views.BookList.as_view()),
    path('books/<int:pk>/', views.BookDetail.as_view()),
    # ... banyak manual routes
]

# Lebih baik pakai Router!
```

**✅ Benar:**
```python
# Pakai router untuk standard CRUD
router = DefaultRouter()
router.register(r'books', views.BookViewSet)
urlpatterns = [
    path('', include(router.urls)),
]
```

### Performance Tips

**1. Gunakan select_related dan prefetch_related:**
```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.select_related('author').prefetch_related('categories')
    serializer_class = BookSerializer
```

**2. Implement pagination:**
```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20
}
```

**3. Gunakan caching:**
```python
from django.utils.decorators import method_decorator
from django.views.decorators.cache import cache_page

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    @method_decorator(cache_page(60 * 15))  # Cache 15 minutes
    def list(self, request, *args, **kwargs):
        return super().list(request, *args, **kwargs)
```

**4. Limit fields dengan query params:**
```python
class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = '__all__'

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
    
    def get_serializer_context(self):
        context = super().get_serializer_context()
        context['fields'] = self.request.query_params.get('fields')
        return context

# Request: /api/books/?fields=id,title,author
```

---

## Rekomendasi Final

**Untuk Pemula:**
1. Mulai dengan DRF ViewSet + Router
2. Pelajari serializers
3. Tambahkan permissions dan authentication
4. Explore pagination dan filtering

**Untuk Intermediate:**
1. Mix ViewSet dengan custom actions
2. Gunakan Generic Views untuk endpoint khusus
3. Implement custom permissions
4. Optimize dengan caching dan query optimization

**Untuk Advanced:**
1. Kombinasi semua approach sesuai kebutuhan
2. Custom routers untuk URL patterns khusus
3. Custom renderers dan parsers
4. Implement versioning dan throttling
5. Microservices architecture dengan DRF

---

## Referensi

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [DRF ViewSets](https://www.django-rest-framework.org/api-guide/viewsets/)
- [DRF Routers](https://www.django-rest-framework.org/api-guide/routers/)
- [DRF Serializers](https://www.django-rest-framework.org/api-guide/serializers/)
- [DRF Permissions](https://www.django-rest-framework.org/api-guide/permissions/)
- [DRF Authentication](https://www.django-rest-framework.org/api-guide/authentication/)
