http://localhost:8080/
 Получение рекомендаций

### GET /recommendation/{user_id}

Получить рекомендации продуктов для пользователя.

**Параметры:**
- `user_id` (path) - UUID пользователя

**Response: 200 OK**
```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "name": "Invest 500",
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "text": "Описание продукта..."
    }
  ]
}
Управление динамическими правилами
POST /rule
Создать новое динамическое правило.

Request:{
  "product_name": "Простой кредит",
  "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
  "product_text": "Текст рекомендации...",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["CREDIT"],
      "negate": true
    }
  ]
}
POST /management/clear-caches
Сбросить все кеши приложения.

Response: 200 OK
"All caches cleared successfully"
GET /management/info
Получить информацию о сервисе.

Response: 200 OK
{
  "name": "bank-recommendation-service",
  "version": "1.0.0"
}
Типы запросов в правилах
USER_OF
Проверяет использование продукта типа X.
{
  "query": "USER_OF",
  "arguments": ["DEBIT"],
  "negate": false
}
ACTIVE_USER_OF
{
  "query": "ACTIVE_USER_OF", 
  "arguments": ["DEBIT"],
  "negate": false
}
TRANSACTION_SUM_COMPARE
Сравнивает сумму транзакций с константой.
{
  "query": "TRANSACTION_SUM_COMPARE",
  "arguments": ["DEBIT", "DEPOSIT", ">", "100000"],
  "negate": false
}
TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW
Сравнивает суммы пополнений и трат.
{
  "query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
  "arguments": ["DEBIT", ">"],
  "negate": false
}
Проверяет активное использование продукта (≥5 транзакций).