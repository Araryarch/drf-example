# Django Native vs Django REST Framework: Perbandingan Lengkap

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

## 6. Kapan Menggunakan Apa?

### Gunakan Django Native ketika:
- Membuat web application dengan HTML templates
- Butuh server-side rendering
- Tidak butuh API
- Membuat admin panel atau dashboard

### Gunakan DRF dengan Router ketika:
- Membuat REST API standar
- Butuh CRUD lengkap
- Ingin development cepat
- API untuk mobile/frontend apps

### Gunakan DRF tanpa Router ketika:
- Butuh custom URL patterns
- Tidak semua endpoints follow REST convention
- Butuh kontrol penuh atas routing
- Mix antara standard dan custom endpoints

### Gunakan APIView ketika:
- Logic sangat custom
- Tidak fit dengan pattern CRUD
- Butuh kontrol penuh atas request/response

---

## 7. Contoh Kombinasi

```python
# books/views.py
from rest_framework import viewsets
from rest_framework.views import APIView
from rest_framework.response import Response

# Standard CRUD dengan ViewSet
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer

# Custom endpoint dengan APIView
class BookStatistics(APIView):
    def get(self, request):
        total_books = Book.objects.count()
        total_pages = Book.objects.aggregate(Sum('pages'))['pages__sum']
        return Response({
            'total_books': total_books,
            'total_pages': total_pages,
        })
```

```python
# books/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'books', views.BookViewSet)

urlpatterns = [
    path('', include(router.urls)),
    path('statistics/', views.BookStatistics.as_view()),  # Custom endpoint
]
```

**Generated URLs:**
```
GET    /books/              -> BookViewSet.list()
POST   /books/              -> BookViewSet.create()
GET    /books/{pk}/         -> BookViewSet.retrieve()
PUT    /books/{pk}/         -> BookViewSet.update()
PATCH  /books/{pk}/         -> BookViewSet.partial_update()
DELETE /books/{pk}/         -> BookViewSet.destroy()
GET    /statistics/         -> BookStatistics.get()
```

---

## 8. Summary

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
