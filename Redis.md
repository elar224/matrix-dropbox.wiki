---
title: Redis
---
### Ключи состояния (FSM)

| Ключ | Тип | TTL | Назначение |
|------|-----|-----|------------|
| `pending:queue:{room}:{user}` | LIST | 1 час | Очередь файлов пользователя |
| `pending:file:{event_id}` | STRING (JSON) | 1 час | Метаданные файла |
| `pending:admin_state:{room}:{user}` | STRING (JSON) | 1 час | Состояние админа |

### Ключи привязок

| Ключ | Тип | Назначение |
|------|-----|------------|
| `drop:rooms` | HASH | user_id → room_id |
| `drop:owners` | HASH | room_id → user_id |
| `drop:lock:{user_id}` | STRING | Блокировка создания комнаты (NX EX 30) |

### Ключи кэша

| Ключ | Тип | TTL | Назначение |
|------|-----|-----|------------|
| `bot:folders` | STRING (JSON) | 30 дней | Кэш списка папок |

### Атомарная привязка (Lua-скрипт)

Для предотвращения гонок при привязке комнат используется Lua-скрипт:

```
local existing_room = redis.call('HGET', KEYS[1], ARGV[1]) if existing_room then return existing_room end local existing_owner = redis.call('HGET', KEYS[2], ARGV[2]) if existing_owner and existing_owner ~= ARGV[1] then return false end redis.call('HSET', KEYS[1], ARGV[1], ARGV[2]) redis.call('HSET', KEYS[2], ARGV[2], ARGV[1]) return ARGV[2]
```

Скрипт атомарно:

1. Проверяет, не привязан ли уже пользователь к комнате.
2. Проверяет, не принадлежит ли комната другому пользователю.
3. Создаёт двустороннюю привязку.

---