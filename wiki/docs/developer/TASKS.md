# FractPoint — список задач реструктуризации

| | |
|---|---|
| **Версия** | 0.1 · 25.09.2026 |
| **Статус** | рабочий список задач; порядок согласован владельцем (план из 8 шагов) |
| **База** | коммит `90e5c69` («Сверка v0.4.1, SNR/спектр/FilterPicker; карточки синхронизированы.») |
| **Связанные** | [project-format.md](project-format.md), [data-formats.md](data-formats.md), `docs/modules/*.md`, `AGENTS.md` |

## Зачем этот файл

Код FractPoint вырос быстрее, чем его договорённости. Пути и имена файлов собираются строками в разных пакетах. Постановки (`docs/modules/`) местами описывают то, чего нет в коде, а местами расходятся с кодом. Между пакетами `core/` есть циклические импорты. Параметры прогонов не сохраняются. Список задач разбивает реструктуризацию на маленькие однозначные шаги. Каждый шаг можно выполнить одной сессией и проверить по критериям приёмки.

Порядок фаз: **0–1** (базовая линия, разделение «постановка / факт») → **2** (контракты и тесты вместе) → **3–5** (по пакетам: сначала `calib` и `process`, затем остальные, затем БД) → **6** (правила и CI).

## Как пользоваться списком задач

1. **Одна задача — одна сессия.** Новая сессия на каждую задачу.
2. **Блок задачи вставлять дословно:** от заголовка `### FP-NNN` до строки «Сообщение коммита» включительно. Перед блоком — одна фраза: «Выполни задачу ниже. Общие правила — в разделе "Правила для исполнителя" файла docs/developer/TASKS.md».
3. **Исполнитель останавливается на «Критериях приёмки».** Он проверяет каждый пункт, отчитывается списком «пункт → выполнено / не выполнено + вывод команды» и ждёт. Коммит (сообщение из блока) делает владелец или исполнитель по явной команде владельца после отчёта.
4. **Задачи с тегом [DECISION] кода не меняют.** Исполнитель может только подготовить в ответе справку по вариантам. Решение владелец записывает сам — в строку «Решение владельца» этого файла или в ADR (`docs/decisions/`). Зависимые задачи до этого не начинаются.
5. Задачи идут по порядку сводной таблицы в конце. Колонка «Зависит от» — жёсткая.

### Правила для исполнителя (общие для всех задач)

- Менять только файлы из раздела «Файлы → изменить / создать». Всё, что в «не трогать», и всё, что не названо, — не менять.
- графический интерфейс не запускать (`python -m app …` запрещён). Проверка — только `pytest` и `grep`/`python -c` без Qt-окон.
- Тесты запускать так: `QT_QPA_PLATFORM=offscreen python -m pytest tests -q`. Если задача называет конкретные файлы — сначала их, потом весь `tests/`.
- Номера строк в «Контексте» даны на коммит `90e5c69` и могут сдвинуться. Искать по имени функции (`grep -n "def имя" файл`). На машине разработчика `rg` не установлен, пользоваться `grep -rn`.
- Если факт из «Контекста» не подтверждается кодом — **остановиться и сообщить**, не «чинить по смыслу».
- Не менять методику счёта (пороги, формулы, статусы), если это прямо не сказано в задаче. Такое — только через [DECISION].
- Имена существующих тестов не переименовывать. Новые тестовые файлы помечены в задачах как **(новый)**.
- Не делать `git push`, `git commit --amend`, `reset --hard`, rebase.
- Устойчивые идентификаторы формата не переименовывать: `fractpoint.json`, `fractpoint-project` (`core/project.py`), `.fractpoint-calib` (`core/calib/tag.py`), `tr.stats.fractpoint`. От них зависят уже созданные проекты.

## Легенда тегов

У задачи 1–2 тега.

| Тег | Значение |
|---|---|
| **[CHORE]** | Обслуживание репозитория без изменения поведения кода: зависимости, `.gitignore`, git-теги, уборка файлов. |
| **[DOCS]** | Документация и строки документации. Исполняемый код по поведению не меняется. |
| **[DECISION]** | Нужно решение владельца (методика, именование, формат). Исполнитель код не пишет, только готовит варианты. Реализация — отдельной задачей. |
| **[TEST]** | Новые или изменённые тесты. Падающий тест на известная ошибка помечается `xfail(strict=True)` до исправления. |
| **[FIX]** | Исправление ошибки. Поведение меняется ровно до описанного в задаче. |
| **[REFACTOR]** | Перестройка без изменения поведения. Все проверки проходят до и после; форматы файлов на диске не меняются. |
| **[ARCH]** | Изменение границ: новые пакеты и модули, перенос между слоями, схема БД, механизм миграций. |
| **[FEAT]** | Новая функциональность, например новые файлы в проекте на диске (`run.json`, `qc_meta.json`). |
| **[CI]** | Автоматические проверки (GitHub Actions, скрипт проверок). |

## Целевые слои (для фаз 2–5)

```text
L0 base      core/contracts/ (новый), core/textnum.py, core/project.py
L1 domain-1  core/io_ingest, core/crs, core/pick, core/velocity
L2 domain-2  core/process, core/trajectory, core/location
L3 domain-3  core/calib, core/cartography, core/view
L4 links     core/links/ (новый) — связки между доменами (траектория → карта)
L5 app       app/
```

Пакет может импортировать только пакеты более низкого слоя (и разрешённые рёбра из `tests/test_layers.py`, задача FP-019). `core/` никогда не импортирует `app/`. Импорты под `if TYPE_CHECKING:` не считаются.

---

## Фаза 0 — Базовая линия

### FP-001 · Зафиксировать базовую линию тестов и поставить git-тег

- **Теги:** [CHORE]
- **Зависит от:** —
- **Цель:** Знать, какие проверки проходят до реструктуризации, и иметь точку отката.
- **Контекст:**
  - Правки документации (`docs/developer/project-format.md`, `data-formats.md`, карточки) уже вошли в коммит `90e5c69`. Отдельно коммитить их не нужно.
  - Тегов в репозитории нет (`git tag` пуст).
  - Тесты лежат в `tests/` (33 файла `test_*.py`). `tests/test_sverka_ae390_sgy.py` и `tests/for_modulus/` git не отслеживает.
  - Неотслеживаемые пути: `AGENTS.md`, `brand/tng/url.html`, `deploy/SampleData/`, `deploy/foreign_code/SeismTomo/`, `deploy/logs/`, `docs/reports/`, `field_data/`, `recearch/`, `speckit/`, `tests/for_modulus/`, `tests/test_sverka_ae390_sgy.py`. В этой задаче их не трогать (см. FP-003).
- **Что сделать:**
  1. `git status --porcelain` — убедиться, что нет изменённых (M) отслеживаемых файлов. Если есть — остановиться и сообщить.
  2. Выполнить `QT_QPA_PLATFORM=offscreen python -m pytest tests -q -rA --ignore=tests/for_modulus 2>&1 | tee /tmp/fp_baseline.txt`.
  3. Создать `docs/developer/BASELINE.md`: дата (МСК), хеш `git rev-parse --short HEAD`, версия Python, команда запуска, итог (passed/failed/skipped/errors), таблица «файл теста → pass/fail/пропуск». Для каждого упавшего теста — одна строка причины из вывода pytest. Отдельно отметить, что `tests/test_sverka_ae390_sgy.py` не отслеживается git.
  4. Упавшие тесты **не чинить**.
- **Файлы:** создать `docs/developer/BASELINE.md`; не трогать всё остальное.
- **Критерии приёмки:**
  - `docs/developer/BASELINE.md` существует, в нём есть хеш коммита и итоговая строка pytest.
  - Число тестов в таблице совпадает с итогом pytest.
  - `git status --porcelain` показывает только новый `docs/developer/BASELINE.md` (плюс прежние неотслеживаемые пути).
  - После коммита владелец ставит тег: `git tag -a baseline-restructure-0 -m "База перед реструктуризацией"`. Исполнитель тег не ставит, только печатает команду.
- **Вне рамок:** исправление упавших тестов, уборка неотслеживаемых файлов.
- **Сообщение коммита:** `chore: record test baseline before restructuring`

### FP-002 · Добавить threadpoolctl в requirements.txt

- **Теги:** [CHORE]
- **Зависит от:** FP-001
- **Цель:** Зависимость, которую код реально использует, должна быть объявлена.
- **Контекст:** `core/io_ingest/convert.py:82` — `from threadpoolctl import threadpool_limits` внутри `try`. Без пакета ограничение потоков BLAS в контроль качества молча не работает. В `requirements.txt` пакета нет. На машине разработчика стоит `threadpoolctl 3.5.0`.
- **Что сделать:**
  1. В `requirements.txt` после строки `scipy>=1.10` добавить `threadpoolctl>=3.1  # ограничение потоков BLAS в QC (core/io_ingest/convert.py)`.
- **Файлы:** изменить `requirements.txt`; не трогать `core/io_ingest/convert.py`.
- **Критерии приёмки:** `grep -n "threadpoolctl" requirements.txt` находит одну строку; `python -c "import threadpoolctl"` без ошибок.
- **Вне рамок:** закрепление версий остальных пакетов.
- **Сообщение коммита:** `chore(deps): declare threadpoolctl used by QC ingest`

### FP-003 · Артефакты сборки и неотслеживаемые файлы: что хранить в git

- **Теги:** [DECISION], [CHORE]
- **Зависит от:** FP-001
- **Цель:** Решить, что из лежащего в корне и неотслеживаемого — часть репозитория, а что удалить или вынести.
- **Контекст (проверено):**
  - `.gitignore` уже исключает `*.zip`, `node_modules/`, `build/`, `dist/`, `dist_packs/`, `projects/`, `out/`. `git ls-files` не содержит ни zip-архивов, ни `node_modules`. **В git этих артефактов нет**, они лежат только на диске.
  - В корне на диске 7 zip-сборок (~10 МБ): `FractPoint_Inclinometry_Windows_build_20260821.zip`, `FractPoint_Windows_build_20260824*.zip` (4 шт.), `…_20260829_iobin.zip`, `…_20260831_io.zip`.
  - Каталоги `node_modules`: `docs/architecture/node_modules`, `docs/reports/node_modules` (плюс копии внутри `dist_packs/`).
  - Отслеживаются, но похожи на мусор: `test.csv`, `vsp1Pkh.csv` в корне.
  - `tests/for_modulus/` содержит полевые бинарники (`*.sgy`, `*.7z`, `*.zip`, `*.mseed`, PNG) — коммитить целиком нельзя.
  - **Не отслеживается `AGENTS.md`** — инструкции агента (сверка цели, фон до ГРП). Также не отслеживаются `recearch/`, `speckit/`, `tests/for_modulus/`, `tests/test_sverka_ae390_sgy.py`, `docs/reports/`, `field_data/`, `deploy/logs/`, `deploy/SampleData/`, `deploy/foreign_code/SeismTomo/`, `brand/tng/url.html`.
- **Вопросы владельцу:**
  1. zip-сборки в корне: удалить / перенести в `dist_packs/` / оставить?
  2. `docs/architecture/node_modules`, `docs/reports/node_modules`: удалить (восстанавливаются `npm ci` по `package-lock.json`)?
  3. `test.csv`, `vsp1Pkh.csv`: `git rm` / перенести в `tests/fixtures/` / оставить?
  4. Добавить в git `AGENTS.md`? (Нужно для FP-038.)
  5. `recearch/`: отслеживать (свободная зона исследований, FP-038) или добавить в `.gitignore`? То же для `speckit/`, `tests/for_modulus/`, `tests/test_sverka_ae390_sgy.py`, `docs/reports/`.
  6. `field_data/`, `deploy/logs/`, `deploy/SampleData/`: в `.gitignore`?
- **Решение владельца:** ______
- **Что сделать (после решения, отдельной сессией):** выполнить ровно записанное решение: `git rm`/`mv`/правка `.gitignore`/`git add` перечисленных путей.
- **Файлы:** изменить `.gitignore` (если решено); остальное — по решению.
- **Критерии приёмки:** `git status --porcelain` не содержит путей, по которым принято решение «игнорировать»; `git ls-files | grep -E "\.zip$|node_modules"` пусто.
- **Вне рамок:** содержимое `recearch/` и `speckit/`.
- **Сообщение коммита:** `chore: tidy repo root and track agent instructions`

### FP-004 · Единое написание имени продукта

- **Теги:** [DECISION]
- **Зависит от:** —
- **Цель:** Одно имя продукта во всех строках интерфейса и документации.
- **Контекст (подсчёт по `grep -rn`):**
  - «FractPoint» — 64 вхождения в `*.py` (больше всего: `app/launcher.py` 7, `app/map_window.py` 6, `app/main_window.py` 6, `app/brand.py` 6, `core/project.py` 5 — в текстах ошибок) и 24 в `docs/`.
  - «FractPoint» — 1 в коде (`core/__init__.py`: `"""FractPoint core library."""`) и 45 в `docs/` и `README.md`, включая имена файлов `docs/architecture/FractPoint_*.pdf|pptx|tex` и `FractPoint_Inclinometry.spec`.
  - Исходный код хранится в закрытом репозитории (доступ по приглашению).
  - Идентификаторы формата в нижнем регистре (`fractpoint.json`, `fractpoint-project`, `.fractpoint-calib`, `stats.fractpoint`) — это данные на диске, а не бренд.
