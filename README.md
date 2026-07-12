# Практическое задание: Безопасный сервис аутентификации

## 🎯 Цель задания

Разработать безопасный REST API сервис с функциями регистрации и аутентификации пользователей на Go.

## 📋 Что нужно реализовать

### Обязательный функционал:
- ✅ **Регистрация пользователя** с хешированием пароля (bcrypt)
- ✅ **Вход в систему** с выдачей JWT токена
- ✅ **Защищенный эндпоинт** для получения профиля (требует JWT)
- ✅ **Защита от SQL-инъекций** (параметризованные запросы)

### API эндпоинты:
| Метод | Путь | Описание | Требует токен |
|-------|------|----------|--------------|
| POST | `/register` | Регистрация пользователя | Нет |
| POST | `/login` | Вход в систему | Нет |
| GET | `/profile` | Получить профиль | **Да** |
| GET | `/health` | Проверка состояния | Нет |

## 🏗️ Структура проекта

```
secure-service/
├── main.go              # Главный файл с запуском сервера
├── handlers.go          # HTTP обработчики
├── models.go            # Структуры данных
├── database.go          # Работа с БД
├── auth.go              # JWT и bcrypt
├── middleware.go        # Проверка токена
├── docker-compose.yml   # PostgreSQL в Docker
├── init.sql             # Схема БД
├── .env                 # Конфигурация (создать из .env.example)
├── go.mod               # Зависимости
└── README.md           # Этот файл
```

## 🚀 Быстрый старт

### 1. Настройка окружения

```bash
# Создайте .env файл из примера
cp .env.example .env

# ВАЖНО: Измените JWT_SECRET в .env на свой ключ (минимум 32 символа)
nano .env
```

### 2. Запуск базы данных

```bash
# Запустите PostgreSQL в Docker
docker-compose up -d

# Проверьте, что БД запустилась
docker-compose ps
```

### 3. Установка зависимостей

```bash
# Скачайте Go модули
go mod download
```

### 4. Что нужно реализовать

Все файлы с пометкой TODO содержат заготовки функций, которые нужно завершить:

#### 📄 `database.go` - Работа с базой данных
- [ ] `CreateUser()` - создание пользователя
- [ ] `GetUserByEmail()` - поиск по email
- [ ] `GetUserByID()` - поиск по ID
- [ ] `UserExistsByEmail()` - проверка существования

#### 🔐 `auth.go` - Аутентификация и безопасность
- [ ] `HashPassword()` - хеширование паролей bcrypt
- [ ] `CheckPassword()` - проверка паролей
- [ ] `GenerateToken()` - создание JWT токенов
- [ ] `ValidateToken()` - проверка JWT токенов

#### 🛡️ `middleware.go` - Защита эндпоинтов
- [ ] `AuthMiddleware()` - проверка токенов

#### 🌐 `handlers.go` - HTTP обработчики
- [ ] `RegisterHandler()` - регистрация
- [ ] `LoginHandler()` - авторизация
- [ ] `ProfileHandler()` - профиль пользователя

## 📝 Пошаговое руководство

### Запустите и протестируйте

```bash
# Запустите сервер
go run *.go

# В другом терминале тестируйте API
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","username":"testuser","password":"SecurePass123!"}'
```

## 🧪 Тестирование API

### 1. Проверка здоровья сервиса
```bash
curl http://localhost:8080/health
```

### 2. Регистрация пользователя
```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "username": "testuser",
    "password": "SecurePass123!"
  }'
```

### 3. Вход в систему
```bash
curl -X POST http://localhost:8080/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123"
  }'
```

### 4. Получение профиля (с токеном)
```bash
# Замените YOUR_JWT_TOKEN на токен из ответа /login
curl http://localhost:8080/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Если что-то не работает:

1. **БД не запускается**
   ```bash
   docker-compose down
   docker-compose up -d
   docker-compose logs postgres
   ```

2. **Ошибки компиляции**
   ```bash
   go mod tidy
   go mod download
   ```

3. **Сервер не запускается**
   - Проверьте .env файл
   - Убедитесь, что JWT_SECRET длиннее 32 символов
   - Проверьте, что PostgreSQL запущен

4.


