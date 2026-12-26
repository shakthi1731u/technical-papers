# AMA

## 1. What is `ALLOWED_HOSTS` in Django?

`ALLOWED_HOSTS` is a setting in `settings.py` that lists the hostnames or domains allowed to serve the Django application. Django checks the incoming request's host against this list.

```python
ALLOWED_HOSTS = ["localhost", "127.0.0.1", "example.com"]
```

Using `["*"]` allows any host. Avoid this in production unless host validation is handled safely elsewhere.

## 2. What is the purpose of the `__init__.py` file in Django project folders?

`__init__.py` marks a directory as a Python package, allowing Python to import modules from that directory.

```text
myproject/
    manage.py
    myproject/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py
```

It can contain package initialization code, but in a normal Django project it is often empty. It does not start the Django application.

## 3. What is the process for creating a pull request in Git?

A pull request (PR) is a request to merge changes from one branch into another. It allows teammates to review the changes before merging.

Typical process:

1. Get the latest changes from the target branch.
2. Create a new branch.
3. Make and test your changes.
4. Stage and commit your changes.
5. Push the branch to the remote repository.
6. Open GitHub or another Git hosting platform.
7. Create a pull request, selecting the source and target branches.
8. Add a title and description.
9. Respond to review comments and update your branch if needed.
10. Merge after approval and required checks pass.

Example commands:

```bash
git switch main
git pull origin main

git switch -c feature/add-login

git add .
git commit -m "Add login feature"

git push -u origin feature/add-login
```

Then create the PR on the repository website. In GitLab, a similar request is called a **merge request**.

## 4. What is the purpose of the Inspect option in browser Developer Tools?

Inspect helps us examine a particular element on a webpage.

We can use it to:

- View and inspect the HTML structure.
- See the CSS rules applied to an element.
- Check computed styles, dimensions, margin and padding.
- Temporarily edit HTML and CSS to test changes.
- Debug layout and styling problems.
- Check responsive layouts using device emulation.

Changes made in DevTools are usually temporary. They do not automatically update the original project files.

## 5. What are atomic transactions in Django?

An atomic transaction makes a group of database operations behave as one unit.

- If all operations succeed, the changes are committed.
- If an error occurs, the changes inside the transaction are rolled back.

Django provides `transaction.atomic()` for this.

```python
from django.db import transaction

with transaction.atomic():
    account_a.balance -= 500
    account_a.save()

    account_b.balance += 500
    account_b.save()
```

For a money transfer, both the debit and credit should succeed together. If one operation fails, the transaction can roll back both changes.

It can also be used as a decorator:

```python
@transaction.atomic
def transfer_money():
    # Database operations
    pass
```

## 6. Explain the arguments of the `render()` function in Django

`render()` combines a template with context data and returns an HTTP response.

Syntax:

```python
render(request, template_name, context=None, content_type=None, status=None, using=None)
```

Arguments:

1. **`request`** – The current `HttpRequest` object.
2. **`template_name`** – The path or name of the template.
3. **`context`** – A dictionary of data passed to the template. Optional.
4. **`content_type`** – The response content type, such as `text/html`. Optional.
5. **`status`** – The HTTP status code. Defaults to `200`.
6. **`using`** – The template engine to use when multiple engines are configured.

Example:

```python
from django.shortcuts import render

def home(request):
    context = {"name": "Kiran", "age": 22}
    return render(request, "home.html", context)
```

In `home.html`:

```html
<h1>Hello, {{ name }}</h1>
<p>Age: {{ age }}</p>
```

## 7. What are the default port numbers for HTTP and HTTPS?

| Protocol | Default port |
|---|---:|
| HTTP | `80` |
| HTTPS | `443` |

HTTP does not provide transport encryption by itself. HTTPS uses TLS to encrypt the connection.

```text
http://example.com   -> port 80
https://example.com  -> port 443
```

## 8. What command is used to create an app in Django?

