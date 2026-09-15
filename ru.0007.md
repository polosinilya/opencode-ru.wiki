# opencode-ru 1.18.31 (ru.0007)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

База: upstream `1.18.31`.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы.
- **Нативное автоисправление раскладки** — `Ctrl+Alt+Z`.
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit`.
- **Нативный экспорт сессии в DOCX** — заголовки, списки, таблицы, гиперссылки.

## Что нового в ru.0007
- Перед преобразованием в кириллицу результат проверяется по **русскому словарю** (hunspell, полная морфология). Поэтому названия продуктов и идентификаторы (`Google`, `opencode`, `LibreOffice`, `Docker`, `Python`, `GitHub`) больше **не преобразуются**, а настоящий русский текст в неверной раскладке исправляется (включая словоформы: `Ghbdtnf` → `Привета`).

> Проверка использует системный словарь hunspell (`hunspell-ru`). На Linux он уже есть. Если словаря нет — поведение прежнее.

## Как экспортировать
В сессии: `Ctrl+X`, затем `x` → **Format: DOCX** (Tab — опции, Space — смена формата) → имя файла → Enter.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.31-ru.0007_amd64.deb
opencode --version
```

### Windows
Запустите `opencode-ru-setup.exe` (per-user, без прав администратора).
Для русского интерфейса: `setx OPENCODE_LANG ru` и перезапуск терминала.

---

Основано на `sst/opencode` (ветка `dev`), лицензия MIT.

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0007/opencode-ru-setup.exe)
* [opencode_1.18.31-ru.0007_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0007/opencode_1.18.31-ru.0007_amd64.deb)

[← Все релизы](Home)
