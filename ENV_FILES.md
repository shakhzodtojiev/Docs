# Environment Files Configuration

## 📁 Current Structure

```
yangizamon.uz/
├── .env                    # ✅ Your active development config (gitignored)
├── .env.dev.example        # ✅ Development template (in git)
└── .env.prod.example       # ✅ Production template (in git)
```

## 🎯 File Purposes

### `.env` - Active Development Config
- **Status:** ❌ Not in Git (gitignored)
- **Contains:** Your real passwords and API keys
- **Used by:** `docker-compose.dev.yml`
- **Example:**
  ```bash
  DEBUG=True
  SECRET_KEY=my_real_secret_key_123
  DB_PASSWORD=my_dev_password
  ```

### `.env.dev.example` - Development Template
- **Status:** ✅ In Git
- **Contains:** Placeholder values
- **Purpose:** Template for new developers
- **Usage:**
  ```bash
  cp .env.dev.example .env
  # Then edit .env with your values
  ```

### `.env.prod.example` - Production Template
- **Status:** ✅ In Git
- **Contains:** Placeholder values with production settings
- **Purpose:** Template for production deployment
- **Usage:**
  ```bash
  # On production server:
  cp .env.prod.example .env.prod
  # Then edit .env.prod with real production values
  ```

## 🔒 Security

### ✅ Committed to Git:
- `.env.dev.example`
- `.env.prod.example`

### ❌ Never Committed:
- `.env`
- `.env.prod`
- Any other `.env.*` files

## 📝 .gitignore Rules

```gitignore
# Ignore all .env files
.env
.env.prod
.env.*

# Except example templates
!.env.dev.example
!.env.prod.example
```

## 🚀 Quick Start

### For New Developers:
```bash
# 1. Clone repo
git clone https://github.com/your-org/yangizamon.uz.git

# 2. Create local config from template
cp .env.dev.example .env

# 3. Edit with your values
nano .env

# 4. Start development
docker compose -f docker-compose.dev.yml up
```

### For Production Deployment:
```bash
# 1. On server
cp .env.prod.example .env.prod

# 2. Edit with production values
nano .env.prod

# 3. Deploy
docker compose -f docker-compose.prod.yml up -d
```

## ✨ Benefits

1. **Simple:** Only 3 files, clear purpose
2. **Standard:** Follows common conventions
3. **Secure:** Real credentials never in git
4. **Easy:** Copy template and edit

---

**Updated:** 2026-02-07
