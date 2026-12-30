# SZ-SPEC-05 — GIS и карта Земли

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

WGS84, плоская карта/глобус, temporal polygons, terrain, rivers, coasts, cities, elevation, climates, resource deposits, infrastructure; карта не зависит от FPS. Слои political, alliances, trade, population, production, energy, supply, research, humanitarian, uncertainty.

## 2. Модель и абстрактные формулы

LOD выбирает наиболее грубую геометрию с error≤threshold; площадь геодезическая; adjacency по топологии.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `GeoFeature{id,geometryRef,crs,type,validFrom,validTo,source}`
- `Region{id,geomRevision,neighbors,area}`
- `MapLayer{id,legend,viewPolicy}`
- `TileKey{projection,z,x,y,revision}`

## 4. Состояния и инварианты

Geometry: staging→validated→indexed→active→archived; layer: available/hidden/restricted.

Resolve geometry version separately from political control; changing title need not mutate polygon.

## 5. Команды, проверки и UX

### SZ-05-C01 — `Geo.Import`

- Payload: `datasetId:Id; crs:Code`.
- Предусловия и переход: Нормализовать координаты и проверить кольца, topology, source/license.
- Граничное условие: Антимеридиан, полюса, анклавы и мультирегионы не теряются.
- UI / проверяемый сценарий: Отчет дефектов; полигон у ±180 выбирается с обеих сторон.

### SZ-05-C02 — `Map.SelectDate`

- Payload: `date:Date; layerId:Id`.
- Предусловия и переход: Выбрать temporal revision и статус покрытия.
- Граничное условие: Неизвестная граница штрихуется, не заменяется нынешней.
- UI / проверяемый сценарий: Легенда дат; два среза одного региона различаются.

### SZ-05-C03 — `Map.Pick`

- Payload: `point:GeoPoint; layers:Set`.
- Предусловия и переход: Вернуть видимые объекты по геометрии; неоднозначность показать.
- Граничное условие: Касание границы, море, острова; нет фиктивного road edge.
- UI / проверяемый сценарий: Инспектор совпадений; клик на анклав выбирает анклав.

### SZ-05-C04 — `Map.SetViewport`

- Payload: `projection:Enum; zoom:Ratio; center:GeoPoint`.
- Предусловия и переход: Вычислить LOD/tiles без изменения game state.
- Граничное условие: Смена проекции сохраняет выделенный ID.
- UI / проверяемый сценарий: Тест переключения globe/flat, тайлы не раскрывают секреты.

## 6. Межсистемные связи

- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [18 Инфраструктура и стройка](18_INFRASTRUCTURE_CONSTRUCTION.md)
- [22 Транспорт и логистика](22_LOGISTICS_TRANSPORT.md)
- [40 UI и локализация](40_UI_UX_LOCALIZATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-05-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Пространственная модель, слои и QA геометрии

Типы: land region polygon, island group multipolygon, water region, city point, river polyline, elevation raster/derived terrain, route node/link. SpatialIndex immutable per geometry revision; административная иерархия country→region→district при доступности, городской объект связан с containing region по временной версии. Изменение полигона не создает новый город. Физическая геометрия независима от правового статуса. Соприкосновение в точке не сухопутная граница; мост или паром добавляет отдельное инфраструктурное ребро. Учитывать береговые полигоны, озера, острова и территориально разорванные объекты.
| Слой | Значение на карте | Инспектор |
|---|---|---|
| Political | sovereignty/control/claim patterns | даты, источник, статус |
| Alliances | организации/соглашения | юридический тип и членство |
| Economy | агрегаты GDP/рост | единица, дата, confidence |
| Infrastructure | транспорт и мощности | condition, throughput |
| Industry | объекты и очередь | recipe, capacity, bottleneck |
| Power | сеть и доступ | MW, MWh, shortfall |
| Population | агрегированная плотность | число, источник |
| Trade | видимые потоки | qty, период, стоимость |
| Research | научная инфраструктура | labs, accessibility |
| Climate/disaster | категории состояния | дата и источник |
| Humanitarian | агрегированные потребности | fulfilled/unmet |
| Unit logistics | условный game-level supply | readiness и ограничения |
| Strategic status | игровые политические индексы | uncertainty, не реальные цели |
Слои имеют metadata unit/category, validity date, coverage, min/max scale, legend, opacity, viewPolicy и display-order. Видимость вычисляется серверной проекцией; закрытый объект не отправляется как тайл, метка, tooltip, search hit или скрытый heatmap scalar. UI может хранить локальный layout, но не mutable authoritative geometry.
Координаты WGS84 longitude/latitude decimal degrees. Валидный lat −90..90, lon normalize по принятому контракту. Геодезическую площадь sanity-check по синтетической геометрии и известной проекции; для вычислений нельзя использовать screen pixel area. LOD выбирается по screen-space error, сохраняет топологически критические участки. Ключ tile cache: content hash, geometry revision, projection, zoom, x/y, view policy; смена исторической даты или доступа инвалидирует нужный кеш. UI selection сохраняет stable ID при смене projection, зуме и языке. Если точные данные города отсутствуют, агрегация региональная с явным статусом, не выдумывать координату.
Набор пространственных тестов: multipart island, donut polygon с анклавом, общая граница-сегмент, касание в точке, antimeridian, полярная область, self-intersection, отсутствующий CRS, неверное кольцо, очень маленький остров. Проверить pick в обоих projection, neighbor graph без self-edge, сохранение ID при generalized rendering, смену дат, невозможность выбора закрытого объекта. Измерить загрузку тайлов и FPS на нескольких масштабе, не обещать 60fps до замера.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-05-G01 | Synthetic polygon antimeridian, enclave и остров. | Pick долготы179/-179, клик на enclave, переключение globe. | Обе стороны одного feature, анклав выделен отдельно, ID persistent. |
| SZ-05-G02 | Два региона соприкасаются в точке, третий общей границей. | Build adjacency. | Ребро только общей границы; инфраструктурный bridge отдельный edge. |
| SZ-05-G03 | Закрытый слой имеет один объект и агрегированную метрику. | Neutral viewer query tile/search/pick. | Ни label, ни heat scalar, ни raw ID не попадают в результат. |
| SZ-05-G04 | Геометрия rev1 до boundary, rev2 после; open cache rev1. | SelectDate rev2 и тот же viewport. | Cache key меняется, старые политические полигоны не отображаются. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-05-P01: Geo.Import

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "datasetId": "fixture:geo_import_datasetid_existing",
  "crs": "EPSG:4326"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-05-P01-01 | `datasetId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:geo_import_datasetid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-05-P01-02 | `crs: Code` | registered CRS code | MISSING_FIELD | `INVALID:999` → UNKNOWN_CRS | Explicit valid transformation and unit required before GIS import. |

### SZ-05-P02: Map.SelectDate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "date": "2000-02-29",
  "layerId": "fixture:map_selectdate_layerid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-05-P02-01 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |
| SZ-05-P02-02 | `layerId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:map_selectdate_layerid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-05-P03: Map.Pick

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "point": {
    "lon": 30,
    "lat": 50
  },
  "layers": [
    "political"
  ]
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-05-P03-01 | `point: GeoPoint` | bounded decimal degrees lon/lat with declared CRS | MISSING_FIELD | `{"lon":30,"lat":91}` → COORD_OUT_OF_RANGE; `{"lat":50}` → MISSING_FIELD | Use synthetic map geometry fixture, not operational coordinates or mapping to real targeting. |
| SZ-05-P03-02 | `layers: Set` | bounded distinct typed IDs/enum values, canonicalize ordering | MISSING_FIELD | `["political","political"]` → DUPLICATE_MEMBER or explicit canonical policy; `["fixture:unknown"]` → UNKNOWN_REF | — |

### SZ-05-P04: Map.SetViewport

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "projection": "flat",
  "zoom": "0.25",
  "center": {
    "lon": 30,
    "lat": 50
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-05-P04-01 | `projection: Enum` | closed registry enum, case-sensitive; declared allowed values flat, globe | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |
| SZ-05-P04-02 | `zoom: Ratio` | positive finite view scale, clamp at UI settings | MISSING_FIELD | `-0.01` → RANGE; `NaN` → BAD_TYPE | View projection only, no authoritative game math. |
| SZ-05-P04-03 | `center: GeoPoint` | bounded decimal degrees lon/lat with declared CRS | MISSING_FIELD | `{"lon":30,"lat":91}` → COORD_OUT_OF_RANGE; `{"lat":50}` → MISSING_FIELD | Use synthetic map geometry fixture, not operational coordinates or mapping to real targeting. |

