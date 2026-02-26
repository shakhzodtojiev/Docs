# Test Coverage - To'liq Qo'llanma

## 📋 Coverage Nima?

**Test Coverage** - bu kodingizning qancha qismi testlar orqali tekshirilganligini ko'rsatuvchi metrika.

**Oddiy qilib aytganda:**
- Sizda 100 qator kod bor
- Testlar 80 qatorni ishga tushirdi
- **Coverage = 80%**

---

## 🎯 Nega Kerak?

### 1. Qaysi Kod Test Qilinmaganligini Ko'rsatadi

**Misol:**
```python
# blog/models.py
def delete_blog(blog_id):
    blog = Blog.objects.get(id=blog_id)
    if blog.is_published:
        blog.is_published = False  # ✅ Test qilingan
        blog.save()
    else:
        blog.delete()  # ❌ Test qilinMAGAN
```

**Coverage report:**
```
blog/models.py
  Line 45: ✅ Covered
  Line 46: ✅ Covered
  Line 47: ✅ Covered
  Line 49: ❌ Not covered  # Bu qator hech qachon ishga tushmagan!
```

### 2. Bug'larni Oldini Oladi

**Scenario:**
```python
# Sizning kodingiz
def calculate_discount(price, user):
    if user.is_premium:
        return price * 0.8  # ✅ Test bor
    elif user.is_student:
        return price * 0.9  # ❌ Test YO'Q
    else:
        return price
```

**Muammo:** `is_student` holati test qilinmagan. Production'da bug bo'lishi mumkin!

**Coverage ko'rsatadi:**
```
calculate_discount: 66% coverage
Missing: Line 5 (student discount)
```

### 3. Kod Sifatini Oshiradi

**Yaxshi coverage = Yaxshi test = Kam bug**

---

## 🔧 Qanday Ishlaydi?

### 1. Coverage.py O'rnatish

```bash
# Docker container ichida
docker compose exec web pip install coverage
```

### 2. Testlarni Coverage Bilan Ishga Tushirish

```bash
# Coverage bilan test
docker compose exec web coverage run --source='.' manage.py test

# Report ko'rish
docker compose exec web coverage report
```

### 3. Natija

```
Name                      Stmts   Miss  Cover
---------------------------------------------
blog/models.py              150     30    80%
blog/views.py               200     50    75%
blog/admin.py               100     40    60%
users/models.py              80     10    87%
---------------------------------------------
TOTAL                       530    130    75%
```

**Tushuntirish:**
- **Stmts** (Statements) - Jami kod qatorlar
- **Miss** (Missing) - Test qilinmagan qatorlar
- **Cover** (Coverage) - Foiz

---

## 📊 Amaliy Misol

### Kod (blog/models.py):

```python
class Blog(models.Model):
    title = models.CharField(max_length=200)
    is_published = models.BooleanField(default=False)
    
    def publish(self):
        """Publish the blog"""
        if not self.is_published:
            self.is_published = True
            self.save()
            return True
        return False
    
    def unpublish(self):
        """Unpublish the blog"""
        if self.is_published:
            self.is_published = False
            self.save()
            return True
        return False
```

### Test (blog/tests/test_models.py):

```python
class BlogModelTest(TestCase):
    def test_publish(self):
        blog = Blog.objects.create(title='Test')
        result = blog.publish()
        self.assertTrue(result)
        self.assertTrue(blog.is_published)
    
    # ❌ unpublish() uchun test YO'Q!
```

### Coverage Report:

```
blog/models.py
  publish(): 100% covered ✅
  unpublish(): 0% covered ❌
  
Overall: 50% coverage
```

**Xulosa:** `unpublish()` test qilinmagan!

---

## 🎨 HTML Report

### Yaratish:

```bash
docker compose exec web coverage html
```

### Natija:

```
htmlcov/
├── index.html           # Umumiy report
├── blog_models_py.html  # blog/models.py detail
└── ...
```

### Ko'rish:

```bash
open htmlcov/index.html
```

**Qulaylik:**
- 🟢 Yashil - Test qilingan qatorlar
- 🔴 Qizil - Test qilinMAGAN qatorlar
- 📊 Grafik ko'rinish

---

## ⚙️ Configuration (.coveragerc)

### Nima?

`.coveragerc` - bu **coverage.py** uchun **configuration fayl**. Coverage qanday ishlashini boshqaradi.

### Loyihada Mavjud

Sizning loyihangizda `.coveragerc` allaqachon sozlangan:

```ini
[run]
source = .
omit = 
    */migrations/*
    */tests/*
    */test_*.py
    */__pycache__/*
    */venv/*
    */env/*
    manage.py
    */node_modules/*
    */static/*
    */media/*

[report]
exclude_lines =
    pragma: no cover
    def __repr__
    def __str__
    raise AssertionError
    raise NotImplementedError
    if __name__ == .__main__.:
    if TYPE_CHECKING:
    @abstractmethod
```

