# Формат проекта FractPoint (каталог, маркер, SQLite)

| Поле | Значение |
|------|----------|
| **Документ** | Формат проекта: каталог, `fractpoint.json`, `project.sqlite`, упаковка |
| **Версия** | 0.1 |
| **Дата** | 24.09.2026 |
| **Статус** | черновик, собрано по коду |
| **Аудитория** | разработчик, подключающийся к проекту |
| **Основные источники** | `core/project.py`, `core/cartography/store.py`, `core/cartography/models.py`, `core/calib/sync.py`, `core/calib/tag.py`, `core/trajectory/project_io.py`, `core/io_ingest/bin_map.py`, `core/io_ingest/r2_map.py`, `core/view/snr_store.py`, `app/launcher.py`, `app/map_window.py` |

Документ описывает то, что **реально делает код** на 24.09.2026. Там, где код расходится с постановками (`docs/modules/*`, `docs/architecture/TARGET-ARCHITECTURE.md`), стоит пометка **⚠ Расхождение**. Где поведение в коде не задано — «не определено в коде».

Форматы файлов внутри подкаталогов (MiniSEED, `record.json`, CSV и т. д.) — в [`data-formats.md`](data-formats.md).

---

## 1. Что такое проект

Проект FractPoint — это **папка на диске** с файлом-маркером `fractpoint.json`, SQLite-базой `project.sqlite` и фиксированным набором подкаталогов. Сырые полевые файлы (`.sgy`, `.BIN`) в проект не копируются; волновые формы хранятся как MiniSEED-файлы на диске, SQLite — только метаданные и ссылки (относительные пути).

Источник: `core/project.py`, модульный строка документации, константы `FORMAT`, `MARKER`, `SQLITE_NAME`, `SUBDIRS`.

| Константа | Значение | Смысл |
|-----------|----------|-------|
| `FORMAT` | `"fractpoint-project"` | признак формата в маркере |
| `SCHEMA` | `1` | версия формата проекта в маркере |
| `MARKER` | `"fractpoint.json"` | файл-маркер в корне |
| `SQLITE_NAME` | `"project.sqlite"` | база ядра в корне |
| `SUBDIRS` | `("waveforms", "process", "maps", "trajectory", "exports", "calib")` | подкаталоги, создаются всегда |
| `KERNEL_MODULE` / `KERNEL_VERSION` | `"kernel"` / `1` | запись в `schema_migrations` |

Каталог считается проектом, если в нём есть `fractpoint.json`, это валидный JSON-объект и `format == "fractpoint-project"` (`is_project_dir`). Корень проекта для любого пути ищется подъёмом вверх по родителям (`find_project_root`) — поэтому модули, получившие путь к файлу внутри проекта (например, к MiniSEED), сами находят проект.

---

## 2. Маркер `fractpoint.json`

Источник: `core/project.py`, `Project.to_dict`, `create_project`, `load_project`.

Пишется один раз при `create_project` (UTF-8, `indent=2`, `ensure_ascii=False`). Код **не переписывает** маркер после создания.

| Поле | Тип | Пример | Смысл / как читается |
|------|-----|--------|----------------------|
| `format` | str | `"fractpoint-project"` | обязательное; иначе `ProjectError` при загрузке |
| `schema` | int | `1` | версия формата; при загрузке `int(data.get("schema") or SCHEMA)`; **логики миграций по этому полю нет** |
| `name` | str | `"скв528"` | имя проекта; при отсутствии берётся имя папки |
| `created` | str | `"2026-09-21T10:15:00Z"` | UTC, формат `%Y-%m-%dT%H:%M:%SZ` (`_now`) |
| `sqlite` | str | `"project.sqlite"` | имя базы; **при загрузке не читается** — всегда используется `SQLITE_NAME` |

