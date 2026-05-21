##  Описание проекта

RESTful API для управления каталогом тротуарной плитки с поддержкой полного CRUD, мягкого удаления (Soft Delete) и пагинации. Разработано в рамках лабораторной работы №2 по дисциплине "Веб-программирование".

### Основные возможности

-  Создание, чтение, обновление и удаление записей о плитке
-  Мягкое удаление (записи не удаляются физически из БД)
-  Пагинация для списка записей
-  Валидация входных данных
-  Обработка ошибок с корректными HTTP статусами
-  Документированное API

**Клонируйте репозиторий:**
```bash
git clone https://github.com/Xeatric/paving-tiles-api.git
cd paving-tiles-api

Запустите приложение:

bash
docker-compose up --build

Приложение будет доступно по адресу: http://localhost:4200
## Пример файла переменных окружения (`.env.example`).
Файл .env.example
env
# Подключение к базе данных
DB_HOST=postgres          # Хост PostgreSQL (postgres для Docker)
DB_PORT=5432              # Порт PostgreSQL
DB_USER=student           # Пользователь БД
DB_PASSWORD=student_secure_password  # Пароль
DB_NAME=paving_tiles_db   # Имя базы данных
PORT=4200                 # Порт HTTP сервера

## API Endpoints
 GET  `/api/v1/tiles`  Получение списка плитки (с пагинацией)  200, 400 
 GET  `/api/v1/tiles/:id`  Получение плитки по ID  200, 404 
 POST `/api/v1/tiles`  Создание новой плитки  201, 400 
 PUT  `/api/v1/tiles/:id`  Полное обновление плитки  200, 400, 404 
 PATCH `/api/v1/tiles/:id`  Частичное обновление плитки  200, 400, 404 
 DELETE `/api/v1/tiles/:id`  Мягкое удаление плитки  204, 404 

 ### Пагинация

Параметры пагинации передаются через query string:
- `page` - номер страницы (default: 1, min: 1)
- `limit` - количество записей на странице (default: 10, min: 1, max: 100)

**Пример**: `GET /api/v1/tiles?page=2&limit=20`
