# SZ-SPEC-04 — Исторические данные и происхождение

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Снимки, датированные события, лицензии и явные пробелы. Реальные факты не смешиваются с оценкой; границы нельзя интерполировать как экономические ряды.

## 2. Модель и абстрактные формулы

snapshot=max date≤start; state=fold(ordered events between snapshot and start); continuous estimate linear only with interval and coverage.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Source{id,url,publisher,license,retrievedAt,hash}`
- `HistoricalFact{id,subject,attribute,value,validFrom,validTo,sourceIds,confidence}`
- `Bookmark{date,hash,coverage}`
- `Event{id,date,order,patch,refs}`

## 4. Состояния и инварианты

Fact: imported→reviewed→accepted/disputed→superseded; coverage: observed/estimated/unknown/fictional.

Store publication date separately from effective date; a dataset released later may describe an earlier period without retroactive interpolation.

## 5. Команды, проверки и UX

### SZ-04-C01 — `History.Import`

- Payload: `manifest:SourceManifest; checksum:Hash`.
- Предусловия и переход: Проверить лицензию, schema, источник; staging, dry-run, commit пакета.
- Граничное условие: Неизвестная лицензия или конфликт без решения блокирует публикацию.
- UI / проверяемый сценарий: Отчет строк импорта; повтор одной версии не дублирует факты.

### SZ-04-C02 — `History.Resolve`

- Payload: `subjectId:Id; attribute:Id; date:Date`.
- Предусловия и переход: Интервал [validFrom,validTo); вернуть observed/estimated/unknown/fictional и ссылки.
- Граничное условие: Две противоречивые версии сохраняются до редакторского решения.
- UI / проверяемый сценарий: Инспектор provenance; факт не действует ровно в validTo.

### SZ-04-C03 — `History.EstimateSeries`

- Payload: `seriesId:Id; date:Date`.
- Предусловия и переход: Сопоставимые точки и единицы, метод зарегистрирован.
- Граничное условие: Нет края — unknown/явная модель, не притворяться точным.
- UI / проверяемый сценарий: Пунктир оценки; midpoint 20/40 дает 30 с меткой estimate.

### SZ-04-C04 — `History.VerifyCoverage`

- Payload: `date:Date; domains:Set`.
- Предусловия и переход: Отчет полноты по полям каждой страны.
- Граничное условие: Пустой data pack не считается историческим.
- UI / проверяемый сценарий: Таблица покрытия; strict mode предупреждает/блокирует.

## 6. Межсистемные связи

- [03 Календарь, время и scheduler](03_CALENDAR_SIMULATION_CLOCK.md)
- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [07 Сценарии и будущее](07_SCENARIOS_FUTURE_GENERATION.md)
- [13 Макроэкономика](13_MACROECONOMY.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-04-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
