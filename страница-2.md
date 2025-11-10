 API Endpoints
GET /recommendation/{user_id} - получение рекомендаций

GET/POST/DELETE /rule - управление динамическими правилами

GET /management/rule/stats - статистика срабатываний

POST /management/clear-caches - сброс кешей

GET /management/info - информация о сервисе

## Обзор системы
Система предоставляет персонализированные рекомендации банковских продуктов на основе анализа транзакционной истории пользователей.

## Диаграмма компонентов
[Внешние системы] → [API Gateway] → [Bank Recommendation Service] → [Базы данных]
↑ ↑ ↑ ↑
Telegram REST Clients Business Logic H2 + PostgreSQL
Bot ↑
[Cache Layer]