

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
