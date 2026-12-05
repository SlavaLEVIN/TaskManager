# TaskManager

Настольная программа для работы с задачами команды. Администратор назначает задачи, пользователи меняют их статус. Данные хранятся в PostgreSQL.

```text
├── src/task_manager/   код приложения и интерфейс
├── database/           схема PostgreSQL и начальные категории
├── scripts/            создание базы и сборка программы
├── packaging/          настройки сборки EXE
├── docs/               инструкции и схемы проекта
├── requirements.txt    зависимости Python
└── run.py              запуск из исходников
```

## Скачать и запустить

Скачайте `TaskManager.zip` в разделе [Релизы](https://github.com/SlavaLEVIN/TaskManager/releases/latest), распакуйте архив и откройте `TaskManager.exe`. Для первой установки на компьютере с PostgreSQL есть мастер `Создать базу.exe`.

- [Создание базы и подключение второго компьютера](docs/SETUP.md)
- [Руководство пользователя](docs/user_manual.md)
- [Обновление программы](docs/UPDATE.md)

Для сборки из исходников установите Python 3.13 x64 и запустите в PowerShell `./scripts/build_windows.ps1`. Готовые файлы появятся в `dist`.
