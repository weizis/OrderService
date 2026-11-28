
# OrderService

Backend-сервис для управления заказами с использованием ASP.NET Core и PostgreSQL.

## Функциональность

- Создание заказов
- Получение списка заказов
- Получение заказа по идентификатору
- Обновление информации о заказах
- Удаление заказов
- Валидация входных данных
- Управление схемой базы данных через миграции
- Документирование API

## Технологии

- C#
- .NET 9
- ASP.NET Core Web API
- Entity Framework Core
- PostgreSQL
- Swagger / OpenAPI

## API

| Метод | Endpoint | Описание |
|---|---|---|
| GET | /api/Orders | Получение всех заказов |
| GET | /api/Orders/{id} | Получение заказа |
| POST | /api/Orders | Создание заказа |
| PUT | /api/Orders/{id} | Обновление заказа |
| DELETE | /api/Orders/{id} | Удаление заказа |

## Пример запроса

```json
{
  "customerName": "Ivan Ivanov",
  "productName": "Laptop",
  "quantity": 2,
  "price": 75000,
  "status": "New"
}
```

## Запуск

Необходимы .NET 9 SDK и PostgreSQL.

```bash
git clone https://github.com/weizis/OrderService.git
cd OrderService
dotnet restore
```

Настроить строку подключения DefaultConnection в appsettings.json.

Применить миграции и запустить приложение:

```bash
dotnet ef database update
dotnet run
```

Для выполнения миграций необходим инструмент dotnet-ef.

## Цель проекта

Практическая реализация REST API, CRUD-операций и взаимодействия backend-приложения с реляционной базой данных.
