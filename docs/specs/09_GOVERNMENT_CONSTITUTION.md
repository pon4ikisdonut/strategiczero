# SZ-SPEC-09 — Конституция и правительство

**Milestone:** P3 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Режим, лидер, ведомства, парламент, суд, автономия, гражданские свободы, коррупция и легитимность. Законность отделена от популярности.

## 2. Модель и абстрактные формулы

L'=clamp(L+effects−unmetCommitments,0,100); jurisdiction via authorityMatrix.

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `Constitution{id,version,regime,authority,amendment}`
- `Office{id,country,holder,term,permissions}`
- `Institution{id,type,scope,status}`

## 4. Состояния и инварианты

Office: vacant→appointed→acting/active→expired/revoked; constitution: draft→approved→effective→superseded.

An acting official receives the explicit subset of authority, not blanket rights.

## 5. Команды, проверки и UX

### SZ-09-C01 — `Government.Appoint`

- Payload: `officeId:Id; candidateId:Id`.
- Предусловия и переход: Проверить право и срок; заменить holder.
- Граничное условие: Вакансия не дает всем полномочий.
- UI / проверяемый сценарий: Кабинет; уникальная должность имеет одного держателя.

### SZ-09-C02 — `Government.Amend`

- Payload: `draftId:Id; voteId:Id`.
- Предусловия и переход: Выполнить процедуру и версионировать полномочия.
- Граничное условие: Старые акты review, не удаляются.
- UI / проверяемый сценарий: Сравнение компетенций; архив голосований неизменен.

### SZ-09-C03 — `Government.Transition`

- Payload: `planId:Id`.
- Предусловия и переход: Фазовое изменение институтов через законное/сценарное событие.
- Граничное условие: Страна, казна и обязательства не исчезают.
- UI / проверяемый сценарий: Timeline; прежний countryId сохранен.

## 6. Межсистемные связи

- [06 Государства и преемственность](06_COUNTRIES_BORDERS_SUCCESSION.md)
- [10 Парламент и выборы](10_PARLIAMENT_ELECTIONS.md)
- [11 Законы, указы и программы](11_LAWS_DECREES.md)
- [12 Кабинет и AI-министры](12_CABINET_DELEGATION.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-09-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