- **Вопросы владельцу:**
  1. Имя продукта: `<ИМЯ_ПРОДУКТА>` = FractPoint или FractPoint? **Решение за владельцем.**
  2. Переименовывать ли идентификаторы формата? Рекомендация: **нет** (сломаются существующие проекты). Если да — нужна отдельная задача с чтением старого имени.
- **Решение владельца:** ______
- **Файлы:** нет (только решение).
- **Критерии приёмки:** строка «Решение владельца» заполнена.
- **Вне рамок:** переименование.
- **Сообщение коммита:** — (нет коммита)

### FP-005 · Применить выбранное имя продукта в интерфейсе-строках и документации

- **Теги:** [CHORE]
- **Зависит от:** FP-004
- **Цель:** Везде одно имя `<ИМЯ_ПРОДУКТА>` из решения FP-004.
- **Контекст:** см. FP-004. Второе написание дальше называется `<ДРУГОЕ_ИМЯ>`.
- **Что сделать:**
  1. `grep -rn "<ДРУГОЕ_ИМЯ>" --include=*.py app core scripts tests` — заменить в строках, строках документации и комментариях на `<ИМЯ_ПРОДУКТА>`.
  2. То же в `README.md` и `docs/**/*.md` (кроме истории изменений в таблицах «История» — там оставить как было).
  3. Имена файлов (`docs/architecture/FractPoint_*`, `*.spec`, скрипты упаковки `scripts/pack_*.sh`, `scripts/build_executable.*`) **не переименовывать**. Выписать их в отчёт.
- **Файлы:** изменить найденные `*.py` и `*.md`. В `core/project.py` менять только слово-бренд в текстах сообщений, константы `FORMAT` и `MARKER` не трогать. Не трогать `core/calib/tag.py` (`CALIB_MARK`), любые `stats.fractpoint` и имена файлов.
- **Критерии приёмки:**
  - `grep -rn "<ДРУГОЕ_ИМЯ>" --include=*.py app core scripts tests` → 0 строк.
  - `grep -rn "fractpoint.json\|fractpoint-project\|\.fractpoint-calib" core` — вхождения на месте (не изменены).
  - `QT_QPA_PLATFORM=offscreen python -m pytest tests -q` — не хуже `BASELINE.md`.
- **Вне рамок:** переименование файлов и репозитория.
- **Сообщение коммита:** `chore: use single product name <ИМЯ_ПРОДУКТА> in UI and docs`

---

## Фаза 1 — Разделить «постановку» и «факт»

Принцип фазы: **карточка `docs/modules/*.md` — это постановка (что хотим)**. Факт о форматах и путях описан в `docs/developer/project-format.md` и `data-formats.md`, решения — в `docs/decisions/`. Если постановка расходится с кодом, код без задачи не правится: требование получает статус «частично» или «не реализовано» и ссылку на задачу или ADR.

### FP-006 · Каталог docs/decisions/, шаблон ADR и ADR-0001 «Сверка: эталон — медиана парка»

- **Теги:** [DOCS]
- **Зависит от:** FP-001
- **Цель:** Завести место для архитектурных и методических решений и записать первое — фактическое устройство эталона сверки.
- **Контекст:**
  - `core/calib/session.py`, `run_match` (строки ~355–515): RMS — к медиане чисел (`db_vs_median(r, med_rms[ch])`); γ² — `mean_coherence(bg, med_tr[ch], …)`, медианная трасса `_median_of_traces`; Δt и знак Z — к медиане окна удара (`_window_medians`) с геометрической поправкой `_geom_delay_s(xy, shot_xy, did, ref_id, v_near)`; без окон знак считается против `virt[ch]` из `pick_reference_node` (`core/calib/reference.py`).
  - `ref_id` (эталон-нод) выбирает `pick_reference_node(banded, fs_w, assigned=assigned_ref)`. Он нужен для окон, score, графиков и геометрической поправки, но не как трасса для γ².
  - CAL-001 §2 (строки 32, 55–57) и §4 (строка 102) это уже описывают. **Устарели** строки документации: `core/calib/__init__.py:1` («Эталон формы — один нод») и `core/calib/session.py:1` («C/Δt/знак — к выбранному ноду»). Их правит FP-015.
- **Что сделать:**
  1. Создать `docs/decisions/README.md`: назначение, правило имени `ADR-NNNN-kebab-title.md`, статусы (`предложено` / `принято` / `заменено ADR-NNNN` / `отклонено`), таблица-указатель ADR.
  2. Создать `docs/decisions/ADR-template.md` с разделами: Статус, Дата, Контекст, Решение, Последствия, Альтернативы, Ссылки на код.
  3. Создать `docs/decisions/ADR-0001-calib-reference-median.md` (статус «принято», фиксирует текущий код): что к чему сравнивается (RMS, γ², Δt, знак Z, N/E), роль эталон-нода, ссылки на функции выше. Перед записью **прочитать** `run_match` и подтвердить каждую строку. Если код отличается от «Контекста» — остановиться.
  4. Добавить ADR-0001 в таблицу `docs/decisions/README.md`.
- **Файлы:** создать `docs/decisions/README.md`, `docs/decisions/ADR-template.md`, `docs/decisions/ADR-0001-calib-reference-median.md`; не трогать `core/`, `docs/modules/`.
- **Критерии приёмки:** три файла существуют; `grep -n "mean_coherence\|_window_medians\|pick_reference_node" docs/decisions/ADR-0001-calib-reference-median.md` находит все три; `git status --porcelain` показывает только `docs/decisions/`.
- **Вне рамок:** правка строк документации (FP-015), изменение методики.
- **Сообщение коммита:** `docs(adr): add decisions log and ADR-0001 calib median reference`

### FP-007 · ADR-0002 «Две SQLite-базы проекта»

- **Теги:** [DOCS], [DECISION]
- **Зависит от:** FP-006
- **Цель:** Записать факт двух баз и получить решение владельца: оставить две или объединить.
- **Контекст:**
  - База ядра `<проект>/project.sqlite`: `core/project.py` (`KERNEL_SQL`: `schema_migrations`, `project_meta`, `asset`, `asset_link`), доступ через `ProjectContext` и `open_context`.
  - База карты `<проект>/maps/project.sqlite`: `core/cartography/store.py` (`MapProjectStore`, своя таблица `schema_version`, `wellhead`, `map_pack`, `map_feature`, `map_vertex`, `map_settings`). Открывают её `app/map_window.py:453` и `core/trajectory/project_io.py:161`.
  - Разные механизмы версий: `schema_migrations(module, version)` против `schema_version(version)`. Подробности — `docs/developer/project-format.md` §4, §8.
- **Что сделать:**
  1. Создать `docs/decisions/ADR-0002-two-sqlite-databases.md` со статусом «предложено»: факт, плюсы и минусы, варианты (A — оставить две, общий механизм миграций (FP-035/036); B — перенести таблицы карты в ядро с префиксом `map_`), рекомендация A.
  2. Добавить строку в `docs/decisions/README.md`.
- **Вопрос владельцу:** A или B? **Решение за владельцем.**
- **Решение владельца:** ______ (после решения владелец меняет статус ADR на «принято»)
- **Файлы:** создать `docs/decisions/ADR-0002-two-sqlite-databases.md`; изменить `docs/decisions/README.md`.
- **Критерии приёмки:** файл существует; в нём есть оба пути к базам и имена обеих таблиц версий.
- **Вне рамок:** любые изменения схем.
- **Сообщение коммита:** `docs(adr): ADR-0002 two sqlite databases (proposed)`

### FP-008 · Куда писать экспорт: корневой exports/ или maps/exports/

- **Теги:** [DECISION]
- **Зависит от:** —
- **Цель:** Одно место для экспортов проекта.
- **Контекст:**
  - `core/project.py:25` — `SUBDIRS` создаёт корневой `exports/`, `Project.exports` (строка ~111).
  - Экспорт карты фактически идёт в `maps/exports/`: `core/cartography/models.py:101` (`… / "exports"` от корня карты), `app/map_window.py:681` (`objects.csv`) и `:866` (`pn.gpx`) — от `self._project_dir`, то есть от каталога карты `maps/`. Корневой `exports/` никто не пишет (см. `project-format.md` §3).
- **Вопрос владельцу:** A — всё в корневой `exports/<модуль>/`; B — экспорт у своего модуля (`maps/exports/`), корневой `exports/` убрать из `SUBDIRS`; C — оставить как есть и описать. **Решение за владельцем.**
- **Решение владельца:** ______
- **Файлы:** нет.
- **Критерии приёмки:** решение записано; если A или B — владелец заводит задачу реализации.
- **Вне рамок:** реализация.
- **Сообщение коммита:** —

### FP-009 · Легенда статусов требований и указатель модулей

- **Теги:** [DOCS]
- **Зависит от:** FP-006
- **Цель:** Единая форма «статус требования» для всех карточек; полный указатель модулей.
- **Контекст:**
  - `docs/modules/README.md` — таблица модулей. **Строки PROC-001 нет**, хотя есть `docs/modules/PROC-001-field-process.md` и команда `python -m app process`.
  - Ссылок на `docs/developer/project-format.md`, `data-formats.md`, `docs/decisions/` нет.
- **Что сделать:**
  1. В `docs/modules/README.md` добавить раздел «Статусы требований»: `реализовано` / `частично` / `не реализовано` / `отклонено`, правило «статус ставится по коду, с путём к функции или тесту; расхождение со спецификацией — ссылка на FP-NNN или ADR».
  2. Дать шаблон таблицы для карточек: `| Требование (US/§) | Статус | Где в коде / тест | Примечание |`.
  3. Добавить строку PROC-001 (краткое описание — из шапки `PROC-001-field-process.md`, команда `python -m app process`).
  4. Добавить раздел «Факт и решения» со ссылками на `../developer/project-format.md`, `../developer/data-formats.md`, `../decisions/README.md`, `../developer/TASKS.md`.
- **Файлы:** изменить `docs/modules/README.md`; не трогать карточки.
- **Критерии приёмки:** `grep -c "PROC-001" docs/modules/README.md` ≥ 1; `grep -n "не реализовано" docs/modules/README.md` находит легенду; ссылки на три документа есть.
- **Вне рамок:** статусы в самих карточках (FP-010…FP-013).
- **Сообщение коммита:** `docs(modules): requirement status legend, add PROC-001 to index`

### FP-010 · CAL-001: статусы требований, единицы BIN, дубль абзаца, ссылки на форматы

- **Теги:** [DOCS]
- **Зависит от:** FP-009
- **Цель:** Карточка сверки различает сделанное и задуманное и не противоречит коду.
- **Контекст:**
  - `docs/modules/CAL-001-sensor-match.md`, строки 298 и 300 — один и тот же абзац «Ось амплитуды на графиках сигнала…» дважды. В обоих: «BIN: отсчёты АЦП».
  - Факт: BIN в каталоге хранится в **мВ**. `core/io_ingest/bin_io.py`: `_unpack_millivolts` («Каталог — float32 мВ»), при чтении `segy_unit_from_code(3)` и `stamp_unit` (строки ~493–501).
  - §7 (строка 231): «если каталог не синхронизирован — пустой список, не "тихий" обход папок». Факт: `core/calib/catalog.py` `list_journal_records` обходит папки (`list_device_ids`/`list_mseed_days` + `peek_mseed_span`), SQLite не читает. Это расхождение; решение — FP-027.
  - §6 US-CAL-02c: `role=calibration` в SQLite не проставляется из-за раннего `return` в `ProjectContext.register_asset` (`core/project.py:194`). Исправление — FP-020.
  - US-CAL-08 (вердикт): `dt_ms` и часы на статус не влияют (`core/calib/session.py` `_verdict`). Решение — FP-021.
  - Каталог сессии и файлы описаны в `docs/developer/data-formats.md` §4.
- **Что сделать:**
  1. Удалить второй экземпляр абзаца (строка ~300). В оставшемся заменить «BIN: отсчёты АЦП» на «BIN: мВ (как SEG-Y AllSeis код 3, `core/io_ingest/bin_io.py`)».
  2. После §6 добавить раздел «Статус реализации» по шаблону FP-009 для US-CAL-01…US-CAL-10 и §7. Статус ставить только после проверки кода (`app/calib_window.py`, `core/calib/*`). Для US-CAL-02c — «частично, FP-020»; для US-CAL-08 — «частично, FP-021»; для §7 — «частично, FP-027».
  3. В §8 «Вход / выход» пересказ структуры файлов сессии заменить одной строкой со ссылкой на `../developer/data-formats.md` §4. Если в карточке есть файлы, которых нет в data-formats, — оставить их с пометкой «не реализовано».
  4. В таблицу «История» — строка от сегодняшней даты: «разделены постановка и факт».
- **Файлы:** изменить `docs/modules/CAL-001-sensor-match.md`; не трогать код.
- **Критерии приёмки:** `grep -c "Ось амплитуды на графиках сигнала" docs/modules/CAL-001-sensor-match.md` = 1; `grep -n "отсчёты АЦП" docs/modules/CAL-001-sensor-match.md` → 0 строк; есть раздел «Статус реализации» со ссылками на FP-020, FP-021, FP-027.
- **Вне рамок:** изменение методики, кода.
- **Сообщение коммита:** `docs(cal): status per requirement, BIN units in mV, drop duplicate paragraph`

### FP-011 · IO-001: версия, `.r2`, qc_meta.json, статусы

