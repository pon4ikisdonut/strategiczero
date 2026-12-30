# SZ-SPEC-03 — Календарь, время и scheduler

**Milestone:** P0/P1 · **Status:** PROPOSED / NOT IMPLEMENTED · **Revision:** 1 · 2026-12-31

[MASTER_GDD](../MASTER_GDD.md) · [Original GDD](../GDD.md) · [Architecture](../ARCHITECTURE.md)

## 1. Назначение и механики

Любой валидный день с 1955-01-01 по 2222-12-31 включительно; игровое UTC время независимо от UI; после старта можно продолжать, если нет отдельного ограничения сценария.

## 2. Модель и абстрактные формулы

Leap(y)=y mod4=0∧(y mod100≠0∨y mod400=0); tick=i64 seconds; order=(tick,phase,sequence,id).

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

Критерий готовности: проверены тесты SZ-03-T и сценарии ниже, применим [общий gate](../MASTER_GDD.md#common-test-fixture-contract).

## 8. Календарные таблицы, фазы и правила планировщика

| Старт | Результат |
|---|---|
| 1954-12-31 | StartOutOfRange |
| 1955-01-01 | принят |
| 1962-02-29 | InvalidDay |
| 1996-02-29 | принят |
| 2000-02-29 | принят |
| 2100-02-29 | InvalidDay |
| 2200-02-29 | InvalidDay |
| 2222-12-31 | принят |
| 2223-01-01 | StartOutOfRange |
| 2020-13-01 | InvalidMonth |
| 2020-04-31 | InvalidDay |
Использовать date-only для исторических validity и UTC tick для scheduler. Конвертация чистой функцией, epoch и формат фиксировать ADR. Не прибавлять 30 дней вместо календарного месяца; последняя дата месяца и годовой переход отдельные fixtures. EndTick exclusive в интервалах. Смена языка изменяет только представление. В UI можно показать местное время региона как справочную информацию, authoritative UTC неизменен.
Предлагаемые фазы: датированные юридические изменения; прием валидированных команд; резервы; распределение входов и труда; обработка production/transport; отчетные ledgers; AI планирование. Порядок подтверждается ADR до реализации. Событие более ранней завершенной фазы переносится по объявленному правилу. Повторяющийся job хранит nextDueTick, lastAppliedPeriod и cadenceId, чтобы reload не повторял завершенный период.
Периодические задачи разделить: короткие игровые команды на boundary; производство и доставка по часам/дням; рынок и труд по дням; бюджетный отчет по месяцам; демографический пересчет по годам. Не пересчитывать 200 стран каждый UI frame. При fast-forward выбрать следующий значимый boundary, но нельзя пропускать scheduled due events. Если dueTick превышает targetTick, его не исполнить. Для долгих шагов проверять overflow signed i64, отрицательное duration запрещено, повторный target равен no-op.
Скорости настраиваются профилем: paused, realtime-like, minute, hour, day, week per wall-second; конкретные множители — балансные настройки, а не обещанная производительность. Сервер показывает requested/effective speed и процент отставания. При перегрузке снижается реальный темп, не качество результатов. Heartbeat/reconnect работают в паузе; game tick не зависит от latency.
Acceptance: начать 1999-12-31, запланировать три разных события на 2000-01-01, сохранить перед полуночью, загрузить и пройти boundary двумя способами; event IDs, ledger, nextDueTick, hash одинаковы. Недельный ускоренный шаг равен семи дневным. Дедлайн на 29 февраля правильно обработан для 2000 и 2100. Несанкционированная попытка менять speed не изменяет ни tick, ни queued events.

## 9. Сквозные сценарии проверки (новые synthetic fixtures)

| Test ID | Начальное состояние | Действия | Проверяемый результат |
|---|---|---|---|
| SZ-03-G01 | Календарь 1999-12-31, три события на 2000-01-01 разных phase. | Advance точно до midnight, save, повторный advance до same tick. | Три события в правильном порядке один раз, второй advance no-op. |
| SZ-03-G02 | Событие due через 1 tick, симуляция paused. | Heartbeat 60 wall seconds, отправка допустимого UI query. | Tick и event pending unchanged; сессия жива. |
| SZ-03-G03 | 1999-12-25→2000-01-01, ежедневные начисления по 10. | Ветка A семь дневных шагов; B один недельный. | Обе начисляют одинаковое число событий и equal hash. |
| SZ-03-G04 | Начало 2100-02-28, next monthly event. | Advance March; попытаться создать 2100-02-29. | Дата следующего дня 03-01; invalid leap rejected без исправления. |

## 10. Контракты параметров и отрицательные тесты

Общие условия фикстур, коды ошибок и требования к изоляции тестов — [MASTER_GDD](../MASTER_GDD.md#common-test-fixture-contract).

### SZ-03-P01: Calendar.Validate

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "date": "2000-02-29"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-03-P01-01 | `date: Date` | ISO YYYY-MM-DD; valid Gregorian date; campaign range when relevant | MISSING_FIELD | `2100-02-29` → INVALID_DATE; `2222-13-01` → INVALID_DATE | — |

### SZ-03-P02: Clock.SetSpeed

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "speedId": "fixture:clock_setspeed_speedid_existing"
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-03-P02-01 | `speedId: Id` | ID ref (common contract) | MISSING_FIELD | `fixture:clock_setspeed_speedid_missing` → UNKNOWN_REF; foreign scope → REF_SCOPE_DENIED | — |

### SZ-03-P03: Scheduler.AdvanceTo

Положительный fixture payload (проект логической схемы; реальный digest/ID связывается тестовой фабрикой до вызова):

```json
{
  "targetTick": 100
}
```

| Parameter case | Field / declared type | Encoding/range contract | Missing/null mutation | Additional negative mutation and expected diagnostic | Fixture notes |
|---|---|---|---|---|---|
| SZ-03-P03-01 | `targetTick: i64` | i64 exact integral value; max 9223372036854775807; domain constraints before commit | MISSING_FIELD | `1.5` → BAD_TYPE; 9223372036854775808 → OVERFLOW/RANGE | — |

