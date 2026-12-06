# Отчёты и расхождения

## Отчёты заказчику

Файлы для скачивания:

- [FractPoint_BA_UML_FR_NFR_2026-09-03.docx](../assets/reports/FractPoint_BA_UML_FR_NFR_2026-09-03.docx)
- [FractPoint_BA_UML_FR_NFR_2026-09-03.pdf](../assets/reports/FractPoint_BA_UML_FR_NFR_2026-09-03.pdf)
- [FractPoint_CAL-001_delta_2026-09-18.docx](../assets/reports/FractPoint_CAL-001_delta_2026-09-18.docx)
- [FractPoint_CAL-001_delta_2026-09-18.pdf](../assets/reports/FractPoint_CAL-001_delta_2026-09-18.pdf)
- [FractPoint_delta_2026-10-04.docx](../assets/reports/FractPoint_delta_2026-10-04.docx)
- [FractPoint_delta_2026-10-04.pdf](../assets/reports/FractPoint_delta_2026-10-04.pdf)
- [FractPoint_Отчет_реализация_функционала_2026-12-04.docx](../assets/reports/FractPoint_Отчет_реализация_функционала_2026-12-04.docx)
- [FractPoint_Отчет_реализация_функционала_2026-12-04.pdf](../assets/reports/FractPoint_Отчет_реализация_функционала_2026-12-04.pdf)
- [Информационнй отчет 02_10.docx](../assets/reports/Информационнй отчет 02_10.docx)
- [Информационный отчет 23_10.docx](../assets/reports/Информационный отчет 23_10.docx)

Сводный отчёт по реализации функционала (срез 4 декабря 2026 г.) — PDF/DOCX в списке выше (в исходном имени файла могло встречаться написание FracPoint; в базе знаний используется **FractPoint**).

## Журнал расхождений документов

| Документ | Проблема | Как читать |
|----------|----------|------------|
| `docs/modules/README.md` | Таблица статусов/версий отстаёт (IO, PROC, STAT, SPEC и др.) | Верить **шапкам карточек** `.md` и разделу «Модули» этой базы |
| `docs/architecture/TARGET-ARCHITECTURE.md` §4.8 (от 25.09) | Целевая архитектура не отражает текущую реализацию окон и версий | Использовать как исторический процессный контекст; статусы — из карточек |
| Написание **FracPoint** / **FractPoint** | В исходных документах встречается оба варианта | В этой базе знаний везде **FractPoint** |
| SIG-001 | Функции фактически разнесены по SPEC / SNR / VIEW / фильтру / контроль качества | Карточка SIG-001 — постановка; рабочие инструменты — отдельные страницы |
| LOC-001 или LOC-WIN | LOC-001 — проектная постановка; рабочее окно — LOC-WIN | Для пользователя смотреть [LOC-WIN](../modules/loc-win.md) |

## Архитектура (справочно)

Исходный текст целевой архитектуры сохранён для разработчиков: [TARGET-ARCHITECTURE](../developer/target-architecture.md). Помните про устаревание раздела 4.8.
