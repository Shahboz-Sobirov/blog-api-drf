# Blog REST API

A simple and secure Blog REST API built with **Django REST Framework**.

## 🚀 Features

- Custom user model (email-based authentication)
- JWT Authentication (access & refresh tokens)
- CRUD operations for blog posts
- Author-only update & delete permissions
- Pagination (PageNumberPagination)
- Filtering, search and ordering
- Swagger / OpenAPI documentation
- Clean and scalable project structure

---

## 🛠 Tech Stack

- Python
- Django
- Django REST Framework
- SimpleJWT
- drf-spectacular (Swagger / OpenAPI)
- SQLite (development)

---

## ⚙️ Installation

```bash
git clone https://github.com/Shahboz-Sobirov/blog-api-drf.git
cd blog-api-drf

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt