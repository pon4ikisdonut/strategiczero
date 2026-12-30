# SZ-SPEC-12 — Кабинет и AI-министры

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Мандаты, бюджет, приоритет, автономия, вето и уведомления. Рекомендация не расходует средства.

## 2. Модель и абстрактные формулы

available=appropriation−spent−reserved; score=benefit−cost−risk.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Ministry{id,domain,office,mandate}`
- `Delegation{id,actor,capabilities,budget,expiry}`
- `Advice{id,command,reason,impact,status}`

## 4. Состояния и инварианты

Advice: proposed→pending→approved/vetoed/expired→executed/rejected; delegation active→revoked/expired.

Revocation stops new actions but not already accepted production obligations.

## 5. Команды, проверки и UX

### SZ-12-C01 — `Cabinet.SetMandate`

- Payload: `ministryId:Id; goals:Map; actions:Set`.
- Предусловия и переход: Право назначения, ограниченный scope.
- Граничное условие: Нельзя делегировать отсутствующее право.
- UI / проверяемый сценарий: Карточка министра; science не подписывает treaty.

### SZ-12-C02 — `Cabinet.Propose`

- Payload: `ministryId:Id; intent:Typed`.
- Предусловия и переход: Сохранить объяснение и estimated impact.
- Граничное условие: Устаревшая смета помечается.
- UI / проверяемый сценарий: Очередь советов; proposal не меняет ledger.

### SZ-12-C03 — `Cabinet.Approve`

- Payload: `adviceId:Id; rev:u32`.
- Предусловия и переход: Повторная validation, отправить обычную команду.
- Граничное условие: Resource shortfall отклоняет.
- UI / проверяемый сценарий: Подтверждение; при closed budget нет минуса.

### SZ-12-C04 — `Cabinet.Veto`

- Payload: `adviceId:Id`.
- Предусловия и переход: До commit; отменить pending advice.
- Граничное условие: Выполненная команда не отменяется вето.
- UI / проверяемый сценарий: Таймер; гонка approve/veto имеет один результат.

## 6. Межсистемные связи

- [09 Конституция и правительство](09_GOVERNMENT_CONSTITUTION.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [14 Казна, налоги, долг](14_TREASURY_TAX_DEBT.md)
- [34 Боты и планирование](34_AI_BOTS.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-12-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