- **Теги:** [DOCS]
- **Зависит от:** FP-009
- **Цель:** Убрать внутренние противоречия карточки приёма данных и отметить нереализованное.
- **Контекст (`docs/modules/IO-001-field-ingest.md`):**
  - Строка 6: версия **v0.3.2**; строка 337 (таблица сводки): «Постановка IO-001 | **v0.3.1**».
  - Строка 320: «командная строка и (позднее) графический интерфейс». графический интерфейс уже есть: `app/io_ingest_window.py`, `python -m app io`.
  - `.r2`: строка 43 «Вход MiniSEED + `.r2` — Да, в v1» читается как обязательный; строки 23, 91, 99, 103, 154 — опционально. Код: `core/io_ingest/pipeline.py:66` `use_r2: bool = False  # раскладка опциональна`.
  - §6.1 (строки 173–191): `qc_meta.json` в папке суток «обязательно писать `time_scale` и offset». Код этот файл **не пишет** (`grep -rn qc_meta core app` пусто). Реализация — FP-031.
  - §6.1: `meta/stations_from_r2.csv`. Факт: `maps/r2_field_nodes.csv` и `maps/bin_field_nodes.csv` (`core/io_ingest/r2_map.py`, `bin_map.py`; `data-formats.md` §3).
- **Что сделать:**
  1. Строка 337: v0.3.1 → v0.3.2 (или удалить дублирующую строку версии, оставив шапку).
  2. Строка 320: «(позднее графический интерфейс)» → «графический интерфейс `app/io_ingest_window.py`».
  3. Строка 43: переформулировать — «поддерживается в v1; `.r2` опционален (флаг `use_r2`, по умолчанию выкл.)».
  4. В §6.1 `meta/stations_from_r2.csv` заменить на фактические `maps/r2_field_nodes.csv`, `maps/bin_field_nodes.csv`; у `qc_meta.json` пометить «не реализовано, FP-031».
  5. Добавить раздел «Статус реализации» (US-IO-* → статус) по шаблону FP-009.
  6. Раскладку каталога не пересказывать — ссылка на `../developer/data-formats.md` §2.
- **Файлы:** изменить `docs/modules/IO-001-field-ingest.md`.
- **Критерии приёмки:** `grep -n "v0\.3\.1" docs/modules/IO-001-field-ingest.md` — только в строках «История»; `grep -n "GUI later" …` → 0; `grep -n "stations_from_r2" …` → 0; есть «FP-031».
- **Вне рамок:** реализация `qc_meta.json`.
- **Сообщение коммита:** `docs(io): fix version and .r2 contradictions, mark qc_meta.json not implemented`

### FP-012 · PROC-001, VIEW-001, SNR-001, SPEC-001, PICK-001: статусы и ссылки на форматы

- **Теги:** [DOCS]
- **Зависит от:** FP-009
- **Цель:** Статусы требований и устранение противоречия цвета заливки.
- **Контекст:**
  - `docs/modules/VIEW-001-wiggle-profile.md`: строки 22 и 49 — положительные фазы **красные**; строка 117 (acceptance) — «чёрная заливка фазы». Код: `core/view/wiggle.py:13` `FILL_POS = "#C41E3A"` (красный), `FILL_NEG = "#1A5FB4"` (синий).
  - PROC-001: каталоги прогонов `bandpass_*`, `notch_*`, `ramanujan`, `window_*` (+ `_combined`), `stack`, суффиксы `_vN` (`core/process/ops.py` `unique_out_dir`). Параметры прогона не сохраняются (FP-028). Сутки сверки исключаются по маркеру (`core/process/catalog.py`).
  - SNR-001: `process/snr/<run_id>_<ID>_<ch>/result.json` и `<ID>_<date>_snr_runs.jsonl` рядом с mseed (`core/view/snr_store.py` `sidecar_path`, `save_run`).
  - PICK-001: `core/pick/filterpicker.py`, в `app/` не используется (сама карточка: «без интерфейса»).
- **Что сделать:**
  1. VIEW-001 строка 117: «чёрная заливка» → «красная заливка (`FILL_POS`)».
  2. В каждую из пяти карточек добавить раздел «Статус реализации» по шаблону FP-009 (проверять по коду).
  3. Пересказ путей и форматов заменить ссылками на `../developer/data-formats.md` §5 (PROC), §6.1 (VIEW), §6.2 (SNR).
- **Файлы:** изменить `docs/modules/PROC-001-field-process.md`, `VIEW-001-wiggle-profile.md`, `SNR-001-snr-tool.md`, `SPEC-001-spectrum-tool.md`, `PICK-001-filterpicker.md`.
- **Критерии приёмки:** `grep -n -i "чёрн" docs/modules/VIEW-001-wiggle-profile.md` → 0; в каждой из 5 карточек `grep -c "Статус реализации"` = 1.
- **Вне рамок:** изменение цвета в коде.
- **Сообщение коммита:** `docs(modules): status tables for PROC/VIEW/SNR/SPEC/PICK, fix fill colour`

### FP-013 · TRAJ-001, MAP-001, COMP-001, ARR-001, CORR-001, SIG-001 и устаревшие обзорные документы

- **Теги:** [DOCS]
- **Зависит от:** FP-009
- **Цель:** Статусы в оставшихся карточках; пометить устаревшие обзорные документы, чтобы исполнитель не брал их за истину.
- **Контекст:**
  - `docs/modules/ARR-001-array-design.md:388` ссылается на `core/array_design/` — такого каталога нет (`ls core`).
  - `docs/architecture/TARGET-ARCHITECTURE.md` расходится с фактическими пакетами `core/` (10 подпакетов: calib, io_ingest, cartography, trajectory, crs, process, view, location, velocity, pick).
  - `handoff_developer/` — пакет передачи от 12.08.2026, устарел.
  - Карточек CRS и LOC нет, хотя есть `core/crs/` и `core/location/`.
- **Что сделать:**
  1. Добавить «Статус реализации» в TRAJ-001, MAP-001, COMP-001, ARR-001, CORR-001, SIG-001. Постановки без кода — статус «не реализовано» по всем пунктам, одной строкой.
  2. ARR-001:388 — `core/array_design/` пометить «(пакета нет — не реализовано)».
  3. В начало `docs/architecture/TARGET-ARCHITECTURE.md` добавить блок «⚠ Целевая картина, не факт. Фактические слои — `docs/developer/TASKS.md` (раздел "Целевые слои"), форматы — `docs/developer/*.md`».
  4. В `docs/modules/README.md` добавить строку «CRS / LOC — карточек нет, код: `core/crs`, `core/location`».
  5. В начало `handoff_developer/README.md` (файл существует) добавить строку «⚠ Устарело (12.08.2026). Актуально: `docs/developer/`, `docs/modules/`, `docs/decisions/`».
- **Файлы:** изменить шесть карточек, `docs/architecture/TARGET-ARCHITECTURE.md`, `docs/modules/README.md`, `handoff_developer/README.md`.
- **Критерии приёмки:** `grep -n "array_design/" docs/modules/ARR-001-array-design.md` — только с пометкой «пакета нет»; `head -5 docs/architecture/TARGET-ARCHITECTURE.md` содержит «не факт».
- **Вне рамок:** написание карточек CRS и LOC.
- **Сообщение коммита:** `docs: status tables for remaining modules, mark stale overview docs`

### FP-014 · README.md: полный список команд запуска

- **Теги:** [DOCS]
- **Зависит от:** FP-001
- **Цель:** README перечисляет все подкоманды `python -m app`.
- **Контекст:**
  - `README.md` (строки ~19–22) перечисляет только `python -m app`, `python -m app.launcher`, `trajectory`, `map`.
  - `app/__main__.py` `main()` поддерживает: `launcher`, `trajectory`, `map`, `io`, `preview`, `process`, `cal`, `wiggle`, `snr`, `spectrum` и синонимы (`qc`, `ingest`, `calib`, `сверка`, `psd` …).
  - Синоним `"просмотр"` есть и у `preview` (строка ~31), и у `wiggle` (строка ~59). Срабатывает первый — `preview`.
- **Что сделать:**
  1. Заменить блок команд в `README.md` таблицей: команда → что открывает → карточка модуля. Синонимы брать дословно из `app/__main__.py`.
  2. Отдельной строкой отметить: «синоним `просмотр` открывает `preview` (дубль у `wiggle` недостижим)».
- **Файлы:** изменить `README.md`; не трогать `app/__main__.py`.
- **Критерии приёмки:** для каждого слова из строки `Использование: python -m app [...]` в `app/__main__.py` — `grep -c` в `README.md` ≥ 1.
- **Вне рамок:** правка синонимов в коде.
- **Сообщение коммита:** `docs(readme): list all app subcommands`

### FP-015 · Устаревшие строки документации calib, convert, units

- **Теги:** [DOCS], [FIX]
- **Зависит от:** FP-006
- **Цель:** Докстринги описывают то, что делает код (агенты читают их как спецификацию).
- **Контекст:**
  - `core/calib/__init__.py:1`: «Эталон формы — один нод; RMS/PSD — медиана чисел». Неверно, см. ADR-0001.
  - `core/calib/session.py:1`: «RMS к медиане чисел; C/Δt/знак — к выбранному ноду». Неверно, см. ADR-0001.
  - `core/io_ingest/convert.py:1–20`: «Allseis SEGY → MiniSEED»; примеры `python read_convert.py …`. Модуль обслуживает SEGY, MiniSEED и BIN через `core/io_ingest/pipeline.py` `run_ingest`; `read_convert.py` — прототип в `deploy/`.
  - `core/io_ingest/units.py` `bin_counts_unit()` (строка ~98): пометка «В каталоге старшие 24 бита (>>8)». Новый приём данных BIN пишет мВ (`bin_io.py`, `segy_unit_from_code(3)`); `bin_counts_unit` остаётся только для старых записей с `amplitude_unit_kind == counts` (`unit_from_mapping`).
- **Что сделать:**
  1. `core/calib/__init__.py:1` → «CAL-001: сверка парка. RMS, γ², Δt и знак Z — к поканальной медиане парка; эталон-нод — окна, score, графики (ADR-0001).»
  2. `core/calib/session.py:1` → то же по смыслу, со ссылкой на ADR-0001.
  3. Строка документации `core/io_ingest/convert.py`: первая строка — «Нарезка по суткам, запись MiniSEED и графики контроля качества для приёма данных IO-001 (SEGY / MiniSEED / BIN)». Примеры `python read_convert.py` заменить на «Точка входа — `core.io_ingest.pipeline.run_ingest`; прототип — `deploy/read_convert.py`». Нумерованный список «Улучшения…» оставить.
  4. `bin_counts_unit` — в `note` заменить фразу про «>>8» на «Устаревшая единица: только для записей, импортированных до v0.3.2 (сейчас BIN → мВ)». Поля `kind`/`key`/`label_ru` не менять.
- **Файлы:** изменить `core/calib/__init__.py`, `core/calib/session.py` (только строка документации модуля), `core/io_ingest/convert.py` (только строка документации модуля), `core/io_ingest/units.py` (только строка `note` в `bin_counts_unit`).
- **Критерии приёмки:** `grep -n "один нод\|к выбранному ноду" core/calib/*.py` → 0; `grep -n "read_convert.py" core/io_ingest/convert.py` → только упоминание `deploy/read_convert.py`; `grep -n ">>8" core/io_ingest/units.py` → 0; `python -m pytest tests/test_units.py tests/test_calib_match.py -q` зелёные.
- **Вне рамок:** любая логика.
- **Сообщение коммита:** `docs(core): align calib/convert/units docstrings with actual behaviour`

---

## Фаза 2 — Контракты и тесты (шаги 3 и 7 вместе)

`core/contracts/` — нижний слой (L0). Он импортирует только стандартную библиотеку (и при необходимости `core.textnum`). В нём: построители путей и имён, константы ролей, dataclass'ы файлов-контрактов. Пакеты переводятся на contracts по одному в фазах 3–4. В этой фазе только создаём и покрываем тестами.

### FP-016 · core/contracts: пути, имена файлов и константы ролей

- **Теги:** [ARCH]
- **Зависит от:** FP-001
- **Цель:** Одно место, где записано, как называются файлы и папки проекта и какие значения `module`/`kind`/`role` бывают в `asset`.
- **Контекст (сейчас имена собираются строками):**
  - `f"{node_id}_{date}_4C.mseed"`: `core/io_ingest/convert.py:325`, `:344`, `:671`; `core/process/ops.py:52`; `core/calib/synth.py:171`; `app/qc_catalog_view.py:159`.
  - Замена `_4C.mseed` на суффикс: `core/io_ingest/units.py:267` (`_record.json`), `core/calib/catalog.py:34–35` (`_record.json`), `core/view/snr_store.py:63–64` (`_snr_runs.jsonl`).
  - Регулярка каталожного файла: `core/io_ingest/discover.py:20` `r"^(.+)_\d{4}-\d{2}-\d{2}_4C\.mseed$"`.
  - `record.json` / `record.log`: `core/io_ingest/record_log.py:242–243`.
  - Сессия сверки: `app/calib_window.py:1482` `datetime.now(timezone.utc).strftime("cal_%Y%m%dT%H%M%SZ")`; `protocol.json`: `core/calib/sync.py:17`, `:40`; `app/calib_window.py:1518`.
  - Папки прогонов PROC: `core/process/ops.py:84` `bandpass_{fmin:g}-{fmax:g}`, `:111` `notch_{tag}`, `:141` `ramanujan`, `:183` `window_{name}`, `:213` `{nid}_window_4C.mseed`, `:266` `stack`.
  - CSV карты: `bin_field_nodes.csv` (`core/io_ingest/bin_map.py:63,65`), `r2_field_nodes.csv` (`core/io_ingest/r2_map.py:102`).
  - Роли в `asset` (`register_asset(module=…, kind=…, role=…)`): `io/mseed/primary`, `io/record_json/sidecar`, `io/record_log/sidecar` (`core/project.py` `_register_day_files`); `io/map_csv/field_from_bin` (`bin_map.py`); `io/map_csv/field_from_r2` (`r2_map.py`); `cal/protocol_json/calibration` и `io/mseed/calibration` (`core/calib/sync.py`); `snr/snr_run/channel_snr` (`core/view/snr_store.py`); `traj/<kind>/<role>` (`core/trajectory/project_io.py:88`). Сводка — `docs/developer/project-format.md` §4.1 «Известные сочетания».
