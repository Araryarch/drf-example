# Books API - Django REST Framework

A simple CRUD API for managing books using Django REST Framework.

## Setup

1. Install dependencies:
```bash
uv pip install django djangorestframework
```

2. Run migrations:
```bash
python manage.py migrate
```

3. Start the development server:
```bash
python manage.py runserver
```

## API Endpoints

Base URL: `http://localhost:8000/api/`

- `GET /api/books/` - List all books
- `POST /api/books/` - Create a new book
- `GET /api/books/{id}/` - Get a specific book
- `PUT /api/books/{id}/` - Update a book (full update)
- `PATCH /api/books/{id}/` - Partially update a book
- `DELETE /api/books/{id}/` - Delete a book

## Book Model

```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "isbn": "9780743273565",
  "published_date": "1925-04-10",
  "pages": 180,
  "created_at": "2026-04-06T11:38:00Z",
  "updated_at": "2026-04-06T11:38:00Z"
}
```

## Bruno API Documentation

Import the `bruno-docs` folder into Bruno to test the API endpoints.
