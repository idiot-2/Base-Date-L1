# Лабораторна робота 05 Керування БД, оптимізація продуктивності та автоматизація

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро Олександрович
**Група:** ІПЗ-31
**Обраний рівень складності:** 1-2

**Мета роботи:** Навчитися аналізувати та оптимізувати продуктивність баз даних через створення індексів та аналіз планів виконання запитів, опанувати механізми автоматизації за допомогою тригерів та представлень, освоїти базові операції адміністрування СУБД, включаючи керування правами доступу та резервне копіювання.

## Виконання завдань

## Рівень 1

---
### Крок 2. Аналіз продуктивності запитів

Генерацiя додаткових даних

```sql
INSERT INTO category (name)
SELECT 'gen_category_' || g FROM generate_series(1, 40) AS g;

INSERT INTO streamer (name)
SELECT 'gen_streamer_' || g FROM generate_series(1, 500) AS g;

INSERT INTO streamer_account (streamer_id, platform_id, nickname)
SELECT s.id,
       (SELECT id FROM platform WHERE name = 'Twitch'),
       'gen_nick_' || s.id
FROM streamer s
WHERE s.name LIKE 'gen_streamer_%';

INSERT INTO stream (account_id, title, started_at)
SELECT a.ids[1 + floor(power(random(), 2) * array_length(a.ids, 1))::int],
       'gen_stream_' || g,
       (now() - random() * INTERVAL '1800 days')::timestamp(0)
FROM generate_series(1, 300000) AS g
CROSS JOIN (SELECT array_agg(id) AS ids FROM streamer_account) a;

INSERT INTO stream_category (stream_id, category_id)
SELECT s.id, c.ids[1 + floor(random() * array_length(c.ids, 1))::int]
FROM stream s
CROSS JOIN (SELECT array_agg(id) AS ids FROM category) c
WHERE s.title LIKE 'gen_stream_%';

INSERT INTO stream_category (stream_id, category_id)
SELECT s.id, c.ids[1 + floor(random() * array_length(c.ids, 1))::int]
FROM stream s
CROSS JOIN (SELECT array_agg(id) AS ids FROM category) c
WHERE s.title LIKE 'gen_stream_%' AND random() < 0.3
ON CONFLICT DO NOTHING;

ANALYZE;
```

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT sr.name AS streamer, COUNT(*) AS streams_count
FROM category c
JOIN stream_category sc ON sc.category_id = c.id
JOIN stream s ON s.id = sc.stream_id
JOIN streamer_account sa ON sa.id = s.account_id
JOIN streamer sr ON sr.id = sa.streamer_id
WHERE c.name = 'gen_category_5'
  AND s.started_at >= now() - INTERVAL '365 days'
GROUP BY sr.id, sr.name
ORDER BY streams_count DESC
LIMIT 10;
```


```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT s.id, s.title, s.started_at, sr.name AS streamer, p.name AS platform
FROM stream s
JOIN streamer_account sa ON sa.id = s.account_id
JOIN streamer sr ON sr.id = sa.streamer_id
JOIN platform p ON p.id = sa.platform_id
WHERE s.title ILIKE '%stream_12345%';
```

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT date_trunc('month', s.started_at) AS month,
       COUNT(*) AS streams_count,
       MIN(s.started_at) AS first_stream,
       MAX(s.started_at) AS last_stream
FROM stream s
WHERE s.account_id = 1
  AND s.started_at >= now() - INTERVAL '2 years'
GROUP BY date_trunc('month', s.started_at)
ORDER BY month;
```

