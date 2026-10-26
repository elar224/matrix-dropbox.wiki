---
title: personal_rooms.json
---
```
Файл создаётся и обновляется ботом автоматически. Хранит соответствие между пользователями и их персональными комнатами.
{
  "@user1:mtrx.domain.local": "!Aaaaaaaaaaaaaaaaaaa:mtrx.domain.local",
  "@user1:mtrx.domain.local": "!Bbbbbbbbbbbbbbbbbbb:mtrx.domain.local"
}
Правила:

    Не редактируйте этот файл вручную — он управляется ботом.
    Используется для восстановления привязок после перезапуска Redis.
    Основной источник — Redis (ключи drop:rooms и drop:owners).
```