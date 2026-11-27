# VANTA MARKET — Современный маркетплейс для Узбекистана (UZS)

Полнофункциональный Full-Stack маркетплейс на базе **Next.js (App Router, JavaScript, Tailwind CSS, Framer Motion)** и **NestJS (TypeScript, Prisma ORM, PostgreSQL, Swagger, JWT + HttpOnly Cookies + RBAC)**.

---

## Основные возможности

- **Локализация Узбекистана и валюта UZS (`so'm`)**:
  - Все цены отображаются в узбекских сумах (`25 000 so'm`, `1 250 000 so'm`).
  - Конвертация цен внешнего каталога DummyJSON из USD в UZS через `CurrencyService` (по умолчанию API Центрального банка Узбекистана `https://cbu.uz/ru/arkhiv-kursov-valyut/json/USD/`) с кэшированием в PostgreSQL и резервным курсом администратора.
  - Денежные расчёты комиссии и заказов выполняются на сервере в целых единицах UZS (`BigInt`).
  - Поддержка телефонных номеров `+998XXXXXXXXX`, областей/районов Узбекистана и часового пояса `Asia/Tashkent`.
- **Интеграция DummyJSON + Пользовательские объявления**:
  - Импорт и кэширование каталога DummyJSON в PostgreSQL с корректным fallback при недоступности внешнего API.
  - Разделение внешнего демо-каталога (`DUMMYJSON`) и пользовательских объявлений (`USER`).
  - Загрузка изображений на сервер, модерация каждого нового объявления администратором.
- **Роли, безопасность и главный администратор**:
  - Три состояния: Гость, Пользователь (`USER`), Администратор (`ADMIN`).
  - Хранение паролей в виде `bcryptjs` хешей, авторизация через защищённые `HttpOnly` cookies + серверная таблица `Session` в PostgreSQL.
  - Зарезервированный логин `Temur` (без учёта регистра: `temur`, `TEMUR`, `Temur` запрещены при регистрации).
  - При блокировке пользователя сессия мгновенно отзывается в базе данных.
- **Профессиональная админ-панель (`/admin`)**:
  - Главная панель с реальными метриками PostgreSQL и графиками (Сегодня / 7 / 30 / 90 дней / Всё время).
  - Финансы (GMV, комиссия платформы, возвраты, разделение `DEMO` и `LIVE`, настройка процента комиссии и курса).
  - Пользователи (поиск, детальный профиль, обратимая блокировка с причиной и сроком).
  - Модерация товаров и синхронизация DummyJSON.
  - Управление заказами и журнал аудита действий (`AuditLog`).
- **Светлая и тёмная тема**: тёмная тема по умолчанию (`#080A09` + акцент `#B5FF45`) и полноценная светлая тема.

---

## Структура проекта

```text
vanta-market/
  backend/
    prisma/
      schema.prisma
      seed.ts
    scripts/
      start-embedded-pg.js
    src/
      admin/ analytics/ audit/ auth/ common/ currency/
      dummyjson/ listings/ moderation/ orders/ payments/
      prisma/ products/ users/
  frontend/
    app/
    components/
    hooks/
    services/
    styles/
  docker-compose.yml
  .env.example
  README.md
```

---

## Инструкция по запуску

### 1. Установка зависимостей

```bash
cd vanta-market/backend && npm install
cd ../frontend && npm install
```

### 2. Настройка `.env`

Скопируйте `.env.example` в `backend/.env` и при необходимости скорректируйте параметры:

```bash
cp .env.example backend/.env
```

Для фронтенда создайте `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL="http://localhost:4000/api"
NEXT_PUBLIC_SITE_URL="http://localhost:3000"
```

### 3. Запуск PostgreSQL

**Вариант A — через Docker Compose (порт 5432):**

```bash
docker compose up -d
```
*(В `backend/.env` укажите `DATABASE_URL="postgresql://vanta:vanta_secret@localhost:5432/vanta_market?schema=public"`)*

**Вариант B — встроенный локальный PostgreSQL без Docker (порт 5433):**

```bash
cd vanta-market/backend
npm run db:local
```

### 4. Миграции (создание таблиц) и Seed администратора

```bash
cd vanta-market/backend
npx prisma generate
npx prisma db push
npm run prisma:seed
```

> **Учетные данные локального демонстрационного администратора:**
> - **Логин:** `Temur`
> - **Пароль:** `1111`
> *(Задаются через `BOOTSTRAP_ADMIN_USERNAME` и `BOOTSTRAP_ADMIN_PASSWORD` в `.env`. Перед публичным развёртыванием обязательно замените пароль на сложный).*

### 5. Запуск Backend (NestJS)

```bash
cd vanta-market/backend
npm run start:dev
```

- REST API: `http://localhost:4000/api`
- Swagger-документация: `http://localhost:4000/api/docs`

### 6. Запуск Frontend (Next.js)

```bash
cd vanta-market/frontend
npm run dev
```

- Сайт: `http://localhost:3000`
- Админ-панель: `http://localhost:3000/admin` (доступна только после входа как `Temur` или другой аккаунт с ролью `ADMIN`)

### 7. Проверка и тесты

```bash
cd vanta-market/backend
npm test
npm run build
```

```bash
cd vanta-market/frontend
npm run build
```
# Vanta
