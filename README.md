# Telegram Bot with Proactive Messaging (n8n)

Telegram-бот с проактивными рассылками на платформе n8n + PostgreSQL

## Возможности
- Регистрация пользователей
- Массовые рассылки (72K сообщений/час)
- AI-ответы через Claude Sonnet 4
- Сегментация аудитории
- Error handling и мониторинг
- Ежедневная статистика

## Архитектура
- **Platform**: n8n
- **Database**: PostgreSQL
- **APIs**: Telegram Bot API, Anthropic Claude API
- **Workflows**: 4 основных процесса

## Установка

### 1. Настройка БД
```bash
psql -U your_user -d your_db -f database/schema.sql
psql -U your_user -d your_db -f database/indexes.sql
