# Форматы данных FractPoint (межмодульный контракт)

| Поле | Значение |
|------|----------|
| **Документ** | Файлы и каталоги, которыми обмениваются модули |
| **Версия** | 0.1 |
| **Дата** | 24.09.2026 |
| **Статус** | черновик, собрано по коду |
| **Аудитория** | разработчик, подключающийся к проекту |
| **Связанный документ** | [`project-format.md`](project-format.md) — каталог проекта, `fractpoint.json`, SQLite |
| **Основные источники** | `core/io_ingest/convert.py`, `record_log.py`, `units.py`, `mseed_io.py`, `bin_io.py`, `layout.py`, `bin_map.py`, `r2_map.py`; `core/calib/tag.py`, `sync.py`, `session.py`; `app/calib_window.py`; `core/process/ops.py`, `geometry.py`, `catalog.py`; `core/view/snr_store.py`, `wiggle.py`; `core/trajectory/project_io.py`, `io.py`, `models.py`; `core/textnum.py` |

Описано то, что **делает код** на 24.09.2026. Где код расходится с постановками `docs/modules/*` — пометка **⚠ Расхождение**. Где поведение не задано — «не определено в коде».

---

## 1. Общие соглашения

### 1.1. Время

- Все времена в файлах — **UTC**. Строки времени ObsPy пишутся через `str(UTCDateTime)`, т. е. вида `2026-08-16T00:00:00.000000Z` (`core/io_ingest/record_log.py`, `write_record_log`; `core/view/snr_store.py`).
- Служебные метки «когда записано» — `%Y-%m-%dT%H:%M:%SZ` (`core/calib/tag.py`, `core/trajectory/project_io.py`, `core/view/snr_store.py`).
- Идентификаторы прогонов: сессия сверки `cal_%Y%m%dT%H%M%SZ` (`app/calib_window.py`, `_session_dir`); прогон SNR `%Y%m%dT%H%M%S` + 6 цифр микросекунд + `Z` (`core/view/snr_store.py`, `_now_id`).

### 1.2. Идентификатор прибора

Полный ID прибора AllSeis — 8 символов, шестнадцатеричная запись серийника с ведущими нулями, пример `713557 → 000AE355` (`core/io_ingest/layout.py`, `format_allseis_id`). Этот ID — имя папки прибора в `waveforms/` и префикс имён файлов.

В заголовке MiniSEED 2 station ограничен 5 символами, поэтому ID раскладывается: `station = ID[:5]`, `location = ID[5:7]`, остаток — в `network`, если сеть пуста или `XX` (`core/io_ingest/mseed_io.py`, `prepare_seed_ids`). **Источник истины полного ID — путь и имя файла**, а не заголовок MiniSEED (`mseed_io.py`, модульный строка документации).

### 1.3. CSV: разделители и десятичный знак

Источник: `core/textnum.py`.

| Функция | Поведение |
|---------|-----------|
| `decimal_point()` | десятичный знак системы: сначала `QLocale.system()` (если PyQt5 доступен), иначе `locale`; результат `","` или `"."` |
| `csv_field_sep()` | `";"`, если десятичный знак `","`; иначе `","` |
| `parse_number(cell)` | принимает и `1,25`, и `1.25`; при обоих символах последний — десятичный; одна запятая всегда десятичная |
| `format_number(value, decimals=3)` | строка с системным десятичным знаком |

Кто как пишет CSV (соглашение **не единое**):

| Файл | Разделитель | Десятичный знак | Кодировка | Источник |
|------|-------------|-----------------|-----------|----------|
| `maps/bin_field_nodes.csv`, `maps/r2_field_nodes.csv` | `csv_field_sep()` | всегда `.` (`f"{x:.8f}"`) | UTF-8 | `bin_map.py`, `r2_map.py` |
| `trajectory/*.csv` | всегда `;` | `.` (pandas `float_format="%.6f"`) | UTF-8 с BOM (`utf-8-sig`) | `core/trajectory/project_io.py`, `io.py` |
| CSV геометрии ТН | всегда `,` | — | запись UTF-8, чтение `utf-8-sig` | `core/process/geometry.py` |
| `sko_coherence.csv` (сверка, экспорт) | `csv_field_sep()` | как в ячейках таблицы интерфейса (`_rms_table_rows`) | не проверялось | `app/calib_window.py` |