### Tushuntirish

#### `[run]` Section

**`source = .`**
- Hozirgi papkadan boshla
- Barcha Python fayllarni tekshir

**`omit`** - Qaysi fayllarni **ignore** qilish:

| Pattern | Nima | Nega ignore? |
|---------|------|--------------|
| `*/migrations/*` | Django migrations | Auto-generated, test kerak emas |
| `*/tests/*` | Test fayllar | Testlarni test qilmaymiz 😄 |
| `*/test_*.py` | Test fayllar | Yuqoridagi bilan bir xil |
| `*/__pycache__/*` | Python cache | Compiled files |
| `*/venv/*` | Virtual env | Dependencies, bizning kod emas |
| `*/env/*` | Virtual env | Yuqoridagi bilan bir xil |
| `manage.py` | Django manage | Standard file |
| `*/node_modules/*` | Node packages | JavaScript |
| `*/static/*` | Static files | CSS/JS |
| `*/media/*` | Media files | Rasmlar |

#### `[report]` Section

**`exclude_lines`** - Qaysi qatorlarni **exclude** qilish:

| Pattern | Nima | Nega exclude? |
|---------|------|---------------|
| `pragma: no cover` | Maxsus comment | Developer belgilagan |
| `def __repr__` | String representation | Debug uchun |
| `def __str__` | String representation | Debug uchun |
| `raise AssertionError` | Error handling | Test qilish qiyin |
| `raise NotImplementedError` | Abstract methods | Implement qilinmagan |
| `if __name__ == .__main__.:` | Script entry | Direct run |
| `if TYPE_CHECKING:` | Type hints | Faqat type checking |
| `@abstractmethod` | Abstract methods | Child class implement qiladi |

### Amaliy Misol

**Kod:**
```python
# blog/models.py
class Blog(models.Model):
    title = models.CharField(max_length=200)
    
    def __str__(self):  # ← exclude_lines da
        return self.title
    
    def publish(self):  # ← Coverage tekshiradi
        self.is_published = True
        self.save()
    
    def some_debug_method(self):  # pragma: no cover
        # Bu method test qilinmaydi
        print("Debug info")
```

**Coverage Result:**
```
blog/models.py
  Line 5 (__str__): Excluded ✅
  Line 8-10 (publish): Covered ✅
  Line 12-14 (debug): Excluded ✅
  
Coverage: 100% (excluding __str__ and pragma)
```

### Nima Uchun Kerak?

**1. Aniq Natijalar**
```
Without .coveragerc:
Total: 60% (migrations included)

With .coveragerc:
Total: 85% (migrations excluded)
```

**2. Faqat Muhim Kod**
```
Test qilish kerak:
✅ Business logic
✅ Views
✅ Models
✅ API endpoints

Test qilish kerak EMAS:
❌ Migrations
❌ __str__ methods
❌ Static files
```

**3. Toza Report**
```
With .coveragerc:
blog/models.py: 90%
blog/views.py: 85%
(migrations hidden)
```

### Qanday Ishlatish?

Coverage avtomatik `.coveragerc` ni o'qiydi:

```bash
# Coverage run
docker compose exec web coverage run manage.py test

# Report (migrations ignored)
docker compose exec web coverage report
```

### O'zgartirish

Agar qo'shimcha ignore kerak bo'lsa:

```ini
[run]
omit = 
    */migrations/*
    */tests/*
    config/wsgi.py      # ← Yangi
    config/asgi.py      # ← Yangi
```

---

## 📈 Coverage Goals

### Industry Standards:

| Coverage | Holat | Tavsiya |
|----------|-------|---------|
| **90%+** | 🟢 Excellent | Production-ready |
| **80-89%** | 🟡 Good | Acceptable |
| **70-79%** | 🟠 Fair | Improve needed |
| **<70%** | 🔴 Poor | Critical |

### YANGI ZAMON Loyihasi:

**Target:**
- Overall: **80%+**
- Models: **90%+**
- Views: **75%+**
- API: **85%+**

---

## 🚀 Amaliy Workflow

### 1. Test Yozish

```python
# blog/tests/test_models.py
class BlogModelTest(TestCase):
    def test_blog_creation(self):
        blog = Blog.objects.create(title='Test')
        self.assertEqual(blog.title, 'Test')
    
    def test_publish(self):
        blog = Blog.objects.create(title='Test')
        blog.publish()
        self.assertTrue(blog.is_published)
    
    def test_unpublish(self):
        blog = Blog.objects.create(title='Test', is_published=True)
        blog.unpublish()
        self.assertFalse(blog.is_published)
```

### 2. Coverage Tekshirish

