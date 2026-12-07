# System Design Trainer

Интерактивный задачник по конкурентности, сети и распределённым системам — для фронтенд-разработчика (middle), который хочет уверенно рассуждать на стыке клиент–сервер–БД.

## Для кого

Вы знаете JS/TS, React, fetch, state management. Здесь вы научитесь думать как системный инженер: race conditions, идемпотентность, изоляция транзакций, кэши, брокеры сообщений. Всё объясняется через мостики к знакомому: `setCount(count + 1)` vs `setCount(c => c + 1)` — это та же гонка, что и Lost Update в Postgres.

## Структура

```
00-timeline-gym/           # ⏱ Тренажёр порядка событий — начните здесь, если путаетесь в шагах
01-lost-update/            # Гонка Read-Modify-Write в БД
02-out-of-order-network/   # Ответы приходят не в том порядке
03-idempotency/            # Double submit, повторные списания
04-cache-stampede/         # Сброс кэша и рассинхрон с БД
05-dual-write-outbox/      # БД + брокер: двойная запись
06-isolation-deadlocks/    # Уровни изоляции, фантомы, дедлоки
07-optimistic-ui/          # Оптимистичный UI и откаты
08-stale-closures-keys/    # Ловушки React: замыкания и key
```

В каждой папке:

| Файл | Что внутри |
|------|-----------|
| `theory.md` | Разобранный кейс: контекст → таймлайн → почему наивный подход падает → эталонное решение |
| `challenge.md` | Задача-близнец из другой бизнес-области + контрольные вопросы + подсказки и эталонный ответ под спойлерами `<details>` |
| `solution.md` | Ваш черновик решения + место для ревью от ИИ |

## Цикл работы с темой

1. **Читаете `theory.md`** — разбираете таймлайн, прокручиваете сценарий в голове.
2. **Решаете `challenge.md`** — не открывая подсказки и ответ. Пишете рассуждение в `solution.md` (свободная форма: где гонка, какой механизм предлагаете, какие сценарии покрыли).
3. **Просите ревью у ИИ**: `Ревью моего решения: <ваш текст>` — наставник проверит корректность, новые уязвимости и edge cases (промт в `MENTOR.md`).
4. **Вставляете ревью в `solution.md`**, дополняете решение.
5. **Коммитите и идёте к следующей теме.**

## Карта тем и зависимости

| # | Тема | Уровень | Ключевые термины |
|---|------|---------|------------------|
| 01 | Lost Update | Backend + DB | Read-Modify-Write, atomic UPDATE, optimistic/pessimistic locking |
| 02 | Out-of-order responses | Network + Frontend | AbortController, request guard, query keys |
| 03 | Idempotency | Frontend + Backend | Idempotency-Key, at-least-once, state machine |
| 04 | Cache Stampede | Backend + Cache | Thundering herd, single-flight, SWR, TTL jitter |
| 05 | Dual Write | Backend + Broker | Transactional Outbox, CDC, at-least-once delivery |
| 06 | Isolation & Deadlocks | DB | Read Committed, Serializable, FOR UPDATE, write skew |
| 07 | Optimistic UI | Frontend | Rollback, reconcile, idempotent mutations |
| 08 | Stale Closures & Keys | Frontend (React) | Closures, refs, reconciliation, key identity |

Темы 01→03 связаны (ретраи → идемпотентность → unique constraints), 05 опирается на 03, 07 опирается на 02–03. Проходите по порядку.

## Правила

- Спойлеры `<details>` не открывать до своего решения. Честность = скорость роста.
- В `solution.md` пишите **рассуждение**, а не только финальный ответ — ревью ценно именно для хода мысли.
- Один кейс в день лучше, чем пять за раз: таймлайны нужно прожить, а не прочитать.
