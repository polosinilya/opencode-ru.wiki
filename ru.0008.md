# opencode-ru 1.18.31 (ru.0008)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

База: upstream `1.18.31`.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы.
- **Нативное автоисправление раскладки** — `Ctrl+Alt+Z`.
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit`.
- **Нативный экспорт сессии в DOCX** — заголовки, списки, таблицы, гиперссылки.

## Разделы
- [Установка](Установка)
- [Возможности](Возможности)
- [Раскладка](Раскладка)
- [Экспорт в DOCX](Экспорт-DOCX)
- [FAQ](FAQ)

## Что нового в ru.0008
- Проверка по **русскому словарю теперь кроссплатформенная**: словарь hunspell (`ru_RU.dic` + правила аффиксов) встроен в сборку, движок аффиксов реализован на JS. Работает одинаково на Linux и Windows, без системных зависимостей.
- Названия продуктов и идентификаторы (`Google`, `opencode`, `LibreOffice`, `Docker`, `Python`, `GitHub`) **не преобразуются**, а настоящий русский текст в неверной раскладке исправляется с учётом словоформ (`Ghbdtnf` → `Привета`).

## Как экспортировать
В сессии: `Ctrl+X`, затем `x` → **Format: DOCX** (Tab — опции, Space — смена формата) → имя файла → Enter.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.31-ru.0008_amd64.deb
opencode --version
```

### Windows
Запустите `opencode-ru-setup.exe` (per-user, без прав администратора).
Для русского интерфейса: `setx OPENCODE_LANG ru` и перезапуск терминала.

---

Основано на `sst/opencode` (ветка `dev`), лицензия MIT. Словарь: hunspell-ru (LGPL/MPL/GPL).

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0008/opencode-ru-setup.exe)
* [opencode_1.18.31-ru.0008_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0008/opencode_1.18.31-ru.0008_amd64.deb)

[← На главную](Home)
