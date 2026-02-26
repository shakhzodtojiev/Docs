# Testing Guide

## Overview

This guide covers testing practices for the YANGI ZAMON project.

## Test Structure

```
app_name/
└── tests/
    ├── __init__.py
    ├── test_models.py
    ├── test_views.py
    ├── test_api.py
    └── test_forms.py
```

## Running Tests

### All Tests
```bash
docker compose -f docker-compose.dev.yml exec web python manage.py test
```

### Specific App
```bash
docker compose -f docker-compose.dev.yml exec web python manage.py test blog
```

### Specific Test Class
```bash
docker compose -f docker-compose.dev.yml exec web python manage.py test blog.tests.test_models.BlogModelTest
```

### With Coverage
```bash
# Run tests with coverage
docker compose -f docker-compose.dev.yml exec web coverage run --source='.' manage.py test

# Generate report
docker compose -f docker-compose.dev.yml exec web coverage report

# Generate HTML report
docker compose -f docker-compose.dev.yml exec web coverage html
# Open htmlcov/index.html in browser
```

## Writing Tests

### Model Tests
```python
from django.test import TestCase
from myapp.models import MyModel

class MyModelTest(TestCase):
    def setUp(self):
        self.obj = MyModel.objects.create(name='Test')
    
    def test_creation(self):
        self.assertEqual(self.obj.name, 'Test')
```

### View Tests
```python
from django.test import TestCase, Client
from django.urls import reverse

class MyViewTest(TestCase):
    def setUp(self):
        self.client = Client()
    
    def test_view_url_exists(self):
        response = self.client.get('/myurl/')
        self.assertEqual(response.status_code, 200)
    
    def test_view_uses_correct_template(self):
        response = self.client.get(reverse('myview'))
        self.assertTemplateUsed(response, 'mytemplate.html')
```

### API Tests
```python
from rest_framework.test import APITestCase
from rest_framework import status

class MyAPITest(APITestCase):
    def test_create_object(self):
        data = {'name': 'Test'}
        response = self.client.post('/api/v1/objects/', data)
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
```

## Test Coverage Goals

- **Overall**: 80%+
- **Models**: 90%+
- **Views**: 75%+
- **API**: 85%+

## Continuous Integration

Tests run automatically on:
- Every commit to `develop`
- Every pull request
- Before deployment

## Best Practices

1. **Write tests first** (TDD when possible)
2. **Test one thing per test**
3. **Use descriptive test names**
4. **Keep tests independent**
5. **Use fixtures for common data**
6. **Mock external services**
7. **Test edge cases**
8. **Keep tests fast**

## Common Patterns

### Testing Authentication
```python
def test_authenticated_view(self):
    self.client.force_login(self.user)
    response = self.client.get('/protected/')
    self.assertEqual(response.status_code, 200)
```

### Testing Forms
```python
def test_valid_form(self):
    form = MyForm(data={'field': 'value'})
    self.assertTrue(form.is_valid())
```

### Testing Signals
```python
def test_signal_fired(self):
    with self.assertSignalSent(my_signal):
        MyModel.objects.create(name='Test')
```

## Debugging Tests

```bash
# Run with verbose output
docker compose -f docker-compose.dev.yml exec web python manage.py test --verbosity=2

# Run with pdb
docker compose -f docker-compose.dev.yml exec web python manage.py test --pdb

# Keep test database
docker compose -f docker-compose.dev.yml exec web python manage.py test --keepdb
```

## Performance Testing

```bash
# Use django-silk for profiling
# Install: pip install django-silk
# Add to INSTALLED_APPS and middleware
# Access at /silk/
```

---

For more information, see [Django Testing Documentation](https://docs.djangoproject.com/en/stable/topics/testing/).
