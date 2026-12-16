# Лабораторна робота 04 Розробка реляційної бази даних з простою інтеграцією

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро Олександрович
**Група:** ІПЗ-31
**Обраний рівень складності:** 3

**Мета роботи:** Здобути практичні навички повного циклу розробки реляційної бази даних від аналізу предметної області до створення функціонального застосунку з веб-інтерфейсом, що включає проєктування нормалізованої структури, реалізацію в PostgreSQL та інтеграцію з програмним додатком.

## Виконання завдань



## Рівень 1

### Крок 1. Аналіз предметної області та вибір теми

Опис предметної області

Система «Архів стрімів» зберігає інформацію про стрімерів, їхні акаунти на різних платформах (Twitch, YouTube тощо), проведені трансляції та категорії (ігри або теми), у яких проходив стрім. Один стрімер може мати кілька акаунтів з різними нікнеймами, а один стрім може охоплювати кілька категорій.

Функціональні вимоги

додавати, переглядати, змінювати та видаляти стрімерів, акаунти і стріми;
прив'язувати до стріму кілька категорій;
шукати стріми за стрімером, платформою, категорією та датою;
формувати звіти: кількість стрімів у стрімера, найпопулярніші категорії, стріми за платформами.

Обмеження

нікнейм унікальний у межах платформи;
у стріма обов'язково є акаунт і час початку;
одну категорію не можна прив'язати до стріму двічі.

Сутності та атрибути

Сутність	Атрибути
streamer	id, name
platform	id, name
streamer_account	id, streamer_id, platform_id, nickname, platform_user_id
stream	id, account_id, title, started_at
category	id, name
stream_category	stream_id, category_id


---
### Крок 2. Створення концептуальної моделі

<img width="1149" height="663" alt="image" src="https://github.com/user-attachments/assets/d9a426d8-d369-43f8-8b50-cc931fce27b5" />

ER-діаграма


---
### Крок 3. Логічне проєктування схеми

#### Таблиця streamer_account
|Назва змінної|Тип|Ключ|Обмеження|
|---|---|---|---|
| id | int | pk | increment |
| streamer_id | int | FK → streamer.id | not null |
| platform_id | int | FK → platform.id | not null |
| nickname | text |  | not null |
| platform_user_id | text |  |  |

Унікальна пара (platform_id, nickname): нікнейм не повторюється в межах однієї платформи.

#### Таблиця platform
|Назва змінної|Тип|Ключ|Обмеження|
|---|---|---|---|
| id | int | pk | increment |
| name | text |  | not null, unique |

#### Таблиця streamer
|Назва змінної|Тип|Ключ|Обмеження|
|---|---|---|---|
| id | int | pk | increment |
| name | text |  | not null |

#### Таблиця stream
|Назва змінної|Тип|Ключ|Обмеження|
|---|---|---|---|
| id | int | pk | increment |
| account_id | int | FK → streamer_account.id | not null |
| title | text |  |  |
| started_at | timestamp |  | not null |

#### Таблиця stream_category
|Назва змінної|Тип|Ключ|Обмеження|
|---|---|---|---|
| stream_id | int | PK, FK → stream.id | not null |
| category_id | int | PK, FK → category.id | not null |

#### Таблиця category
|Назва змінної|Тип|Ключ|Обмеження|
|---|---|---|---|
| id | int | pk | increment |
| name | text |  | not null, unique |

#### Зв'язки
- streamer 1:N streamer_account
- platform 1:N streamer_account
- streamer_account 1:N stream
- stream M:N category (через проміжну таблицю stream_category)

#### Перевірка нормальних форм
- 1НФ: усі атрибути атомарні, списків значень в одному полі немає. Категорії стріму винесені в окрему таблицю.
- 2НФ: складений ключ є лише в stream_category, неключових атрибутів там немає, тому часткових залежностей немає. В інших таблицях ключ простий.
- 3НФ: транзитивних залежностей немає. У stream немає стрімера й платформи, вони визначаються через account_id. Назви платформ і категорій винесені в довідники й не дублюються.