### 1.4. Единицы амплитуды

Источник: `core/io_ingest/units.py`, `core/io_ingest/bin_io.py`.

| Исходник | Что лежит в каталоге MiniSEED | Метка единиц |
|----------|-------------------------------|--------------|
| SEG-Y | числа как в файле | код единиц из заголовка трассы (SEG-Y Rev.1, байты 203–204), `segy_unit_from_code`; AllSeis код `3` = **мВ** |
| AllSeis BIN | **мВ, float32**: `мВ = int32 × 2.5 / 2^31 × 1000` (`_unpack_millivolts`, `_MV_PER_INT32`) | трассе ставится `segy_unit_from_code(3)` = мВ (`bin_io.py`, `stamp_unit`) |
| MiniSEED на входе | как в файле | не определено в коде (метка берётся из `record.json`, если есть: `attach_units_from_record_json`) |

Пересчёт в **м/с** — только для показа, копия массива, каталог не переписывается (`to_meters_per_second`). Паспорт `PASSPORT_S0_V_PER_MPS`: `CH0`–`CH2` = **200 В/(м/с)** (ШП AllSeis-4CLF); `CH3` = **78.7 В/(м/с)** (ION SM-24HS, system 70 %).

> **⚠ Расхождение.** CAL-001 (§5 и заключительный абзац) пишет «BIN: отсчёты АЦП» на осях графиков. По коду и IO-001 v0.3.2 BIN в каталоге — мВ. В `units.py` остался `bin_counts_unit()` с примечанием «в каталоге старшие 24 бита (>>8)» — для каталога это уже неверно (используется только при явной метке `counts`).

---

## 2. Каталог `waveforms/`

Источник: `core/io_ingest/convert.py` (`mseed_path`, `qc_png_paths`, `day_start_utc`, `date_folder_str`, `iter_calendar_days`, `slice_day`, `should_skip`, `window_folder_name`, `write_import_window_views`), `core/io_ingest/pipeline.py` (`IngestConfig`), `core/io_ingest/record_log.py`.

### 2.1. Раскладка

```text
waveforms/
  <ID>/                                   8 символов, напр. 000AE355
    <YYYY-MM-DD>/                         сутки в выбранной шкале (§2.3)
      <ID>_<YYYY-MM-DD>_4C.mseed          волна, 4 канала
      <ID>_<YYYY-MM-DD>_record.json       журнал записи (§2.5)
      <ID>_<YYYY-MM-DD>_record.log        то же, текстом
      <ID>_<YYYY-MM-DD>_CH0_waveform.png  QC: сигнал
      <ID>_<YYYY-MM-DD>_CH0_spectrogram.png
      … CH1, CH2, CH3                     всего 8 PNG
      <ID>_<YYYY-MM-DD>_snr_runs.jsonl    (SNR-001, §6)
      .fractpoint-calib                   (CAL-001, §4.2)
    window_<YYYYMMDDTHHMMSS>_<YYYYMMDDTHHMMSS>/   окно импорта (опц.)
      <ID>_<t0>_<t1>_4C.mseed, _record.json/.log, PNG
```

Папки `window_…` пишет `write_import_window_views` («сутки не трогаем»). Обработка (`core/process/catalog.py`) видит только папки вида `YYYY-MM-DD` (`_is_date_dir`), поэтому окна импорта в PROC не попадают.

### 2.2. MiniSEED `*_4C.mseed`

| Свойство | Значение | Источник |
|----------|----------|----------|
| Формат записи | **MiniSEED 2**, кодирование FLOAT32, записи по 4096 байт | `mseed_io.py`, `write_mseed`, `_RECLEN` |
| MiniSEED 3 | только чтение (обратная совместимость), каталог его не пишет | `mseed_io.py`, строка документации; `mseed3.py` |
| Каналы | `CH0`, `CH1`, `CH2`, `CH3` (код канала SEED = `CHk`) | `layout.py` (`f"CH{k}"`), `bin_io.py` |
| Число каналов на прибор | 4 (`CHANNELS_PER_DEVICE`) | `layout.py` |
| Разрывы | разрыв > 2 с **не заполняется нулями**: пишутся несколько сегментов одного канала | `mseed_io.py`, `write_mseed` (строка документации) |
| Частота дискретизации | не фиксирована: из заголовка файла; для BIN — код в статусе блока; затем SPS по прибору; ручное значение `IngestConfig.sample_rate_hz` (0 = авто) | `pipeline.py`, `IngestConfig`; `bin_io.py` |

Назначение каналов (подписи `record_log._SENSOR`):

| Канал | Датчик |
|-------|--------|
| `CH0` | DPZ — широкополосный Z (0.2/1 Гц) |
| `CH1` | DPN — широкополосный N |
| `CH2` | DPE — широкополосный E |
| `CH3` | EDH — геофон 10 Гц, Z |

### 2.3. Нарезка суток: UTC или местное время

- `IngestConfig.time_scale`: `"utc"` (по умолчанию) или `"local"`; для `local` — `utc_offset_hours` (местное = UTC + offset). Часовой пояс по имени не поддерживается, только числовое смещение.
- Начало суток: `day_start_utc` — полночь UTC или полночь местных суток, выраженная как момент UTC.
- Имя папки: `date_folder_str` — дата `YYYY-MM-DD` **в выбранной шкале**.
- Вырезка: `slice_day` — интервал `[day0, day0 + 86400)` в абсолютном UTC.
- Сутки создаются только там, где реально есть отсчёты (`iter_calendar_days`).

> **⚠ Расхождение.** IO-001 §6.1 требует писать `time_scale` и смещение в `qc_meta.json`. Файл `qc_meta.json` **кодом не создаётся** (поиск по `core/`, `app/`). В `record.json` шкала и смещение тоже не записываются, есть только `day_start_utc`/`day_end_utc` (§2.5). По папке нельзя однозначно узнать, в какой шкале её нарезали.

### 2.4. контроль качества PNG и правило пропуска

- Имена: `<ID>_<дата>_<CHk>_waveform.png` и `<ID>_<дата>_<CHk>_spectrogram.png`, для `CH0…CH3` (`qc_png_paths`).
- Верх оси частот спектрограммы — пользовательский `spec_fmax`, по умолчанию `DEFAULT_SPEC_FMAX_HZ = 240.0`; длина чанка STFT `DEFAULT_SPEC_CHUNK_SEC = 600.0` (`convert.py`).
- Пропуск суток (`should_skip`): если не `force` **и** есть непустой `*_4C.mseed` **и** все 8 PNG непустые.
- контроль качества PNG не попадают в архив проекта (`project-format.md` §6).

### 2.5. `<ID>_<дата>_record.json`

Источник: `core/io_ingest/record_log.py`, `write_record_log`, `collect_source_record`. Пишется UTF-8, `indent=2`. Рядом — текстовая версия `_record.log` (`_format_log`), содержимое то же.

