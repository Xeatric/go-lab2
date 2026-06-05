## ЛАБОРАТОРНАЯ РАБОТА №2

##  Описание проекта

RESTful API для управления каталогом тротуарной плитки с поддержкой полного CRUD, мягкого удаления (Soft Delete) и пагинации.

### Основные возможности

-  Создание, чтение, обновление и удаление записей о плитке
-  Мягкое удаление (записи не удаляются физически из БД)
-  Пагинация для списка записей
-  Валидация входных данных
-  Обработка ошибок с корректными HTTP статусами
-  Документированное API

**Клонируйте репозиторий:**

git clone https://github.com/Xeatric/go-lab2
cd paving-tiles-api

Запустите приложение:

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

 POST `/api/v1/tiles`  Создание новой плитки  201, 400 

 Ответ (201 Created):
```JSON
{
  "id": 1,
  "name": "Тротуарная плитка Классик",
  "material": "Бетон",
  "price": 850.50,
  "dimensions": "250x250x40",
  "in_stock": 200,
  "deleted_at": null
}
```
 PUT  `/api/v1/tiles/:id`  Полное обновление плитки  200, 400, 404 
 PATCH `/api/v1/tiles/:id`  Частичное обновление плитки  200, 400, 404
 Ответ (200 OK):

```json
{
  "id": 1,
  "name": "Тротуарная плитка Классик",
  "material": "Бетон",
  "price": 790.00,
  "dimensions": "250x250x40",
  "in_stock": 180,
  "deleted_at": null
}
```
 DELETE `/api/v1/tiles/:id`  Мягкое удаление плитки  204, 404 

 Ответ: 204 No Content

 GET  `/api/v1/tiles/:id`  Получение плитки по ID  200, 404 

 Попытка получить удалённую плитку (GET)
 
 Ответ (404 Not Found):

```json
{
  "error": "Tile not found"
}
```

 ### Пагинация

Параметры пагинации передаются через query string:
- `page` - номер страницы (default: 1, min: 1)
- `limit` - количество записей на странице (default: 10, min: 1, max: 100)

**Пример**: `GET /api/v1/tiles?page=2&limit=20`
Пример ответа с пагинацией
```json
{
  "data": [
    {
      "id": 1,
      "name": "Брусчатка Старый город",
      "material": "Гранит",
      "price": 1250.00,
      "dimensions": "200x100x50",
      "in_stock": 150,
      "deleted_at": null
    }
  ],
  "pagination": {
    "current_page": 2,
    "limit": 20,
    "total_pages": 5,
    "total_items": 95
  }
}
```