#### Логічна схема
<img width="1149" height="663" alt="image" src="https://github.com/user-attachments/assets/d9a426d8-d369-43f8-8b50-cc931fce27b5" />


---
### Крок 4. Реалізація бази даних в PostgreSQL

```sql
CREATE TABLE streamer (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE platform (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE streamer_account (
    id SERIAL PRIMARY KEY,
    streamer_id INT NOT NULL REFERENCES streamer(id) ON DELETE CASCADE,
    platform_id INT NOT NULL REFERENCES platform(id),
    nickname TEXT NOT NULL,
    platform_user_id TEXT,
    UNIQUE (platform_id, nickname)
);

CREATE TABLE stream (
    id SERIAL PRIMARY KEY,
    account_id INT NOT NULL REFERENCES streamer_account(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    started_at TIMESTAMP NOT NULL
);

CREATE TABLE category (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE stream_category (
    stream_id INT NOT NULL REFERENCES stream(id) ON DELETE CASCADE,
    category_id INT NOT NULL REFERENCES category(id),
    PRIMARY KEY (stream_id, category_id)
);

CREATE INDEX idx_streamer_account_streamer_id ON streamer_account(streamer_id);
CREATE INDEX idx_stream_account_id ON stream(account_id);
CREATE INDEX idx_stream_started_at ON stream(started_at);
```


---
### Крок 5. Наповнення тестовими даними
```sql
INSERT INTO streamer (name) VALUES
('qeqoqeq'),
('akane_iwawwa'),
('RUINA911'),
('jeneveli'),
('serega_pirat'),
('tyankahikka');

INSERT INTO platform (name) VALUES
('Twitch'),
('YouTube'),
('Kick'),
('Trovo'),
('GoodGame'),
('WASD');

INSERT INTO category (name) VALUES
('Just Chatting'),
('Minecraft'),
('Dota 2'),
('Rust'),
('Valheim'),
('GTA V'),
('Noita'),
('ELDEN RING'),
('Chess'),
('Valorant');

INSERT INTO streamer_account (streamer_id, platform_id, nickname, platform_user_id) VALUES
(1, 1, 'qeqoqeq', '1548754645'),
(1, 2, 'qeqoqeq_ofichal_2', NULL),
(2, 1, 'akane_iwawwa', '722263361'),
(3, 1, 'RUINA911', '966828467'),
(4, 1, 'jeneveli', '1006549374'),
(4, 3, 'jeneveli_kick', NULL),
(5, 1, 'serega_pirat', '83644032'),
(6, 1, 'tyankahikka', '432043888');

INSERT INTO stream (account_id, title, started_at) VALUES
(1, 'Продал мерч и стал неприлично богатым', '2026-08-05 18:00'),
(2, 'всем привет я новичок в иньтернете ꕀ ໒꒱ 🐖🐖', '2026-11-19 17:01'),
(3, 'Каникулы❌', '2026-10-29 23:00'),
(4, 'куда я пропадала на 5 месяцев', '2026-09-07 21:26'),
(5, 'новогодний билли', '2026-12-09 19:17'),
(6, '彡☆ я хочу быть 2д и не выходить из дома // !тг', '2026-12-13 20:18');

INSERT INTO stream_category (stream_id, category_id) VALUES
(1, 1), (1, 2),
(2, 1),
(3, 3),
(4, 2),
(5, 2), (5, 1),
(6, 8);
```


---
### Крок 6. Створення SQL-запитів
```sql
-- Запит 1 (проста вибірка): стріми, що почалися після 1 жовтня 2026, від нових до старих
SELECT title, started_at
FROM stream
WHERE started_at >= '2026-10-01'
ORDER BY started_at DESC;
```

<img width="490" height="138" alt="image" src="https://github.com/user-attachments/assets/93002d0f-0daa-4433-85f5-c78c007d1878" />


