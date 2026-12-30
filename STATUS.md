# STATUS — CrystalNotes

> Памятка для ИИ-агентов и разработчиков. Проверено по коду 2026-12-30 (коммит до этого файла: `db5c8d9`).

## Назначение
**Crystal Notes** — офлайн-заметки и списки задач в одном HTML-файле. Без регистрации, данные на устройстве; опциональная синхронизация между устройствами через **собственный приватный репозиторий GitHub** с шифрованием AES-256-GCM.
Онлайн: https://finn013.github.io/CrystalNotes/ · релиз `v1.0` (2026-10-30): `CrystalNotes.html`, `CrystalNotes.apk`, `CrystalNotes-Setup.exe`, `CrystalNotes-Portable.exe`.

## Стек
Vanilla HTML/CSS/JS, один большой файл (~5800 строк, ~270 КБ). Хранение — **IndexedDB** `CrystalNotesDB`, версия схемы **2** (`docs/index.html:2760–2761`). Crypto — WebCrypto (PBKDF2-SHA256 200 000 итераций → AES-256-GCM). Свой генератор QR (Рид–Соломон, ~`:4690`). PWA: `docs/sw.js` + `docs/manifest.webmanifest`. Интерфейс только на русском.

## Карта файлов
| Файл | Что это |
|---|---|
| `docs/index.html` | **Единственный исходник приложения в репо** (корневого `CrystalNotes.html` нет — он только в релизе; релизная копия на ~590 байт меньше, вероятно без PWA-тегов в `<head>`). |
| `docs/sw.js` | SW: network-first для своего origin, fallback на кэш; кэш `crystalnotes-v1.0`; чужие origin (API GitHub) не трогает. |
| `docs/manifest.webmanifest`, `docs/icon-*.png`, `docs/apple-touch-icon.png`, `docs/.nojekyll` | PWA-обвязка для Pages. |
| `assets/icon.png` | Иконка README. |
| `README.md` | RU/EN описание, таблица загрузок. |

### Ориентиры внутри `docs/index.html`
- SW-регистрация: `:11`. Основной `<script>`: с `:2747`.
- БД и слой хранения: `initDB` ~`:2770`, сторы данных `notes`, `todos`, `lists` (`DATA_STORES` `:2870`); настройки через `getSetting/setSetting` (в т.ч. `TODOS_SORT: 'todosSort'` `:2913`).
- Заметки: markdown-лайт (`**`, `*`, списки), `#теги`, цвет, закрепление, счётчик слов, drag-and-drop.
- Списки задач: вложенность (`childrenOf/rootsOf/descendantIds`), приоритеты, фильтры, drag.
- Синхронизация: конфиг `repo/token/path` (по умолчанию `crystal-notes.json`) `:4152–4160`; `deriveKey/encryptJSON` `:4202–4214`; `ghGet/ghPut` через Contents API; `mergeData` `:4291` (слияние с tombstones удалённых записей); `syncNow` `:4418`; `initSync` `:4590`.
- Экспорт/импорт JSON: `exportData` `:5311`, `importData` `:5336`. `init` `:5762`.
- Темы светлая/тёмная + акцент, **E-Ink режим** (`[data-eink="1"]`, ~`:1837`).

## Как запустить / собрать
- Открыть `docs/index.html` в браузере (или релизный `CrystalNotes.html`).
- Сборки нет. Деплой — правка `docs/index.html` + push в `main` (Pages из `/docs`). При изменении файлов поднять `CACHE` в `docs/sw.js`, иначе PWA-клиенты могут видеть старую версию до сетевого запроса.
- APK/EXE собираются вне репозитория (скриптов сборки здесь нет).

## Что готово
Полный функционал из README: заметки, задачи, поиск, QR, статистика, темы, E-Ink, GitHub-синхронизация с шифрованием, экспорт/импорт, релизы для всех платформ. TODO/FIXME в коде нет.

## Незавершённое / риски
- Исходник лежит только в `docs/`; корневой `CrystalNotes.html` для релизов в репо не хранится — легко разойтись версиям.
- Токен GitHub и пароль синхронизации хранятся локально в устройстве (по README — намеренно).
- Тестов нет; логика слияния (`mergeData`) — самое хрупкое место, менять осторожно.
- Возможно функционально перекрывается более новым **Quartz** (заметки + синхронизация через GitHub) — решить, развивать ли оба.

## Связанные репозитории
- **Crystal-Notes** (через дефис) — ранний прототип (январь 2026) того же приложения, v1 схемы БД. **Опасный конфликт:** оба на origin `finn013.github.io` и открывают одну и ту же IndexedDB `CrystalNotesDB`; после того как CrystalNotes поднял её до версии 2, прототип с версией 1 при открытии получит `VersionError`. Рекомендуется архивировать Crystal-Notes.
- **Quartz / Matrix** — более новая линейка заметок с GitHub-синхронизацией (шифрование тоже PBKDF2 + AES-GCM, но свой код).
- Шаблон репо общий с FXManual, MigraineDiary, Tetrad, Hypervault.

## Соглашения
- Схема БД: при изменении — поднимать `DB_VERSION` и писать миграцию в `onupgradeneeded`.
- Формат файла синхронизации: `{ app: 'crystal-notes', v: 1, enc: 'AES-256-GCM', kdf: 'PBKDF2-SHA256', iter: 200000, ... }` — менять только с обратной совместимостью, иначе старые устройства не расшифруют.
- Коммиты — загрузки по одному файлу через веб («Pages: …»).
