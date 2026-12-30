# SZ-SPEC-04 — Исторические данные и происхождение

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Снимки, датированные события, лицензии и явные пробелы. Реальные факты не смешиваются с оценкой; границы нельзя интерполировать как экономические ряды.

## 2. Модель и абстрактные формулы

snapshot=max date≤start; state=fold(ordered events between snapshot and start); continuous estimate linear only with interval and coverage.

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

Критерий готовности: проверены тесты SZ-04-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Источники, темпоральное хранилище и покрытие

| Категория | Метаданные | Нельзя выводить |
|---|---|---|
| физическая карта | CRS, edition, scale, лицензия, hash | историческую принадлежность по современной карте |
| динамические границы | интервал, юридический статус, viewpoint, источники | точный день из year-only границы |
| население | census/estimate, reference date, регион, метод | ежедневную точную демографию |
| экономический ряд | год, валюта, цены, дефлятор, revision | неизвестный месяц из годового итога |
| договор | текст, дата подписи/действия, стороны, legal type | коллективную оборону из политической assurance |
| техника/наука | класс, доступность, provenance | точные ежедневные запасы |
| будущее | generator version, seed, base, model | достоверный прогноз реальности |
Кандидаты для последующей проверки лицензий: Natural Earth (физическая база), CShapes (исторические государственные границы), национальные статистические ведомства и World Bank, UN Treaty Collection и оригинальные публикации соглашений. Не считать источники уже импортированными. Для любого набора проверить точную версию, историческое покрытие, право копировать, модифицировать и распространять; сохранить ссылку, правовой текст/идентификатор лицензии, hash загрузки, дату извлечения и скрипт преобразования. Если лицензия на производный пакет неясна, блокировать релиз, а не угадывать.
Модель статуса данных: observed(day/month/year precision); derived(method, source IDs); estimated(method, interval, confidence); unknown(reason); fictional(generator and seed). Числовой confidence не заменяет категорию происхождения. Факт имеет valid_from, valid_to, published_at и ingested_at. Исправление источника создает superseding record, а не silently перезаписывает исторический факт. При конфликте исторических свидетельств сохранять версии и причину выбора в сценарии; юридический title, control и claim отдельно, разные точки зрения не смешиваются.
Импорт staging → schema checks → unit normalization → temporal reference validation → geometry validation → provenance review → content hash → immutable package. Отчет содержит число записей в каждом статусе, пропуски на timeline, список конфликтующих ID. Промежуточные даты восстанавливать из последнего подтвержденного bookmark и событий до нужного дня; непрерывные ряды оценивать только разрешенным методом, политические границы никогда не интерполировать линейно. При gaps в архиве явная оценочная политика, а не подмена ближайшей современной картой.
Сценарий фикстуры: три вымышленных государства, split в середине года, один спорный timestamp, один регион изменяется на boundary, количественный ряд содержит 20 и 40 через год без промежуточных данных. На середине допустима помеченная оценка 30, геометрия же сохраняет предшествующий подтвержденный статус либо unknown. Импорт дважды дает identical hash; query before/on/after date resolves правильно; unknown license блокирует публикацию. Проверить, что экспорт энциклопедии дает источник для каждого наблюденного значения. Файл manifest не должен содержать частных credentials доступа к архиву.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-04-G01 | HistoricalFact validFrom Jan1, validTo Jul1, следующее значение from Jul1. | Resolve Jun30/Jul1; replay snapshot до Jul1. | Первое значение только Jun30, новое на Jul1; source IDs сохранены. |
| SZ-04-G02 | Набор датированных фактов, единственная неизвестная лицензия. | Import staging; повтор import с корректным source review. | Первый pack не публикуется; второй deterministic hash, нет двойных записей. |
| SZ-04-G03 | Два источника утверждают несовместимые title одного региона. | Resolve без scenario policy; затем указать reviewed choice. | Первый сообщает disputed/unknown; второй имеет rationale и обе исходные refs. |
| SZ-04-G04 | Ряд 20/40 в двух годах, географический факт известен только в первом. | Estimate midpoint обоих. | Числовой 30 estimate, геометрия не интерполирована; confidence различается. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-04-P01: History.Import

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "manifest": {
    "datasetId": "fixture:dataset",
    "license": "fixture:reviewed_license",
    "checksum": "fixture:digest",
    "sourceRefs": [
      "fixture:source"
    ]
  },
  "checksum": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-04-P01-01 | `manifest: SourceManifest` | versioned typed schema | MISSING_FIELD | `raw_eval()` → BAD_TYPE; missing nested required field → MISSING_FIELD at nested path | — |
| SZ-04-P01-02 | `checksum: Hash` | digest (hex proposal) | MISSING_FIELD | `xyz` → MALFORMED_HASH; valid different digest → HASH_MISMATCH | — |

### SZ-04-P02: History.Resolve

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "subjectId": "fixture:history_resolve_subjectid_existing",
  "attribute": "fixture:history_resolve_attribute_existing",
  "date": "2000-02-29"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-04-P02-01 | `subjectId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:history_resolve_subjectid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-04-P02-02 | `attribute: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:history_resolve_attribute_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-04-P02-03 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |

### SZ-04-P03: History.EstimateSeries

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "seriesId": "fixture:history_estimateseries_seriesid_existing",
  "date": "2000-02-29"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-04-P03-01 | `seriesId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:history_estimateseries_seriesid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-04-P03-02 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |

### SZ-04-P04: History.VerifyCoverage

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "date": "2000-02-29",
  "domains": [
    "history",
    "economy"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-04-P04-01 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |
| SZ-04-P04-02 | `domains: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["history","history"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

