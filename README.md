# Django Blogging Platform

A feature-rich blogging platform built using Django. This project provides blog management, user authentication, role-based dashboards, comments, search functionality, and media uploads.

## Features

* User authentication (Login, Logout, Registration)
* Role-based access control
* Blog CRUD operations
* Category management
* Comment system
* Search functionality
* Featured and recent blog posts
* Image uploads and media management
* Admin dashboard
* Manager and Editor dashboards
* Pagination for blog listings
* Slug-based URLs for SEO-friendly blog links

## Tech Stack

* Python
* Django
* SQLite
* HTML
* CSS
* Bootstrap

## Project Structure

```text
blogging-system/
├── about_us/
├── blogs/
├── dashboards/
├── blog_main/
├── templates/
├── media/
├── db.sqlite3
└── manage.py
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/AdityaBhairawkar/django-blog.git
cd django-blog
```

2. Create and activate a virtual environment

```bash
python -m venv venv

# Linux/macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Apply migrations

```bash
python manage.py migrate
```

5. Run the development server

```bash
python manage.py runserver
```

6. Open your browser and visit

```text
http://127.0.0.1:8000/
```

## Future Improvements

* REST API integration using Django REST Framework
* User profile management
* Rich text editor for blog content
* Email notifications
* Docker deployment
* CI/CD pipeline

## Author

Aditya Bhairawkar

GitHub: https://github.com/AdityaBhairawkar

