# opencode-ru 1.18.31 (ru.0005)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

База: upstream `1.18.31`.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы.
- **Нативное автоисправление раскладки** — `Ctrl+Alt+Z`.
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit`.
- **Нативный экспорт сессии в DOCX** — без pandoc/LibreOffice. Поддерживает заголовки, **жирный**, _курсив_, `код`, блоки кода, списки, ссылки и **таблицы**.

## Что нового в ru.0005
- Таблицы Markdown теперь рендерятся как настоящие таблицы Word (с границами и жирной шапкой).

## Как экспортировать
В сессии: `Ctrl+X`, затем `x` → диалог экспорта → **Format: DOCX** (Tab — опции, Space — смена формата) → имя файла → Enter.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.31-ru.0005_amd64.deb
opencode --version
```

### Windows
Запустите `opencode-ru-setup.exe` (per-user, без прав администратора).
Для русского интерфейса: `setx OPENCODE_LANG ru` и перезапуск терминала.

---

Основано на `sst/opencode` (ветка `dev`), лицензия MIT.

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0005/opencode-ru-setup.exe)
* [opencode_1.18.31-ru.0005_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0005/opencode_1.18.31-ru.0005_amd64.deb)

[← Все релизы](Home)
