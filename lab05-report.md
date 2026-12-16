# Лабораторна робота 05 Керування БД, оптимізація продуктивності та автоматизація

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро Олександрович
**Група:** ІПЗ-31
**Обраний рівень складності:** 3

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

Після створення індексів повторно виконано EXPLAIN (ANALYZE, BUFFERS) для тих самих запитів. Запит 1 прискорився з 23,39 до 2,19 мс (на 90,6%): паралельне послідовне сканування stream_category замінено на Index Only Scan за складеним індексом (category_id, stream_id). Запит 2 прискорився з 59,32 до 19,57 мс (на 67,0%): послідовне сканування таблиці stream замінено на Bitmap Index Scan за триграмним GIN-індексом, кількість прочитаних буферів зменшилася з 2577 до 375. Запит 3 прискорився з 6,57 до 2,04 мс (на 69,0%): складений індекс (account_id, started_at) дозволив виконати вибірку через Index Only Scan без звернення до таблиці, кількість буферів зменшилася з 2502 до 26. Ефект від індексів найбільший для запитів із високою селективністю умови; ціною є додатковий простір на диску та сповільнення операцій запису.

```sql
SELECT indexname, pg_size_pretty(pg_relation_size(indexname::regclass)) AS size
FROM pg_indexes
WHERE tablename IN ('stream', 'stream_category')
ORDER BY pg_relation_size(indexname::regclass) DESC;
```

<img width="268" height="202" alt="image" src="https://github.com/user-attachments/assets/71c4d2cf-d193-49d1-a29a-979e7d4c5d32" />