- **Что сделать:**
  1. Создать пакет `core/contracts/` с `__init__.py` (реэкспорт публичных имён).
  2. `core/contracts/paths.py` **(новый)**: `DATE_FMT = "%Y-%m-%d"`; `MSEED_4C_SUFFIX = "_4C.mseed"`; `MSEED_4C_RE` (та же регулярка, что в `discover.py:20`); `device_day_dir(waveforms, device_id, date_str) -> Path`; `mseed_4c_name(device_id, date_str) -> str`; `record_json_name(...)`, `record_log_name(...)`; `RECORD_JSON_SUFFIX = "_record.json"` (для `glob`, как в `core/calib/clock.py:292`); `sidecar_for_mseed(mseed: Path, suffix: str) -> Path` (заменить хвост `_4C.mseed` на `suffix`; поведение для имени без хвоста — как в `calib/catalog.py` `_record_json_path`, **прочитать и повторить**); `calib_session_id(now: datetime) -> str` (`cal_%Y%m%dT%H%M%SZ`, UTC); константы `PROTOCOL_JSON = "protocol.json"`, `RUN_JSON = "run.json"`, `QC_META_JSON = "qc_meta.json"`, `MAPS_BIN_NODES_CSV`, `MAPS_R2_NODES_CSV`; имена папок PROC: `proc_bandpass_dir(fmin, fmax)`, `proc_notch_dir(tag)`, `PROC_RAMANUJAN = "ramanujan"`, `proc_window_dir(name)`, `PROC_STACK = "stack"`, `window_combined_mseed_name(nid)`. Строки — побайтно как в коде из «Контекста».
  3. `core/contracts/roles.py` **(новый)**: константы `MODULE_IO/CAL/SNR/TRAJ`, `KIND_MSEED/RECORD_JSON/RECORD_LOG/PROTOCOL_JSON/MAP_CSV/SNR_RUN`, `ROLE_PRIMARY/SIDECAR/CALIBRATION/FIELD_FROM_BIN/FIELD_FROM_R2/CHANNEL_SNR`. Значения — строки из «Контекста». Строка документации со ссылкой на `project-format.md` §4.1.
  4. `tests/test_contracts_paths.py` **(новый)**: для каждой функции — ожидаемая строка (например, `mseed_4c_name("000AE029", "2025-06-27") == "000AE029_2025-06-27_4C.mseed"`); `MSEED_4C_RE` совпадает с регуляркой из `core.io_ingest.discover` на 3 примерах; `calib_session_id(datetime(2026,9,24,21,6,0,tzinfo=timezone.utc)) == "cal_20260924T210600Z"`.
  5. Существующие модули **не менять**.
- **Файлы:** создать `core/contracts/__init__.py`, `core/contracts/paths.py`, `core/contracts/roles.py`, `tests/test_contracts_paths.py`; не трогать всё остальное.
- **Критерии приёмки:** `python -m pytest tests/test_contracts_paths.py -q` зелёный; `grep -rn "^from core\.\|^import core\." core/contracts` → 0 строк (кроме допустимого `core.textnum`); весь `tests/` не хуже `BASELINE.md`.
- **Вне рамок:** перевод модулей на contracts (FP-024, FP-025, FP-030, FP-032).
- **Сообщение коммита:** `feat(contracts): path/name builders and asset role constants`

### FP-017 · core/contracts: dataclass'ы record.json, protocol.json и run.json с schema_version

- **Теги:** [ARCH]
- **Зависит от:** FP-016
- **Цель:** Формы межмодульных JSON-файлов описаны кодом с версией схемы. Читатели проверяют поля, а не угадывают.
- **Контекст:**
  - `record.json` пишет `core/io_ingest/record_log.py` `write_record_log` (строки ~128–250). Ключи: `device_id`, `date`, `day_start_utc`, `day_end_utc`, `record_start_utc`, `record_end_utc`, `duration_seconds`, `fs_hz`, `sample_interval_ms`, `nyquist_hz`, `channels`, `n_traces`, `bind_mode`, `units`, `amplitude_unit`, `sources`, `sps`, `r2`, `day_channels[]`, `passport_S0_V_per_mps`, `passport_S0_note`, опционально `bin_layout`. **`schema_version` нет.** Описание — `data-formats.md` §2.5.
  - Читатели `record.json`: `core/calib/catalog.py`, `core/calib/clock.py`, `core/io_ingest/units.py` `attach_units_from_record_json`, `bin_map.py`, `r2_map.py`.
  - `protocol.json` = `MatchResult.to_dict()` (`core/calib/session.py`), пишет `core/calib/sync.py` `write_session`. `schema_version` нет.
  - `run.json` пока нигде не пишется (FP-028, FP-029).
- **Что сделать:**
  1. `core/contracts/records.py` **(новый)**: `RECORD_JSON_SCHEMA = 1`; `@dataclass RecordJson` с обязательными полями `device_id`, `date`, `record_start_utc`, `record_end_utc`, `fs_hz`, `channels`, `n_traces` и `extra: dict` для остальных; `RecordJson.from_dict(d)` принимает файлы без `schema_version` (считать 0), бросает `ValueError` с именем поля при отсутствии обязательного; `to_dict()` возвращает ключи в исходном виде плюс `schema_version`.
  2. Там же: `PROTOCOL_JSON_SCHEMA = 1` и функция `protocol_envelope(payload: dict) -> dict` (добавляет `schema_version` и `kind: "calib_protocol"`, не меняя остальных ключей).
  3. `core/contracts/run.py` **(новый)**: `RUN_JSON_SCHEMA = 1`; `@dataclass RunJson(operation: str, params: dict, inputs: list[str], outputs: list[str], started_utc: str, finished_utc: str, code_version: str, git_commit: str | None, schema_version: int = 1)`, `to_dict()`/`from_dict()`. Вычисление git и времени — не здесь (FP-028).
  4. `tests/test_contracts_records.py` **(новый)**: полный цикл выгрузки и загрузки `RecordJson` на словаре с ключами из «Контекста»; файл без `schema_version` читается; без `fs_hz` — `ValueError`; полный цикл выгрузки и загрузки `RunJson`.
  5. Писатели и читатели **не менять**.
- **Файлы:** создать `core/contracts/records.py`, `core/contracts/run.py`, `tests/test_contracts_records.py`; изменить `core/contracts/__init__.py`.
- **Критерии приёмки:** новый тест зелёный; `grep -rn "contracts.records\|contracts.run" core app` → 0 (ещё никто не использует); весь `tests/` не хуже базы.
- **Вне рамок:** запись `schema_version` в реальные файлы (FP-030, FP-029).
- **Сообщение коммита:** `feat(contracts): record/protocol/run json dataclasses with schema_version`

### FP-018 · Контрактный тест: приём данных синтетического мини-проекта

- **Теги:** [TEST]
- **Зависит от:** FP-017
- **Цель:** Один тест ловит любое изменение раскладки `waveforms/` и полей `record.json`.
- **Контекст:**
  - Готовый образец создания входного MiniSEED и вызова приёма данных — `tests/test_project.py::test_run_ingest_does_not_touch_sqlite` (строки ~210–252): 4 трассы `CH0…CH3`, станция `000AE029`, `IngestConfig(input_path=src, out_root=project.waveforms, skip_plots=True, workers=1, mode="mseed")`.
  - `core/project.py` `create_project`, `sync_waveforms_index`, `open_context(...).list_assets(kind=...)`.
- **Что сделать:**
  1. `tests/test_contract_miniproject.py` **(новый)**: заготовка для проверки — проект через `create_project(tmp_path, "mini")` и вход как в образце, но **2 прибора** (`000AE029`, `000AE030`), \(f_s\) = 100 Гц, 60 с.
  2. Тест `test_ingest_layout_matches_contracts`: после `run_ingest` для каждого прибора существует `device_day_dir(...) / mseed_4c_name(...)` и `record_json_name(...)` (из `core.contracts.paths`); посторонних `*.mseed` в `waveforms/` нет.
  3. Тест `test_record_json_parses_with_contract`: каждый `*_record.json` проходит `RecordJson.from_dict`; `fs_hz == 100.0`; `channels` содержит `CH0…CH3`.
  4. Тест `test_sync_index_roles`: после `sync_waveforms_index(project.waveforms)` у всех `kind == KIND_MSEED` роль `ROLE_PRIMARY`, у `record_json` — `ROLE_SIDECAR` (константы из `core.contracts.roles`).
  5. Если тест падает на текущем коде — **не чинить код**, остановиться и приложить вывод.
- **Файлы:** создать `tests/test_contract_miniproject.py`; не трогать `core/`, `app/`.
- **Критерии приёмки:** `python -m pytest tests/test_contract_miniproject.py -q` — 3 passed; время теста < 30 с.
- **Вне рамок:** графики контроля качества (`skip_plots=True`), BIN и SEGY.
- **Сообщение коммита:** `test(contracts): ingest mini-project layout and record.json contract`

### FP-019 · Тест слоёв импортов с явным списком известных нарушений

- **Теги:** [TEST], [ARCH]
- **Зависит от:** FP-016
- **Цель:** Новые циклы и импорты «вверх» ломают тесты. Известные нарушения видны списком, и он может только сокращаться.
- **Контекст (граф `core.<пакет>` на `90e5c69`, без TYPE_CHECKING):**
  - `process → calib` (`core/process/catalog.py:7` `from core.calib.tag import is_calib_day`) — нарушение, устраняет FP-023.
  - `crs → trajectory` (`core/crs/transform.py:219`, в функции `apply_wellhead_from_geo`) — нарушение, FP-033.
  - `trajectory → cartography` (`core/trajectory/project_io.py:158–159`, в `publish_inclinometry_to_map`) — нарушение, FP-034.
  - `view → calib` (`core/view/snr.py:11` `from core.calib.windows import sta_lta_ratio`) — нарушение (один слой L3), FP-032.
  - `cartography → trajectory` только под `if TYPE_CHECKING:` (`core/cartography/sync_trajectory.py:10–11`) — не считается.
  - Разрешённые сейчас: `calib → io_ingest, process, project`; `io_ingest → project, textnum`; `cartography → crs, textnum`; `trajectory → crs, project`; `crs → textnum`; `process → io_ingest`; `view → io_ingest, process, project`; `location → velocity`. `core → app` — нет ни одного.
- **Что сделать:**
  1. `tests/test_layers.py` **(новый)**, без новых зависимостей (`ast`, `pathlib`):
     - обойти `core/**/*.py`; для каждого `Import`/`ImportFrom` с именем `core.<pkg>…` (включая импорты внутри функций) записать ребро `(<свой пакет>, <pkg>)`; относительные импорты — свой пакет; узлы внутри `if TYPE_CHECKING:` пропускать;
     - «пакет» — первый компонент после `core.` (`project`, `textnum`, `contracts` — это модули и пакеты L0);
     - `LAYER = {"contracts":0,"textnum":0,"project":0,"io_ingest":1,"crs":1,"pick":1,"velocity":1,"process":2,"trajectory":2,"location":2,"calib":3,"cartography":3,"view":3,"links":4}`;
     - ребро разрешено, если `LAYER[dst] < LAYER[src]` или ребро есть в `ALLOWED_SAME_LEVEL = set()`;
     - `KNOWN_VIOLATIONS = {("process","calib"), ("crs","trajectory"), ("trajectory","cartography"), ("view","calib")}` с комментарием «FP-023 / FP-033 / FP-034 / FP-032».
  2. `test_no_new_layer_violations`: нарушения ⊆ `KNOWN_VIOLATIONS`; сообщение об ошибке — файл:строка.
  3. `test_known_violations_still_exist`: каждое ребро из `KNOWN_VIOLATIONS` реально есть (иначе «удалите из списка»).
  4. `test_core_never_imports_app`: в `core/` нет `import app` / `from app`.
  5. `test_every_core_package_has_layer`: каждый подкаталог `core/` с `__init__.py` и каждый модуль верхнего уровня `core/*.py` (кроме `__init__.py`) есть в `LAYER`. Импорт `from core import __version__` ребром не считается.
- **Файлы:** создать `tests/test_layers.py`; не трогать `core/`.
- **Критерии приёмки:** `python -m pytest tests/test_layers.py -q` — 4 passed на текущем коде. Проверка на чувствительность: временно добавить `from core.app_x import y` в любой файл — тест красный; изменение откатить, в коммит не включать.
- **Вне рамок:** устранение нарушений; import-linter (без новой зависимости).
- **Сообщение коммита:** `test(arch): enforce core layer order with known-violations list`

### FP-020 · Роль calibration не попадает в SQLite: падающий тест и исправление register_asset

