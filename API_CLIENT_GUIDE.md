# API Client Integration Guide

## 🔑 Authentication System

Sizning API'ingiz **JWT (JSON Web Token)** authentication ishlatadi. API key'lar emas, balki **user account** orqali ishlaydi.

---

## 📋 Client'larga API Berish Jarayoni

### Variant 1: Public API (Hozirgi Holat) ✅

**Hozir sizda:**
- Har kim register qilib, token olishi mumkin
- CORS faqat `yangizamon.uz` domainiga ruxsat beradi
- Rate limiting: 50 req/hour (anonim), 500 req/hour (auth)

**Client'lar uchun:**
```
1. Register endpoint'dan account yaratish
2. Login qilib access token olish
3. Token bilan API ishlatish
```

---

### Variant 2: Controlled Access (Tavsiya) 🔒

Agar client'larga maxsus ruxsat bermoqchi bo'lsangiz:

#### Option A: Admin orqali account yaratish
```python
# Django admin'da user yaratish
# Har bir client uchun alohida account
```

#### Option B: API Key System (Qo'shimcha)
Kelajakda API key tizimini qo'shish mumkin.

---

## 🚀 Client Integration Steps

### Step 1: CORS Configuration

Client domain'ini qo'shish kerak:

```python
# config/settings/prod.py
CORS_ALLOWED_ORIGINS = [
    'https://yangizamon.uz',
    'https://www.yangizamon.uz',
    'https://client-domain.com',  # Client domain
    'https://mobile-app.com',      # Mobile app domain
]
```

**Server'da `.env` faylida:**
```bash
CORS_ALLOWED_ORIGINS=https://yangizamon.uz,https://client-domain.com
```

---

### Step 2: Client Account Yaratish

#### Admin Panel orqali:
```
1. https://yangizamon.uz/admin/ ga kiring
2. Users → Add User
3. Username: client_company_name
4. Password: secure_password_here
5. Save
```

#### Yoki command line orqali:
```bash
docker compose -f docker-compose.prod.yml exec web python manage.py createsuperuser
```

---

### Step 3: Client'ga Ma'lumot Berish

Client'ga quyidagilarni bering:

```
API Base URL: https://yangizamon.uz/api/v1/

Credentials:
- Username: client_username
- Password: client_password

Documentation: https://yangizamon.uz/api/v1/docs/
```

---

## 💻 Client Integration Examples

### Web App (JavaScript/React)

```javascript
// 1. Login va token olish
const login = async () => {
  const response = await fetch('https://yangizamon.uz/api/v1/auth/login/', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      username: 'client_username',
      password: 'client_password'
    })
  });
  
  const data = await response.json();
  
  // Token'ni saqlash
  localStorage.setItem('access_token', data.tokens.access);
  localStorage.setItem('refresh_token', data.tokens.refresh);
};

// 2. API request qilish
const getDoctors = async () => {
  const token = localStorage.getItem('access_token');
  
  const response = await fetch('https://yangizamon.uz/api/v1/doctors/', {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  });
  
  return await response.json();
};

// 3. Token refresh
const refreshToken = async () => {
  const refresh = localStorage.getItem('refresh_token');
  
  const response = await fetch('https://yangizamon.uz/api/v1/auth/token/refresh/', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ refresh })
  });
  
  const data = await response.json();
  localStorage.setItem('access_token', data.access);
};
```

---

### Mobile App (React Native)

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

// API Client class
class YangizamonAPI {
  constructor() {
    this.baseURL = 'https://yangizamon.uz/api/v1';
  }
  
  async login(username, password) {
    const response = await fetch(`${this.baseURL}/auth/login/`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password })
    });
    
    const data = await response.json();
    await AsyncStorage.setItem('access_token', data.tokens.access);
    await AsyncStorage.setItem('refresh_token', data.tokens.refresh);
    
    return data;
  }
  
  async getDoctors() {
    const token = await AsyncStorage.getItem('access_token');
    
    const response = await fetch(`${this.baseURL}/doctors/`, {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    
    return await response.json();
  }
  
  async bookAppointment(doctorId, date, timeSlot) {
    const token = await AsyncStorage.getItem('access_token');
    
    const response = await fetch(`${this.baseURL}/appointments/`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        doctor: doctorId,
        date,
        time_slot: timeSlot,
        patient_name: 'Patient Name',
        phone: '+998901234567'
      })
    });
    
    return await response.json();
  }
}

// Usage
const api = new YangizamonAPI();
await api.login('client_username', 'client_password');
const doctors = await api.getDoctors();
```

---

### Python Client

```python
import requests

