# SZ-SPEC-10 — Парламент и выборы

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Партии, идеология, места, коалиции, issue salience, кворум, выборы и сроки; не случайные независимые голоса.

## 2. Модель и абстрактные формулы

yes≥approvalThreshold ∧ participation≥ceil(quorum×eligible); ties stable rule.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Party{id,platform,seats,approval}`
- `Legislature{id,term,seats,rules}`
- `Ballot{id,motion,eligible,choices,status}`
- `Coalition{id,members,agreement,validity}`

## 4. Состояния и инварианты

Election: scheduled→campaign→poll→certified→seated; ballot: open→closed→passed/rejected/noQuorum.

Abstention and absence represented separately; old chamber term ends under constitutional rules.

## 5. Команды, проверки и UX

### SZ-10-C01 — `Election.Schedule`

- Payload: `date:Date; rulesId:Id`.
- Предусловия и переход: Проверить полномочие и срок; создать кампанию.
- Граничное условие: Досрочные выборы отдельно отменяют старую.
- UI / проверяемый сценарий: Календарь; один активный цикл на орган.

### SZ-10-C02 — `Election.Certify`

- Payload: `id:Id; votes:Map`.
- Предусловия и переход: Проверить electorate; распределить места, остатки детерминированы.
- Граничное условие: Ничья по установленному правилу.
- UI / проверяемый сценарий: Результаты; сумма мест точна.

### SZ-10-C03 — `Parliament.Cast`

- Payload: `ballotId:Id; faction:Id; choice:Enum; seats:u32`.
- Предусловия и переход: Открытый ballot, места доступны; записать голос.
- Граничное условие: Изменение заменяет, не добавляет.
- UI / проверяемый сценарий: Таблица; 60+40 из 100 не превышает 100.

### SZ-10-C04 — `Parliament.Close`

- Payload: `ballotId:Id`.
- Предусловия и переход: Зафиксировать quorum/result, создать событие.
- Граничное условие: Недостаточный кворум не равен голосованию против.
- UI / проверяемый сценарий: Порог и причина; 40 при 50% не проходит.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [32 Переговоры, ратификация и соблюдение](32_NEGOTIATION_RATIFICATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-10-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
