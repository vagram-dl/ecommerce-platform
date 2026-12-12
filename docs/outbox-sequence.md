# Transactional Outbox Pattern: Sequence Diagram

Эта диаграмма иллюстрирует применение паттерна Transactional Outbox для гарантии надежной доставки задач в асинхронном агрегаторе статусов (Health Checker).

## Проблема: Dual Write (Двойная запись)
Без Outbox существует окно уязвимости между сохранением задачи в БД и отправкой её в Redis. Если в этот момент произойдет сбой, задача останется в БД со статусом "pending", но никогда не будет обработана воркером.

## Решение: Атомарная транзакция + Polling Publisher

```mermaid
sequenceDiagram
    participant Client as Клиент (Frontend)
    participant API as REST API (Producer)
    participant DB as MySQL (Бизнес-данные + Outbox)
    participant Worker as Outbox Poller (Фоновый процесс)
    participant Redis as Redis (Брокер)
    participant Consumer as Async Worker (Потребитель)

    Client->>API: POST /api/tasks/ {url: "https://example.com"}
    
    rect rgb(220, 250, 220)
        Note over API,DB: 1. АТОМАРНАЯ ТРАНЗАКЦИЯ (Решение Dual Write)
        API->>DB: BEGIN TRANSACTION
        API->>DB: INSERT INTO tasks (status="pending", url="...")
        API->>DB: INSERT INTO outbox_events (event_id=UUID, event_type="task.created", payload={...}, status="pending")
        API->>DB: COMMIT
    end
    
    API-->>Client: 202 Accepted (Задача принята)
    
    Note over Worker: 2. ПЕРИОДИЧЕСКИЙ ОПРОС (Каждые 5 сек)
    Worker->>DB: SELECT * FROM outbox_events WHERE status="pending" LIMIT 10
    DB-->>Worker: Возвращает список событий
    
    rect rgb(255, 240, 220)
        Note over Worker,Redis: 3. СЕМАНТИКА AT-LEAST-ONCE (Возможны дубли)
        loop Для каждого события
            Worker->>Redis: LPUSH tasks {event_id, payload}
            alt Успешная публикация
                Redis-->>Worker: OK
                Worker->>DB: UPDATE outbox_events SET status="published" WHERE event_id=...
            else Сбой (Redis упал / сеть моргнула)
                Note over Worker: Статус остается "pending"<br/>Событие будет отправлено повторно при следующем цикле
            end
        end
    end
    
    Note over Consumer: 4. ЗАЩИТА ОТ ДУБЛИКАТОВ (Идемпотентность потребителя)
    Consumer->>Redis: RPOP tasks
    Redis-->>Consumer: Возвращает задачу
    
    Consumer->>DB: SELECT 1 FROM processed_events WHERE event_id=...
    alt Событие уже обработано
        Note over Consumer: ИГНОРИРУЕМ (Идемпотентность)
    else Событие новое
        Consumer->>Consumer: Обрабатывает URL (HTTP запрос)
        Consumer->>DB: UPDATE tasks SET status="completed"
        Consumer->>DB: INSERT INTO processed_events (event_id=...)
    end