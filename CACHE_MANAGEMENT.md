# Cache Management Guide

## 🔴 Muammolar va Yechimlar

### Muammo: Development'da o'zgarishlar ko'rinmaydi

**Sabab:** View caching enabled bo'lganda, sahifalar 5-10 daqiqa cache'da saqlanadi.

**Yechim 1: Development'da caching'ni o'chirish** ✅ (Eng yaxshi)

```python
# config/settings/dev.py
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.dummy.DummyCache',
    }
}
```

Bu development'da cache ishlamaydi, lekin production'da ishlaydi.

---

### Yechim 2: Cache'ni qo'lda tozalash

#### Django shell orqali:
```bash
docker compose -f docker-compose.dev.yml exec web python manage.py shell
```

```python
from django.core.cache import cache
cache.clear()  # Barcha cache'ni tozalash
```

#### Redis CLI orqali:
```bash
# Barcha cache'ni tozalash
docker compose -f docker-compose.prod.yml exec redis redis-cli FLUSHDB

# Muayyan key'ni tozalash
docker compose -f docker-compose.prod.yml exec redis redis-cli DEL "yangizamon:1:views.decorators.cache.cache_page..."
```

---

### Yechim 3: DEBUG mode'da caching'ni o'chirish

```python
# base/views.py
from django.conf import settings

# Only cache in production
if not settings.DEBUG:
    @method_decorator(cache_page(60 * 5), name='dispatch')
    class HomePageView(TemplateView):
        ...
else:
    class HomePageView(TemplateView):
        ...
```

Yoki qisqaroq:

```python
from django.views.decorators.cache import cache_page
from django.conf import settings

# Cache only in production
cache_timeout = 0 if settings.DEBUG else 60 * 5

@method_decorator(cache_page(cache_timeout), name='dispatch')
class HomePageView(TemplateView):
    ...
```

---

### Yechim 4: Management command yaratish

```python
# base/management/commands/clear_cache.py
from django.core.management.base import BaseCommand
from django.core.cache import cache

class Command(BaseCommand):
    help = 'Clear all cache'

    def handle(self, *args, **options):
        cache.clear()
        self.stdout.write(self.style.SUCCESS('Cache cleared successfully!'))
```

**Ishlatish:**
```bash
docker compose exec web python manage.py clear_cache
```

---

## 🎯 Best Practices

### 1. Development vs Production

```python
# config/settings/dev.py
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.dummy.DummyCache',  # No caching
    }
}

# config/settings/prod.py
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',  # Real caching
        'LOCATION': 'redis://redis:6379/1',
        ...
    }
}
```

### 2. Cache Invalidation (Ma'lumot o'zgarganda cache'ni tozalash)

```python
# doctor/models.py
from django.core.cache import cache
from django.db.models.signals import post_save, post_delete
from django.dispatch import receiver

@receiver([post_save, post_delete], sender=Doctor)
def invalidate_doctor_cache(sender, **kwargs):
    """Clear cache when doctor data changes"""
    cache.delete_pattern('*doctor*')  # Requires django-redis
    # Or clear specific keys
    cache.delete('views.decorators.cache.cache_page.doctor_list')
```

### 3. Conditional Caching

```python
# Only cache for anonymous users
from django.utils.decorators import method_decorator
from django.views.decorators.cache import cache_page
from django.views.decorators.vary import vary_on_cookie

@method_decorator(vary_on_cookie, name='dispatch')
@method_decorator(cache_page(60 * 5), name='dispatch')
class HomePageView(TemplateView):
    ...
```

### 4. Template Fragment Caching (Faqat qismlarni cache qilish)

```django
{% load cache %}

<!-- Cache only the doctor list, not the whole page -->
{% cache 600 doctor_list %}
  {% for doctor in doctors %}
    ...
  {% endfor %}
{% endcache %}

<!-- This part is NOT cached, always fresh -->
<div class="user-info">
  Welcome, {{ user.username }}
</div>
```

---

## 🛠️ Debugging Tools

### 1. Cache Debug Middleware

```python
# config/middleware.py
class CacheDebugMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        
        # Add cache status to response headers
        if hasattr(response, 'from_cache'):
            response['X-Cache-Status'] = 'HIT'
        else:
            response['X-Cache-Status'] = 'MISS'
        
        return response
```

### 2. Cache Stats

```python
# View cache statistics
from django.core.cache import cache
from django_redis import get_redis_connection

conn = get_redis_connection("default")
info = conn.info()
print(f"Used memory: {info['used_memory_human']}")
print(f"Keys: {conn.dbsize()}")
```

---

## ⚠️ Ogohlantirishlar

1. **Admin panel o'zgarishlari** - Admin'da ma'lumot o'zgartirsangiz, cache invalidation kerak
2. **User-specific content** - Har bir user uchun turli content bo'lsa, `vary_on_cookie` ishlatish kerak
3. **Real-time data** - Real-time bo'lishi kerak bo'lgan ma'lumotlarni cache qilmang
4. **File uploads** - Media fayllar o'zgarganda cache tozalash kerak

---

## 📝 Tavsiyalar

✅ **Development:** Caching'ni o'chiring (DummyCache)
✅ **Production:** Redis caching ishlatish
✅ **Cache timeout:** 5-10 daqiqa optimal
✅ **Invalidation:** Ma'lumot o'zgarganda cache tozalash
✅ **Monitoring:** Cache hit rate kuzatish
❌ **User-specific content:** Umuman cache qilmang yoki vary_on_cookie ishlatish