Имя проекта проверяется `sanitize_project_name`: непустое, без `/`, `\`, `:`, не `.`/`..`, не начинается с точки.

---

## 3. Структура каталога

Источник: `core/project.py` (`SUBDIRS`, `_ensure_subdirs`, свойства `Project.*`); писатели — по ссылкам в таблице.

`_ensure_subdirs` вызывается и в `create_project`, и в `load_project`, т. е. недостающие подкаталоги создаются при каждом открытии.

```text
<проект>/
  fractpoint.json          маркер (§2)
  project.sqlite           база ядра (§4.1)
  waveforms/               рабочий каталог MiniSEED по приборам и суткам
  process/                 результаты обработки (новая папка на прогон)
  maps/                    CSV слоёв карты + отдельная SQLite карты (§4.2)
  trajectory/              инклинометрия
  exports/                 создаётся, но код в него не пишет (см. ниже)
  calib/                   сессии сверки cal_<UTC>/
```

| Подкаталог | Кто пишет | Что | Источник |
|------------|-----------|-----|----------|
| `waveforms/` | IO-001 (импорт) | `<ID>/<YYYY-MM-DD>/…_4C.mseed`, `_record.json`, `_record.log`, контроль качества PNG; окна импорта `<ID>/window_<t0>_<t1>/` | `core/io_ingest/pipeline.py`, `convert.py` (`mseed_path`, `qc_png_paths`, `write_import_window_views`), `record_log.py` |
| `waveforms/…/<сутки>/` | CAL-001 | маркер `.fractpoint-calib` | `core/calib/tag.py` (`tag_day`) |
| `waveforms/…/<сутки>/` | SNR-001 | `<ID>_<дата>_snr_runs.jsonl` | `core/view/snr_store.py` (`sidecar_path`) |
| `process/` | PROC-001 | `bandpass_*`, `notch_*`, `ramanujan`, `window_*`, `stack` (+ суффиксы `_v2…`) | `core/process/ops.py` |
| `process/snr/` | SNR-001 | `<run_id>_<ID>_<канал>/result.json`, `work.log` | `core/view/snr_store.py` (`save_run`) |
| `maps/` | IO-001 | `bin_field_nodes.csv`, `r2_field_nodes.csv` | `core/io_ingest/bin_map.py`, `r2_map.py` |
| `maps/` | MAP-001 | `project.sqlite` карты, подпапки `maps/maps/`, `maps/maps/wells/`, `maps/wells/`, `maps/exports/` | `core/cartography/models.py` (`ProjectPaths.ensure`), `app/launcher.py` (`_open_map`) |
| `trajectory/` | TRAJ-001 | `survey.csv`, `params.json`, `trajectory.csv`, `sleeves.csv`, `state.json` | `core/trajectory/project_io.py` (`save_inclinometry`) |
| `calib/` | CAL-001 | `cal_<YYYYMMDDTHHMMSSZ>/…` | `app/calib_window.py` (`_session_dir`), `core/calib/sync.py` (`write_session`) |
| `exports/` | — | в коде записи в корневой `exports/` не найдено | `core/project.py` только создаёт папку |

> **⚠ Расхождение (структура проекта).** `TARGET-ARCHITECTURE.md` §1.1 описывает `data/waveforms/`, `survey/`, `models/`, `calib/`, `exports/`. В коде: `waveforms/` в корне (не `data/waveforms/`), нет `survey/` и `models/`, есть `process/` и `trajectory/`. IO-001 §6.1 упоминает `meta/stations_from_r2.csv` — в коде вместо этого `maps/r2_field_nodes.csv`.

> **⚠ Расхождение (экспорт карты).** MAP-001 §10.1 кладёт `exports/map_view.png` в корень проекта. Окно карты открывается на `<проект>/maps` (`app/launcher.py`, `_open_map`: `MapWindow(self._project.maps)`), и пути по умолчанию в диалогах — `maps/exports/objects.csv`, `maps/exports/pn.gpx`, `maps/exports/map_view.png` (`app/map_window.py`). Корневой `exports/` не используется.

---

## 4. SQLite

В проекте **две разные базы** с одним и тем же именем файла:

| Файл | Схема | Кто создаёт | Источник |
|------|-------|-------------|----------|
| `<проект>/project.sqlite` | ядро: `schema_migrations`, `project_meta`, `asset`, `asset_link` | `core.project._init_sqlite` | `core/project.py`, `KERNEL_SQL` |
| `<проект>/maps/project.sqlite` | карта: `schema_version`, `project_meta`, `wellhead`, `map_pack`, `map_feature`, `map_vertex`, `map_settings` | `MapProjectStore(<проект>/maps)` | `core/cartography/store.py`, `SCHEMA`; путь — `ProjectPaths.sqlite` = `root / "project.sqlite"`, где `root` = `<проект>/maps` (`core/trajectory/project_io.py`, `publish_inclinometry_to_map`; `app/launcher.py`, `_open_map`) |

> **⚠ Расхождение.** `core/project.py` в строке документации говорит «Схема карты в этот файл не переносится» — это совпадает с кодом. Но `TARGET-ARCHITECTURE.md` §1.1 и MAP-001 §10 описывают **одну** `project.sqlite` в корне с таблицами карты. Фактически таблицы карты живут в `maps/project.sqlite`, а при запуске `python -m app map` без проекта — в `projects/demo_map/project.sqlite` (`app/map_window.py`, `MapWindow.__init__`).

Обе таблицы `project_meta` независимы: имя проекта в базе карты по умолчанию `'Проект'` и **не синхронизируется** с `fractpoint.json` (`MapProjectStore._init_schema`, `set_project_name`).

Формат меток времени различается: ядро — `%Y-%m-%dT%H:%M:%SZ` (`core/project.py`, `_now`); карта — `datetime.isoformat()` с `+00:00` без микросекунд (`core/cartography/store.py`, `_now`).

### 4.1. База ядра `project.sqlite`

Источник: `core/project.py`, `KERNEL_SQL`, `_init_sqlite`, `ProjectContext`.

Соединения открываются с `timeout=30.0` и `PRAGMA foreign_keys = ON`; `row_factory = sqlite3.Row` (`open_context`). Режим журнала (WAL) явно не задаётся.

#### `schema_migrations`

| Колонка | Тип | Ограничения |
|---------|-----|-------------|
| `module` | TEXT | NOT NULL, часть PK |
| `version` | INTEGER | NOT NULL, часть PK |
| `applied_at` | TEXT | NOT NULL, UTC `…Z` |

PK: `(module, version)`. При каждом `_init_sqlite` вставляется `('kernel', 1, now)`, если строки нет. Другие модули в эту таблицу **не пишут** (поиск по `core/`, `app/`).

#### `project_meta`

| Колонка | Тип | Ограничения |
|---------|-----|-------------|
| `id` | INTEGER | PK, `CHECK (id = 1)` — одна строка |
| `name` | TEXT | NOT NULL |
| `created_at` | TEXT | NOT NULL |
| `updated_at` | TEXT | NOT NULL |
| `notes` | TEXT | — (кодом не заполняется) |

При первом `_init_sqlite` строка создаётся с `name` из маркера и `created_at = project.created`; при последующих — `UPDATE name, updated_at`.

#### `asset` — индекс файлов проекта

| Колонка | Тип | Ограничения | Смысл |
|---------|-----|-------------|-------|
| `id` | INTEGER | PK AUTOINCREMENT | |
| `uid` | TEXT | NOT NULL UNIQUE | стабильный ключ; по умолчанию `"{module}:{kind}:{rel_path}"` |
| `module` | TEXT | NOT NULL | модуль-владелец (`io`, `cal`, `traj`, `snr`) |
| `kind` | TEXT | NOT NULL | тип артефакта (см. таблицу ниже) |
| `role` | TEXT | — | роль (см. ниже) |
| `rel_path` | TEXT | NOT NULL UNIQUE | путь относительно корня, POSIX |
| `device_id` | TEXT | — | полный ID прибора |
| `t0`, `t1` | TEXT | — | интервал времени (строки; формат задаёт вызывающий) |
| `bytes` | INTEGER | — | размер файла на момент регистрации |
| `sha256` | TEXT | — | **всегда NULL** (в INSERT подставляется `NULL`) |
| `meta_json` | TEXT | — | произвольный JSON |
| `created_at`, `updated_at` | TEXT | NOT NULL | UTC `…Z` |

Индексы: `idx_asset_kind(kind)`, `idx_asset_device(device_id)`.

#### `asset_link`

| Колонка | Тип | Ограничения |
|---------|-----|-------------|
| `parent_id` | INTEGER | NOT NULL, FK → `asset(id)` ON DELETE CASCADE |
| `child_id` | INTEGER | NOT NULL, FK → `asset(id)` ON DELETE CASCADE |
| `rel` | TEXT | NOT NULL |

PK: `(parent_id, child_id, rel)`. **В коде таблица создаётся, но нигде не заполняется и не читается.**

#### Известные сочетания `module` / `kind` / `role`

Собрано по всем вызовам `register_asset` в `core/`.

| module | kind | role | uid | Файл | Кто регистрирует |
|--------|------|------|-----|------|------------------|
| `io` | `mseed` | `primary` | `io:mseed:{ID}:{папка суток}:{имя файла}` | `waveforms/<ID>/<сутки>/*.mseed` | `core/project.py`, `_register_day_files` |
| `io` | `record_json` | `sidecar` | `io:record_json:{ID}:{папка}` | `*_record.json`; `meta` = `line`, `point`, `lat_deg`, `lon_deg`, `continuity_gaps_block` из `bin_layout`, если есть | то же |
| `io` | `record_log` | `sidecar` | `io:record_log:{ID}:{папка}` | `*_record.log` | то же |
| `io` | `map_csv` | `field_from_bin` | `io:map:bin_field_nodes` | `maps/bin_field_nodes.csv`; `meta.source = allseis_bin_block_gnss`, `crs = EPSG:4326` | `core/io_ingest/bin_map.py`, `register_bin_map_csv` |
| `io` | `map_csv` | `field_from_r2` | `io:map:r2_field_nodes` | `maps/r2_field_nodes.csv`; `meta.source = allseis_r2_layout` | `core/io_ingest/r2_map.py`, `register_r2_map_csv` |
| `io` | `mseed` | `calibration` | `io:mseed:{ID}:{дата}:{имя}` | сутки, вошедшие в сессию сверки; `meta.calib_session` | `core/calib/sync.py`, `sync_calib_index` |
| `cal` | `protocol_json` | `calibration` | `cal:protocol:{session_id}` | `calib/<сессия>/protocol.json` | то же |
| `traj` | `survey_csv` / `survey_params` / `trajectory_csv` / `sleeves_csv` | `primary` / `sidecar` / `derived` / `derived` | `traj:{kind}` | `trajectory/*.csv`, `params.json` | `core/trajectory/project_io.py`, `save_inclinometry` |
| `snr` | `snr_run` | `channel_snr` | `snr:run:{run_id}` | `process/snr/…/result.json`; `meta` — канал, дата, SNR, параметры | `core/view/snr_store.py`, `save_run` |

Читатели индекса: `core/view/wiggle.py` (`list_ids_indexed` — `kind="mseed"` под выбранным корнем, иначе обход папок); `core/calib/catalog.py` (t0/t1 записи из `kind="mseed"`, иначе `record.json`/шапка).

> **⚠ Расхождение (пометка сверки в SQLite не перезаписывается).** `ProjectContext.register_asset` сначала ищет строку по `rel_path` и **сразу возвращает её `id`, если размер файла не изменился** — без UPDATE. Поэтому `sync_calib_index`, регистрируя уже проиндексированный MiniSEED с `role="calibration"`, на практике **не меняет** `role="primary"`, `t0/t1` и `meta`. CAL-001 §2 и §7 обещают, что синхронизация ставит `asset.role = calibration` и повторная синхронизация перезаписывает метку. Фактически исключение суток из обработки работает через файл-маркер `.fractpoint-calib` (`core/calib/tag.py`, `core/process/catalog.py`), а не через SQLite. То же правило «не обновлять при том же размере» касается любых повторных регистраций (`traj`, `map_csv`).

### 4.2. База карты `maps/project.sqlite`

Источник: `core/cartography/store.py`, `SCHEMA`, `MapProjectStore._init_schema`.

Соединение: `sqlite3.connect` без явного `timeout` (умолчание sqlite3), `PRAGMA foreign_keys = ON`. При открытии: `executescript(SCHEMA)`; если таблицы пусты — вставляются `schema_version(1)`, `project_meta(1, 'Проект', …)`, `wellhead(1, 'Устье', 'local', 0, 0, 0)`, `map_settings(1, 'local')`.

#### `schema_version`

| Колонка | Тип |
|---------|-----|
| `version` | INTEGER NOT NULL |

Одна строка `1`. Код апгрейда схемы отсутствует.

#### `project_meta`

Та же структура, что в ядре (§4.1), но `name` ПО УМОЛЧАНИЮ `'Проект'`.

#### `wellhead` (одна строка, `id = 1`)

| Колонка | Тип | Ограничения / умолчание |
|---------|-----|-------------------------|
| `id` | INTEGER | PK, `CHECK (id = 1)` |
| `name` | TEXT | NOT NULL ПО УМОЛЧАНИЮ `'Устье'` |
| `crs` | TEXT | NOT NULL |
| `x`, `y` | REAL | NOT NULL |
| `z` | REAL | NOT NULL ПО УМОЛЧАНИЮ 0 |
| `lon_wgs84`, `lat_wgs84` | REAL | — |
| `elev_m` | REAL | — (в `set_wellhead` не пишется) |

#### `map_pack` — зарегистрированные подложки

| Колонка | Тип | Умолчание |
|---------|-----|-----------|
| `id` | INTEGER PK AUTOINCREMENT | |
| `name` | TEXT NOT NULL | |
| `kind` | TEXT NOT NULL | |
| `file_path` | TEXT NOT NULL | |
| `format` | TEXT NOT NULL | `'mbtiles'` |
| `crs` | TEXT NOT NULL | `'EPSG:3857'` |
| `min_zoom`, `max_zoom` | INTEGER | |
| `lon_min`, `lat_min`, `lon_max`, `lat_max` | REAL | |
| `center_lon`, `center_lat`, `radius_m` | REAL | |
| `source`, `version_label` | TEXT | |
| `is_active` | INTEGER NOT NULL | 1 |
| `created_at` | TEXT NOT NULL | |

#### `map_feature` — объекты карты

| Колонка | Тип | Умолчание / смысл |
|---------|-----|-------------------|
| `id` | INTEGER PK AUTOINCREMENT | |
| `stable_key` | TEXT UNIQUE | ключ идемпотентного вставка или обновление |
| `name` | TEXT NOT NULL | |
| `geom_type` | TEXT NOT NULL | `point` / `line` / `polygon` (по MAP-001; CHECK в схеме нет) |
| `crs` | TEXT NOT NULL | СК вершин |
| `source` | TEXT NOT NULL | `'manual'` |
| `is_visible` | INTEGER NOT NULL | 1 |
| `z_order` | INTEGER NOT NULL | 0 |
| `style_json`, `props_json` | TEXT | |
| `created_at`, `updated_at` | TEXT NOT NULL | |

#### `map_vertex`

| Колонка | Тип | Ограничения |
|---------|-----|-------------|
| `id` | INTEGER PK AUTOINCREMENT | |
| `feature_id` | INTEGER NOT NULL | FK → `map_feature(id)` ON DELETE CASCADE |
| `seq` | INTEGER NOT NULL | порядок вершины |
| `x`, `y` | REAL NOT NULL | |
| `z` | REAL | |

`UNIQUE (feature_id, seq)`; индекс `idx_vertex_feature(feature_id)`.

#### `map_settings` (одна строка)

| Колонка | Тип | Умолчание |
|---------|-----|-----------|
| `id` | INTEGER PK, `CHECK (id = 1)` | |
| `display_crs` | TEXT NOT NULL | `'local'` |
| `last_center_x`, `last_center_y` | REAL | |
| `last_zoom` | REAL | |
| `show_labels`, `show_scalebar` | INTEGER NOT NULL | 1 |
| `detail_radius_m` | REAL NOT NULL | 10000 |

> **⚠ Расхождение (MAP-001 §10.2).** В постановке `map_settings.display_crs` ПО УМОЛЧАНИЮ `'EPSG:3857'` и колонки `last_center_lon/last_center_lat`; в коде — ПО УМОЛЧАНИЮ `'local'` и `last_center_x/last_center_y`. Индексы `idx_feature_type` и `idx_feature_source` из постановки в коде не создаются.

---

## 5. Программный интерфейс проекта (`core/project.py`)

| Функция / класс | Что делает | Примечания |
|-----------------|------------|------------|
| `create_project(parent, name) -> Project` | создаёт `parent/<name>/`, пишет маркер, подкаталоги, инициализирует SQLite | `ProjectError`, если `parent` не каталог или папка уже есть |
| `load_project(path) -> Project` | читает маркер, досоздаёт подкаталоги, `_init_sqlite` | `path` — именно корень, вверх не ищет |
| `find_project_root(path) -> Path \| None` | поиск корня вверх от файла/папки | |
| `is_project_dir(path) -> bool` | проверка маркера | |
| `open_context(project_or_path) -> ProjectContext` | открывает соединение с `project.sqlite` | контекстный менеджер (`with … as ctx`) |
| `ProjectContext.rel(path)` / `.abs(rel)` | перевод путей; вне корня и `..` — `ProjectError` | в БД хранятся только относительные пути |
| `ProjectContext.register_asset(path, *, module, kind, role, device_id, t0, t1, uid, meta) -> int` | вставка или обновление в `asset` по `rel_path` | файл должен существовать; при том же размере — ранний возврат без обновления (⚠ §4.1); `sha256` не считается |
| `ProjectContext.list_assets(*, kind, module, device_id)` | выборка, сортировка по `rel_path` | |
| `ProjectContext.checkpoint()` | `PRAGMA wal_checkpoint(TRUNCATE)`, ошибки глушатся | вызывается перед упаковкой |
| `notify_waveforms_written(day_dir)` | регистрирует файлы одной папки суток | тихий no-op вне проекта; ошибки SQLite/OS глушатся |
| `sync_waveforms_index(out_root) -> int` | обходит `out_root` (`rglob("*.mseed")`), регистрирует файлы каждой папки суток; возвращает число MiniSEED | вызывается кнопкой в `app/io_ingest_window.py` |
| `pack_project(project, zip_path)` / `unpack_project(zip_path, dest_parent)` | архив проекта (§6) | |

Регистрация по папке суток (`_register_day_files`): `*.mseed` → `kind=mseed`, `*_record.json` → `record_json`, `*_record.log` → `record_log`; `device_id` = имя родительской папки. PNG, `.jsonl` и маркер сверки не индексируются. Папки окон импорта `window_…` тоже попадают в индекс, если в них есть `.mseed` (обход по `rglob`).

---

## 6. Упаковка и распаковка

Источник: `core/project.py`, `pack_project`, `unpack_project`, `_should_skip_pack`, `_SKIP_DIR_NAMES`, `_SKIP_SUFFIXES`, `_SKIP_NAME_TAILS`.

`pack_project` делает `checkpoint()`, затем кладёт в ZIP (DEFLATED) все файлы проекта под префиксом `<project.name>/`.

**Исключается** (проверка по пути в нижнем регистре):

| Правило | Значение |
|---------|----------|
| папки в пути | `__pycache__`, `.pytest_cache` |
| расширения | `.sgy`, `.bin` |
| окончания имени | `_waveform.png`, `_spectrogram.png` (контроль качества PNG импорта) |
| служебные SQLite | `*-wal`, `*-shm`, `*-journal` |

**Попадает всё остальное**: MiniSEED, `_record.json/.log`, обе `project.sqlite`, маркеры `.fractpoint-calib`, `process/`, `calib/` (включая PNG сверки), `maps/` (включая `.mbtiles`), `trajectory/`.

Префикс в архиве — `name` из маркера, а не имя папки; если они различаются, при распаковке получится папка с именем из маркера.

`unpack_project`: ищет в архиве `fractpoint.json` с минимальной глубиной; маркер в корне архива без папки — ошибка; если `dest_parent/<верхняя папка>` уже существует — ошибка; иначе `extractall(dest_parent)` и `load_project`. После распаковки контроль качества PNG отсутствуют — их можно пересчитать из MiniSEED (правило пропуск в `convert.should_skip`, см. `data-formats.md`).

---

## 7. Правила конкурентного доступа

Собрано из кода и строк документации; единого механизма блокировок между процессами нет.

| Правило | Источник |
|---------|----------|
| Внутри процесса `register_asset` сериализуется `threading.Lock` (`_DB_LOCK`); между процессами — только `timeout=30.0` SQLite | `core/project.py` |
| `notify_waveforms_written` не вызывать из пула потоков импорта — только после пакета | `core/project.py`, строка документации |
| Импорт сам в SQLite не синхронизирует MiniSEED: после прогона пишет в журнал «Синхронизация с БД проекта — кнопка … (сама не выполняется)»; индекс обновляет `sync_waveforms_index` по кнопке | `core/io_ingest/pipeline.py` (конец `run_ingest`), `app/io_ingest_window.py` |
| Исключение: в конце `run_ingest` (в вызывающем потоке, не в воркерах) регистрируются `maps/*_field_nodes.csv` | `core/io_ingest/pipeline.py` |
| фоновые процессы контроля качества получают только пути и числа (без `Stream`), общаются через slot-каталог | `core/io_ingest/qc_pool.py`, `qc_worker.py` |
| Сверка: «SQLite — только отсюда, не из воркеров» — запись в БД только в `sync_calib_index`, по кнопке | `core/calib/sync.py`, строка документации |
| Запись MiniSEED сериализуется `threading.Lock` (libmseed не потокобезопасна) | `core/io_ingest/mseed_io.py`, `_WRITE_LOCK` |

---

## 8. Версионирование и миграции

| Уровень | Что есть в коде | Чего нет |
|---------|-----------------|----------|
| Формат проекта | `fractpoint.json.schema = 1` | проверки/апгрейда по значению |
| База ядра | `schema_migrations(kernel, 1)`; все DDL — `CREATE … IF NOT EXISTS` | механизма применения миграций версии > 1 |
| База карты | `schema_version = 1` | кода апгрейда |
| Модули | — | собственных записей в `schema_migrations` |

Практически: добавление таблицы через `CREATE TABLE IF NOT EXISTS` безопасно для старых проектов; изменение колонок существующих таблиц потребует написать механизм миграций — в коде его пока нет.

---

## 9. История

| Дата | Версия | Изменение |
|------|--------|-----------|
| 2026-09-24 | 0.1 | Первая редакция по коду `core/project.py`, `core/cartography/store.py` и вызовам `register_asset` |
