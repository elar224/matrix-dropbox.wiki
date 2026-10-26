---
title: drop_users.json
---
```
Whitelist пользователей в форматеФайл содержит список пользователей, которым доступны персональные комнаты. Поддерживаются два формата: TSV (табуляция) и JSON.

**Формат TSV (рекомендуется для ручного редактирования)**
@user1:mtrx.domian.local	smb://serv1.domain.local/user1
@user2:mtrx.domian.local	smb://serv2/common/user2/

Правила: 

Формат строки: user_id\tpath (разделитель — символ табуляции).

**Формат JSON**
{
  "@user1:mtrx.domian.local": {
    "display_name": "Иванов И. И. ",
    "path": "smb://serv1.domain.local/MATRIX_DROPBOX/user1"
  },
  "@user2:mtrx.domian.local	": {
    "display_name": "Сидоров В. В.",
    "path": "smb://serv2/common/user2/MATRIX_DROPBOX"
  }
}

Правила: 

Автоматическая нормализация:
    smb:// → smb:/
    К каждому пути автоматически добавляется подпапка MATRIX_DROPBOX.

Правила:
    user_id должен начинаться с @ и содержать домен (:mtrx.npp-elar.tech).
    Пути могут указывать на разные SMB-серверы (srve1.silar.local, serv2).
    Файл обновляется через команду /drop_users.
```