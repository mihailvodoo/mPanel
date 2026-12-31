# mPanel

[Русский](#русский) | [English](#english)

---

## Русский

Лёгкая веб-панель управления файлами и папками на сервере (`panel.php` + `codemirror`) без внешних сборщиков и баз данных.

### Возможности
- **Файловый менеджер**: просмотр списком и крупными значками с превью изображений и шрифтов (`otf`, `ttf`, `woff`, `woff2`), хлебные крошки, подгрузка больших директорий порциями (по 2000 элементов).
- **Операции с файлами и папками**: создание, переименование, дублирование, смена прав (`chmod` в формате `0644`/`0755`), скачивание и удаление.
- **Мультивыделение и буфер обмена**: выделение чекбоксами (`M`, `Ctrl+A`, `Del`, `Esc`), массовое копирование, вставка, удаление и упаковка в ZIP.
- **Drag & Drop загрузка**: загрузка отдельных файлов (включая файлы без расширения) и целых папок с сохранением структуры.
- **ZIP и резервные копии**: распаковка `.zip` (с проверкой небезопасных путей), архивация отдельных папок и выбранных элементов, создание полного бэкапа `DOCUMENT_ROOT` (`backupServer_DD-MM-YYYY.zip`).
- **Редактор кода CodeMirror**: светлая и тёмная темы, сворачивание блоков, автодополнение, панель функций и CSS-стилей с сортировкой, шаблон HTML, пипетка цвета.
- **Безопасное сохранение**: проверка синтаксиса PHP перед записью (с возможностью принудительного сохранения) и построчный просмотр `diff` относительно версии на диске.
- **Поиск и защита**: рекурсивный поиск по имени файла (до 500 результатов, с пропуском `.git`, `node_modules`, `vendor`, `.idea`), ограничение путей внутри `DOCUMENT_ROOT`, CSRF-токены, хеш пароля (`password_verify`) и блокировка IP после 5 неудачных попыток входа на 15 минут.

### Установка на сервер
```bash
git clone https://github.com/mihailvodoo/mPanel.git /var/www/mPanel
```

Откройте `http://ваш-домен/panel.php` (требуется PHP и расширение `zip` для архивации и бэкапов).

### Смена логина и пароля
Сгенерируйте новый хеш пароля и подставьте его в переменные `$login` и `$passHash` в `panel.php`:

```bash
php -r "echo password_hash('НовыйПароль', PASSWORD_DEFAULT), PHP_EOL;"
```

---

## English

Lightweight single-entry PHP web file manager (`panel.php` + `codemirror`) with no build step or database required.

### Features
- **File browser**: list and large-icon views with image and font previews (`otf`, `ttf`, `woff`, `woff2`), clickable breadcrumbs, and incremental loading for large directories (2,000 items per batch).
- **File & folder operations**: create, rename, duplicate, edit octal permissions (`chmod` such as `0644`/`0755`), download, and delete.
- **Multi-select & clipboard**: checkbox selection (`M`, `Ctrl+A`, `Del`, `Esc`) with batch copy, paste, delete, and ZIP archiving.
- **Drag & Drop uploads**: upload individual files (including extensionless files) and nested folders while preserving directory structure.
- **ZIP & full backups**: extract `.zip` archives (with path-traversal checks), zip folders or selected items, and create full `DOCUMENT_ROOT` backups (`backupServer_DD-MM-YYYY.zip`).
- **CodeMirror editor**: light and dark themes, code folding, hints, sortable function and CSS selector outline, HTML boilerplate generator, and color picker.
- **Safe saving**: PHP syntax validation before writing (with optional force save) and line-by-line `diff` preview against the file on disk.
- **Search & security**: recursive filename search (capped at 500 results, skipping `.git`, `node_modules`, `vendor`, `.idea`), `DOCUMENT_ROOT` path confinement, CSRF tokens, `password_verify` authentication, and 15-minute rate limiting after 5 failed logins.

### Server Installation
```bash
git clone https://github.com/mihailvodoo/mPanel.git /var/www/mPanel
```

Open `http://your-domain/panel.php` (requires PHP and the `zip` extension for archive and backup actions).

### Changing Credentials
Generate a new password hash and update `$login` and `$passHash` in `panel.php`:

```bash
php -r "echo password_hash('NewPassword', PASSWORD_DEFAULT), PHP_EOL;"
```