| Поле | Тип | Смысл |
|------|-----|-------|
| `device_id` | str | полный ID |
| `date` | str | имя папки (`YYYY-MM-DD` или тег окна `t0_t1`) |
| `day_start_utc`, `day_end_utc` | str | границы суток; `day_end = day_start + 86400` (так же и для окон импорта) |
| `record_start_utc`, `record_end_utc` | str | фактический охват трасс |
| `duration_seconds` | float | `record_end − record_start` |
| `fs_hz` | float | частота первой трассы |
| `sample_interval_ms`, `nyquist_hz` | float \| null | производные от `fs_hz` |
| `channels` | list[str] | коды каналов трасс (могут повторяться при разрывах) |
| `n_traces` | int | число трасс (сегментов) |
| `bind_mode` | str | способ привязки ID (напр. `header_stamp`, `import_window`) |
| `units` | str | подпись единиц (`label_ru`) |
| `amplitude_unit` | object | `{kind, code, key, label_ru, note}` (`AmplitudeUnit.to_dict`) |
| `sources` | list[object] | исходные файлы, пересекающие сутки (§ ниже) |
| `sps` | object \| null | строка SPS.csv по прибору |
| `r2` | object \| null | строка `.r2` (`line`, `point`, `device_id`, `lon`, `lat`, `elev`, …) |
| `day_channels` | list[object] | по трассам: `channel`, `sensor`, `npts`, `start_utc`, `end_utc`, `rms`, `min`, `max`, `mean`, `amplitude_unit`, `amplitude_unit_code`, `amplitude_unit_label`, `passport_S0_V_per_mps` |
| `passport_S0_V_per_mps` | object | `{"CH0":200.0,"CH1":200.0,"CH2":200.0}` |
| `passport_S0_note` | str | пояснение про S0 |
| `bin_layout` | object | только для BIN: `line`, `point`, `lat_deg`, `lon_deg`, `continuity_gaps_sample`, `continuity_gaps_block`, `sample_seq0`, `sample_seq1` и др. |

Элемент `sources[]` (`collect_source_record`): `kind`, `file`, `path`, `size_bytes`, `device_id`, `device_ids`, `start_utc`, `end_utc`, `fs_hz`, `n_traces`, `channels`, `channels_detail[]` (до 16 трасс), `file_meta` (метаданные исходника; для AllSeis — поля ридера, иначе `SourceKind`, `FileName`, `SamplingRate_Hz`, …; всегда `n_traces`, `n_segments`, `samples_per_channel`, `npts_segments`, `duration_segments_s`, `duration_samples_s`). Полный перечень ключей `file_meta` зависит от ридера (`segy_io.py`, `bin_io.py`) и здесь не зафиксирован.

`record.json` читают: `core/io_ingest/bin_map.py` (`bin_layout`), `core/project.py` (мета для индекса), `core/calib/clock.py` (`check_record_json` — якоря времени кусков), `core/calib/catalog.py` (t0/t1, если нет SQLite), `units.attach_units_from_record_json`.

> **⚠ Расхождение.** IO-001 §6.1 называет файл `*_record.json` с «единицами амплитуды … паспорт S0» — это совпадает. Но там же обещан `qc_meta.json` с `fs, f_max, time_scale, plot_start/end, converter_version` — не реализовано (см. §2.3).

---

## 3. Слои карты `maps/*.csv`

Источник: `core/io_ingest/bin_map.py` (`write_bin_field_csv`), `core/io_ingest/r2_map.py` (`write_r2_field_csv`). Пишутся в конце `run_ingest` (`pipeline.py`) и регистрируются в `asset` (`kind=map_csv`, см. `project-format.md` §4.1). Путь: `<проект>/maps/`; вне проекта — `<родитель waveforms>/maps/`.

| Колонка | `bin_field_nodes.csv` | `r2_field_nodes.csv` |
|---------|-----------------------|----------------------|
| `имя` | ID прибора | ID прибора |
| `тип` | `point` | `point` |
| `crs` | `EPSG:4326` | `EPSG:4326` |
| `x` | долгота, `.8f` | долгота, `.8f` |
| `y` | широта, `.8f` | широта, `.8f` |
| `z` | пусто | высота из `.r2`, `.3f`, или пусто |
| `stable_key` | `bin:gnss:<ID>` | `r2:layout:<ID>` |
| `device_id` | ID | ID |
| `линия` | линия из блока BIN | линия из `.r2` |
| `пикет` | пикет из блока BIN | точка из `.r2` |
| `gaps_sample` | пропуски по счётчику отсчётов | — |
| `gaps_block` | пропуски блоков | — |

