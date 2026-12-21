# WordVault

Личный словарь английского с интервальными повторениями и локальной библиотекой. Приложение не использует облачную базу, серверную авторизацию или облачную синхронизацию.

## Установка
Загрузите содержимое этой папки в корень GitHub Pages-репозитория. Не переименовывайте `index.html`.

## Локальное хранение
- Слова, коллекции, история повторений FSRS, статистика и настройки хранятся локально в браузере.
- Файлы книг хранятся в IndexedDB. Одновременно поддерживается не более трех книг.
- Прогресс чтения хранится локально на устройстве.
- Mac и iPhone не синхронизируются автоматически. Для переноса используйте полную ZIP-резервную копию.

## Резервное копирование
Кнопка «Создать ZIP-копию» формирует архив `wordvault-backup.zip`. В него входят JSON-манифест/база данных, слова, коллекции, история FSRS, метаданные и бинарные файлы всех книг (до трех), а также позиции чтения. Архив создается локально в браузере; сторонний ZIP-сервис и сервер не используются. При восстановлении проверяются структура архива и CRC32 каждого файла до замены текущей базы. Восстановление заменяет текущие данные; сначала создайте копию текущего состояния. Объединение добавляет слова/историю и книги, не превышая лимит трех книг.

Для переноса на iPhone сохраните ZIP в Files/iCloud Drive или передайте через AirDrop, затем выберите его в «Восстановить ZIP-копию». iCloud здесь является только способом переноса файла, а не интеграцией WordVault и не автоматической синхронизацией.

## Чтение
Поддерживаются EPUB, PDF, TXT и Markdown. EPUB.js и PDF.js загружаются с CDN, поэтому интернет нужен для загрузки библиотек при первом запуске или после очистки кеша/на новом устройстве. Сами книги остаются локальными и доступны офлайн, если необходимые библиотеки уже закешированы. Для EPUB, TXT и Markdown можно выделять текст и создавать карточки. PDF поддерживает выделение текста при наличии текстового слоя; сканы без текстового слоя требуют OCR.

Машинный перевод выделенного фрагмента использует MyMemory и требует интернет-соединения. Перевод необходимо проверять. OCR также загружает Tesseract.js и языковые данные из CDN.

## Ограничения
Очистка данных сайта/браузера может удалить локальную базу и книги. Регулярно создавайте ZIP-копию и храните ее отдельно от устройства. На разных устройствах данные независимы до ручного переноса резервной копии.


## Visual update v14

The interface follows the approved Modern Library direction: warm graphite surfaces, deep burgundy accents, calm typography, restrained book-cover styling, thin dividers, and smooth gradients. The previous SVG fractal-noise background has been removed entirely.


## Visual design v14
Editorial Library: warm chocolate and parchment palette, Cormorant Garamond editorial headings with Manrope interface text, burgundy accents, illustrated editorial image details, book-cover collection cards, and layered paper-like surfaces. No noise overlays or generic SaaS dashboard styling.


## Visual update v14 — Editorial Library

The home screen has been rebuilt around the approved Editorial Library reference: a large photographic editorial hero, a parchment daily-plan sheet, a current-reading feature, a compact monthly calendar, a personal archive panel, and editorial word/collection lists. The design uses the existing local editorial image assets and remains responsive on mobile. Core app navigation and data workflows are retained.

## WordVault v15 — Editorial Library interiors

This release extends the approved Editorial Library visual direction beyond the home screen:
- Collections use illustrated catalogue-cover cards and parchment-style collection details.
- All Words uses a warm archive-index surface with paper-toned search/filter controls and word rows.
- Study uses a large parchment flashcard with restrained burgundy rating controls.
- Reading uses a richly framed library introduction, book-cover cards, and a coordinated reader toolbar/settings surface.
- Statistics uses archival report cards and a parchment activity chart.
- Settings uses folio-like panels, with destructive actions visually separated.
- Section mastheads use the existing bundled editorial artwork; no new external image dependencies were added.
- Service worker shell cache is `wordvault-shell-v15`.

Validation performed: `node --check app.js`, HTML ID uniqueness check (97 IDs, no duplicates), CSS brace-balance check, and ZIP integrity check. A full interactive Safari/macOS/iOS test has not been performed.
