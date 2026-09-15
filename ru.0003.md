# opencode-ru 1.18.31 (ru.0003)

Русифицированная сборка [opencode](https://github.com/sst/opencode) — неофициальный форк.

База: upstream `1.18.31`.

## Что внутри
- **Русский интерфейс** — TUI и CLI локализованы (меню, диалоги, подсказки, описания команд).
- **Нативное автоисправление раскладки** — прямо в TUI, без внешних утилит:
  - `Ctrl+Alt+Z` — исправить раскладку выделения или последнего слова (`Ghbdtn` → `Привет`);
  - одинаково работает на Linux и Windows.
- **Проверка раскладки перед отправкой** — опция `layout_check_on_submit` в `~/.config/opencode/tui.json`:
  - перед отправкой промпт проверяется по словарю, при находке показывается диалог с исправленным текстом;
  - работает в промпте сессии, на стартовом экране и в ответе на вопрос модели.

## Что нового в ru.0003
- `[` и `]` (клавиши для `х` и `ъ`) теперь конвертируются в начале и конце слова.
- Отображаемая пунктуация по краям слов: `;`→ж, `'`→э, `,`→б, `.`→ю, `` ` ``→ё.
- Подряд идущая отображаемая пунктуация: `j,]`v` → `объём`, `dth,k.l` → `верблюд`.

## Установка

### Linux (deb, amd64)
```bash
sudo dpkg -i opencode_1.18.31-ru.0003_amd64.deb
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

Основано на `sst/opencode` (ветка `dev`), лицензия MIT.

## Файлы

* [opencode-ru-setup.exe](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0003/opencode-ru-setup.exe)
* [opencode_1.18.31-ru.0003_amd64.deb](https://github.com/polosinilya/opencode-ru/releases/download/v1.18.31-ru.0003/opencode_1.18.31-ru.0003_amd64.deb)

[← Все релизы](Home)