- **Теги:** [TEST], [FIX]
- **Зависит от:** FP-018
- **Цель:** После «Синхронизировать» в сверке mseed-записи в `asset` получают `role='calibration'`, как обещает строка документации `sync_calib_index`.
- **Контекст:**
  - `core/project.py` `ProjectContext.register_asset` (строки 169–233): если строка с тем же `rel_path` есть и `bytes` совпадает — `return` на строке 194–195, **без обновления** `role`/`kind`/`module`/`meta`.
  - Приём данных регистрирует mseed с `role="primary"` (`_register_day_files`, через `sync_waveforms_index`). Потом `core/calib/sync.py` `sync_calib_index` (строки 25–62) вызывает `register_asset(p, module="io", kind="mseed", role="calibration", …)` для того же файла. Размер тот же → роль остаётся `primary`.
  - Исключение суток из PROC работает независимо, через маркер `.fractpoint-calib` (`core/calib/tag.py`). Этот ошибка его не ломает.
  - Ранний `return` сделан ради скорости повторного `sync_waveforms_index`: тест `tests/test_project.py::test_sync_waveforms_index_after_ingest_files` проверяет, что `updated_at` не меняется при повторном синхронизация. Это поведение сохранить.
- **Что сделать:**
  1. `tests/test_calib_role_sqlite.py` **(новый)**: проект через `create_project`, сутки как в `test_sync_waveforms_index_after_ingest_files` (файлы-заглушки), `sync_waveforms_index` → создать каталог `project.calib / "cal_test"` → `sync_calib_index(project.calib / "cal_test", [CatalogRec(did, date, mseed_path, UTCDateTime(0), UTCDateTime(1))], session_id="cal_test")` → в `asset` у этого `rel_path` `role == "calibration"`. Сначала пометить `@pytest.mark.xfail(strict=True, reason="FP-020")`, запустить и убедиться, что xfail.
  2. В `register_asset` ранний `return` делать, только если совпадают `bytes` **и** `module`, `kind`, `role`, `device_id`, `t0`, `t1` (`SELECT` расширить этими колонками). Иначе — существующий `INSERT … ON CONFLICT DO UPDATE`.
  3. Снять `xfail`.
- **Файлы:** изменить `core/project.py` (только `register_asset`); создать `tests/test_calib_role_sqlite.py`.
- **Критерии приёмки:** `python -m pytest tests/test_calib_role_sqlite.py tests/test_project.py tests/test_calib_match.py tests/test_contract_miniproject.py -q` зелёные (в том числе `test_sync_waveforms_index_after_ingest_files`); `grep -n "xfail" tests/test_calib_role_sqlite.py` → 0.
- **Вне рамок:** что делать, если после сверки снова запустить `sync_waveforms_index` (роль вернётся в `primary`, потому что приём данных передаёт `role="primary"`). Это вопрос FP-026: зафиксировать его в отчёте, не решать.
- **Сообщение коммита:** `fix(project): register_asset updates role/kind when size unchanged`

### FP-021 · Вердикт сверки: учитывать ли Δt и часы

- **Теги:** [DECISION]
- **Зависит от:** FP-006
- **Цель:** Решить, должны ли порог Δt и проверка часов менять статус канала или прибора.
- **Контекст:**
  - `core/calib/session.py` `_verdict(dead, rms_db, c, dt_ms, polarity_ok, thr)` (строки 262–282): статусы — `"в ремонт"` (dead), `"в резерв"` (|ΔRMS| > `thr["rms_db"]`, γ² < `thr["c_min"]`, инверсия Z), иначе `"в работу"`. **`dt_ms` принимается, но не используется**, хотя `run_match` кладёт `thr["dt_ms"] = 0.5` (параметр `dt_ms: float = 0.5`, строки 368, 378) и считает `dt` (строки ~470–479).
  - Часы: `core/calib/clock.py` `check_chunks` ставит свой `ClockVerdict.status` (`"в работу"` / `"в резерв"` при |ΔN|>1 и |δt| > `TOL_MS = 1.0` мс; `"нет меток"`). Результаты лежат в `MatchResult.clocks` (заполняет `app/calib_window.py:242–287`) и на статус каналов **не влияют**.
  - CAL-001 §4 (таблица критериев) и US-CAL-08 — сверить формулировки владельцу.
- **Вопросы владельцу (решение за владельцем):**
  1. |Δt| > `thr["dt_ms"]` → `"в резерв"`? Да / нет / только предупреждение в `note`.
  2. Относительно чего Δt (медиана окна удара с геометрической поправкой — как сейчас в коде) — подтвердить.
  3. `ClockVerdict.status == "в резерв"` → все каналы прибора `"в резерв"`? Да / нет / отдельная колонка протокола.
  4. `"нет меток"` у часов — влияет ли?
- **Решение владельца:** ______ (записать также в ADR-0003 `docs/decisions/ADR-0003-calib-verdict-rules.md`, если меняется методика)
- **Файлы:** нет.
- **Критерии приёмки:** решение записано по каждому из 4 вопросов.
- **Вне рамок:** код.
- **Сообщение коммита:** —

### FP-022 · Вердикт по решению FP-021: сначала тест, потом код

- **Теги:** [TEST], [FIX]
- **Зависит от:** FP-021, FP-015
- **Цель:** Реализовать правила вердикта, записанные в FP-021, и закрепить их тестами.
- **Контекст:** см. FP-021. `_verdict` — чистая функция, её можно тестировать напрямую. Существующие тесты вердикта: `tests/test_calib_match.py::test_rms_plus_6db_fails_default`, `::test_polarity_inversion_is_reserve`, `::test_dead_channel_repair_others_counted`.
- **Что сделать:**
  1. `tests/test_calib_verdict.py` **(новый)**: по одному тесту на каждое правило из решения FP-021, например `_verdict(dead=False, rms_db=0.0, c=0.99, dt_ms=0.8, polarity_ok=True, thr={"rms_db":3.0,"c_min":0.95,"dt_ms":0.5})`. Плюс тест, что при |Δt| ≤ порога статус `"в работу"`. Сначала `xfail(strict=True, reason="FP-022")` и прогон.
  2. Изменить `_verdict` (и при решении по часам — место, где собирается итог по прибору) строго по решению. Тексты причин в `note` — в стиле существующих (`"|ΔRMS|=… дБ"`), например `"|Δt|=0.80 мс"`.
  3. Снять `xfail`. Обновить US-CAL-08 и «Статус реализации» в `docs/modules/CAL-001-sensor-match.md`.
- **Файлы:** изменить `core/calib/session.py` (`_verdict`; при решении по часам — ещё одно названное в отчёте место), `docs/modules/CAL-001-sensor-match.md`; создать `tests/test_calib_verdict.py`.
- **Критерии приёмки:** `python -m pytest tests/test_calib_verdict.py tests/test_calib_match.py tests/test_calib_gold.py tests/test_calib_clock.py -q` зелёные; `grep -n "xfail" tests/test_calib_verdict.py` → 0.
- **Вне рамок:** пороги по умолчанию, интерфейс.
- **Сообщение коммита:** `fix(calib): verdict honours dt/clock rules per owner decision (FP-021)`

---

## Фаза 3 — Пакеты calib и process (шаги 4–6)

### FP-023 · Маркер суток сверки в base: разорвать process → calib

- **Теги:** [ARCH]
- **Зависит от:** FP-019
- **Цель:** `core/process` не импортирует `core/calib`. Маркер сверки — часть общего контракта каталога.
- **Контекст:**
  - `core/calib/tag.py`: `CALIB_MARK = ".fractpoint-calib"`, `is_calib_day(day_dir)`, `tag_day(day_dir, *, session_id)` (пишет JSON `role`, `session_id`, `tagged_at`).
  - Импортёры: `core/process/catalog.py:7` (`is_calib_day`, используется в строках 24, 58); `core/calib/__init__.py:5`; `core/calib/sync.py:10`; `tests/test_calib_match.py:13`.
  - В `tests/test_layers.py` ребро `("process","calib")` в `KNOWN_VIOLATIONS`.
- **Что сделать:**
  1. Создать `core/contracts/calib_mark.py` **(новый)**: перенести дословно `CALIB_MARK`, `is_calib_day`, `tag_day` и строка документации модуля.
  2. `core/calib/tag.py` оставить тонким реэкспортом: `from core.contracts.calib_mark import CALIB_MARK, is_calib_day, tag_day` + `__all__`; в строке документации — «совместимость, новое — в core.contracts.calib_mark».
  3. `core/process/catalog.py:7` → `from core.contracts.calib_mark import is_calib_day`.
  4. Убрать `("process","calib")` из `KNOWN_VIOLATIONS` в `tests/test_layers.py`.
- **Файлы:** создать `core/contracts/calib_mark.py`; изменить `core/calib/tag.py`, `core/process/catalog.py`, `tests/test_layers.py`, `core/contracts/__init__.py`; не трогать `core/calib/sync.py`, `tests/test_calib_match.py`.
- **Критерии приёмки:** `grep -rn "core.calib" core/process` → 0; `python -m pytest tests/test_layers.py tests/test_calib_match.py tests/test_process_filters.py -q` зелёные; значение `CALIB_MARK` не изменилось (`grep -n "\.fractpoint-calib" core/contracts/calib_mark.py`).
- **Вне рамок:** семантика пометки (FP-026).
- **Сообщение коммита:** `refactor(arch): move calib day marker to core.contracts, break process→calib`

### FP-024 · process: пути и имена через core/contracts

- **Теги:** [REFACTOR]
- **Зависит от:** FP-016, FP-023
- **Цель:** В `core/process` нет литералов имён файлов и папок прогонов.
- **Контекст:** `core/process/ops.py`: `:52` (`f"{device_id}_{date_str}_4C.mseed"` в `_write_device_day`), `:84`, `:111`, `:141`, `:183`, `:213`, `:266` — см. FP-016. `core/process/catalog.py:60`: `day.glob("*_4C.mseed")`.
- **Что сделать:**
  1. Заменить строки на `mseed_4c_name`, `proc_bandpass_dir`, `proc_notch_dir`, `PROC_RAMANUJAN`, `proc_window_dir`, `window_combined_mseed_name`, `PROC_STACK`, `f"*{MSEED_4C_SUFFIX}"` из `core.contracts.paths`.
  2. `unique_out_dir` не менять.
- **Файлы:** изменить `core/process/ops.py`, `core/process/catalog.py`.
- **Критерии приёмки:** `grep -n "_4C\|\"bandpass_\|\"notch_\|\"ramanujan\"\|\"window_\|\"stack\"" core/process/*.py` → 0; `python -m pytest tests/test_process_filters.py tests/test_process_geometry_align.py tests/test_calib_match.py tests/test_wiggle_profile.py -q` зелёные; весь `tests/` не хуже базы.
- **Вне рамок:** `run.json` (FP-028).
- **Сообщение коммита:** `refactor(process): build paths via core.contracts`

### FP-025 · calib: пути, имена и роли через core/contracts

- **Теги:** [REFACTOR]
- **Зависит от:** FP-016, FP-023
- **Цель:** В `core/calib` и в окне сверки нет литералов имён файлов и значений `role`/`kind`.
- **Контекст:**
  - `core/calib/catalog.py:32–36` `_record_json_path` → `sidecar_for_mseed(mseed, RECORD_JSON_SUFFIX)`.
  - `core/calib/clock.py:292` `day.glob("*_record.json")`.
  - `core/calib/synth.py:171` (`_4C.mseed`), `:203` (`_record.json`).
  - `core/calib/sync.py`: `:17`, `:40` `"protocol.json"`; `register_asset(... module="cal", kind="protocol_json", role="calibration" ...)`, `(... module="io", kind="mseed", role="calibration" ...)`; `:10` `from core.calib.tag import tag_day`.
  - `app/calib_window.py:1480–1485` `_session_dir` (формат `cal_%Y%m%dT%H%M%SZ`), `:1518` `"protocol.json"`.
- **Что сделать:**
  1. Заменить перечисленные литералы на функции и константы `core.contracts.paths` и `core.contracts.roles`.
  2. `core/calib/sync.py:10` → `from core.contracts.calib_mark import tag_day`.
  3. В `app/calib_window.py` менять **только** `_session_dir` (использовать `calib_session_id(datetime.now(timezone.utc))`) и строку 1518.
- **Файлы:** изменить `core/calib/catalog.py`, `core/calib/clock.py`, `core/calib/synth.py`, `core/calib/sync.py`, `app/calib_window.py` (два места).
- **Критерии приёмки:** `grep -n "_4C\.mseed\|_record\.json\|\"protocol\.json\"\|role=\"\|kind=\"" core/calib/*.py` → 0 (строки документации допустимы — перечислить в отчёте); `grep -n "cal_%Y" app/calib_window.py` → 0; `python -m pytest tests/test_calib_*.py tests/test_contracts_paths.py -q` зелёные.
- **Вне рамок:** логика сверки, `list_journal_records` (FP-027).
- **Сообщение коммита:** `refactor(calib): build paths and asset roles via core.contracts`

### FP-026 · Пометка сверки: сутки целиком или интервал t0–t1; что считать источником истины

