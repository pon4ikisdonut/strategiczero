# SZ-SPEC-06 — Государства и преемственность

**Milestone:** P1/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Стабильный ID страны не ISO; правовой суверенитет, фактический контроль, притязание и признание независимо. Разделение/объединение распределяет активы и обязательства.

## 2. Модель и абстрактные формулы

A_i=floor(A×populationShare_i), остаток по stable ID; физические активы передаются по месту, не долям.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Country{id,names,aliases,capital,regime,existence}`
- `Territory{region,sovereign,controller,claims,interval}`
- `SuccessionPlan{oldIds,newIds,assets,treaties}`
- `Recognition{from,to,status,date}`

## 4. Состояния и инварианты

Country: proposed→recognized/existing→dissolved/successor; title/control/claim all independent.

On split, legal entity status and property settlement must complete together or roll back; history retains former IDs.

## 5. Команды, проверки и UX

### SZ-06-C01 — `Country.ApplySuccession`

- Payload: `planId:Id; revision:u32`.
- Предусловия и переход: Все новые ID и доли валидны; атомарно распределить население, долг, запасы, договоры.
- Граничное условие: Неделимый актив одному или escrow, спорные обязательства отмечены.
- UI / проверяемый сценарий: Мастер сопоставления; суммарные активы сохраняются.

### SZ-06-C02 — `Region.TransferControl`

- Payload: `regionId:Id; controllerId:Id; cause:Id`.
- Предусловия и переход: Изменить de facto контроль; пересмотреть доступ грузов.
- Граничное условие: Не менять суверенитет автоматически.
- UI / проверяемый сценарий: Двойные слои карты; claim остается.

### SZ-06-C03 — `Region.TransferTitle`

- Payload: `regionId:Id; countryId:Id; treatyId:Id`.
- Предусловия и переход: Только действующий инструмент; изменить юридический статус.
- Граничное условие: Де-факто контроль может отличаться.
- UI / проверяемый сценарий: Таймлайн территории; население не телепортируется.

### SZ-06-C04 — `Country.Recognize`

- Payload: `targetId:Id; status:Enum`.
- Предусловия и переход: Право внешней политики, направленное отношение.
- Граничное условие: A→B не значит B→A.
- UI / проверяемый сценарий: Матрица признания.

## 6. Межсистемные связи

- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [05 GIS и карта Земли](05_EARTH_MAP_GIS.md)
- [08 Население и общество](08_POPULATION_SOCIETY.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: проверены тесты SZ-06-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Правовой статус и распределение активов

| Домен преемственности | Политика | Проверка |
|---|---|---|
| регионы | явная карта legal title/control/claims | один действующий controller или neutral |
| люди | сохранять когорты по месту | численность сохраняется кроме отдельной миграции |
| стационарные активы | по региону и legal settlement | один factory ID |
| склады и лоты | location и owner независимо | qty conserved |
| денежные средства | договорные доли в каждой валюте | двойная запись |
| долг | распределение инструментов и споров | principal conserved кроме explicit writeoff |
| договора | explicit succession/consent/suspension | нет автоматического обязательства |
| организации | admission/continuation rule | голосование отдельно |
| техправа и лицензии | правообладание/допуск | old version references remain |
| дипломатическая память | переход по объявленной политике | claims и recognition не исчезают |
Страна хранит устойчивый ID, интервал существования, локализованные имена и aliases по датам, capital ref, regime ref, predecessor/successor links. ISO-код не используется primary key, потому что код может меняться или переиспользоваться. Не использовать имя для уникальности. Region legal title и de facto control могут расходиться; claim есть направленная запись с источником, статусом и датой. Recognition направленное свойство A к B, не глобальная истина. Карта показывает нейтральные легенды и различие правовых статусов, а не скрыто решает реальный спор.
События rename, capital relocation, regime change, merger, split, transfer control, transfer title и recognition отличаются полями. Rename не изменяет countryId; перенос столицы имеет срок и временный центр; потеря контроля не меняет legal title без отдельного инструмента. Преемственность составляется как settlement plan, валидируется на staging, затем атомарно публикуется; обрывы ссылок на исторический country ref запрещены. Условия договора могут пережить старого участника, если есть explicit successor clause; неизвестный статус помещается в review/disputed, не применяется по умолчанию.
Пример вымышленного раздела: 101 minor units cash, доли 60/40; floor 60 и 40, остаток 1 назначен определенному счету по политике. Завод в регионе A переходит по settlement, груз направленный B остается transit и проверяет новый access. Население остается в когортах; если сценарий хочет миграцию, отдельный event. Капитал, депозиты и долг проверять independently. Если один из обязательных активов не имеет назначения, reject whole settlement. После commit прежний countryId архивен и доступен хронике, но не selectable как существующий.
Тесты: смена имени при активном договоре не ломает party ID; признание A→B не меняет B→A; control transfer сохраняет claim; юридическая передача не переносит город; повтор split не создает новый stock; сохранение после merger загружает архивные ссылки; карта на boundary показывает соответствующий статус. UI settlement editor: список затронутых активов, сумма до/после, спорные обязательства, source/fiction, выбор сценарного правила и подтверждение.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-06-G01 | A cash101, shares B60% C40%, fixed factory в C. | ApplySuccession. | 101 сохранено по rounding policy, factory только C; old A архивирован. |
| SZ-06-G02 | Регион legal A, control A, claim B, shipment доступ B отсутствует. | TransferControl в B. | Legal A и claim B неизменны; новый transit check, no teleport. |
| SZ-06-G03 | Договор с country A, A переименовывается. | Rename и Resolve diplomacy party. | Party ID сохраняется, отображаемое имя меняется на effective date. |
| SZ-06-G04 | План split не назначил один долг. | ApplySuccession expectedRev. | Весь settlement отклонен; ресурсы/население/казна остаются прежними. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-06-P01: Country.ApplySuccession

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "planId": "fixture:country_applysuccession_planid_existing",
  "revision": 1
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-06-P01-01 | `planId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:country_applysuccession_planid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-06-P01-02 | `revision: u32` | u32 exact integral value; max 4294967295; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 4294967296 → OVERFLOW/RANGE | Compare against consistent authoritative revision; older valid integer may still be STALE_REVISION. |

### SZ-06-P02: Region.TransferControl

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "regionId": "fixture:region_transfercontrol_regionid_existing",
  "controllerId": "fixture:region_transfercontrol_controllerid_existing",
  "cause": "fixture:region_transfercontrol_cause_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-06-P02-01 | `regionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:region_transfercontrol_regionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-06-P02-02 | `controllerId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:region_transfercontrol_controllerid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-06-P02-03 | `cause: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:region_transfercontrol_cause_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-06-P03: Region.TransferTitle

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "regionId": "fixture:region_transfertitle_regionid_existing",
  "countryId": "fixture:region_transfertitle_countryid_existing",
  "treatyId": "fixture:region_transfertitle_treatyid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-06-P03-01 | `regionId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:region_transfertitle_regionid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-06-P03-02 | `countryId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:region_transfertitle_countryid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-06-P03-03 | `treatyId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:region_transfertitle_treatyid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-06-P04: Country.Recognize

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "targetId": "fixture:country_recognize_targetid_existing",
  "status": "recognized"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-06-P04-01 | `targetId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:country_recognize_targetid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |
| SZ-06-P04-02 | `status: Enum` | closed registry enum, case-sensitive; declared allowed values recognized, unrecognized, disputed | MISSING_FIELD | `__unknown__` → UNKNOWN_ENUM; numeric ordinal not accepted | — |

