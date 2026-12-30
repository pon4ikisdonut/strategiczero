# SZ-SPEC-28 — Сдерживание и кризисы

**Milestone:** P4/P7 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Агрегированный условный stock, политический сигнал, бюджет, doctrine tag, confidence; никаких реальных процедур запуска, выбора целей, траекторий, эффекта поражения или инженерии.

## 2. Модель и абстрактные формулы

T'=clamp(T+Σ fictionalEventWeights−diplomacyRelief,0,100); perceivedRisk bounded game index.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Deterrence{country,abstractStock,policyTag,readinessBand,budget}`
- `Crisis{id,parties,tension,status,channels}`
- `Signal{id,source,visibility,tag,confidence}`
- `Commitment{id,treaty,aggregateLimit,schedule}`

## 4. Состояния и инварианты

Crisis latent→elevated→dialogue/de-escalation→resolved; signal public/restricted/retracted; inspection unknown/compliant/violation.

Political assurance is a distinct legal tag; no real attack mechanism attached to changes in readiness.

## 5. Команды, проверки и UX

### SZ-28-C01 — `Deterrence.SetPolicy`

- Payload: `countryId:Id; tag:Id; lawId:Id`.
- Предусловия и переход: Допустимый абстрактный тег и власть.
- Граничное условие: Политика не создает запас.
- UI / проверяемый сценарий: Кризисный центр.

### SZ-28-C02 — `Deterrence.AdjustAggregate`

- Payload: `countryId:Id; delta:Qty; cause:Id`.
- Предусловия и переход: Игровая транзакция или договорное ограничение.
- Граничное условие: Нельзя отрицательный агрегат; нет реальной спецификации.
- UI / проверяемый сценарий: Запас меняется один раз.

### SZ-28-C03 — `Crisis.PublishSignal`

- Payload: `crisisId:Id; tag:Id; visibility:Enum`.
- Предусловия и переход: Сигнал из библиотеки, ACL.
- Граничное условие: Секретный сигнал не отправлять всем.
- UI / проверяемый сценарий: Лента сигналов.

### SZ-28-C04 — `Crisis.OpenChannel`

- Payload: `crisisId:Id; counterpart:Id`.
- Предусловия и переход: Предложение консультации.
- Граничное условие: Бот может отказать; signal не гарантирует de-escalation.
- UI / проверяемый сценарий: Диалог.

### SZ-28-C05 — `Deterrence.Verify`

- Payload: `commitmentId:Id; reportId:Id`.
- Предусловия и переход: Агрегированная проверка, known/uncertain/breach.
- Граничное условие: Unknown не compliance.
- UI / проверяемый сценарий: Таблица.

## 6. Межсистемные связи

- [26 Формирования и снабжение](26_UNITS_ORGANIZATION.md)
- [27 Абстрактное игровое командование](27_ABSTRACT_MILITARY_COMMAND.md)
- [29 Катастрофы и восстановление](29_DISASTERS_RECONSTRUCTION.md)
- [30 Дипломатия и отношения](30_DIPLOMACY_RELATIONS.md)
- [31 Конструктор договоров](31_TREATY_DESIGNER.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-28-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
