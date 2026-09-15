# opencode-ru 1.18.31 (ru.0004)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

База: upstream `1.18.31`.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы.
- **Нативное автоисправление раскладки** — `Ctrl+Alt+Z` (выделение или последнее слово).
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit` (диалог с исправленным текстом).
- **Новый: экспорт транскрипта сессии в DOCX** — нативно, без внешних программ (pandoc/LibreOffice не нужны).

## Что нового в ru.0004
- Экспорт сессии в **DOCX** (Word/LibreOffice/OpenOffice): заголовки, **жирный**/**курсив**/`код`, блоки кода, списки, ссылки.
- В диалоге экспорта появился выбор **Format: Markdown / DOCX** (Tab — переключение опций, Space — смена формата).
- Markdown-экспорт работает как раньше.

## Как экспортировать
В сессии: лидер-клавиша (`Ctrl+X`), затем `x` → диалог экспорта → выберите **Format: DOCX** → укажите имя файла → Enter. Файл сохранится в текущей папке.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.31-ru.0004_amd64.deb
opencode --version
```

### Windows
Запустите `opencode-ru-setup.exe` (per-user, без прав администратора).

**Для русского интерфейса на Windows** задайте переменную окружения `OPENCODE_LANG=ru`:
```powershell
setx OPENCODE_LANG ru
```

## Включить проверку перед отправкой
В `~/.config/opencode/tui.json`:
```json
{ "layout_check_on_submit": true }
```

---

Основано на `sst/opencode` (ветка `dev`), лицензия MIT.

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0004/opencode-ru-setup.exe)
* [opencode_1.18.31-ru.0004_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0004/opencode_1.18.31-ru.0004_amd64.deb)

[← Все релизы](Home)