Правила: BIN — по одной строке на прибор из всех `*_record.json` (приоритет строки с координатами); строки без lat/lon пропускаются. `.r2` — строки без валидных координат пропускаются; если строк 0 — файл удаляется. Колонки `имя;тип;crs;x;y;z;stable_key` совпадают с диалектом CSV объектов карты (MAP-001 §13); импортирует ли их карта автоматически — в просмотренном коде не видно.

---

## 4. Сверка: `calib/` и пометка суток

### 4.1. Каталог сессии `calib/cal_<YYYYMMDDTHHMMSSZ>/`

Источник: `app/calib_window.py` (рабочий поток расчёта, `_session_dir`, `_save`, `_load_protocol`), `core/calib/sync.py` (`write_session`, `read_session`, `load_calib_session`), `core/calib/session.py` (`MatchResult`, `ChannelVerdict`). Запись PNG окон ударов, `psd_4c.png` в корне сессии и `hits.json` выполняет графический интерфейс. `read_session` восстанавливает `MatchResult` из `protocol.json`. Волновых форм в протоколе нет. Спектр Уэлча на вкладке «Спектры» строится после расчёта. В подпапки `band_*` PNG спектра и полярная диаграмма не пишутся.

| Файл | Содержимое |
|------|------------|
| `protocol.json` | `MatchResult.to_dict()` для первой полосы |
| `band_<fmin>-<fmax>/protocol.json` | протокол для каждой полосы (до 3) |
| `psd_4c.png` | PSD парка, корень сессии |
| `azimuth_hits.png` | азимуты ударов |
| `windows/<ID>.png` | окна ударов по каждому прибору |
| `windows_ref.png` | окна эталон-нода |
| `hits.json` | список найденных вступлений (`annotate_hits`), если они есть |
| `sko_coherence.csv` | имя по умолчанию для экспорта таблицы СКО/γ² (диалог сохранения) |

Какие файлы появляются, зависит от флагов (удары, авто-детект, наличие окон); точные условия здесь не разбирались.

`protocol.json` (`MatchResult`):

| Поле | Тип | Смысл |
|------|-----|-------|
| `ref_id`, `ref_note` | str | эталон-нод и пояснение выбора |
| `fs` | float | рабочая частота (`FS_WORK = 200.0` в `session.py`) |
| `n_devices`, `n_windows` | int | |
| `thresholds` | object | пороги; умолчания `DEFAULTS`: `fmin 5`, `fmax 65`, `rms_db 3`, `c_min 0.95`, `dt_ms 0.5`, `v_near 500`; плюс `welch_nperseg/overlap/window` |
| `channels[]` | `ChannelVerdict` | `device_id`, `channel`, `dead`, `rms`, `rms_db`, `c`, `dt_ms`, `polarity`, `polarity_ok`, `status`, `note` |
| `clocks[]` | `ClockVerdict` | проверка часов (`core/calib/clock.py`) |
| `telemetry[]` | `TelemetryRow` | SPS/АКБ или заглушка (`core/calib/telemetry.py`) |
| `hits[]` | object | вступления/удары |
| `created` | str | |

`status` канала (`session._verdict`): `в ремонт` (мёртвый канал / полка), `в резерв` (|ΔRMS| > `rms_db`, γ² < `c_min` или инверсия Z), иначе `в работу`.

> **⚠ Расхождение.** CAL-001 §4: «часы > 1 мс/сут или C < 0,95 или |Δt| > 0,5 мс или |ΔRMS| > 3 дБ → не в работу». В `_verdict` параметр `dt_ms` передаётся, но **в решении не участвует**; часы тоже не влияют на `status` канала.

> **⚠ Расхождение.** CAL-001 §8 обещает в выходе «CSV протокола» и «вырезки ударов (новые MiniSEED/фрагменты)». Автоматической записи CSV (кроме экспорта по кнопке) и MiniSEED-вырезок в коде сверки не найдено (`write_mseed` в `core/calib` используется только в `synth.py`).

### 4.2. Пометка суток сверки (исключение из PROC)

Источник: `core/calib/tag.py`, `core/calib/sync.py`, `core/process/catalog.py`.