class YangizamonClient:
    def __init__(self, username, password):
        self.base_url = 'https://yangizamon.uz/api/v1'
        self.username = username
        self.password = password
        self.access_token = None
        self.refresh_token = None
        
    def login(self):
        response = requests.post(
            f'{self.base_url}/auth/login/',
            json={'username': self.username, 'password': self.password}
        )
        data = response.json()
        self.access_token = data['tokens']['access']
        self.refresh_token = data['tokens']['refresh']
        
    def get_headers(self):
        return {'Authorization': f'Bearer {self.access_token}'}
        
    def get_doctors(self):
        response = requests.get(
            f'{self.base_url}/doctors/',
            headers=self.get_headers()
        )
        return response.json()
        
    def get_services(self):
        response = requests.get(
            f'{self.base_url}/services/',
            headers=self.get_headers()
        )
        return response.json()

# Usage
client = YangizamonClient('client_username', 'client_password')
client.login()
doctors = client.get_doctors()
```

---

## 🔒 Security Best Practices

### 1. Environment Variables
Client'lar credentials'ni environment variable'larda saqlashi kerak:

```bash
# .env
YANGIZAMON_API_URL=https://yangizamon.uz/api/v1
YANGIZAMON_USERNAME=client_username
YANGIZAMON_PASSWORD=client_password
```

### 2. Token Management
- Access token: 60 daqiqa amal qiladi
- Refresh token: 1 kun amal qiladi
- Token expire bo'lganda refresh qilish kerak

### 3. Error Handling
```javascript
const apiCall = async () => {
  try {
    const response = await fetch(url, options);
    
    if (response.status === 401) {
      // Token expired, refresh
      await refreshToken();
      // Retry request
    }
    
    return await response.json();
  } catch (error) {
    console.error('API Error:', error);
  }
};
```

---

## 📊 Rate Limiting

**Hozirgi limitlar:**
- Anonymous: 50 requests/hour
- Authenticated: 500 requests/hour

**Agar client ko'proq kerak bo'lsa:**
```python
# config/settings/prod.py
REST_FRAMEWORK['DEFAULT_THROTTLE_RATES'] = {
    'anon': '100/hour',
    'user': '1000/hour',  # Oshirish
}
```

---

## 📝 Client'ga Berish Kerak Bo'lgan Hujjatlar

### 1. API Documentation
```
Swagger UI: https://yangizamon.uz/api/v1/docs/
ReDoc: https://yangizamon.uz/api/v1/redoc/
OpenAPI Schema: https://yangizamon.uz/api/v1/schema/
```

### 2. Quick Start Guide
```markdown
# Quick Start

1. Login:
POST /api/v1/auth/login/
Body: {"username": "your_username", "password": "your_password"}

2. Get Token:
Response: {"tokens": {"access": "...", "refresh": "..."}}

3. Use Token:
Headers: {"Authorization": "Bearer YOUR_ACCESS_TOKEN"}

4. Make Requests:
GET /api/v1/doctors/
GET /api/v1/services/
POST /api/v1/appointments/
```

### 3. Postman Collection
Swagger'dan export qilish mumkin:
```
1. https://yangizamon.uz/api/v1/schema/ dan OpenAPI schema yuklab oling
2. Postman'ga import qiling
3. Client'ga Postman collection bering
```

---

## 🎯 Recommended Workflow

### Har bir yangi client uchun:

1. **Account yaratish**
   ```bash
   docker compose -f docker-compose.prod.yml exec web python manage.py shell
   >>> from django.contrib.auth.models import User
   >>> User.objects.create_user('client_name', 'email@example.com', 'secure_password')
   ```

2. **CORS qo'shish** (agar kerak bo'lsa)
   ```bash
   # .env faylga domain qo'shish
   CORS_ALLOWED_ORIGINS=https://yangizamon.uz,https://client-domain.com
   ```

3. **Credentials berish**
   - Username
   - Password
   - API documentation link

4. **Monitoring**
   - Client'ning API usage'ini kuzatish
   - Rate limit'ga yetganini tekshirish

---

## ⚠️ Important Notes

### Token Expiry
- Access token: 60 minutes
- Refresh token: 1 day
- Client'lar refresh logic'ni implement qilishi kerak

### HTTPS Only
- Production'da faqat HTTPS
- HTTP requests ishlamaydi

### CORS
- Faqat allowed origins'dan request qabul qilinadi
- Yangi client domain qo'shish kerak

---

## 🚀 Next Steps

Agar API key system kerak bo'lsa (kelajakda):
1. `djangorestframework-api-key` package qo'shish
2. API key model yaratish
3. Custom authentication class
4. Admin panel'da key generation

Hozircha JWT authentication yetarli! 👍