Use the `startapp` command:

```bash
python manage.py startapp app_name
```

Example:

```bash
python manage.py startapp students
```

Django creates an app folder containing files such as:

```text
students/
    migrations/
    __init__.py
    admin.py
    apps.py
    models.py
    tests.py
    views.py
```

Add the app to `INSTALLED_APPS` in the project's `settings.py`:

```python
INSTALLED_APPS = [
    # Other apps...
    "students",
]
```

## 9. How do we reference static files in HTML templates in Django?

Use Django's `{% static %}` template tag. First load it with `{% load static %}`.

```django
{% load static %}

<link rel="stylesheet" href="{% static 'css/style.css' %}">
<script src="{% static 'js/script.js' %}"></script>
<img src="{% static 'images/logo.png' %}" alt="Logo">
```

Example app-level folder structure:

```text
students/
    static/
        students/
            css/style.css
            images/logo.png
```

References for this structure:

```django
{% static 'students/css/style.css' %}
{% static 'students/images/logo.png' %}
```

In production, static files are commonly collected using:

```bash
python manage.py collectstatic
```

## 10. Which template file does Django display when a requested URL is not found?

When a URL does not match any configured URL pattern, Django returns a `404 Not Found` response.

Django can display a custom `404.html` template when `DEBUG = False` and the template is available.

```text
templates/
    404.html
```

Example:

```html
<h1>Page not found</h1>
<p>The page you are looking for does not exist.</p>
```

When `DEBUG = True`, Django normally displays its technical 404 debug page instead.

## 11. Which methods can we use to retrieve unique records in Django?

Use the QuerySet `distinct()` method to remove duplicate rows from query results.

Example model:

```python
class Student(models.Model):
    name = models.CharField(max_length=100)
    city = models.CharField(max_length=100)
```

Get each city only once:

```python
cities = Student.objects.values("city").distinct()
```

You can also use it on a normal QuerySet:

```python
students = Student.objects.distinct()
```

`distinct()` removes duplicate rows from the SQL result. To get unique values from one field, `values("field").distinct()` is commonly used.

**Note:** `distinct("field")` is supported by PostgreSQL, with ordering requirements. It is not supported by every database backend.

## 12. What is the purpose of `request.method` in Django?

`request.method` tells us which HTTP method the client used for the request.

Common methods:

- `GET` – Retrieve data.
- `POST` – Submit data or create a resource.
- `PUT` – Replace a resource.
- `PATCH` – Partially update a resource.
- `DELETE` – Delete a resource.

Example:

```python
from django.http import HttpResponse

def student_view(request):
    if request.method == "GET":
        return HttpResponse("Getting student details")

    elif request.method == "POST":
        return HttpResponse("Creating student")

    return HttpResponse("Method not allowed", status=405)
```

We use `request.method` to handle different types of requests in a view.

## 13. What is the purpose of the `tests.py` file in Django?

`tests.py` is used to write automated tests for a Django app. Tests help check whether the application works as expected and catch bugs when code changes.

Example:

```python
from django.test import TestCase
from django.urls import reverse

class HomePageTests(TestCase):
    def test_home_page_returns_200(self):
        response = self.client.get(reverse("home"))
        self.assertEqual(response.status_code, 200)
```

Run tests using:

```bash
python manage.py test
```

We can test models, views, URLs, forms and other application behaviour. Tests can also be organized into multiple files or a `tests/` package.

## 14. What is the purpose of the `models.py` file in Django?

`models.py` is used to define the data models of a Django app.

A model is a Python class that usually represents a database table. Its attributes define fields (columns), and Django's ORM lets us work with database records using Python.

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    email = models.EmailField(unique=True)
```

Create and apply database migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Use the model to create and retrieve records:

```python
Student.objects.create(
    name="Kiran",
    age=22,
    email="kiran@example.com"
)

students = Student.objects.all()
```