По кнопке синхронизации `sync_calib_index` для каждой папки суток, вошедшей в сессию, пишет маркер `waveforms/<ID>/<сутки>/.fractpoint-calib` (`CALIB_MARK`):

```json
{
  "role": "calibration",
  "session_id": "cal_20260918T101500Z",
  "tagged_at": "2026-09-18T10:20:00Z"
}
```

Повторная синхронизация перезаписывает маркер последней сессией. PROC исключает помеченные сутки **по наличию файла**: `is_calib_day` → `list_mseed_days(include_calib=False)`, `list_device_ids`, `unique_dates`. Помечаются сутки целиком, не интервал t0–t1.

> **⚠ Расхождение.** CAL-001 §7 описывает цепочку «`asset.role = calibration` → PROC пропускает». PROC SQLite не читает — работает только маркер. Кроме того, из-за раннего возврата в `register_asset` роль в SQLite для уже проиндексированных MiniSEED не меняется (`project-format.md` §4.1). PROC-001 §2 и CAL-001 §2 говорят о пометке «на запись (t0–t1 / сутки)» — в коде только сутки.

> **⚠ Расхождение.** CAL-001 §7: «если каталог не синхронизирован — предупреждение и пустой список, не тихий обход папок». `core/calib/catalog.py` (`list_journal_records`) перечисляет записи **обходом папок** (`list_device_ids`/`list_mseed_days`), SQLite используется только для t0/t1 с откатом на `record.json`.

---

## 5. Обработка: `process/<операция>/`

Источник: `core/process/ops.py`, `core/process/geometry.py`, `core/process/catalog.py`.

### 5.1. Папки прогонов

Каждая операция создаёт **новую** папку через `unique_out_dir`: если имя занято — `_v2`, `_v3`, … Вход — `waveforms/` (только чтение), сутки с маркером сверки пропускаются.

| Операция | Папка | Содержимое |
|----------|-------|------------|
| Полоса (`bandpass_catalog`) | `bandpass_<fmin>-<fmax>[_vN]/` | `<ID>/<дата>/<ID>_<дата>_4C.mseed`; при `lightweight` — прореживание до `max(fs_out, 2.2·fmax)`, `fs_out` по умолчанию 200 Гц |
| Режектор (`notch_catalog`) | `notch_<f1-f2-…>[_vN]/` | то же |
| Рамануджан (`ramanujan_catalog`) | `ramanujan[_vN]/` | то же |
| Окно (`window_catalog`) | `window_<имя>[_vN]/` | `<ID>/<дата>/…_4C.mseed` + `_combined/<ID>_window_4C.mseed` (все сутки прибора в окне) |
| Когерентный стек (`stack_observation`) | `stack[_vN]/` | супертрассы `<TN>/<дата>/<TN>_<дата>_4C.mseed` |

Внутри папки при конфликте имени файла — `…_4C_v2.mseed`, `…_4C_v3.mseed` (`_write_device_day`). Фильтры — нулевая фаза, данные float32 (`core/process/filters.py`). В папки обработки **не пишутся** `record.json`, `record.log`, контроль качества PNG, параметры прогона; параметры видны только в имени папки и в логе графический интерфейс.

Супертрасса (`stack_observation`): для каждой ТН и каждых общих суток — по каналу пересечение интервалов членов, выравнивание по взаимной корреляции (`align_traces`, `max_lag_s = 0.08`), среднее (`stack_aligned`). Заголовок: `network = "FP"`, `station` = `obs_id` (в MiniSEED урезается по §1.2), `channel` = исходный `CHk`. Автономная ТН даёт «стек из одного».

> **⚠ Расхождение.** PROC-001 §3 US-PR-04b: результат Рамануджана — «`process/ramanujan/` (затем `_v2`)» — совпадает; строка документации `ramanujan_catalog` говорит `process/ramanujan_…` — это неточность строки документации. VIEW-001 §2–3 ссылается на `process/stack_*`; код создаёт `stack`, `stack_v2`, … и ищет `stack` или новейшую `stack*` (`core/view/wiggle.py`, `resolve_obs_root`).

