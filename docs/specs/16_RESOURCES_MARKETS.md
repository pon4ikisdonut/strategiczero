# SZ-SPEC-16 — Рынки и ресурсы

**Milestone:** P2 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Нефть, топливо, газ, уголь, гражданский абстрактный уран, пища, вода, MWh, сталь, алюминий, медь, редкоземельные, литий, химикаты, электроника, чипы, бетон, станки, детали, consumer goods. У каждого единица и storage class.

## 2. Модель и абстрактные формулы

P'=clamp(P×[1+α×(D−S)/max(D,S,ε)],floor,cap); fixed unit conversion.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Resource{id,unit,scale,storageClass,shelfLife,substitutes}`
- `MarketOrder{id,side,good,qty,limit,owner,expiry}`
- `Fill{id,buy,sell,qty,price}`

## 4. Состояния и инварианты

Order: open→partial→filled/cancelled/expired; price quote indicative/firm/expired.

Matching must reserve both money and goods; limit price not guaranteed settlement if fees exceed declared bound.

## 5. Команды, проверки и UX

### SZ-16-C01 — `Market.PlaceBuy`

- Payload: `resourceId:Id; qty:Qty; limit:Money`.
- Предусловия и переход: Положительный объем, денежный резерв.
- Граничное условие: Цена сверх лимита не проходит.
- UI / проверяемый сценарий: Стакан; cancel освобождает остаток.

### SZ-16-C02 — `Market.PlaceSell`

- Payload: `lotId:Id; qty:Qty; limit:Money`.
- Предусловия и переход: Free usable lot, reserve.
- Граничное условие: Damaged не продается как usable.
- UI / проверяемый сценарий: Наличие; двойной sell отклонен.

### SZ-16-C03 — `Market.Match`

- Payload: `marketId:Id; tick:Tick`.
- Предусловия и переход: Совместимые лимиты и доступ; fill и ledger.
- Граничное условие: Partial сохраняет остаток.
- UI / проверяемый сценарий: Сделки; buy100/sell40→40.

### SZ-16-C04 — `Market.Reprice`

- Payload: `marketId:Id; period:Period`.
- Предусловия и переход: Ограниченный пересчет по спросу и предложению.
- Граничное условие: Нулевой объем last known/unknown.
- UI / проверяемый сценарий: График цены; нет supply→cap, не infinity.

## 6. Межсистемные связи

- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [17 Торговля, валюта и санкции](17_TRADE_FX_SANCTIONS.md)
- [19 Энергетика и коммунальные сети](19_ENERGY_UTILITIES.md)
- [20 Фабрики, рецепты и очереди](20_FACTORIES_PRODUCTION.md)
- [21 Склады и физическая бухгалтерия](21_WAREHOUSES_INVENTORY.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-16-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Каталог ресурсов и детерминированный рынок

| Resource family | Canonical unit | Storage / movement |
|---|---|---|
| ore, coal, grain, cement | kg or fixed tonne scale | bulk |
| steel, aluminium, copper | mass | industrial |
| oil, fuel, chemicals | declared mass/volume unit | compatible tanks |
| gas/water | declared volume | network/tank |
| rare earth, lithium | mass | industrial |
| abstract civilian uranium input | abstract industry unit | civilian category only |
| electricity | MWh flow | grid or supported buffer |
| labor | person-hour flow | not stored |
| electronics/chips | items/batches | controlled goods |
| machine tools, spare parts | items | equipment/storage |
| consumer goods | defined bundle | mixed goods |
| original equipment variant | whole items/version ref | warehouse class |
ResourceDef содержит dimension, canonical scale, minStep, storageClass, shelfLife/quality policy, converter table, marketable flag, substitution group, source and era. Conversion kg→tonne uses exact rational scale and explicit rounding; нельзя суммировать разные dimensions. Mods can add resources but must specify unit and economy implications. Labor-hours и MWh как flow не превращать в постоянный физический stock без отдельной модели storage. Извлечение primitive resource потребляет доступность месторождения и capacity/labor/time; не бесплатный вывод.
Market order включает origin market/warehouse, owner, side, qty, remaining, unit, limit price, currency, expiry, reservation IDs, time priority, legal eligibility. Proposed matching: highest buy limit then earliest sequence; lowest sell then earliest sequence; stable orderId tie. Settlement price выбрать ADR, показать в preview. До исполнения проверить buyer cash including fees, seller lot, authorized ownership, restrictions and delivery feasibility. Partial fill immutable event уменьшает remaining; cancel releases unused reserve. Transfer ownership отдельно от location: товар может быть куплен в порту и ждать транспорт. Trade contract reservation не доступен спотовому рынку.
Price reference update toy: demand120, supply80, price100, alpha .25; imbalance 40/120, reference≈108.33 with rounding/clamp. Не реальное предсказание. Если ни продаж, ни спроса, last known or unknown policy. Extreme scarcity capped, no division zero. Supply responds через производство/импорт with time and inputs, цена сама не создает товары. Substitution только declared recipe ratios and quality effect; if 2 alternative units replace one original, consume 2. No arbitrary conversion between money and missing resources.
UI: resource dictionary with unit and storage use, local market price/volume/shortage, buy/sell order form, origin and destination, fee estimate, partial fills, cancellation reason, tariffs/restrictions. Graph shows price history plus confidence and actual trade volume. Tests: no orders/no supply, equal-price ordering, expired bid, asymmetric limit, insufficient funds including fees, double reserve, damaged lot excluded, rounding minStep, illegal substitution, restricted counterpart, identical sequence replay.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-16-G01 | Buy100 max10, sell40 min8, adequate reserve. | Match then cancel outstanding. | 40 delivered/settled, 60 outstanding released on cancel. |
| SZ-16-G02 | Two equal price sell orders with seq1 and2. | Buy matching first order quantity. | Seq1 fill first according rule; shuffled file order no change. |
| SZ-16-G03 | Demand120 supply80 price100 alpha.25. | Reprice. | Approx108.33 bounded and rounded; no physical goods added. |
| SZ-16-G04 | Lot10 damaged offered as usable, recipe substitutes incompatible dimension. | PlaceSell then Substitute. | Both rejected with specific reasons; lot stays damaged. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-16-P01: Market.PlaceBuy

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "resourceId": "fixture:market_placebuy_resourceid_existing",
  "qty": "10",
  "limit": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-16-P01-01 | `resourceId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:market_placebuy_resourceid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-16-P01-02 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |
| SZ-16-P01-03 | `limit: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-16-P02: Market.PlaceSell

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "lotId": "fixture:market_placesell_lotid_existing",
  "qty": "10",
  "limit": "10"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-16-P02-01 | `lotId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:market_placesell_lotid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-16-P02-02 | `qty: Qty` | canonical Qty | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |
| SZ-16-P02-03 | `limit: Money` | fixed minor Money | MISSING_FIELD | `NaN` → BAD_NUMBER; `99999999999999999999999999999999` → OVERFLOW; negative → RANGE | — |

### SZ-16-P03: Market.Match

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "marketId": "fixture:market_match_marketid_existing",
  "tick": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-16-P03-01 | `marketId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:market_match_marketid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-16-P03-02 | `tick: Tick` | Tick exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | Deadline/target/event time checked against simulation UTC and phase, not wall time. |

### SZ-16-P04: Market.Reprice

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "marketId": "fixture:market_reprice_marketid_existing",
  "period": {
    "start": "2000-02-01",
    "end": "2000-03-01"
  }
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-16-P04-01 | `marketId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:market_reprice_marketid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-16-P04-02 | `period: Period` | typed nonempty interval [start,end), declared cadence | MISSING_FIELD | `{"start":"2000-03-01","end":"2000-02-01"}` → INVALID_INTERVAL | Close/query only appropriate past/current periods; no duplicate close and no unit mixing. |

