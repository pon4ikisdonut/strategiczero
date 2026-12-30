# SZ-SPEC-03 — Календарь, время и scheduler

**Milestone:** P0/P1 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Любой валидный день с 1955-01-01 по 2222-12-31 включительно; игровое UTC время независимо от UI; после старта можно продолжать, если нет отдельного ограничения сценария.

## 2. Модель и абстрактные формулы

Leap(y)=y mod4=0∧(y mod100≠0∨y mod400=0); tick=i64 seconds; order=(tick,phase,sequence,id).

Балансные коэффициенты, не заданные исходным GDD, являются предлагаемыми настройками игры; численные значения фиксируются в версионированном контенте с тестовыми fixtures, а не зашиваются в визуальный слой.

## 3. Сущности и схема данных

Логические record definitions (не утвержденный wire format):

- `SimClock{utcTick,paused,requestedSpeed,effectiveSpeed}`
- `ScheduledEvent{id,dueTick,phase,seq,payload}`
- `TimePolicy{pauseRole,speedRole,cap,voteRule}`

## 4. Состояния и инварианты

Clock: paused↔running; event: queued→executing→committed/rejected/cancelled.

At a phase boundary, commands due in current phase have stable sequence order; clock advancement cannot silently drop scheduled events.

## 5. Команды, проверки и UX

### SZ-03-C01 — `Calendar.Validate`

- Payload: `date:Date`.
- Предусловия и переход: Проверить диапазон и длину месяца, вернуть midnight UTC.
- Граничное условие: 2100 и 2200 не високосные; 2000 високосный.
- UI / проверяемый сценарий: Date picker; обе границы принимаются, 2100-02-29 отклоняется.

### SZ-03-C02 — `Clock.SetSpeed`

- Payload: `speedId:Id`.
- Предусловия и переход: Проверить роль, ограничить effective speed при перегрузке.
- Граничное условие: Пауза сохраняет сеть и ожидающие события.
- UI / проверяемый сценарий: Показывать requested/effective; hash одинаков при разных скоростях на одном tick.

### SZ-03-C03 — `Scheduler.AdvanceTo`

- Payload: `targetTick:i64`.
- Предусловия и переход: Проходить границы событий, фаз и cadence; не пропускать обязательства.
- Граничное условие: Событие уже прошедшей фазы переносится или отклоняется.
- UI / проверяемый сценарий: Timeline; семь дневных шагов равны одному недельному.

## 6. Межсистемные связи

- [02 Режимы и мастер кампании](02_CAMPAIGN_MODES.md)
- [04 Исторические данные и происхождение](04_HISTORICAL_DATA_PROVENANCE.md)
- [41 C++20 core и CommandBus](41_CORE_COMMAND_BUS.md)
- [42 Сохранения и реплеи](42_SAVE_REPLAY_MIGRATION.md)
- [43 Сеть и мультиплеер](43_NETWORK_MULTIPLAYER.md)

## 7. Acceptance / тесты

Тесты задаются проверяемыми сценариями в разделе 5. Для каждой команды Cnn создать соответствующий тест Tnn, покрывающий указанный контракт и пограничный случай; UI проверяется отдельно от изменения состояния.

Критерий готовности: все SZ-03-T тесты воспроизводимы; реализован соответствующий маршрут GUI или CLI, контролируемые переходы состояния и сохранение/загрузка затронутых данных. Проверки отрицательных исходов выполняются с неизменным authoritative hash. Отклонения от предложенной схемы документируются в [DECISIONS](../DECISIONS.md). Не считать наличие этого документа реализацией.