### 5.2. CSV геометрии системы наблюдения

Источник: `core/process/geometry.py` (`save_csv`, `load_csv`, `from_rows`, `parse_clipboard`).

```text
obs_id,node_id,is_center
TN-001,000AE355,1
TN-001,000AE076,0
TN-002,000AE367,1
```

| Колонка | Смысл | Синонимы при чтении |
|---------|-------|---------------------|
| `obs_id` | ID точки наблюдения (ТН); автонумерация `TN-001…` (`obs_label`) | `tn` |
| `node_id` | ID прибора (может быть пустым — пустой слот) | `id` |
| `is_center` | `1`, если нод совпадает с ТН | `center`; истина: `1`, `true`, `yes`, `y`, `да` |

Одна строка на член патча; ТН с одним нодом — автономная (`is_autonomous`). Разделитель при записи всегда `,`; из буфера обмена — TAB или `,`. Где хранится CSV, выбирает пользователь (`app/field_process_window.py`, `_save_csv`); фиксированного места в проекте нет.

---

## 6. Просмотр трасс и SNR

### 6.1. VIEW-001 (разрез колебательных трасс)

Источник: `core/view/wiggle.py`. Ничего не пишет на диск. Читает: `waveforms/` (список ID — из SQLite `asset kind=mseed` под выбранным корнем, иначе из папок) и список суток — **включая** сутки сверки (`list_device_ids(include_calib=True)`, `list_dates_for_ids` → `list_mseed_days(include_calib=True)`); ТН — из `process/stack*`.

### 6.2. SNR-001

Источник: `core/view/snr_store.py` (`save_run`, `result_to_dict`, `sidecar_path`).

Каждый «Рассчитать» → новый `run_id`, ничего не перезаписывается:

| Артефакт | Путь | Формат |
|----------|------|--------|
| Лента прогонов | рядом с выбранным MiniSEED: `<ID>_<дата>_snr_runs.jsonl` (если файл не `*_4C.mseed` — `<stem>_snr_runs.jsonl`) | JSON Lines, дописывается |
| Результат | `process/snr/<run_id>_<ID>_<канал>/result.json` | JSON, `indent=2` |
| Журнал | `process/snr/work.log` | текст, дописывается |
| Индекс | `asset kind=snr_run`, `role=channel_snr`, `uid=snr:run:<run_id>` | `project-format.md` §4.1 |

Поля записи: `run_id`, `session_at`, `device_id`, `date_str`, `channel`, `fs`, `t_start`, `t_end`, `snr_db` (null при отсутствии сигнала), `status`, `energy_signal`, `energy_noise`, `n_signal`, `n_noise`, `sta_s`, `lta_s`, `threshold`, `detrigger`, `fmin`, `fmax`, `use_aic`, `auto_params`, `min_dur_s`, `max_events`, `noise_s`, `n_crossings`, `n_short_rejected`, `windows[]` (`kind`, `t0`, `t1`, `i0`, `i1`).

> **⚠ Расхождение.** SNR-001 §2: `process/snr/<run_id>/result.json` и `waveforms/…/snr_runs.jsonl`. В коде папка — `<run_id>_<ID>_<канал>`, а jsonl называется `<ID>_<дата>_snr_runs.jsonl` и лежит рядом с тем MiniSEED, который выбрал пользователь (не обязательно в `waveforms/`).

---

## 7. Инклинометрия `trajectory/` и экспорт

Источник: `core/trajectory/project_io.py` (`save_inclinometry`, `load_inclinometry`, `publish_inclinometry_to_map`), `core/trajectory/io.py` (`save_trajectory_csv`), `core/trajectory/models.py` (`TrajectoryResult.to_dataframe`), `core/trajectory/survey_params.py`.