```sql
-- Запит 2 (JOIN): хто, де і що стрімив
SELECT sr.name AS streamer,
       p.name AS platform,
       sa.nickname,
       s.title,
       s.started_at
FROM stream s
INNER JOIN streamer_account sa ON sa.id = s.account_id
INNER JOIN streamer sr ON sr.id = sa.streamer_id
INNER JOIN platform p ON p.id = sa.platform_id
ORDER BY s.started_at;
```

<img width="755" height="177" alt="image" src="https://github.com/user-attachments/assets/b8b26afd-caac-4a63-b783-b139e936daf4" />


```sql
-- Запит 3 (агрегатний): кількість стрімів у кожного стрімера (включно з нулем)
SELECT sr.name,
       COUNT(s.id) AS streams_count,
       MIN(s.started_at) AS first_stream,
       MAX(s.started_at) AS last_stream
FROM streamer sr
LEFT JOIN streamer_account sa ON sa.streamer_id = sr.id
LEFT JOIN stream s ON s.account_id = sa.id
GROUP BY sr.id, sr.name
ORDER BY streams_count DESC;
```

<img width="576" height="174" alt="image" src="https://github.com/user-attachments/assets/bdc49a7c-0ea9-4773-a5fa-8ab704752429" />


```sql
-- Запит 4 (підзапит): стрімери, які мають більше одного акаунта
SELECT name
FROM streamer
WHERE id IN (
    SELECT streamer_id
    FROM streamer_account
    GROUP BY streamer_id
    HAVING COUNT(*) > 1
);
```

<img width="109" height="81" alt="image" src="https://github.com/user-attachments/assets/b7bb82f5-423c-4b40-a283-968b216f10bb" />


```sql
-- Запит 5 (кілька JOIN + агрегація): стріми зі списком категорій в одному рядку
SELECT s.id,
       s.title,
       STRING_AGG(c.name, ', ' ORDER BY c.name) AS categories
FROM stream s
INNER JOIN stream_category sc ON sc.stream_id = s.id
INNER JOIN category c ON c.id = sc.category_id
GROUP BY s.id, s.title
ORDER BY s.id;
```

<img width="537" height="179" alt="image" src="https://github.com/user-attachments/assets/4615e8c2-7fce-44e1-b4b9-b90cd80c30c7" />


```sql
-- Запит 6 (агрегатний): популярність категорій
SELECT c.name, COUNT(sc.stream_id) AS streams_count
FROM category c
LEFT JOIN stream_category sc ON sc.category_id = c.id
GROUP BY c.id, c.name
ORDER BY streams_count DESC, c.name;
```

<img width="223" height="270" alt="image" src="https://github.com/user-attachments/assets/a99ea55c-ce9f-4897-80f8-1dc8da649628" />


```sql
-- Запит 7 (підзапит): платформи, на яких немає жодного акаунта
SELECT name
FROM platform
WHERE id NOT IN (SELECT platform_id FROM streamer_account);
```

<img width="125" height="114" alt="image" src="https://github.com/user-attachments/assets/4803c86f-fa4e-4bad-97cb-02dfcae6648d" />


---
### Крок 7. Створення збережених процедур

