# BibleQuote 7.5 — Verse Comparison Tools

> Сторонние HTA-утилиты для [BibleQuote 7.5](https://github.com/BibleQuote/BibleQuote): параллельное сравнение стихов между переводами и менеджер модулей.
> Third-party HTA utilities for BibleQuote 7.5: side-by-side verse comparison and a module manager.

[Русский](#russian) · [English](#english)

![Сравнение стиха — основное окно](screenshots/compare-main.png)

---

<a id="russian"></a>

## Русский

### Что это

Две независимые утилиты для портативной BibleQuote 7.5:

- **`СравнениеСтиха.hta`** — открывает один и тот же стих в нескольких переводах одновременно. Пять режимов выбора (избранные / все русские / все украинские / RU+UK / RU+UK+EN), сохранение настроек, поддержка номеров Стронга.
- **`mod_manager.hta`** — управление установленными модулями: просмотр, фильтр, поиск, добавление, удаление в Корзину, мягкий сброс состояния BibleQuote.

Утилиты **не модифицируют BibleQuote**. Это HTA-приложения (HTML+JavaScript), запускаемые встроенным в Windows `mshta.exe`. Никакой установки не требуется.

### Совместимость

- ✔ BibleQuote **7.5.0.900** (целевая версия)
- ✔ Должно работать с близкими 7.x-сборками, использующими структуру `Library\{Bibles,Books,Commentaries,Dictionaries}\` и хранящими состояние в `%APPDATA%\BibleQuote\`
- ✘ **Не работает с BibleQuote 6.x** — для этой ветки есть [отдельный репозиторий](https://github.com/it7fG/BibleQuote-VerseComparison-v6.5-Tools)

### Установка

1. Установите BibleQuote 7.5 ([официальные релизы](https://github.com/BibleQuote/BibleQuote/releases)).
2. Скопируйте из этого репозитория `СравнениеСтиха.hta` и `mod_manager.hta` в корень папки BibleQuote — туда же, где `BibleQuote.exe`.
3. Запускайте двойным кликом. Никаких прав администратора не нужно.

При первом запуске Windows может спросить разрешение для `mshta.exe` — это стандартный системный движок HTML-приложений, ничего ставить не нужно.

### `СравнениеСтиха.hta`

Открывает один стих параллельно во всех выбранных переводах в одном окне.

![Основное окно сравнения](screenshots/compare-main.png)

**Пять режимов сравнения:**

| # | Режим | Что в выводе |
|---|---|---|
| 1 | Избранные | Только модули, отмеченные ★ в окне «Избранные…» |
| 2 | Все русские | Все модули с языком `ru` |
| 3 | Все украинские | Все `uk` |
| 4 | RU + UK | Объединение |
| 5 | RU + UK + EN | Плюс английский |

Чекбокс «Чисто» убирает номера Стронга и служебную разметку. В окне «Избранные…» два списка: ★ (избранные для режима 1) и ⊘ (исключённые из всех режимов).

![Окно «Избранные…» с двумя списками](screenshots/compare-favorites.png)

**Особенности:**

- Кросс-скриптовое сопоставление имён книг (Jn ↔ Ин ↔ Iв)
- Поддержка кодировок UTF-8 (с BOM/без) и Windows-1251
- Автоматическая склейка длинных стихов, разбитых на несколько `<p>`
- Рекурсивное сканирование модулей (поддерживает вложенные структуры `Library\Bibles\Bible_X\Bible_X\`)

### `mod_manager.hta`

Таблица всех модулей по четырём разделам (Bibles, Books, Commentaries, Dictionaries) с фильтрами по языку, разделу, типу и текстовым поиском.

![Менеджер модулей](screenshots/manager.png)

**Действия:** обновить список, открыть папку Library, добавить модуль (с автоопределением раздела), удалить модуль (в Корзину), сбросить волатильное состояние BibleQuote, открыть папку состояния.

**Сброс состояния** переименовывает в `.bak` следующие файлы в `%APPDATA%\BibleQuote\`:

- `cached.lst`, `hotmodules.lst`, `tabs_config.json`
- `layout_forms.dat`, `bqErr.log`, `bibleqt_bookmarks.ini`

**НЕ трогаются** (содержат ваши данные): `BibleQuote.ini`, `TagsDb.bqd`, `UserMemos.mls`.

### Где хранится состояние

| Файл | Что хранит |
|---|---|
| `%APPDATA%\BibleQuote\compare_favorites.txt` | Избранные модули |
| `%APPDATA%\BibleQuote\compare_excludes.txt` | Исключённые модули |
| `%APPDATA%\BibleQuote\compare_state.txt` | Последний выбор (модуль/глава/стих/режим) |

Файлы — обычные UTF-8, по одной папке модуля на строку. Можно редактировать вручную или переносить на другой компьютер вместе с остальным состоянием BibleQuote.

### Решение проблем

- **«Загружено модулей: 0»** — `.hta` лежит не в корне BibleQuote или нет подпапки `Library\Bibles\`.
- **Модуля нет в списке** — проверьте, что в его `bibleqt.ini` есть `Bible=Y` (для `СравнениеСтиха.hta`). Иначе он попадёт в `mod_manager.hta`, но не сюда.
- **Язык определился как `[?]`** — добавьте имя папки в `LANG_MAP` в верхней части `СравнениеСтиха.hta`.
- **После удаления модуля BibleQuote крашится** — нажмите «🧹 Сбросить состояние» в `mod_manager.hta` и перезапустите BibleQuote.

### О BibleQuote

Это сторонний проект, **не связанный** с командой BibleQuote.

> [BibleQuote 7](https://github.com/BibleQuote/BibleQuote) — «Quote the Bible with confidence | Цитируй Библию уверенно»  
> © BibleQuote.org, 2017–2024

BibleQuote разрабатывается командой BibleQuote и распространяется через [официальные релизы](https://github.com/BibleQuote/BibleQuote/releases). Скачивайте программу оттуда. Этот репозиторий содержит только дополнительные утилиты, не саму программу и не модули.

### Лицензия

Код и документация в этом репозитории — под [MIT License](./LICENSE). Лицензия распространяется только на файлы из этого репозитория, не на BibleQuote и не на модули.

---

<a id="english"></a>

## English

### What this is

Two standalone HTA utilities for portable BibleQuote 7.5:

- **`СравнениеСтиха.hta`** ("VerseComparison.hta") — opens the same Bible verse in multiple translations side-by-side. Five selection modes (favorites / all Russian / all Ukrainian / RU+UK / RU+UK+EN), persistent settings, Strong's number stripping.
- **`mod_manager.hta`** — module management: browse, filter, search, add, recycle-bin delete, soft reset of BibleQuote state.

The utilities **do not modify BibleQuote**. They are HTA applications (HTML+JavaScript) launched by the Windows-built-in `mshta.exe`. No installation required.

### Compatibility

- ✔ BibleQuote **7.5.0.900** (target version)
- ✔ Should work with nearby 7.x builds that use `Library\{Bibles,Books,Commentaries,Dictionaries}\` and store state in `%APPDATA%\BibleQuote\`
- ✘ **Does not work with BibleQuote 6.x** — see the [v6.5 repository](https://github.com/it7fG/BibleQuote-VerseComparison-v6.5-Tools)

### Installation

1. Install BibleQuote 7.5 from the [official releases](https://github.com/BibleQuote/BibleQuote/releases).
2. Copy `СравнениеСтиха.hta` and `mod_manager.hta` from this repo into the BibleQuote folder, next to `BibleQuote.exe`.
3. Double-click to launch. No admin rights needed.

On first launch Windows may prompt for `mshta.exe` permission — this is the standard system HTML application engine, nothing to install.

### `СравнениеСтиха.hta` (VerseComparison)

Shows one verse across all selected translations in a single window.

![Main comparison window](screenshots/compare-main.png)

**Five comparison modes:**

| # | Mode | Output |
|---|---|---|
| 1 | Favorites | Only modules marked ★ in the Favorites dialog |
| 2 | All Russian | All `ru` modules |
| 3 | All Ukrainian | All `uk` modules |
| 4 | RU + UK | Union |
| 5 | RU + UK + EN | Plus English |

The "Clean" checkbox strips Strong's numbers and metadata markup. The Favorites dialog has two lists: ★ (favorites for mode 1) and ⊘ (excluded from all modes).

![Favorites dialog with two lists](screenshots/compare-favorites.png)

**Features:**

- Cross-script book name matching (Jn ↔ Ин ↔ Iв)
- UTF-8 (BOM/no BOM) and Windows-1251 encoding support
- Automatic stitching of long verses split across multiple `<p>` blocks
- Recursive module scanning (handles nested `Library\Bibles\Bible_X\Bible_X\` layouts)

### `mod_manager.hta`

Table of all modules across the four sections (Bibles, Books, Commentaries, Dictionaries) with language/section/type filters and free-text search.

![Module manager](screenshots/manager.png)

**Actions:** rescan, open Library folder, add a module (with auto-detected section), delete a module (recycle bin), reset volatile BibleQuote state, open state folder.

**State reset** renames the following files in `%APPDATA%\BibleQuote\` to `.bak`:

- `cached.lst`, `hotmodules.lst`, `tabs_config.json`
- `layout_forms.dat`, `bqErr.log`, `bibleqt_bookmarks.ini`

**Preserved** (your data): `BibleQuote.ini`, `TagsDb.bqd`, `UserMemos.mls`.

### Where state lives

| File | Stores |
|---|---|
| `%APPDATA%\BibleQuote\compare_favorites.txt` | Favorite modules |
| `%APPDATA%\BibleQuote\compare_excludes.txt` | Excluded modules |
| `%APPDATA%\BibleQuote\compare_state.txt` | Last selection (module/chapter/verse/mode) |

Plain UTF-8, one module folder per line. Editable by hand or portable along with the rest of BibleQuote's state.

### Troubleshooting

- **"Загружено модулей: 0"** ("0 modules loaded") — `.hta` is not in the BibleQuote root, or `Library\Bibles\` is missing.
- **Module missing from list** — check that its `bibleqt.ini` has `Bible=Y` (required for VerseComparison). Otherwise it will appear in `mod_manager.hta` but not here.
- **Language detected as `[?]`** — add the folder name to `LANG_MAP` near the top of `СравнениеСтиха.hta`.
- **BibleQuote crashes after deleting a module** — click "🧹 Reset state" in `mod_manager.hta` and restart BibleQuote.

### About BibleQuote

This is a third-party project, **not affiliated** with the BibleQuote team.

> [BibleQuote 7](https://github.com/BibleQuote/BibleQuote) — "Quote the Bible with confidence"  
> © BibleQuote.org, 2017–2024

BibleQuote is developed by the BibleQuote team and distributed through their [official releases](https://github.com/BibleQuote/BibleQuote/releases). Download the program from there. This repository contains only the auxiliary utilities, not the program itself, and not the Bible modules.

### License

Code and documentation in this repository are under the [MIT License](./LICENSE). The license covers only files in this repository, not BibleQuote itself and not the modules.
