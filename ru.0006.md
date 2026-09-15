# opencode-ru 1.18.31 (ru.0006)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

База: upstream `1.18.31`.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы.
- **Нативное автоисправление раскладки** — `Ctrl+Alt+Z`.
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit`.
- **Нативный экспорт сессии в DOCX** — без pandoc/LibreOffice: заголовки, **жирный**, _курсив_, `код`, блоки кода, настоящие списки (маркированные/нумерованные), таблицы и **кликабельные гиперссылки**.

## Что нового в ru.0006
- При снятых галочках в экспорте больше **не остаются заголовки исключённых разделов** (`Tool: …`, `Input:`, `Output:`, `Thinking:`).
- В заголовке ассистента всегда пишется его имя (агент), даже если метаданные выключены: `## Assistant (Build)`.

## Как экспортировать
В сессии: `Ctrl+X`, затем `x` → диалог экспорта → **Format: DOCX** (Tab — опции, Space — смена формата) → имя файла → Enter.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.31-ru.0006_amd64.deb
opencode --version
```

### Windows
Запустите `opencode-ru-setup.exe` (per-user, без прав администратора).
Для русского интерфейса: `setx OPENCODE_LANG ru` и перезапуск терминала.

---

Основано на `sst/opencode` (ветка `dev`), лицензия MIT.

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0006/opencode-ru-setup.exe)
* [opencode_1.18.31-ru.0006_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0006/opencode_1.18.31-ru.0006_amd64.deb)

[← Все релизы](Home)