```sql
-- Процедура 1: додавання стріму разом з категоріями
-- Якщо категорії ще немає, вона створюється автоматично
CREATE OR REPLACE FUNCTION add_stream_with_categories(
    p_account_id INT,
    p_title TEXT,
    p_started_at TIMESTAMP,
    p_categories TEXT[]
) RETURNS INT AS $$
DECLARE
    v_stream_id INT;
    v_category_id INT;
    v_cat_name TEXT;
BEGIN
    IF NOT EXISTS (SELECT 1 FROM streamer_account WHERE id = p_account_id) THEN
        RAISE EXCEPTION 'Акаунт з id % не існує', p_account_id;
    END IF;

    IF p_title IS NULL OR length(trim(p_title)) = 0 THEN
        RAISE EXCEPTION 'Назва стріму не може бути порожньою';
    END IF;

    INSERT INTO stream (account_id, title, started_at)
    VALUES (p_account_id, p_title, p_started_at)
    RETURNING id INTO v_stream_id;

    FOREACH v_cat_name IN ARRAY COALESCE(p_categories, ARRAY[]::TEXT[]) LOOP
        v_cat_name := trim(v_cat_name);
        CONTINUE WHEN v_cat_name = '';

        SELECT id INTO v_category_id FROM category WHERE name = v_cat_name;

        IF v_category_id IS NULL THEN
            INSERT INTO category (name) VALUES (v_cat_name)
            RETURNING id INTO v_category_id;
        END IF;

        INSERT INTO stream_category (stream_id, category_id)
        VALUES (v_stream_id, v_category_id)
        ON CONFLICT DO NOTHING;
    END LOOP;

    RETURN v_stream_id;
END;
$$ LANGUAGE plpgsql;


-- Процедура 2: додавання нового стрімера разом з першим акаунтом
CREATE OR REPLACE FUNCTION add_streamer_with_account(
    p_streamer_name TEXT,
    p_platform_name TEXT,
    p_nickname TEXT,
    p_platform_user_id TEXT DEFAULT NULL
) RETURNS INT AS $$
DECLARE
    v_platform_id INT;
    v_streamer_id INT;
    v_account_id INT;
BEGIN
    SELECT id INTO v_platform_id FROM platform WHERE name = p_platform_name;

    IF v_platform_id IS NULL THEN
        RAISE EXCEPTION 'Платформу "%" не знайдено', p_platform_name;
    END IF;

    INSERT INTO streamer (name) VALUES (p_streamer_name)
    RETURNING id INTO v_streamer_id;

    INSERT INTO streamer_account (streamer_id, platform_id, nickname, platform_user_id)
    VALUES (v_streamer_id, v_platform_id, p_nickname, p_platform_user_id)
    RETURNING id INTO v_account_id;

    RETURN v_account_id;
EXCEPTION
    WHEN unique_violation THEN
        RAISE EXCEPTION 'Нікнейм "%" вже існує на платформі "%"', p_nickname, p_platform_name;
END;
$$ LANGUAGE plpgsql;


-- Процедура 3: статистика стрімера по всіх його акаунтах
CREATE OR REPLACE FUNCTION get_streamer_statistics(p_streamer_id INT)
RETURNS TABLE(
    streamer_name TEXT,
    accounts_count INT,
    streams_count INT,
    first_stream TIMESTAMP,
    last_stream TIMESTAMP,
    categories_count INT
) AS $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM streamer WHERE id = p_streamer_id) THEN
        RAISE EXCEPTION 'Стрімера з id % не існує', p_streamer_id;
    END IF;

    RETURN QUERY
    SELECT sr.name,
           COUNT(DISTINCT sa.id)::INT,
           COUNT(DISTINCT s.id)::INT,
           MIN(s.started_at),
           MAX(s.started_at),
           COUNT(DISTINCT sc.category_id)::INT
    FROM streamer sr
    LEFT JOIN streamer_account sa ON sa.streamer_id = sr.id
    LEFT JOIN stream s ON s.account_id = sa.id
    LEFT JOIN stream_category sc ON sc.stream_id = s.id
    WHERE sr.id = p_streamer_id
    GROUP BY sr.id, sr.name;
END;
$$ LANGUAGE plpgsql;
```

Процедура add_stream_with_categories додає стрім і прив'язує до нього список категорій. Якщо категорії не існує, вона створюється. Перевіряє існування акаунта та непорожню назву.

Процедура add_streamer_with_account в одній операції створює стрімера та його перший акаунт на вказаній платформі. Обробляє помилки: невідома платформа, дублювання нікнейма.

Процедура get_streamer_statistics повертає кількість акаунтів, стрімів, дати першого й останнього стріму та кількість різних категорій стрімера по всіх платформах.