- **Теги:** [DECISION]
- **Зависит от:** FP-020
- **Цель:** Однозначно определить, что именно исключается из обработки после сверки и где это записано.
- **Контекст:**
  - `core/calib/sync.py` `sync_calib_index`: `tag_day(day)` на **каждые сутки**, где есть запись сессии. Маркер `.fractpoint-calib` в папке суток прибора исключает сутки **целиком** из PROC (`core/process/catalog.py` `list_mseed_days(include_calib=False)`), хотя сверка шла в окне [t0, t1] журнала (`list_journal_records(waveforms, t0, t1)`).
  - SQLite: после FP-020 `role='calibration'` у mseed-файла (тоже файл целиком, `asset.t0/t1` — интервал файла, а не сверки). Повторный `sync_waveforms_index` вернёт `role='primary'` (`_register_day_files` передаёт `role="primary"`).
  - Два источника (маркер на диске и SQLite) могут разойтись. CAL-001 §7: «диск — канон файлов; SQLite — индекс по явной кнопке».
- **Вопросы владельцу (решение за владельцем):**
  1. Исключать из PROC сутки целиком (как сейчас) или только интервал [t0, t1] сессии? Если интервал — PROC должен резать записи, это отдельная задача.
  2. Источник истины для «это сверка»: маркер на диске (как сейчас) / SQLite / маркер, а SQLite — производный индекс?
  3. Должен ли `sync_waveforms_index` сохранять `role='calibration'` (не понижать до `primary`)?
- **Решение владельца:** ______ (записать в ADR-0004 `docs/decisions/ADR-0004-calib-marking.md`)
- **Файлы:** нет.
- **Критерии приёмки:** ответы на 3 вопроса записаны.
- **Вне рамок:** реализация (по итогам владелец заводит задачу FIX/FEAT).
- **Сообщение коммита:** —

### FP-027 · Список записей для сверки: из SQLite или обходом папок

- **Теги:** [DECISION]
- **Зависит от:** FP-010
- **Цель:** Убрать расхождение постановки CAL-001 §7 и кода.
- **Контекст:**
  - CAL-001 §2 (строка 34) и §7 (строка 231): вход сессии — только записи из SQLite после ручной синхронизации; если не синхронизировано — «пустой список, не тихий обход папок».
  - Код: `core/calib/catalog.py` `list_journal_records` обходит `waveforms/` (`list_device_ids`, `list_mseed_days`, `peek_mseed_span`), SQLite не читает. `record_span_utc` читает SQLite только для уточнения t0/t1 и падает обратно на `record.json`.
  - Тест `tests/test_calib_match.py::test_list_journal_uses_record_json_not_full_read` закрепляет текущее поведение (без полного чтения отсчётов).
- **Вопрос владельцу:** A — привести код к постановке (SQLite; без синхронизация — пусто с предупреждением); B — привести постановку к коду (обход папок; SQLite — опционально для t0/t1); C — обход, но предупреждение, если SQLite не синхронизирован. **Решение за владельцем.**
- **Решение владельца:** ______
- **Файлы:** нет.
- **Критерии приёмки:** решение записано; при B — владелец правит CAL-001 §7 (или задача DOCS); при A/C — задача FIX.
- **Вне рамок:** реализация.
- **Сообщение коммита:** —

### FP-028 · run.json: общий писатель и запись во все операции process

- **Теги:** [FEAT]
- **Зависит от:** FP-017, FP-024
- **Цель:** Каждая папка прогона PROC содержит `run.json`: операция, параметры, входы, выходы, время, версия кода и git-коммит.
- **Контекст:**
  - Операции в `core/process/ops.py` (каждая возвращает `dest`): `bandpass_catalog(waveforms, out_root, node_ids, *, fmin, fmax, lightweight, fs_out, log)`, `notch_catalog(waveforms, out_root, node_ids, freqs_hz, *, log)`, `ramanujan_catalog(..., threshold_ratio, min_freq, max_freq, coherent_template, log)`, `window_catalog(..., name, log)` (+ строки 116–117), `stack_observation(waveforms, out_root, points, *, max_lag_s, log)`.
  - Сейчас параметры прогона нигде не сохраняются (`data-formats.md` §5.1, §9).
  - Версия кода: `core/__init__.py` `__version__ = "0.1.0"`. Приложение собирается PyInstaller'ом (`scripts/build_executable.*`) — в .exe git недоступен.
- **Что сделать:**
  1. В `core/contracts/run.py` добавить: `current_git_commit() -> str | None` (`subprocess.run(["git","rev-parse","--short","HEAD"], cwd=<каталог core>, timeout=2)`; любая ошибка или `sys.frozen` → `None`); `utc_now_iso() -> str` (`%Y-%m-%dT%H:%M:%SZ`); `code_version() -> str` (`from core import __version__`); `write_run_json(out_dir: Path, run: RunJson) -> Path` (UTF-8, `ensure_ascii=False`, `indent=2`, имя `RUN_JSON`).
  2. В каждой из 5 операций: запомнить `started_utc` в начале; перед `return dest` вызвать `write_run_json(dest, RunJson(operation=<имя функции>, params={все именованные параметры, кроме log}, inputs=[пути исходных mseed относительно waveforms, POSIX], outputs=[пути созданных файлов относительно dest], …))`. Для `stack_observation` в `params` записать `points` как список словарей через `dataclasses.asdict` (`ObservationPoint` — dataclass, `core/process/geometry.py:17`).
  3. `tests/test_process_run_json.py` **(новый)**: на синтетическом каталоге `core.calib.synth.write_gold_project(tmp_path)` (создаёт `tmp_path/waveforms/<ID>/2026-08-16/*_4C.mseed`; ID — ключи `gold_fleet()[0]`) `bandpass_catalog(tmp_path/"waveforms", tmp_path/"process", ids[:2], fmin=5, fmax=65)` создаёт `run.json`, который проходит `RunJson.from_dict`; `params["fmin"]` совпадает; `inputs` не пуст. Тест `current_git_commit` — только тип `str | None`.
  4. Дописать в `docs/developer/data-formats.md` §5.1 абзац «`run.json`» (поля, `schema_version`) и строку в «Историю».
- **Файлы:** изменить `core/contracts/run.py`, `core/process/ops.py`, `docs/developer/data-formats.md`; создать `tests/test_process_run_json.py`.
- **Критерии приёмки:** `grep -c "write_run_json(" core/process/ops.py` = 5; новый тест и `tests/test_process_*.py` зелёные; `pack_project` не падает на `run.json` (`python -m pytest tests/test_project.py -q`).
- **Вне рамок:** `run.json` для calib (FP-029), SNR, приёма данных; интерфейс.
- **Сообщение коммита:** `feat(process): write run.json with params/inputs/git into every run folder`

### FP-029 · run.json в каталоге сессии сверки

- **Теги:** [FEAT]
- **Зависит от:** FP-028, FP-025
- **Цель:** Сессия сверки воспроизводима: рядом с `protocol.json` лежит `run.json` с параметрами `run_match` и списком записей.
- **Контекст:**
  - `core/calib/sync.py` `write_session(out_dir, result)` пишет `protocol.json` = `result.to_dict()`. Пороги уже есть в `MatchResult.thresholds` (`thr`: `fmin`, `fmax`, `rms_db`, `c_min`, `dt_ms`, `v_near`).
  - `write_session` вызывается из `app/calib_window.py:300`, `:303`, `:1416`, `:1502`, `:1519` — по сессии и по полосам `band_*`.
  - Список записей сессии — `self._recs` в `app/calib_window.py` (передаётся в `sync_calib_index`, `:1524`).
- **Что сделать:**
  1. Добавить в `write_session` необязательный аргумент `inputs: list[str] | None = None`. Писать `run.json` через `write_run_json(out_dir, RunJson(operation="calib.run_match", params=result.thresholds | {"ref_id": result.ref_id, "fs": result.fs}, inputs=inputs or [], outputs=["protocol.json"], …))`.
  2. В `protocol.json` добавить `schema_version` и `kind` через `protocol_envelope` (FP-017). Существующие ключи не менять.
  3. В `app/calib_window.py` в вызовы `write_session` для корня сессии (`:1519`) передать `inputs=[str(r.path) for r in self._recs]`. Остальные вызовы не трогать.
  4. `tests/test_calib_run_json.py` **(новый)**: `write_session(tmp_path, result)` на результате из `core.calib.synth` (`gold_fleet` + `run_match`, как в `tests/test_calib_gold.py`, прочитать) создаёт `run.json` и `protocol.json` с `schema_version == 1`.
  5. `docs/developer/data-formats.md` §4.1 — добавить `run.json` и `schema_version`.
- **Файлы:** изменить `core/calib/sync.py`, `app/calib_window.py` (один вызов), `docs/developer/data-formats.md`; создать `tests/test_calib_run_json.py`.
- **Критерии приёмки:** новый тест и `tests/test_calib_*.py` зелёные; `grep -n "schema_version" docs/developer/data-formats.md` находит §4.1.
- **Вне рамок:** пересчёт старых сессий.
- **Сообщение коммита:** `feat(calib): run.json and schema_version in calib session folder`

---

## Фаза 4 — Остальные пакеты: io_ingest, view, crs/trajectory/cartography

### FP-030 · io_ingest: пути, имена и роли через core/contracts

- **Теги:** [REFACTOR]
- **Зависит от:** FP-016, FP-018
- **Цель:** Приём данных собирает имена файлов только через contracts. Раскладка на диске не меняется.
- **Контекст:**
  - `core/io_ingest/convert.py:325`, `:344`, `:671` — `f"{node_id}_{…}_4C.mseed"`.
  - `core/io_ingest/discover.py:20` — регулярка `_4C.mseed`.
  - `core/io_ingest/record_log.py:242–243` — `_record.log`, `_record.json`.
  - `core/io_ingest/units.py:267` — `p.name.replace("_4C.mseed", "_record.json")`.
  - `core/io_ingest/bin_map.py:20`, `r2_map.py:60` — `rglob("*_record.json")`; `bin_map.py:63,65` и `r2_map.py:102` — имена CSV.
  - `register_asset(module="io", kind="map_csv", role="field_from_bin" | "field_from_r2")` — `bin_map.py:~119–123`, `r2_map.py:~164–168`.
- **Что сделать:**
  1. Заменить литералы на `mseed_4c_name`, `MSEED_4C_RE`, `record_json_name`, `record_log_name`, `sidecar_for_mseed(p, RECORD_JSON_SUFFIX)`, `f"*{RECORD_JSON_SUFFIX}"`, `MAPS_BIN_NODES_CSV`, `MAPS_R2_NODES_CSV`, константы ролей.
  2. В `convert.py:325` суффикс `tag` может быть не датой — проверить, что `mseed_4c_name(node_id, tag)` даёт ту же строку.
  3. Докстринги с шаблонами имён (`mseed_io.py:4`, `discover.py:72,114,163`) не трогать.
- **Файлы:** изменить `core/io_ingest/convert.py`, `discover.py`, `record_log.py`, `units.py`, `bin_map.py`, `r2_map.py`.
- **Критерии приёмки:** `grep -n "\"_4C\|_4C\.mseed\"\|_record\.json\"\|_field_nodes\.csv\"\|role=\"" core/io_ingest/*.py` → только строки документации (перечислить в отчёте); `python -m pytest tests/test_contract_miniproject.py tests/test_bin_ingest.py tests/test_discover.py tests/test_ingest_bind.py tests/test_ingest_write_phase.py tests/test_mseed_io.py tests/test_units.py tests/test_project.py -q` зелёные.
- **Вне рамок:** `app/qc_catalog_view.py:159`, `app/io_ingest_window.py` (отдельно, если понадобится).
- **Сообщение коммита:** `refactor(io_ingest): build paths and asset roles via core.contracts`

### FP-031 · Приём данных пишет qc_meta.json (шкала времени и смещение) и schema_version в record.json

- **Теги:** [FEAT]
- **Зависит от:** FP-030, FP-011
- **Цель:** По каталогу суток однозначно понятно, в какой шкале нарезаны сутки (UTC или местное) и с каким смещением. Требование IO-001 §6.1.
- **Контекст:**
  - `core/io_ingest/pipeline.py` `IngestConfig.time_scale` (`"utc" | "local"`), `utc_offset_hours`; передаются в `core/io_ingest/convert.py` `prepare_device_day(..., time_scale=…, utc_offset_hours=…)` (строки 1122–1200). Там же вызывается `write_record_log` (строка ~1188). Имя папки суток даёт `date_folder_str(day0, time_scale=…, utc_offset_hours=…)`.
  - `qc_meta.json` не пишется нигде; `record.json` шкалу не содержит (`data-formats.md` §2.3, §9).
  - IO-001 §6.1: «`qc_meta.json` — \(f_s\), f_max, time_scale, plot_start/end, converter_version… обязательно писать `time_scale` и offset/timezone».
- **Что сделать:**
  1. В `core/contracts/records.py` добавить `QC_META_SCHEMA = 1` и `@dataclass QcMeta(device_id, date, time_scale, utc_offset_hours, day_start_utc, fs_hz, spec_fmax_hz, plot_start_utc: str | None, plot_end_utc: str | None, converter_version, written_utc, schema_version=1)` с `to_dict`/`from_dict`.
  2. В `prepare_device_day` сразу после успешного `write_record_log` записать `<день>/qc_meta.json` (`QC_META_JSON`). `converter_version` = `core.__version__`; `day_start_utc = str(day0)`. Писать только тогда, когда пишется mseed (при пропуске суток — не писать).
  3. В `write_record_log` (`core/io_ingest/record_log.py`) добавить в `payload` ключ `"schema_version": RECORD_JSON_SCHEMA`. Другие ключи не менять.
  4. Расширить `tests/test_contract_miniproject.py`: `qc_meta.json` есть в каждой папке суток, `time_scale == "utc"`, `utc_offset_hours == 0.0`; новый тест с `time_scale="local", utc_offset_hours=3.0` — в `qc_meta.json` `"local"` и `3.0`; `record.json` содержит `schema_version == 1`.
  5. `docs/developer/data-formats.md` — §2.1 (раскладка) и новый §2.6 «qc_meta.json»; в `docs/modules/IO-001-field-ingest.md` снять пометку «не реализовано, FP-031».