| Файл | Формат | Содержимое |
|------|--------|------------|
| `survey.csv` | `;`, UTF-8 BOM | колонки `MD`, `Incl`, `Az` — станции замера |
| `params.json` | JSON | `SurveyParams` целиком (`asdict`): идентификация (`well_name`, `wellbore`, `field_name`, …), вертикаль (`kb_elevation_m`, …), СК и устье (`crs_name`, `geo_crs`, `wellhead_n`, `wellhead_e`, `grid_convergence_deg`, `azi_orientation`, …), магнетизм (`declination_deg`, …), VS/DLS (`vs_azimuth_deg`, `course_length_m`, …), `extra` |
| `trajectory.csv` | `;`, UTF-8 BOM, `%.6f` | таблица с кириллическими заголовками (`TABLE_COLUMNS_RU` в `columns.py`: `MD, м`, `Зенитный угол, °`, …, `Дир. угол (интервал), °`). Колонка `Zабс, м` = TVD − `kb_elevation_m` |
| `sleeves.csv` | `;`, UTF-8 BOM | муфты/элементы хвостовика. Если есть колонка `MD, м`, при загрузке проекта точки пересчитываются и `Zабс, м` = TVD − `kb_elevation_m` |
| `state.json` | JSON | `saved_at`, `source_path`, `has_result`, `has_sleeves` |

`load_inclinometry` **пересчитывает** траекторию из `survey.csv` + `params.json`; `trajectory.csv` при загрузке не читается. `publish_inclinometry_to_map` пишет устье, ствол, забой и муфты в `maps/project.sqlite` (вставка или обновление по `stable_key`, `core/cartography/sync_trajectory.py`).

Экспорт: в корневой `exports/` код не пишет; окно карты предлагает `maps/exports/objects.csv`, `maps/exports/pn.gpx`, `maps/exports/map_view.png` (`app/map_window.py`) — см. `project-format.md` §3.

---

## 8. Кто пишет / кто читает

W — пишет, R — читает, (R) — читает опционально/как запасной вариант.

| Артефакт | IO-001 | CAL-001 | PROC-001 | VIEW-001 | SNR-001 | TRAJ-001 | MAP-001 |
|----------|:------:|:-------:|:--------:|:--------:|:-------:|:--------:|:-------:|
| `waveforms/…/*_4C.mseed` | W | R | R | R | R (выбранный файл) | | |
| `waveforms/…/*_record.json` / `.log` | W | R | | | | | |
| `waveforms/…/*_CHk_*.png` | W | | | | | | |
| `waveforms/…/.fractpoint-calib` | | W | R | (R, не фильтрует) | | | |
| `waveforms/…/*_snr_runs.jsonl` | | | | | W/R | | |
| `maps/bin_field_nodes.csv`, `r2_field_nodes.csv` | W | | | | | | не определено в коде |
| `calib/cal_*/…` | | W | | | | | |
| `process/<операция>/…` | | | W | R (`stack*`) | | | |
| `process/snr/…` | | | | | W | | |
| `trajectory/*` | | | | | | W/R | R (через `publish_inclinometry_to_map`) |
| `project.sqlite` → `asset` | W (`map_csv`; `mseed`/`record_*` по кнопке) | W/R | | R | W | W | |
| `maps/project.sqlite` | | | | | | W | W/R |

---

## 9. Что не определено в коде

- Шкала нарезки суток (UTC/местное) и смещение не сохраняются рядом с данными (§2.3).
- Полный список ключей `file_meta` в `record.json` зависит от ридера и не зафиксирован.
- Параметры прогонов обработки (полоса, частоты режектора, окно, `max_lag_s`) нигде не сохраняются, кроме имени папки.
- Формат `hits.json`, `clocks[]`, `telemetry[]` здесь не расписан — см. `core/calib/session.py` (`annotate_hits`), `clock.py` (`ClockVerdict`), `telemetry.py` (`TelemetryRow`).
- Колонки `sleeves.csv`.
- Автоматическая загрузка `maps/*_field_nodes.csv` слоем карты.

---

## 10. История

| Дата | Версия | Изменение |
|------|--------|-----------|
| 2026-09-24 | 0.1 | Первая редакция по коду `core/io_ingest`, `core/calib`, `core/process`, `core/view`, `core/trajectory`, `app/calib_window.py` |