---
### Крок 8. Створення тригерів
```sql
-- Таблиця аудиту змін у стрімах
CREATE TABLE stream_audit (
    audit_id SERIAL PRIMARY KEY,
    stream_id INT,
    operation TEXT NOT NULL,
    old_title TEXT,
    new_title TEXT,
    old_started_at TIMESTAMP,
    new_started_at TIMESTAMP,
    changed_by TEXT DEFAULT current_user,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Тригер 1: логування зміни та видалення стрімів
CREATE OR REPLACE FUNCTION log_stream_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.title IS DISTINCT FROM NEW.title
           OR OLD.started_at IS DISTINCT FROM NEW.started_at THEN
            INSERT INTO stream_audit (stream_id, operation, old_title, new_title,
                                      old_started_at, new_started_at)
            VALUES (OLD.id, 'UPDATE', OLD.title, NEW.title,
                    OLD.started_at, NEW.started_at);
        END IF;
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO stream_audit (stream_id, operation, old_title, old_started_at)
        VALUES (OLD.id, 'DELETE', OLD.title, OLD.started_at);
        RETURN OLD;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER stream_audit_trigger
AFTER UPDATE OR DELETE ON stream
FOR EACH ROW
EXECUTE FUNCTION log_stream_changes();


-- Тригер 2: валідація даних стріму перед вставкою/оновленням
CREATE OR REPLACE FUNCTION validate_stream_data()
RETURNS TRIGGER AS $$
BEGIN
    NEW.title := trim(NEW.title);

    IF NEW.title = '' THEN
        RAISE EXCEPTION 'Назва стріму не може бути порожньою';
    END IF;

    -- запас у 1 день на різницю часових поясів
    IF NEW.started_at > CURRENT_TIMESTAMP + INTERVAL '1 day' THEN
        RAISE EXCEPTION 'Час початку стріму не може бути в майбутньому (%)', NEW.started_at;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER stream_validate_trigger
BEFORE INSERT OR UPDATE ON stream
FOR EACH ROW
EXECUTE FUNCTION validate_stream_data();


-- Тригер 3: нормалізація даних акаунта
CREATE OR REPLACE FUNCTION normalize_account_data()
RETURNS TRIGGER AS $$
BEGIN
    NEW.nickname := trim(NEW.nickname);

    IF NEW.nickname = '' THEN
        RAISE EXCEPTION 'Нікнейм не може бути порожнім';
    END IF;

    -- порожній рядок замість ID платформи перетворюємо на NULL
    IF NEW.platform_user_id IS NOT NULL AND trim(NEW.platform_user_id) = '' THEN
        NEW.platform_user_id := NULL;
    ELSE
        NEW.platform_user_id := trim(NEW.platform_user_id);
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER account_normalize_trigger
BEFORE INSERT OR UPDATE ON streamer_account
FOR EACH ROW
EXECUTE FUNCTION normalize_account_data();
```

Тригер stream_audit_trigger після зміни або видалення стріму записує в таблицю stream_audit стару та нову назву, час початку, користувача і час операції.

Тригер stream_validate_trigger перед вставкою чи оновленням стріму обрізає пробіли в назві, забороняє порожню назву та час початку в майбутньому.

Тригер account_normalize_trigger перед збереженням акаунта обрізає пробіли в нікнеймі, забороняє порожній нікнейм і замінює порожній ID платформи на NULL.