- **Файлы:** изменить `core/contracts/records.py`, `core/io_ingest/convert.py` (только `prepare_device_day`), `core/io_ingest/record_log.py`, `tests/test_contract_miniproject.py`, `docs/developer/data-formats.md`, `docs/modules/IO-001-field-ingest.md`.
- **Критерии приёмки:** тесты из FP-030 и `tests/test_qc_parallel.py` зелёные; `grep -rn "QC_META_JSON" core/io_ingest` ≥ 1; `core/project.py` `_register_day_files` **не** регистрирует `qc_meta.json` (не трогали).
- **Вне рамок:** запись `qc_meta.json` задним числом для старых проектов; регистрация в SQLite.
- **Сообщение коммита:** `feat(io_ingest): write qc_meta.json with time scale/offset, schema_version in record.json`

### FP-032 · view: пути через contracts; sta_lta_ratio из calib в process

- **Теги:** [REFACTOR], [ARCH]
- **Зависит от:** FP-019, FP-016
- **Цель:** `core/view` не зависит от `core/calib`, имена файлов берутся из contracts.
- **Контекст:**
  - `core/view/snr.py:11` `from core.calib.windows import sta_lta_ratio` (используется в строках 290, 436). Сама функция — `core/calib/windows.py:27`, внутри calib вызывается в строке 107. Зависимостей, кроме `numpy`, нет.
  - `core/view/snr_store.py:61–66` `sidecar_path` (`_4C.mseed` → `_snr_runs.jsonl`); `:102` `process_root / "snr" / f"{run_id}_{device}_{channel}"`; `:124` `register_asset(module="snr", kind="snr_run", role="channel_snr")`.
  - `core/view/wiggle.py:58` `root / "stack"`.
  - В `tests/test_layers.py` ребро `("view","calib")` в `KNOWN_VIOLATIONS`.
- **Что сделать:**
  1. Создать `core/process/detect.py` **(новый)**, перенести в него `sta_lta_ratio` дословно. В `core/calib/windows.py` импортировать её оттуда (`from core.process.detect import sta_lta_ratio`), чтобы имя `core.calib.windows.sta_lta_ratio` продолжало работать.
  2. `core/view/snr.py:11` → `from core.process.detect import sta_lta_ratio`.
  3. В `core/contracts/paths.py` добавить `SNR_RUNS_SUFFIX = "_snr_runs.jsonl"`, `PROC_SNR = "snr"`, `snr_run_dir_name(run_id, device_id, channel)`; тесты в `tests/test_contracts_paths.py`.
  4. `snr_store.py` и `wiggle.py:58` перевести на contracts и константы ролей.
  5. Убрать `("view","calib")` из `KNOWN_VIOLATIONS`.
- **Файлы:** создать `core/process/detect.py`; изменить `core/calib/windows.py`, `core/view/snr.py`, `core/view/snr_store.py`, `core/view/wiggle.py`, `core/contracts/paths.py`, `tests/test_contracts_paths.py`, `tests/test_layers.py`.
- **Критерии приёмки:** `grep -rn "core.calib" core/view` → 0; `python -m pytest tests/test_layers.py tests/test_snr_tool.py tests/test_spectrum_tool.py tests/test_wiggle_profile.py tests/test_calib_match.py tests/test_contracts_paths.py -q` зелёные.
- **Вне рамок:** логика SNR.
- **Сообщение коммита:** `refactor(view): paths via contracts, move sta_lta_ratio to core.process.detect`

### FP-033 · SurveyParams в base: разорвать crs → trajectory

- **Теги:** [ARCH]
- **Зависит от:** FP-019
- **Цель:** `core/crs` не импортирует `core/trajectory`.
- **Контекст:**
  - `core/trajectory/survey_params.py` (85 строк): `@dataclass SurveyParams` (метаданные рапорта 1526: устье, СК, альтитуды) с `to_dict`, `from_dict`, `azimuth_correction_defaults`. Импорты — только стандартная библиотека.
  - `core/crs/transform.py:219` — `from core.trajectory.survey_params import SurveyParams` внутри `apply_wellhead_from_geo`.
  - Другие импортёры (не менять — останутся через реэкспорт): `core/trajectory/__init__.py:14`, `io_xlsx_1526.py:13`, `project_io.py:16`, `app/survey_params_dialog.py:22`, `app/main_window.py`, `tests/test_crs.py`, `tests/test_trajectory_project.py:20`.
- **Что сделать:**
  1. Перенести содержимое `core/trajectory/survey_params.py` дословно в `core/contracts/survey_params.py` **(новый)**.
  2. `core/trajectory/survey_params.py` превратить в реэкспорт: `from core.contracts.survey_params import SurveyParams` + `__all__`.
  3. `core/crs/transform.py:219` → `from core.contracts.survey_params import SurveyParams`.
  4. Убрать `("crs","trajectory")` из `KNOWN_VIOLATIONS`.
- **Файлы:** создать `core/contracts/survey_params.py`; изменить `core/trajectory/survey_params.py`, `core/crs/transform.py`, `tests/test_layers.py`.
- **Критерии приёмки:** `grep -rn "core.trajectory" core/crs` → 0; `python -m pytest tests/test_layers.py tests/test_crs.py tests/test_crs_calculator.py tests/test_trajectory_project.py tests/test_1526_and_interpolate.py -q` зелёные; сохранённые проекты читаются так же (формат `to_dict` не менялся).
- **Вне рамок:** перенос `Wellhead` и `TrajectoryResult` (карта использует их только под `TYPE_CHECKING`).
- **Сообщение коммита:** `refactor(arch): move SurveyParams to core.contracts, break crs→trajectory`

### FP-034 · Связка «траектория → карта» в core/links: разорвать trajectory → cartography

- **Теги:** [ARCH]
- **Зависит от:** FP-033
- **Цель:** Ни `trajectory`, ни `cartography` не импортируют друг друга во время выполнения. Оркестрация живёт слоем выше.
- **Контекст:**
  - `core/trajectory/project_io.py:153–168` `publish_inclinometry_to_map(project_root)`: `load_inclinometry` → `MapProjectStore(project_root/"maps")` → `sync_trajectory_to_map`, `sync_sleeves_to_map` (`core/cartography/sync_trajectory.py`). Импорты карты — ленивые, строки 158–159.
  - Вызовы: `app/map_window.py:956`, `app/main_window.py:733`, `tests/test_trajectory_project.py:16` (импорт из `core.trajectory.project_io`).
  - `core/cartography/sync_trajectory.py` зависит от trajectory только под `TYPE_CHECKING` — остаётся на месте (его импортируют `tests/test_cartography.py`, `tests/test_tiles_fetch.py`, `scripts/init_map_demo.py`).
- **Что сделать:**
  1. Создать `core/links/__init__.py` и `core/links/trajectory_map.py` **(новые)**; перенести `publish_inclinometry_to_map` дословно (импорты — на уровне модуля).
  2. Удалить функцию из `core/trajectory/project_io.py`. Реэкспорт не оставлять — он вернул бы цикл.
  3. Обновить импорты: `app/map_window.py:956`, `app/main_window.py:733` (разделить: `save_inclinometry` — из `core.trajectory.project_io`, `publish_inclinometry_to_map` — из `core.links.trajectory_map`), `tests/test_trajectory_project.py:14–18`.
  4. Убрать `("trajectory","cartography")` из `KNOWN_VIOLATIONS`. После этого множество должно быть пустым; оставить его пустым с комментарием.
- **Файлы:** создать `core/links/__init__.py`, `core/links/trajectory_map.py`; изменить `core/trajectory/project_io.py`, `app/map_window.py` (одна строка), `app/main_window.py` (одна строка), `tests/test_trajectory_project.py` (только импорт), `tests/test_layers.py`.
- **Критерии приёмки:** `grep -rn "core.cartography" core/trajectory` → 0; `grep -rn "publish_inclinometry_to_map" app core tests` — только `core/links`, два вызова в `app/` и тест; `python -m pytest tests/test_layers.py tests/test_trajectory_project.py tests/test_cartography.py tests/test_tiles_fetch.py -q` зелёные; `KNOWN_VIOLATIONS == set()`.
- **Вне рамок:** перенос `sync_trajectory.py`.
- **Сообщение коммита:** `refactor(arch): move trajectory→map publishing to core.links`

---

## Фаза 5 — Слой БД

### FP-035 · Механизм миграций ядра на schema_migrations

- **Теги:** [ARCH]
- **Зависит от:** FP-020, FP-007
- **Цель:** Схема ядра меняется только добавлением пронумерованной миграции. Код, который пишет в SQLite ядра, живёт в одном месте.
- **Контекст:**
  - `core/project.py` `_init_sqlite` (строки 300–328): `executescript(KERNEL_SQL)`, затем строка `(KERNEL_MODULE="kernel", KERNEL_VERSION=1)` в `schema_migrations`. Вызывается из `create_project`, `load_project` и **при каждом** `open_context` (строка 380).
  - `ALTER TABLE` в `core/` нет: механизма изменения схемы нет (`project-format.md` §8).
  - Все записи в `project.sqlite` уже идут через `ProjectContext` (`sqlite3.connect` для этой базы — только `core/project.py:301`, `:381`). Воркеры SQLite не открывают: `tests/test_project.py::test_run_ingest_does_not_touch_sqlite`, `::test_prepare_device_day_does_not_open_sqlite`.
  - Литералы ролей в `_register_day_files` (строки ~396–434): `module="io"`, `kind="mseed"|"record_json"|"record_log"`, `role="primary"|"sidecar"`.
- **Что сделать:**
  1. В `core/project.py` ввести `KERNEL_MIGRATIONS: list[tuple[int, str]] = [(1, KERNEL_SQL)]` и функцию `apply_migrations(conn, module: str, migrations: list[tuple[int, str]]) -> list[int]`: гарантирует таблицу `schema_migrations`, применяет по возрастанию версии, которых нет для `module`. Каждая версия — атомарно: SQL миграции и `INSERT INTO schema_migrations` в одной явной транзакции; при исключении — `ROLLBACK`, и версия не записывается. Учесть, что `sqlite3.Connection.executescript` перед запуском сам делает COMMIT незавершённой транзакции, поэтому `BEGIN`/`COMMIT` ставить внутри скрипта. Функция возвращает список применённых версий.
  2. `_init_sqlite` переписать через `apply_migrations(conn, KERNEL_MODULE, KERNEL_MIGRATIONS)`. `project_meta` обновлять как раньше. Для базы, созданной старым кодом (есть `kernel/1`), ничего не выполнять.
  3. Литералы в `_register_day_files` заменить константами `core.contracts.roles`.
  4. `tests/test_project_migrations.py` **(новый)**: свежий проект → `schema_migrations` содержит `("kernel", 1)`; `apply_migrations(conn, "test", [(1, "CREATE TABLE t1(x)"), (2, "CREATE TABLE t2(x)")])` применяет `[1, 2]`, повторный вызов — `[]`; миграция с ошибкой SQL откатывается и не записывается; база, созданная до изменения (сделать `KERNEL_SQL` + строку `kernel/1` вручную), открывается `open_context` без ошибок.
  5. `docs/developer/project-format.md` §8 — описать механизм и правило «новая версия = новая строка в `KERNEL_MIGRATIONS`, старые не редактировать».
- **Файлы:** изменить `core/project.py`, `docs/developer/project-format.md`; создать `tests/test_project_migrations.py`.
- **Критерии приёмки:** `python -m pytest tests/test_project.py tests/test_project_migrations.py tests/test_calib_role_sqlite.py tests/test_contract_miniproject.py -q` зелёные; `grep -n "role=\"\|kind=\"" core/project.py` → 0.
- **Вне рамок:** новые таблицы и колонки; `sha256`; `asset_link`.
- **Сообщение коммита:** `feat(project): numbered schema migrations for kernel sqlite`

### FP-036 · База карты на том же механизме миграций

- **Теги:** [ARCH]
- **Зависит от:** FP-035, FP-007 (при решении A)
- **Цель:** Обе базы версионируются одинаково. Если в FP-007 выбран вариант B (объединение), эту задачу не выполнять — владелец заводит другую.
- **Контекст:**
  - `core/cartography/store.py`: `SCHEMA` (строка ~14, таблица `schema_version(version)`), `MapProjectStore.__init__` (строка 104) → `_init_schema()` (строки ~121–130): `executescript(SCHEMA)`, если `schema_version` пуст — `INSERT version 1`.
  - Открывают: `app/map_window.py:453`, `app/map_tiles_dialog.py`, `core/links/trajectory_map.py` (после FP-034), тесты `tests/test_cartography.py`, `tests/test_tiles_fetch.py`.
- **Что сделать:**
  1. `MAP_MIGRATIONS = [(1, SCHEMA)]`; в `_init_schema` вызвать `core.project.apply_migrations(self._conn, "maps", MAP_MIGRATIONS)`.
  2. Совместимость: если `schema_migrations` не содержит `("maps", 1)`, а `schema_version` содержит 1 — записать `("maps", 1)` без выполнения SQL. Таблицу `schema_version` не удалять и по-прежнему заполнять `1` при пустой (для старых сборок приложения).
  3. `tests/test_cartography.py` не менять. Новый `tests/test_map_migrations.py` **(новый)**: новая база карты → `("maps", 1)` в `schema_migrations`; старая база (только `SCHEMA` + `schema_version=1`) → открывается, получает `("maps",1)`, данные `map_feature` на месте.
  4. `docs/developer/project-format.md` §4.2 и §8 — дописать.
