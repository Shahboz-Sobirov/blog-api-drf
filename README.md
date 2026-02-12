# Blog REST API

A simple and secure Blog REST API built with Django Rest Framework.

## 🚀 Features
- Custom User model (email based authentication)
- JWT Authentication (access & refresh tokens)
- Create, Read, Update, Delete (CRUD) blog posts
- Object-level permissions (only author can edit/delete)
- Public post listing
- Admin panel support

## 🛠 Tech Stack
- Python
- Django
- Django Rest Framework
- Simple JWT
- SQLite (development)
- Postman (API testing)

## 🔐 Authentication
JWT authentication is used.

### Login
**POST**

/api/auth/login/


Request body:
```json
{
  "email": "user@gmail.com",
  "password": "password"
}


Response:

{
  "refresh": "...",
  "access": "..."
}


Use access token as:

Authorization: Bearer ACCESS_TOKEN

👤 User
Get current user profile

GET

/api/users/me/

📝 Posts API
List posts (public)

GET

/api/posts/

Create post (JWT required)

POST

/api/posts/

{
  "title": "My first post",
  "body": "This is my first blog post"
}

Get single post

GET

/api/posts/{id}/

Update post (author only)

PUT / PATCH

/api/posts/{id}/

Delete post (author only)

DELETE

/api/posts/{id}/