---
### Крок 9. Створення представлень
```sql
-- Представлення 1: стріми з повною інформацією (стрімер, платформа, категорії)
CREATE OR REPLACE VIEW stream_details AS
SELECT s.id AS stream_id,
       s.title,
       s.started_at,
       sr.id AS streamer_id,
       sr.name AS streamer_name,
       p.name AS platform_name,
       sa.nickname,
       COALESCE(STRING_AGG(c.name, ', ' ORDER BY c.name), '') AS categories
FROM stream s
INNER JOIN streamer_account sa ON sa.id = s.account_id
INNER JOIN streamer sr ON sr.id = sa.streamer_id
INNER JOIN platform p ON p.id = sa.platform_id
LEFT JOIN stream_category sc ON sc.stream_id = s.id
LEFT JOIN category c ON c.id = sc.category_id
GROUP BY s.id, s.title, s.started_at, sr.id, sr.name, p.name, sa.nickname;


-- Представлення 2: статистика по стрімерах (усі платформи разом)
CREATE OR REPLACE VIEW streamer_statistics AS
SELECT sr.id AS streamer_id,
       sr.name AS streamer_name,
       COUNT(DISTINCT sa.id) AS accounts_count,
       COUNT(DISTINCT s.id) AS streams_count,
       MIN(s.started_at) AS first_stream,
       MAX(s.started_at) AS last_stream
FROM streamer sr
LEFT JOIN streamer_account sa ON sa.streamer_id = sr.id
LEFT JOIN stream s ON s.account_id = sa.id
GROUP BY sr.id, sr.name;


-- Представлення 3: популярність категорій
CREATE OR REPLACE VIEW category_popularity AS
SELECT c.id AS category_id,
       c.name AS category_name,
       COUNT(DISTINCT sc.stream_id) AS streams_count,
       COUNT(DISTINCT sa.streamer_id) AS streamers_count
FROM category c
LEFT JOIN stream_category sc ON sc.category_id = c.id
LEFT JOIN stream s ON s.id = sc.stream_id
LEFT JOIN streamer_account sa ON sa.id = s.account_id
GROUP BY c.id, c.name;
```

Представлення stream_details об'єднує стріми зі стрімером, платформою, нікнеймом та списком категорій в одному рядку. Спрощує вибірку, яка інакше потребує п'яти з'єднань таблиць.

Представлення streamer_statistics показує для кожного стрімера кількість акаунтів і стрімів та дати першого й останнього стріму по всіх платформах.

Представлення category_popularity показує, у скількох стрімах і в скількох різних стрімерів зустрічається кожна категорія.


---
### Крок 10. Розробка консольного застосунку

Консольний застосунок написано мовою Python із використанням бібліотеки psycopg2. Він підключається до бази даних stream_archive, що працює в Docker-контейнері (порт 5433 на хості), і дозволяє виконувати всі базові операції CRUD через текстове меню.

#### Структура

- database.py містить клас DatabaseConnection. Він відповідає за підключення до PostgreSQL, виконання параметризованих запитів і закриття з'єднання. У разі помилки транзакція відкочується (rollback), а користувач бачить зрозуміле повідомлення. Для помилок, які генерують тригери та збережені функції (наприклад, порожня назва стріму або дублювання нікнейма), виводиться лише текст повідомлення.
- main.py містить функції для роботи з даними та головне меню.
- requirements.txt містить залежність psycopg2-binary.

#### Операції меню
|Пункт|Операція|Реалізація|
|---|---|---|
| 1 | Перегляд усіх стрімів (Read) | представлення stream_details |
| 2 | Перегляд акаунтів стрімерів (Read) | зєднання таблиць streamer_account, streamer, platform |
| 3 | Додавання стріму (Create) | функція add_stream_with_categories |
| 4 | Додавання стрімера з акаунтом (Create) | функція add_streamer_with_account |
| 5 | Зміна назви стріму (Update) | запит UPDATE |
| 6 | Видалення стріму (Delete) | запит DELETE із підтвердженням |
| 7 | Пошук стрімів | запит LIKE до представлення stream_details |
| 8 | Статистика по стрімерах | представлення streamer_statistics |
| 0 | Вихід | закриття з'єднання |

#### Пошук