- **Файлы:** изменить `core/cartography/store.py`, `docs/developer/project-format.md`; создать `tests/test_map_migrations.py`.
- **Критерии приёмки:** `python -m pytest tests/test_cartography.py tests/test_tiles_fetch.py tests/test_trajectory_project.py tests/test_map_migrations.py tests/test_layers.py -q` зелёные.
- **Вне рамок:** объединение баз.
- **Сообщение коммита:** `feat(cartography): map sqlite uses shared schema_migrations mechanism`

### FP-037 · Тест границ записи в SQLite

- **Теги:** [TEST]
- **Зависит от:** FP-036
- **Цель:** Новый код не открывает SQLite где попало. Воркеры процессов никогда не пишут в базы.
- **Контекст:**
  - `sqlite3.connect` сейчас есть только в `core/project.py` (база ядра), `core/cartography/store.py` (база карты), `core/cartography/mbtiles.py` (только чтение `mode=ro`), `core/cartography/tiles_fetch.py` (свои `.mbtiles`, не база проекта). В `app/` вызовов нет.
  - Процессы-воркеры: `core/io_ingest/qc_worker.py`, `core/io_ingest/qc_pool.py`, `core/calib/parallel.py` — сейчас не импортируют `sqlite3`, `core.project`, `core.cartography.store`.
- **Что сделать:**
  1. `tests/test_db_boundaries.py` **(новый)**, через `ast`:
     - `test_sqlite_connect_only_in_allowed_modules`: вызовы `sqlite3.connect` в `core/` и `app/` — только в 4 файлах выше;
     - `test_workers_do_not_import_db`: 3 файла воркеров не импортируют `sqlite3`, `core.project`, `core.cartography.store` (в том числе внутри функций);
     - `test_register_asset_only_via_context`: `INSERT INTO asset` встречается только в `core/project.py`.
  2. В `docs/developer/project-format.md` §7 сослаться на тест.
- **Файлы:** создать `tests/test_db_boundaries.py`; изменить `docs/developer/project-format.md`.
- **Критерии приёмки:** 3 passed; проверка на чувствительность — временный `import sqlite3` в `core/calib/parallel.py` делает тест красным (изменение откатить).
- **Вне рамок:** перенос записи из потока графического интерфейса.
- **Сообщение коммита:** `test(db): enforce sqlite write boundaries and worker isolation`

---

## Фаза 6 — Правила и CI (шаг 8)

### FP-038 · Правила изменения core/: conventions.md и раздел в AGENTS.md

- **Теги:** [DOCS]
- **Зависит от:** FP-019, FP-003 (решение по `AGENTS.md` и `recearch/`)
- **Цель:** Исполнитель и человек видят одни правила: где можно экспериментировать и что нужно, чтобы код попал в `core/`.
- **Контекст:**
  - `AGENTS.md` в корне (132 строки, git не отслеживает) — вероятно, файл инструкций исполнителя. Сейчас в нём научные правила: «сверка цели», карточка «фон до ГРП». Правил о коде нет.
  - `recearch/` (имя именно такое) — исследовательская зона вне git.
  - Инфраструктура после фаз 2–5: `core/contracts/`, `tests/test_layers.py`, `tests/test_db_boundaries.py`, `docs/decisions/`, статусы в карточках.
- **Что сделать:**
  1. Создать `docs/developer/conventions.md` **(новый)**:
     - «`recearch/` — свободная зона: любые зависимости и стиль, `core/` оттуда не импортирует»;
     - чек-лист переноса в `core/`: (1) строка документации модуля и публичных функций с единицами величин (мс, м, °, Гц, мВ); (2) пути и имена файлов — только через `core.contracts`; (3) хотя бы один тест в `tests/`; (4) пакет в `LAYER` в `tests/test_layers.py`, без новых нарушений; (5) запись в SQLite — только через `ProjectContext` / `MapProjectStore`, из главного процесса; (6) новая папка результата пишет `run.json`; (7) обновлены статус требования в карточке `docs/modules/` и, если менялась методика или формат, ADR в `docs/decisions/` и `docs/developer/data-formats.md`;
     - правило «методика — через [DECISION]»;
     - формат коммитов (conventional commits, как в TASKS.md).
  2. В конец `AGENTS.md` добавить раздел `## Правила изменения core/` (5–8 строк): ссылка на `docs/developer/conventions.md` и `docs/developer/TASKS.md`, пункт «задача из TASKS.md: остановиться на "Критериях приёмки" и отчитаться». Существующие разделы не менять.
- **Файлы:** создать `docs/developer/conventions.md`; изменить `AGENTS.md` (только дописать раздел в конец).
- **Критерии приёмки:** `grep -n "## Правила изменения core/" AGENTS.md` находит 1 строку; `git diff --stat AGENTS.md` (если отслеживается) — только добавления; в `conventions.md` 7 пунктов чек-листа.
- **Вне рамок:** содержимое `recearch/`.
- **Сообщение коммита:** `docs(dev): core change rules and research promotion checklist`

### FP-039 · GitHub Actions: тесты на каждый push

- **Теги:** [CI]
- **Зависит от:** FP-002, FP-037
- **Цель:** Тесты, слои и границы БД проверяются автоматически.
- **Контекст:**
  - Исходный код хранится в закрытом репозитории (доступ по приглашению); каталога `.github/` нет.
  - Зависимости — `requirements.txt` (PyQt5, obspy, pyproj, scipy, …). Тесты запускаются без окна (`QT_QPA_PLATFORM=offscreen`).
  - `tests/test_sverka_ae390_sgy.py` и `tests/for_modulus/` зависят от локальных полевых данных (решение FP-003).
- **Что сделать:**
  1. `.github/workflows/tests.yml` **(новый)**: `on: [push, pull_request]`; `ubuntu-latest`; Python 3.13 (как на машине разработчика: `tests/__pycache__/*.cpython-313*`); `pip install -r requirements.txt`; `QT_QPA_PLATFORM=offscreen python -m pytest tests -q --ignore=tests/for_modulus`; для PyQt5 — `apt-get install -y libegl1 libxkbcommon-x11-0` (при ошибке импорта Qt добавить пакеты по сообщению).
  2. Тесты, которым нужны локальные данные, при отсутствии файлов должны делать `skip`, а не `fail`. Если какой-то тест падает в CI из-за отсутствия данных — **не менять его**, выписать в отчёт для владельца.
  3. В `README.md` — строка «Проверки: см. `.github/workflows/tests.yml`».
- **Файлы:** создать `.github/workflows/tests.yml`; изменить `README.md`.
- **Критерии приёмки:** YAML валиден (`python -c "import yaml,sys; yaml.safe_load(open('.github/workflows/tests.yml'))"`, если `pyyaml` установлен); локально та же команда команда pytest проходит; первый прогон в GitHub — владелец смотрит после push.
- **Вне рамок:** сборка .exe в CI, линтеры.
- **Сообщение коммита:** `ci: run pytest on push via GitHub Actions`

---

## Сводная таблица порядка и зависимостей

Порядок строк — рекомендуемый порядок выполнения. Задачи [DECISION] можно закрывать заранее, параллельно с остальными.

| № | ID | Задача | Теги | Зависит от |
|---|---|---|---|---|
| 1 | FP-001 | Зафиксировать базовую линию тестов и поставить git-тег | [CHORE] | — |
| 2 | FP-002 | Добавить threadpoolctl в requirements.txt | [CHORE] | FP-001 |
| 3 | FP-003 | Артефакты сборки и неотслеживаемые файлы: что хранить в git | [DECISION] [CHORE] | FP-001 |
| 4 | FP-004 | Единое написание имени продукта | [DECISION] | — |
| 5 | FP-005 | Применить выбранное имя продукта в интерфейсе-строках и документации | [CHORE] | FP-004 |
| 6 | FP-006 | Каталог docs/decisions/, шаблон ADR и ADR-0001 «Сверка: эталон — медиана парка» | [DOCS] | FP-001 |
| 7 | FP-007 | ADR-0002 «Две SQLite-базы проекта» | [DOCS] [DECISION] | FP-006 |
| 8 | FP-008 | Куда писать экспорт: корневой exports/ или maps/exports/ | [DECISION] | — |
| 9 | FP-009 | Легенда статусов требований и указатель модулей | [DOCS] | FP-006 |
| 10 | FP-010 | CAL-001: статусы требований, единицы BIN, дубль абзаца, ссылки на форматы | [DOCS] | FP-009 |
| 11 | FP-011 | IO-001: версия, `.r2`, qc_meta.json, статусы | [DOCS] | FP-009 |
| 12 | FP-012 | PROC-001, VIEW-001, SNR-001, SPEC-001, PICK-001: статусы и ссылки на форматы | [DOCS] | FP-009 |
| 13 | FP-013 | TRAJ-001, MAP-001, COMP-001, ARR-001, CORR-001, SIG-001 и устаревшие обзорные документы | [DOCS] | FP-009 |
| 14 | FP-014 | README.md: полный список команд запуска | [DOCS] | FP-001 |
| 15 | FP-015 | Устаревшие строки документации calib, convert, units | [DOCS] [FIX] | FP-006 |
| 16 | FP-016 | core/contracts: пути, имена файлов и константы ролей | [ARCH] | FP-001 |
| 17 | FP-017 | core/contracts: dataclass'ы record.json, protocol.json и run.json с schema_version | [ARCH] | FP-016 |
| 18 | FP-018 | Контрактный тест: приём данных синтетического мини-проекта | [TEST] | FP-017 |
| 19 | FP-019 | Тест слоёв импортов с явным списком известных нарушений | [TEST] [ARCH] | FP-016 |
| 20 | FP-020 | Роль calibration не попадает в SQLite: падающий тест и исправление register_asset | [TEST] [FIX] | FP-018 |
| 21 | FP-021 | Вердикт сверки: учитывать ли Δt и часы | [DECISION] | FP-006 |
| 22 | FP-022 | Вердикт по решению FP-021: сначала тест, потом код | [TEST] [FIX] | FP-021, FP-015 |
| 23 | FP-023 | Маркер суток сверки в base: разорвать process → calib | [ARCH] | FP-019 |
| 24 | FP-024 | process: пути и имена через core/contracts | [REFACTOR] | FP-016, FP-023 |
| 25 | FP-025 | calib: пути, имена и роли через core/contracts | [REFACTOR] | FP-016, FP-023 |
| 26 | FP-026 | Пометка сверки: сутки целиком или интервал t0–t1; что считать источником истины | [DECISION] | FP-020 |
| 27 | FP-027 | Список записей для сверки: из SQLite или обходом папок | [DECISION] | FP-010 |
| 28 | FP-028 | run.json: общий писатель и запись во все операции process | [FEAT] | FP-017, FP-024 |
| 29 | FP-029 | run.json в каталоге сессии сверки | [FEAT] | FP-028, FP-025 |
| 30 | FP-030 | io_ingest: пути, имена и роли через core/contracts | [REFACTOR] | FP-016, FP-018 |
| 31 | FP-031 | Приём данных пишет qc_meta.json (шкала времени и смещение) и schema_version в record.json | [FEAT] | FP-030, FP-011 |
| 32 | FP-032 | view: пути через contracts; sta_lta_ratio из calib в process | [REFACTOR] [ARCH] | FP-019, FP-016 |
| 33 | FP-033 | SurveyParams в base: разорвать crs → trajectory | [ARCH] | FP-019 |
| 34 | FP-034 | Связка «траектория → карта» в core/links: разорвать trajectory → cartography | [ARCH] | FP-033 |
| 35 | FP-035 | Механизм миграций ядра на schema_migrations | [ARCH] | FP-020, FP-007 |
| 36 | FP-036 | База карты на том же механизме миграций | [ARCH] | FP-035, FP-007 (при решении A) |
| 37 | FP-037 | Тест границ записи в SQLite | [TEST] | FP-036 |
| 38 | FP-038 | Правила изменения core/: conventions.md и раздел в AGENTS.md | [DOCS] | FP-019, FP-003 (решение по `AGENTS.md` и `recearch/`) |
| 39 | FP-039 | GitHub Actions: тесты на каждый push | [CI] | FP-002, FP-037 |

## Решения владельца, которые блокируют задачи

| ID | Вопрос | Блокирует |
|---|---|---|
| FP-003 | Артефакты сборки и неотслеживаемые файлы: что хранить в git | FP-038 |
| FP-004 | Единое написание имени продукта | FP-005 |
| FP-007 | ADR-0002 «Две SQLite-базы проекта» | FP-035, FP-036 |
| FP-008 | Куда писать экспорт: корневой exports/ или maps/exports/ | — (по итогам владелец заводит задачу) |
| FP-021 | Вердикт сверки: учитывать ли Δt и часы | FP-022 |
| FP-026 | Пометка сверки: сутки целиком или интервал t0–t1; что считать источником истины | — (по итогам владелец заводит задачу) |
| FP-027 | Список записей для сверки: из SQLite или обходом папок | — (по итогам владелец заводит задачу) |

## История

| Дата | Версия | Изменение |
|---|---|---|
| 2026-09-25 | 0.1 | Первая версия: 39 задач, 6 фаз, по принятому плану из 8 шагов. |
