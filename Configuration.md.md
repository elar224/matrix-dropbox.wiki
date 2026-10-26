---
title: Configuration
---
# Конфигурация бота Matrix Dropbox

---

## Структура проекта

```text
Matrix dropbox/
├── main.py                 # Точка входа, хэндлеры событий, фоновые задачи
├── config.py               # Загрузка конфигурации из переменных окружения
├── drop_box_rooms.py       # Управление персональными комнатами (DropRoomManager)
├── requirements.txt        # Python-зависимости
├── Containerfile           # Docker/Podman образ
├── container.env           # Переменные окружения (секреты, НЕ в Git)
├── .env.example            # Шаблон .env для разработчиков
├── .gitignore              # Исключения для Git
└── config/                 # Runtime-конфигурация (монтируется через volume)
    ├── folders.json        # Список общих папок
    ├── drop_users.json     # Whitelist пользователей с путями
    └── personal_rooms.json # Реестр привязок комнат (создаётся автоматически)
```