Пошук стрімів реалізовано з вибором поля: за стрімером (ім'я або нікнейм), за назвою стріму, за категорією, за платформою або за всіма полями одразу. Додатково результати можна обмежити діапазоном дат. Пошук не залежить від регістру та знаходить збіг за частиною слова. Це дозволяє відрізнити стріми конкретного стрімера від стрімів, у назві яких лише згадується його нікнейм.

#### Безпека та перевірка даних

- Усі запити параметризовані (плейсхолдери %s), конкатенація рядків для формування SQL не використовується, що захищає від SQL-ін'єкцій.
- Введені числа й дати перевіряються на коректність до відправлення в базу. Формат дати та часу: РРРР-ММ-ДД ГГ:ХХ.
- Порожні значення в обов'язкових полях не приймаються.
- Видалення потребує підтвердження користувача.
- Додаткову перевірку виконують тригери бази даних: заборона порожньої назви, часу початку в майбутньому та порожнього нікнейма.

<img width="1007" height="470" alt="image" src="https://github.com/user-attachments/assets/351693d2-f1a3-4bc6-82aa-2efeb92d819d" />
*Підключення до бази даних і перегляд усіх стрімів (пункт 1 меню, операція Read)*

<img width="731" height="348" alt="image" src="https://github.com/user-attachments/assets/120a8556-63dd-4d2d-8b34-4d99e4ade631" />
*Додавання нового стріму з категоріями (пункт 3, операція Create)*

<img width="1001" height="290" alt="image" src="https://github.com/user-attachments/assets/14d6f45d-fd98-4d69-b9dc-5e8bf74a4229" />
*Зміна назви стріму (пункт 5, операція Update)*

<img width="1007" height="299" alt="image" src="https://github.com/user-attachments/assets/03f68919-ef7c-49cd-aea5-5f141bbe37e6" />
*Видалення стріму з підтвердженням (пункт 6, операція Delete)*

<img width="1008" height="316" alt="image" src="https://github.com/user-attachments/assets/2918fad4-882f-4523-af30-b3a9797bf6da" />
*Пошук стрімів за назвою, стрімером, нікнеймом або категорією (пункт 7)*

<img width="746" height="369" alt="image" src="https://github.com/user-attachments/assets/368e65e7-c4b2-4d63-92c5-e34d8e29c121" />
*Обробка помилки: нікнейм уже існує на платформі, застосунок виводить повідомлення без аварійного завершення (пункт 4)*


---
### Крок 11. Створення вебзастосунку (рівень 2)

<img width="1385" height="950" alt="image" src="https://github.com/user-attachments/assets/423a36ea-c50f-4064-98a0-588076187588" />

<img width="1216" height="950" alt="image" src="https://github.com/user-attachments/assets/df173590-5df5-43ec-9f94-c44782c93a62" />

<img width="1172" height="591" alt="image" src="https://github.com/user-attachments/assets/2b58bdaf-7769-42bd-9547-eb00b45d3ac9" />

<img width="664" height="540" alt="image" src="https://github.com/user-attachments/assets/681fa236-5301-4c5b-9b9b-33f44b5dcbee" />

<img width="1176" height="531" alt="image" src="https://github.com/user-attachments/assets/62c6fd35-3ca4-488b-8729-a3cf2a2ee48a" />

<img width="1179" height="638" alt="image" src="https://github.com/user-attachments/assets/3bd3eb39-04d8-4ac5-af36-7a15598cf80b" />

<img width="1183" height="810" alt="image" src="https://github.com/user-attachments/assets/f61d72cb-5f00-40d6-83e9-8a9b09d1d397" />

Вебзастосунок реалізовано з використанням фреймворку Flask та бібліотеки psycopg2. Структура: app.py (маршрути та серверна валідація), database.py (підключення до PostgreSQL), HTML-шаблони Jinja2 з базовим шаблоном base.html та файл стилів. Застосунок надає сторінки перегляду стрімів, стрімерів, акаунтів і категорій, пошук стрімів, додавання, редагування та видалення записів. Дані читаються з представлень, а додавання стрімів і стрімерів виконується через збережені функції бази даних. Серверна валідація перевіряє обов'язкові поля, довжину значень, формат дати, існування вибраних записів та унікальність нікнейма, а помилки, що повертає база (тригери та функції), показуються користувачу у вигляді повідомлень. Усі запити параметризовані, що захищає від SQL-ін'єкцій.


---
### Крок 12. Розширена функціональність (рівень 3)