```bash
# Run tests with coverage
docker compose exec web coverage run manage.py test blog

# View report
docker compose exec web coverage report

# Generate HTML
docker compose exec web coverage html
```

### 3. Missing Lines Topish

```bash
docker compose exec web coverage report --show-missing
```

**Natija:**
```
Name              Stmts   Miss  Cover   Missing
-----------------------------------------------
blog/models.py       50      5    90%   45-49
```

**Tushuntirish:** 45-49 qatorlar test qilinmagan

### 4. Test Qo'shish

```python
# 45-49 qatorlar uchun test yozish
def test_edge_case(self):
    # Test for lines 45-49
    ...
```

### 5. Qayta Tekshirish

```bash
docker compose exec web coverage run manage.py test blog
docker compose exec web coverage report
```

**Natija:**
```
blog/models.py: 100% coverage ✅
```

---

## 💡 Best Practices

### ✅ Qiling:

1. **Har bir funksiya uchun test yozing**
   ```python
   def my_function():
       # Code
   
   # Test
   def test_my_function():
       # Test code
   ```

2. **Edge cases test qiling**
   ```python
   def test_empty_input():
       result = process([])
       self.assertEqual(result, [])
   
   def test_large_input():
       result = process([1]*1000)
       self.assertIsNotNone(result)
   ```

3. **Coverage'ni CI/CD ga qo'shing**
   ```yaml
   # .github/workflows/test.yml
   - name: Run tests with coverage
     run: coverage run manage.py test
   
   - name: Check coverage
     run: coverage report --fail-under=80
   ```

### ❌ Qilmang:

1. **100% coverage maqsad qilmang**
   - Ba'zi kodlar test qilish kerak emas (settings, migrations)
   - 80-90% yetarli

2. **Faqat coverage uchun test yozmang**
   - Test meaningful bo'lishi kerak
   - Coverage - metric, maqsad emas

3. **Coverage'ni ignore qilmang**
   - Har commit'da tekshiring
   - Pasaysa, tuzating

---

## 🔍 Real Example

### Hozirgi Holat (YANGI ZAMON):

```bash
docker compose exec web coverage run manage.py test
docker compose exec web coverage report
```

**Natija:**
```
Name                           Stmts   Miss  Cover
--------------------------------------------------
blog/models.py                   150     30    80%
blog/views.py                    200     50    75%
blog/tests/test_models.py        100      0   100%
users/models.py                   80     10    87%
api/v1/views/doctor.py           120     40    67%
--------------------------------------------------
TOTAL                            650    130    80%
```

**Tahlil:**
- ✅ Overall: 80% (target achieved)
- ✅ blog/models.py: 80% (good)
- ⚠️ api/v1/views/doctor.py: 67% (needs improvement)

**Action:**
```bash
# Missing lines topish
docker compose exec web coverage report --show-missing

# api/v1/views/doctor.py uchun test yozish
# ...
```

---

## 🎯 Coverage vs Quality

### Coverage ≠ Quality

**Yomon test (100% coverage):**
```python
def test_publish(self):
    blog = Blog.objects.create(title='Test')
    blog.publish()
    # ❌ Assert yo'q! Faqat ishga tushirish
```

**Yaxshi test (100% coverage):**
```python
def test_publish(self):
    blog = Blog.objects.create(title='Test')
    self.assertFalse(blog.is_published)  # Before
    
    result = blog.publish()
    
    self.assertTrue(result)  # Return value
    self.assertTrue(blog.is_published)  # After
    blog.refresh_from_db()
    self.assertTrue(blog.is_published)  # Database
```

---

## 📝 Commands Cheat Sheet

```bash
# Install
pip install coverage

# Run tests with coverage
coverage run --source='.' manage.py test

# View report (terminal)
coverage report

# View report (detailed)
coverage report --show-missing

# Generate HTML report
coverage html

# Open HTML report
open htmlcov/index.html

# Check minimum coverage
coverage report --fail-under=80

# Erase previous data
coverage erase
```

---

## 🎯 Xulosa

**Coverage nima?**
- Kod qancha test qilinganligini ko'rsatadi

**Nega kerak?**
- ✅ Test qilinmagan kodlarni topish
- ✅ Bug'larni oldini olish
- ✅ Kod sifatini oshirish
- ✅ Confidence beradi

**Qanday ishlatish?**
1. `coverage run manage.py test`
2. `coverage report`
3. Missing lines topish
4. Test yozish
5. Qayta tekshirish

**Target:**
- Overall: 80%+
- Critical code: 90%+

**Esda tuting:**
- Coverage - tool, maqsad emas
- Quality > Coverage
- 80-90% yetarli

---

**Keyingi qadam:** Loyihangizda coverage sozlash va 80% ga erishish! 🚀