[explain_bafore_q1.txt](https://github.com/user-attachments/files/36413729/explain_bafore_q1.txt)
[explain_bafore_q2.txt](https://github.com/user-attachments/files/36413730/explain_bafore_q2.txt)
[explain_bafore_q3.txt](https://github.com/user-attachments/files/36413731/explain_bafore_q3.txt)


---
### Крок 3. Створення індексів для оптимізації
```sql
CREATE INDEX idx_stream_category_category
ON stream_category (category_id, stream_id);

CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_stream_title_trgm
ON stream USING gin (title gin_trgm_ops);

CREATE INDEX idx_stream_account_started
ON stream (account_id, started_at);
```

[explain_after_q2.txt](https://github.com/user-attachments/files/36413740/explain_after_q2.txt)
[explain_after_q3.txt](https://github.com/user-attachments/files/36413741/explain_after_q3.txt)
[explain_after_q1.txt](https://github.com/user-attachments/files/36413739/explain_after_q1.txt)

#### Порівняльна таблиця продуктивності (до та після індексації)

| Запит | Тип сканування (ДО) | Час, мс (ДО) | Буфери `shared hit` (ДО) | Тип сканування (ПІСЛЯ) | Час, мс (ПІСЛЯ) | Буфери `shared hit` (ПІСЛЯ) | Прискорення |
|---|---|---|---|---|---|---|---|
| **Запит 1** (топ стрімерів у категорії за рік) | `Parallel Seq Scan` по `stream_category` | 23,390 | 4485 | `Index Only Scan` (`idx_stream_category_category`) | 2,191 | 2693 | **-90,6%** (у 10,7 раза) |
| **Запит 2** (пошук підрядка в назві `ILIKE`) | `Parallel Seq Scan` по `stream` | 59,324 | 2577 | `Bitmap Index Scan` (`idx_stream_title_trgm`) | 19,568 | 375 | **-67,0%** (у 3,0 раза) |
| **Запит 3** (місячна статистика акаунта за 2 роки) | `Bitmap Heap Scan` (`idx_stream_account_id`) | 6,569 | 2502 | `Index Only Scan` (`idx_stream_account_started`) | 2,039 | 26 | **-69,0%** (у 3,2 раза) |

Після створення індексів повторно виконано EXPLAIN (ANALYZE, BUFFERS) для тих самих запитів. Запит 1 прискорився з 23,39 до 2,19 мс (на 90,6%): паралельне послідовне сканування stream_category замінено на Index Only Scan за складеним індексом (category_id, stream_id). Запит 2 прискорився з 59,32 до 19,57 мс (на 67,0%): послідовне сканування таблиці stream замінено на Bitmap Index Scan за триграмним GIN-індексом, кількість прочитаних буферів зменшилася з 2577 до 375. Запит 3 прискорився з 6,57 до 2,04 мс (на 69,0%): складений індекс (account_id, started_at) дозволив виконати вибірку через Index Only Scan без звернення до таблиці, кількість буферів зменшилася з 2502 до 26. Ефект від індексів найбільший для запитів із високою селективністю умови; ціною є додатковий простір на диску та сповільнення операцій запису.

```sql
SELECT indexname, pg_size_pretty(pg_relation_size(indexname::regclass)) AS size
FROM pg_indexes
WHERE tablename IN ('stream', 'stream_category')
ORDER BY pg_relation_size(indexname::regclass) DESC;
```

<img width="268" height="202" alt="image" src="https://github.com/user-attachments/assets/71c4d2cf-d193-49d1-a29a-979e7d4c5d32" />

## Рівень 2
---
### Крок 4. Створення представлень
```sql
-- Представлення 1 (просте, з фільтром): стріми за останні 30 днів
CREATE OR REPLACE VIEW recent_streams AS
SELECT s.id AS stream_id,
       s.title,
       s.started_at,
       sr.name AS streamer_name,
       p.name AS platform_name
FROM stream s
INNER JOIN streamer_account sa ON sa.id = s.account_id
INNER JOIN streamer sr ON sr.id = sa.streamer_id
INNER JOIN platform p ON p.id = sa.platform_id
WHERE s.started_at >= now() - INTERVAL '30 days';


-- Представлення 2 (складне, з агрегацією): активність по місяцях і платформах
CREATE OR REPLACE VIEW monthly_stream_stats AS
SELECT date_trunc('month', s.started_at)::date AS month,
       p.name AS platform_name,
       COUNT(*) AS streams_count,
       COUNT(DISTINCT sa.streamer_id) AS active_streamers,
       ROUND(COUNT(*)::numeric / COUNT(DISTINCT sa.streamer_id), 2) AS streams_per_streamer
FROM stream s
INNER JOIN streamer_account sa ON sa.id = s.account_id
INNER JOIN platform p ON p.id = sa.platform_id
GROUP BY 1, p.name;
```

```sql
SELECT * FROM recent_streams ORDER BY started_at DESC LIMIT 10;
```

<img width="612" height="268" alt="image" src="https://github.com/user-attachments/assets/3f45523b-d0a5-48e0-979c-f8ebbf48f897" />

```sql
SELECT * FROM monthly_stream_stats ORDER BY month DESC, streams_count DESC LIMIT 12;
```

<img width="579" height="311" alt="image" src="https://github.com/user-attachments/assets/19c8ac62-c923-4235-b208-1b53ac45b190" />

Представлення recent_streams повертає стріми за останні 30 днів разом зі стрімером і платформою. Воно приховує чотири з'єднання таблиць і умову за датою, тому типовий запит зводиться до SELECT * FROM recent_streams.

Представлення monthly_stream_stats агрегує дані по місяцях і платформах: кількість стрімів, кількість різних активних стрімерів і середню кількість стрімів на стрімера. Воно призначене для аналітики й звітів та інкапсулює складний запит з групуванням. Додатково в базі наявні представлення stream_details, streamer_statistics і category_popularity, створені в лабораторній роботі №4.


---
### Крок 5. Реалізація тригерів

```sql
-- Таблиця журналу змін
CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name TEXT NOT NULL,
    operation TEXT NOT NULL CHECK (operation IN ('INSERT', 'UPDATE', 'DELETE')),
    record_id INT,
    old_values JSONB,
    new_values JSONB,
    changed_by TEXT NOT NULL DEFAULT current_user,
    changed_at TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_table_changed ON audit_log (table_name, changed_at);


-- Універсальна функція аудиту: працює для будь-якої таблиці зі стовпцем id
CREATE OR REPLACE FUNCTION audit_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_values)
        VALUES (TG_TABLE_NAME, TG_OP, (to_jsonb(NEW)->>'id')::int, to_jsonb(NEW));
        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN
        -- не логуємо "порожні" оновлення, де нічого не змінилось
        IF to_jsonb(OLD) IS DISTINCT FROM to_jsonb(NEW) THEN
            INSERT INTO audit_log (table_name, operation, record_id, old_values, new_values)
            VALUES (TG_TABLE_NAME, TG_OP, (to_jsonb(NEW)->>'id')::int,
                    to_jsonb(OLD), to_jsonb(NEW));
        END IF;
        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values)
        VALUES (TG_TABLE_NAME, TG_OP, (to_jsonb(OLD)->>'id')::int, to_jsonb(OLD));
        RETURN OLD;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;


-- Лабораторна 04 мала простіший журнал лише для стрімів: тепер його замінює audit_log,
-- тому старий тригер видаляємо, щоб зміни не логувалися двічі (таблиця stream_audit лишається)
DROP TRIGGER IF EXISTS stream_audit_trigger ON stream;

CREATE TRIGGER trg_audit_streamer
AFTER INSERT OR UPDATE OR DELETE ON streamer
FOR EACH ROW EXECUTE FUNCTION audit_changes();

CREATE TRIGGER trg_audit_streamer_account
AFTER INSERT OR UPDATE OR DELETE ON streamer_account
FOR EACH ROW EXECUTE FUNCTION audit_changes();

CREATE TRIGGER trg_audit_stream
AFTER INSERT OR UPDATE OR DELETE ON stream
FOR EACH ROW EXECUTE FUNCTION audit_changes();

CREATE TRIGGER trg_audit_category
AFTER INSERT OR UPDATE OR DELETE ON category
FOR EACH ROW EXECUTE FUNCTION audit_changes();


-- Тригер валідації: ім'я стрімера
CREATE OR REPLACE FUNCTION validate_streamer_name()
RETURNS TRIGGER AS $$
BEGIN
    NEW.name := trim(NEW.name);

    IF NEW.name = '' THEN
        RAISE EXCEPTION 'Ім''я стрімера не може бути порожнім'
            USING ERRCODE = 'check_violation';
    END IF;

    IF length(NEW.name) > 100 THEN
        RAISE EXCEPTION 'Ім''я стрімера не може бути довшим за 100 символів (зараз %)', length(NEW.name)
            USING ERRCODE = 'check_violation';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_streamer
BEFORE INSERT OR UPDATE ON streamer
FOR EACH ROW EXECUTE FUNCTION validate_streamer_name();
```


```sql
INSERT INTO streamer (name) VALUES ('audit_test');
UPDATE streamer SET name = 'audit_test_2' WHERE name = 'audit_test';
DELETE FROM streamer WHERE name = 'audit_test_2';

SELECT log_id, table_name, operation, record_id, old_values, new_values, changed_by, changed_at
FROM audit_log
ORDER BY log_id DESC
LIMIT 5;
```

<img width="972" height="113" alt="image" src="https://github.com/user-attachments/assets/6e332087-eb93-4689-8480-e065113059b3" />

Для логування змін створено таблицю audit_log, що зберігає назву таблиці, тип операції (INSERT, UPDATE, DELETE), ідентифікатор запису, старі та нові значення у форматі JSONB, користувача та час операції. Універсальна функція audit_changes() визначає тип події через змінну TG_OP, назву таблиці через TG_TABLE_NAME і не записує оновлення, що не змінили жодного значення. Тригери AFTER INSERT OR UPDATE OR DELETE підключено до таблиць streamer, streamer_account, stream і category.

Для валідації даних створено BEFORE-тригер trg_validate_streamer: він обрізає зайві пробіли, відхиляє порожнє або надто довге ім'я стрімера повідомленням із кодом check_violation, і запис у таблицю не потрапляє.


---
### Крок 6. Керування користувачами та правами
Для демонстрації розмежування доступу створено користувача `report_viewer`, якому дозволено лише читання частини даних.

```sql
CREATE USER report_viewer WITH PASSWORD '********';

GRANT CONNECT ON DATABASE stream_archive TO report_viewer;
GRANT USAGE ON SCHEMA public TO report_viewer;

GRANT SELECT ON streamer, platform, category, stream, stream_category TO report_viewer;
GRANT SELECT (id, streamer_id, platform_id, nickname) ON streamer_account TO report_viewer;

GRANT SELECT ON recent_streams, monthly_stream_stats,
                stream_details, streamer_statistics, category_popularity
TO report_viewer;
```

### Таблиця прав

| Об'єкт | Права `report_viewer` |
|---|---|
| База `stream_archive` | CONNECT |
| Схема `public` | USAGE |
| `streamer`, `platform`, `category`, `stream`, `stream_category` | SELECT |
| `streamer_account` | SELECT лише для стовпців `id`, `streamer_id`, `platform_id`, `nickname` |
| Представлення (5 штук) | SELECT |
| `audit_log`, `stream_audit` | немає доступу |
| Усі таблиці | немає INSERT, UPDATE, DELETE |

### Перевірка

Під користувачем `report_viewer` виконано такі операції:

| Операція | Результат |
|---|---|
| `SELECT * FROM recent_streams` | виконується |
| `SELECT id, nickname FROM streamer_account` | виконується |
| `INSERT INTO streamer ...` | `permission denied` |
| `UPDATE stream ...` | `permission denied` |
| `DELETE FROM category ...` | `permission denied` |
| `SELECT * FROM audit_log` | `permission denied` |
| `SELECT platform_user_id FROM streamer_account` | `permission denied` |
| `CREATE TABLE ...` | `permission denied` |

<img width="927" height="426" alt="image" src="https://github.com/user-attachments/assets/1b9e1b6f-990c-4045-9677-520f9f036326" />

<img width="521" height="218" alt="image" src="https://github.com/user-attachments/assets/3cb8ab41-d1ac-4f7c-a0af-ea9a9353e1ab" />

<img width="486" height="207" alt="image" src="https://github.com/user-attachments/assets/23110a74-bf06-41b7-8fec-47a20228c7d9" />

<img width="514" height="182" alt="image" src="https://github.com/user-attachments/assets/8a406ae9-faf9-4667-a0fd-e45979b80de5" />


---
### Крок 7. Резервне копіювання

<img width="1141" height="419" alt="image" src="https://github.com/user-attachments/assets/07360a97-f6f2-4b57-98e0-7570fa486cb9" />

<img width="779" height="211" alt="image" src="https://github.com/user-attachments/assets/cf06da3e-9e00-4db8-bb43-e7164862cb9b" />

<img width="809" height="363" alt="image" src="https://github.com/user-attachments/assets/dc52900c-9631-41de-bcd4-9b45d395103a" />

Для резервного копіювання використано утиліту pg_dump, що виконувалась усередині Docker-контейнера. Створено дві копії: у стисненому custom-форматі (-F c, розмір 5 МБ) для відновлення командою pg_restore та у вигляді SQL-скрипта (розмір 18 МБ). Для перевірки відновлення створено порожню базу test_restore, до якої відновлено копію командою pg_restore --no-owner. Порівняння кількості записів в основній і відновленій базах (стрімерів, акаунтів, стрімів, зв'язків із категоріями, записів журналу аудиту) показало повний збіг. Також перевірено наявність таблиць, представлень та індексів у відновленій базі. Резервна копія містить структуру й дані бази, але не містить ролей сервера, які зберігаються на рівні кластера й потребують окремого копіювання (pg_dumpall --roles-only).


---
## Висновки

У ході виконання лабораторної роботи було опановано методи аналізу продуктивності, автоматизації та базового адміністрування бази даних `stream_archive` у PostgreSQL:

1. **Оптимізація запитів та індексація:** За допомогою `EXPLAIN (ANALYZE, BUFFERS)` виявлено вузькі місця на обсязі у 300 000 записів стрімів. Створення складених B-tree індексів (`idx_stream_category_category`, `idx_stream_account_started`) забезпечило використання `Index Only Scan` без звернення до основної таблиці (`Heap Fetches: 0`), а триграмний GIN-індекс (`idx_stream_title_trgm`) прискорив нечіткий пошук тексту `ILIKE`. Загальний час виконання тестових запитів скоротився на 67–90%. Водночас індекси потребують додаткового місця на диску (найбільшим є GIN-індекс) і створюють накладні витрати під час операцій запису, тому індексувати доцільно лише критичні для вибірки стовпці.
2. **Представлення (VIEW):** Створені представлення `recent_streams` та `monthly_stream_stats` дозволили інкапсулювати складні багатотабличні з'єднання та агрегацію, спростивши отримання оперативних та аналітичних звітів.
3. **Автоматизація за допомогою тригерів:** Реалізовано універсальний механізм аудиту змін (`audit_log` + `audit_changes()`), який фіксує операції `INSERT`, `UPDATE` (лише за фактичної зміни даних) та `DELETE` у форматі `JSONB`, а також `BEFORE`-тригер валідації `trg_validate_streamer`, що запобігає збереженню некоректних імен.
4. **Безпека та резервне копіювання:** Налаштовано принцип найменших привілеїв для користувача `report_viewer` (доступ лише на читання визначених таблиць, представлень та окремих стовпців без доступу до журналу аудиту). Перевірено процедуру створення резервних копій утилітою `pg_dump` (у форматах `custom` та `SQL`) та повного відновлення цілісності даних через `pg_restore` у тестову БД `test_restore`.
