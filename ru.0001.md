# opencode-ru 1.18.30 (ru.0001)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы (меню, диалоги, подсказки, описания команд).
- **Нативное автоисправление раскладки** — прямо в TUI, без внешних утилит:
  - `Ctrl+Alt+Z` — исправить раскладку выделения или последнего слова (`Ghbdtn` → `Привет`);
  - одинаково работает на Linux и Windows.
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit` в `~/.config/opencode/tui.json`:
  - перед отправкой промпт проверяется по словарю, при находке показывается диалог с исправленным текстом;
  - работает в промпте сессии, на стартовом экране и в ответе на вопрос модели.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.30-ru.0001_amd64.deb
opencode --version
```

### Windows
Запустите `opencode-ru-setup.exe` — установка per-user, без прав администратора.

**Для русского интерфейса на Windows** задайте переменную окружения `OPENCODE_LANG=ru` (иначе интерфейс останется английским):
```powershell
setx OPENCODE_LANG ru
```
Затем перезапустите терминал и opencode.

## Включить проверку перед отправкой
В `~/.config/opencode/tui.json`:
```json
{ "layout_check_on_submit": true }
```

---

Основано на `sst/opencode` (ветка `dev`, база `1.18.30`), лицензия MIT.

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.30-ru.0001/opencode-ru-setup.exe)
* [opencode_1.18.30-ru.0001_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.30-ru.0001/opencode_1.18.30-ru.0001_amd64.deb)

[← Все релизы](Home)
