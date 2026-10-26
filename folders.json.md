---
title: folders.json
---
```
{ "1": "smb://serv1.domain.local//MATRIX_DROPBOX/Отчеты", 
  "2": "smb://serv1.domain.local//MATRIX_DROPBOX/Все подряд",
  "3": "smb://serv2/common/MATRIX_DROPBOX/Документы", 
  "4": "smb://serv2/local_user_folder/MATRIX_DROPBOX",
  ........ }
*Правила*
  Ключи должны быть строками (цифры в кавычках).
  Значения — строки с путями.
  Пути могут начинаться с smb://   или smb:/ (бот нормализует автоматически).
  Локальные пути указываются без префикса.
  Файл обновляется через команду /list.
```