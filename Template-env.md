---
title: Template .env
---
<table>
<tr>
<td colspan="4">

**Matrix**
</td>
</tr>
<tr>
<td align="center">

**Переменная**
</td>
<td align="center">

**Обязательная**
</td>
<td align="center">

**Описание**
</td>
<td align="center">

**Пример**
</td>
</tr>
<tr>
<td>MATRIX_URL</td>
<td>

:white_check_mark:
</td>
<td>URL Matrix-сервера</td>
<td>

[https://mtrx.domain.](https://mtrx.domain.tech)local
</td>
</tr>
<tr>
<td>MATRIX_USER_ID</td>
<td>

:white_check_mark:
</td>
<td>Полный Matrix ID бота</td>
<td>@mtrx_usr:mtrx.domain.local</td>
</tr>
<tr>
<td>TOKEN_MATRIX</td>
<td>

:white_check_mark:
</td>
<td>Токен авторизации бота</td>
<td></td>
</tr>
<tr>
<td>USER_PASS</td>
<td>

:x:
</td>
<td>Пароль (если не используется токен)</td>
<td></td>
</tr>
<tr>
<td>MATRIX_DEVICE_ID</td>
<td>

:white_check_mark:
</td>
<td>ID устройства бота</td>
<td></td>
</tr>
<tr>
<td>ROOM_ID</td>
<td>

:x:
</td>
<td>ID общей комнаты (устаревший параметр)</td>
<td>!Aaaaaaaaaaaaaa</td>
</tr>
<tr>
<td>ROOM_ID_PRIV</td>
<td>

:x:
</td>
<td>ID приватной общей комнаты</td>
<td>!Bbbbbbbbbbbbb</td>
</tr>
<tr>
<td>ADMIN_USERS</td>
<td>

:white_check_mark:
</td>
<td>Список админов через запятую</td>
<td>@admin1:mtrx.domain.tech,@admin2:...</td>
</tr>
<tr>
<td colspan="4">

**Redis**
</td>
</tr>
<tr>
<td align="center">

**Переменная**
</td>
<td align="center">

**Обязательная**
</td>
<td align="center">

**Описание**
</td>
<td align="center">

**Пример**
</td>
</tr>
<tr>
<td>DB_HOST</td>
<td>

:white_check_mark:
</td>
<td>Хост Redis-сервера</td>
<td></td>
</tr>
<tr>
<td>DB_PORT</td>
<td>

:white_check_mark:
</td>
<td>Порт Redis</td>
<td></td>
</tr>
<tr>
<td>DB_PASSWORD</td>
<td>

:x:
</td>
<td>Пароль Redis</td>
<td></td>
</tr>
<tr>
<td colspan="4">

**SMB (общие учётные данные)**
</td>
</tr>
<tr>
<td align="center">

**Переменная**
</td>
<td align="center">

**Обязательная**
</td>
<td align="center">

**Описание**
</td>
<td align="center">

**Пример**
</td>
</tr>
<tr>
<td>SMB_ENABLED</td>
<td>

:white_check_mark:
</td>
<td>Включить SMB</td>
<td>true/false</td>
</tr>
<tr>
<td>SMB_SERVER_IP</td>
<td>

:white_check_mark:
</td>
<td>IP основного SMB-сервера</td>
<td></td>
</tr>
<tr>
<td>SMB_PORT</td>
<td>

:x:
</td>
<td>Порт SMB (по умолчанию 445)</td>
<td align="right">445</td>
</tr>
<tr>
<td>SMB_USERNAME</td>
<td>

:white_check_mark:
</td>
<td>Логин SMB (для AD: user@domain)</td>
<td>bot_user@yourdomain.local</td>
</tr>
<tr>
<td>SMB_PASSWORD</td>
<td>

:white_check_mark:
</td>
<td>Пароль SMB</td>
<td></td>
</tr>
<tr>
<td>SMB_SHARE_NAME</td>
<td>

:white_check_mark:
</td>
<td>Имя основной шары</td>
<td></td>
</tr>
<tr>
<td colspan="4">

**Dropbox (персональные комнаты)**
</td>
</tr>
<tr>
<td align="center">

**Переменная**
</td>
<td align="center">

**Обязательная**
</td>
<td align="center">

**Описание**
</td>
<td align="center">

**Пример**
</td>
</tr>
<tr>
<td>DROPBOX_ENABLED</td>
<td>

:white_check_mark:
</td>
<td>Включить персональный дроп</td>
<td>true/false</td>
</tr>
<tr>
<td>DROP_USERS_FILE</td>
<td>

:x:
</td>
<td>Путь к файлу whitelist</td>
<td>/app/config/drop_users.json</td>
</tr>
<tr>
<td>DROP_BINDINGS_FILE</td>
<td>

:x:
</td>
<td>Путь к реестру привязок</td>
<td>/app/config/personal_rooms.json</td>
</tr>
<tr>
<td>DROP_PATH_TEMPLATE</td>
<td>

:x:
</td>
<td>Шаблон пути (устаревший)</td>
<td>smb:/drops/{localpart}</td>
</tr>
<tr>
<td>DROP_ROOM_NAME</td>
<td>

:x:
</td>
<td>Шаблон имени комнаты</td>
<td>Личный Dropbox — {display_name}</td>
</tr>
<tr>
<td>DROP_MAX_FILE_MB</td>
<td>

:x:
</td>
<td>Макс. размер файла в МБ</td>
<td align="right">50</td>
</tr>
<tr>
<td colspan="4">

**Файлы и логирование**
</td>
</tr>
<tr>
<td align="center">

**Переменная**
</td>
<td align="center">

**Обязательная**
</td>
<td align="center">

**Описание**
</td>
<td align="center">

**Пример**
</td>
</tr>
<tr>
<td>FOLDERS_FILE</td>
<td>

:x:
</td>
<td>Путь к файлу общих папок</td>
<td>/app/config/folders.json</td>
</tr>
<tr>
<td>LOG_LEVEL</td>
<td>

:x:
</td>
<td>Уровень логирования</td>
<td>INFO</td>
</tr>
<tr>
<td>LOG_FILE</td>
<td>

:x:
</td>
<td>Путь к файлу логов</td>
<td>/app/logs/bot.log</td>
</tr>
<tr>
<td>LOG_MAX_BYTES</td>
<td>

:x:
</td>
<td>Макс. размер лога (байт)</td>
<td>10485760 (10 МБ)</td>
</tr>
<tr>
<td>LOG_BACKUP_COUNT</td>
<td>

:x:
</td>
<td>Количество бэкапов логов</td>
<td align="right">5</td>
</tr>
</table>

