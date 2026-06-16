# Feniks Auto — Markerovka Kodlar

## GitHub'ga qo'yish bo'yicha qo'llanma

### 1. Yangi repo yaratish
- github.com ga kiring
- "New repository" → nom: `feniks-auto` → Create

### 2. Fayllarni yuklash
Bu 2 ta faylni repo'ga yuklang:
- `.github/workflows/feniks.yml`
- `feniks_script.py`

### 3. Secrets qo'shish
`Settings → Secrets and variables → Actions → New repository secret`

| Nom | Qiymat |
|-----|--------|
| `FENIKS_LOGIN` | Admin |
| `FENIKS_PAROL` | (parolingiz) |
| `TELEGRAM_TOKEN` | (bot token) |
| `TELEGRAM_CHAT_ID` | 855204630 |

### 4. Ishlatish
- `Actions` → `Feniks Markerovka Olish` → `Run workflow`
- Sana kiriting: `16.06.2026`
- Mashina tanlang: `ISUZU 890`
- `Run workflow` bosing

### 5. Natija
- ZIP fayl `Artifacts` bo'limida paydo bo'ladi
- Telegram'ga xulosa + ZIP yuboriladi
