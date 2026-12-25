# Лабораторна робота 07 Повний цикл розробки NoSQL застосунку з інтеграцією

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро

**Група:** ІПЗ-31

**Обраний рівень складності:** 1-2

**Мета роботи:** Застосувати знання роботи з NoSQL базами даних для створення повноцінного вебзастосунку, навчитися проєктувати документні схеми для реальних предметних областей, опанувати інтеграцію MongoDB з клієнтськими вебтехнологіями, розвинути навички аналізу та оптимізації продуктивності документо-орієнтованих систем.

## Виконання завдань

## Рівень 1

### Крок 1. Проєктування схеми бази даних

Для блог-системи спроєктовано три колекції: users, posts, categories. Схема побудована за гібридним підходом з урахуванням основних запитів до даних.

Коментарі вбудовано в документ посту (масив comments), оскільки вони завжди читаються разом із постом, а кількість коментарів до одного посту обмежена. Дані про автора посту (user_id, username, avatar_url) і категорії (category_id, name) частково дубльовано всередині посту, що дозволяє показати список постів одним запитом без з'єднань. Повні відомості про користувачів і категорії зберігаються в окремих колекціях і пов'язані з постами через ідентифікатори user_id і category_id. Лічильники (statistics.views, statistics.likes, statistics.comments_count) зберігаються безпосередньо в документі посту, щоб не обчислювати їх при кожному читанні. Теги зберігаються масивом tags у документі посту.

Колекція users містить роль (admin, author, reader), вкладений профіль profile та статистику statistics. Колекція categories має поле parent_id для вкладених категорій і лічильник statistics.posts_count.

---
### Крок 2. Створення колекцій з валідацією

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["username", "email", "password_hash", "role", "created_at"],
      properties: {
        username: { bsonType: "string", minLength: 3, maxLength: 30, description: "Ім'я користувача має бути рядком від 3 до 30 символів" },
        email: { bsonType: "string", pattern: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$", description: "Email має відповідати стандартному формату" },
        password_hash: { bsonType: "string", minLength: 60, description: "Хеш пароля обов'язковий" },
        role: { enum: ["admin", "author", "reader"], description: "Роль має бути одна з: admin, author, reader" },
        status: { enum: ["active", "suspended", "deleted"], description: "Статус користувача" },
        created_at: { bsonType: "date", description: "Дата створення обов'язкова" }
      }
    }
  }
})

< { ok: 1 }
```

```javascript
db.createCollection("posts", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "content", "author", "created_at", "status"],
      properties: {
        title: { bsonType: "string", minLength: 3, maxLength: 200, description: "Назва має бути від 3 до 200 символів" },
        slug: { bsonType: "string", pattern: "^[a-z0-9-]+$", description: "Slug має містити тільки малі літери, цифри та дефіси" },
        content: { bsonType: "string", minLength: 100, description: "Контент має містити мінімум 100 символів" },
        author: {
          bsonType: "object",
          required: ["user_id", "username"],
          properties: {
            user_id: { bsonType: "objectId" },
            username: { bsonType: "string" }
          }
        },
        status: { enum: ["draft", "published", "archived"], description: "Статус посту" },
        created_at: { bsonType: "date" }
      }
    }
  }
})

< { ok: 1 }
```

```javascript
db.createCollection("categories", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "slug", "created_at"],
      properties: {
        name: { bsonType: "string", minLength: 2, maxLength: 50 },
        slug: { bsonType: "string", pattern: "^[a-z0-9-]+$" },
        created_at: { bsonType: "date" }
      }
    }
  }
})

< { ok: 1 }
```

```javascript
> show collections
< categories
  posts
  users
```

```javascript
> db.getCollectionInfos({ name: "users" })[0].options.validator
< {
   '$jsonSchema': {
     bsonType: 'object',
     required: [ 'username', 'email', 'password_hash', 'role', 'created_at' ],
     properties: {
       username: {
         bsonType: 'string',
         minLength: 3,
         maxLength: 30,
         description: "Ім'я користувача має бути рядком від 3 до 30 символів"
       },
       email: {
         bsonType: 'string',
         pattern: '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$',
         description: 'Email має відповідати стандартному формату'
       },
       password_hash: {
         bsonType: 'string',
         minLength: 60,
         description: "Хеш пароля обов'язковий"
       },
       role: {
         enum: [ 'admin', 'author', 'reader' ],
         description: 'Роль має бути одна з: admin, author, reader'
       },
       status: {
         enum: [ 'active', 'suspended', 'deleted' ],
         description: 'Статус користувача'
       },
       created_at: { bsonType: 'date', description: "Дата створення обов'язкова" }
     }
   }
 }
```

<img width="998" height="96" alt="image" src="https://github.com/user-attachments/assets/5728efb8-e675-425b-acb4-26b5cf113829" />

Створено базу даних blog_system з трьома колекціями: users, posts, categories. Для кожної колекції задано правила валідації за допомогою $jsonSchema. У users обов'язкові поля username (3–30 символів), email (регулярний вираз формату адреси), password_hash (не менше 60 символів, довжина bcrypt-хешу), role (одне зі значень admin, author, reader) та created_at; необов'язкове поле status також обмежено переліком значень. У posts обов'язкові title (3–200 символів), content (не менше 100 символів), author (вкладений документ з user_id типу objectId та username), status (draft, published, archived) і created_at; slug має містити лише малі літери, цифри та дефіси. У categories обов'язкові name (2–50 символів), slug і created_at. Перевірка показала, що документи, які порушують ці правила, відхиляються з помилкою Document failed validation.

---
### Крок 3. Створення унікальних індексів

<img width="568" height="168" alt="image" src="https://github.com/user-attachments/assets/67f9b524-40b2-44b9-99a2-3420a152f7b1" />

<img width="574" height="720" alt="image" src="https://github.com/user-attachments/assets/ea738eee-e2d0-4757-ab96-d9c4884c55a4" />

<img width="500" height="151" alt="image" src="https://github.com/user-attachments/assets/9306e066-c8bb-4e20-8cc3-901fdea16923" />

Для колекцій створено індекси. У users унікальні індекси за username та email гарантують відсутність дублікатів, індекс за created_at прискорює сортування за датою реєстрації. У posts унікальний індекс за slug забезпечує унікальність адреси статті; складений індекс { "author.user_id": 1, created_at: -1 } оптимізує вибірку постів автора з сортуванням за датою; складений індекс { "category.category_id": 1, status: 1 } оптимізує вибірку постів категорії за статусом; індекс { status: 1, published_at: -1 } прискорює відображення стрічки опублікованих постів; індекс за масивом tags дозволяє швидко шукати за тегами; текстовий індекс за title, content та excerpt (з параметром default_language: "none", оскільки української мови серед мов текстових індексів MongoDB немає) призначений для повнотекстового пошуку. У categories унікальні індекси за slug та name не дозволяють створити дві категорії з однаковою назвою чи адресою.

---
### Крок 4. Заповнення тестовими даними

<img width="404" height="628" alt="image" src="https://github.com/user-attachments/assets/6a959281-eec4-4c5d-be22-b1705aa5aa79" />

<img width="408" height="389" alt="image" src="https://github.com/user-attachments/assets/73befba0-d0c4-4c2a-9921-b03f108a9bc4" />

<img width="524" height="295" alt="image" src="https://github.com/user-attachments/assets/4c0194ab-50b3-469a-86c8-bc0b5dd2e789" />

----

<img width="945" height="48" alt="image" src="https://github.com/user-attachments/assets/84147bf2-62a4-4be9-92cc-6c5af979abc7" />

<img width="782" height="121" alt="image" src="https://github.com/user-attachments/assets/915b5e40-8ad8-4994-893a-8b11786c667f" />

<img width="595" height="315" alt="image" src="https://github.com/user-attachments/assets/bf350fb9-108f-4cc2-be99-d6b1881d9ae6" />

```javascript
> db.posts.findOne({}, { title: 1, author: 1, category: 1, tags: 1, "statistics": 1, comments: { $slice: 2 } })
< {
    _id: ObjectId('6b2bcda1a02ccb3f3f828055'),
    title: 'Стаття 1: Цікава тема про програмування',
   author: {
      user_id: ObjectId('6b2bcd97a02ccb3f3f82803e'),
     username: 'user8',
     avatar_url: 'https://api.dicebear.com/9.x/avataaars/svg?seed=7'
   },
   category: {
     category_id: ObjectId('6b2bcd9da02ccb3f3f828054'),
     name: 'Тестування'
   },
   tags: [
     'typescript',
     'aws'
   ],
   comments: [
     {
       comment_id: ObjectId('6b2bcdaaa02ccb3f3f828087'),
       author: {
         user_id: ObjectId('6b2bcd97a02ccb3f3f828041'),
         username: 'user11'
       },
       text: 'Це коментар 1 до статті. Дуже цікава думка про тему.',
       created_at: ISODate('2026-09-17T18:40:30.640Z'),
       status: 'approved',
       likes: 18
     },
     {
       comment_id: ObjectId('6b2bcdaaa02ccb3f3f828088'),
       author: {
         user_id: ObjectId('6b2bcd97a02ccb3f3f828049'),
         username: 'user19'
       },
       text: 'Це коментар 2 до статті. Дуже цікава думка про тему.',
       created_at: ISODate('2026-09-24T08:05:22.324Z'),
       status: 'approved',
       likes: 1
     }
   ],
   statistics: {
     views: 440,
     likes: 32,
     comments_count: 8
   }
 }
```
Базу даних заповнено тестовими даними за допомогою скриптів mongosh. Створено 20 користувачів з ролями, що розподіляються по колу (admin, author, reader), так що в системі є авторі постів; 10 категорій; 50 опублікованих постів, кожен із яких має випадкового автора, категорію, від одного до трьох тегів, лічильники переглядів і вподобань та вбудований масив коментарів. До кожного посту додано від 4 до 8 коментарів від випадкових користувачів, загалом ... коментарів (підставте результат підрахунку), а лічильник statistics.comments_count оновлено оператором $inc. Дані автора й категорії вбудовано в документ посту, що відповідає гібридній схемі з Кроку 1. Усі вставлені документи пройшли валідацію $jsonSchema.

---
### Крок 5. Розробка агрегаційних запитів

```javascript
> db.posts.aggregate([
   { $match: { status: "published" } },
   { $group: { _id: "$author.user_id", username: { $first: "$author.username" }, posts_count: { $sum: 1 }, total_views: { $sum: "$statistics.views" }, total_likes: { $sum: "$statistics.likes" } } },
   { $sort: { posts_count: -1 } },
   { $limit: 10 },
   { $project: { _id: 0, author_id: "$_id", username: 1, posts_count: 1, total_views: 1, total_likes: 1, avg_views_per_post: { $divide: ["$total_views", "$posts_count"] } } }
 ])
 < {
   username: 'user17',
   posts_count: 9,
   total_views: 2740,
   total_likes: 497,
   author_id: ObjectId('6b2bcd97a02ccb3f3f828047'),
   avg_views_per_post: 304.44444444444446
 }
  {
   username: 'user20',
   posts_count: 8,
   total_views: 3291,
   total_likes: 392,
   author_id: ObjectId('6b2bcd97a02ccb3f3f82804a'),
   avg_views_per_post: 411.375
 }
...
```

```javascript
> db.posts.aggregate([
   { $match: { status: "published" } },
   { $group: { _id: "$category.category_id", category_name: { $first: "$category.name" }, posts_count: { $sum: 1 }, total_views: { $sum: "$statistics.views" }, avg_likes: { $avg: "$statistics.likes" } } },
   { $sort: { posts_count: -1 } },
   { $project: { _id: 0, category_name: 1, posts_count: 1, total_views: 1, avg_likes: { $round: ["$avg_likes", 2] } } }
 ])
 {
   category_name: 'Бази даних',
   posts_count: 12,
   total_views: 5900,
   avg_likes: 55.08
 }
 {
   category_name: 'Мобільні додатки',
   posts_count: 7,
   total_views: 3235,
   avg_likes: 39.86
 }
...
```

```javascript
> db.posts.aggregate([
   { $match: { status: "published" } },
   { $project: { title: 1, author: 1, comments_count: "$statistics.comments_count", views: "$statistics.views" } },
   { $group: { _id: null, total_posts: { $sum: 1 }, total_comments: { $sum: "$comments_count" }, avg_comments_per_post: { $avg: "$comments_count" }, max_comments: { $max: "$comments_count" } } },
   { $project: { _id: 0, total_posts: 1, total_comments: 1, avg_comments_per_post: { $round: ["$avg_comments_per_post", 2] }, max_comments: 1 } }
 ])
< {
   total_posts: 50,
   total_comments: 304,
   max_comments: 8,
   avg_comments_per_post: 6.08
 }
```

```javascript
> db.posts.aggregate([
   { $match: { status: "published" } },
   { $unwind: "$tags" },
   { $group: { _id: "$tags", count: { $sum: 1 }, avg_views: { $avg: "$statistics.views" } } },
   { $sort: { count: -1 } },
   { $limit: 10 },
   { $project: { _id: 0, tag: "$_id", posts_count: "$count", avg_views: { $round: ["$avg_views", 0] } } }
 ])
< {
   tag: 'docker',
   posts_count: 15,
   avg_views: 437
 }
 {
   tag: 'typescript',
   posts_count: 12,
   avg_views: 470
 }
```

Розроблено агрегаційні запити для статистики блог-системи. Рейтинг авторів побудовано етапами $match, $group (кількість постів, сумарні перегляди й вподобання за автором), $sort, $limit і $project з обчислюваним полем середньої кількості переглядів на пост. Популярність категорій визначено групуванням постів за category.category_id з підрахунком кількості постів, переглядів і середньої кількості вподобань. Статистику коментарів отримано групуванням усіх постів в одну групу (_id: null) з обчисленням загальної кількості коментарів ($sum), середньої на пост ($avg) та максимальної ($max). Додатково виконано розподіл постів за тегами через $unwind масиву tags. Оскільки авторів у системі 7, у рейтингу відображається не 10, а 7 рядків.

---
### Крок 6. Створення вебінтерфейсу

<img width="398" height="52" alt="image" src="https://github.com/user-attachments/assets/a0e20aa2-5123-480f-ab85-3270cf83350e" />

<img width="1133" height="940" alt="image" src="https://github.com/user-attachments/assets/26764d86-b41b-4696-9431-be9f74b8d17d" />

<img width="744" height="877" alt="image" src="https://github.com/user-attachments/assets/1b1e42ec-ab04-4be5-85f7-ed72a0906760" />

<img width="1079" height="768" alt="image" src="https://github.com/user-attachments/assets/f21f3a99-30ef-4da7-b513-9e9c31f87a01" />

<img width="1911" height="339" alt="image" src="https://github.com/user-attachments/assets/58a512b3-29a7-470d-858d-5a00355a72ef" />

Для відображення даних створено вебзастосунок на Node.js з фреймворком Express. Серверна частина (server.js) підключається до MongoDB за допомогою драйвера mongodb один раз під час запуску, а маршрут GET /api/posts повертає у форматі JSON до 50 опублікованих постів, відсортованих за датою створення. Клієнтська частина (public/index.html) на JavaScript завантажує дані через fetch, відображає список постів у вигляді карток (назва, автор, категорія, перегляди, короткий опис, теги) і показує детальну інформацію про пост з коментарями у модальному вікні. Реалізовано також пошук за назвою, описом і тегами. Текст, що надходить із бази, екранується перед вставкою в HTML, щоб запобігти XSS-атакам.

---
### Крок 7. Порівняльний аналіз

```sql
-- Для автоінкременту використовується GENERATED ... AS IDENTITY (сучасна заміна SERIAL)
-- Таблиця користувачів
CREATE TABLE users (
    user_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(30) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Таблиця категорій
CREATE TABLE categories (
    category_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,
    slug VARCHAR(50) UNIQUE NOT NULL,
    description TEXT
);

-- Таблиця постів
CREATE TABLE posts (
    post_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    slug VARCHAR(200) UNIQUE NOT NULL,
    content TEXT NOT NULL,
    excerpt TEXT,
    user_id INT REFERENCES users(user_id),
    category_id INT REFERENCES categories(category_id),
    status VARCHAR(20) NOT NULL,
    views INT DEFAULT 0,
    likes INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    published_at TIMESTAMP
);

-- Таблиця тегів
CREATE TABLE tags (
    tag_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

-- Зв'язок постів і тегів
CREATE TABLE post_tags (
    post_id INT REFERENCES posts(post_id),
    tag_id INT REFERENCES tags(tag_id),
    PRIMARY KEY (post_id, tag_id)
);

-- Таблиця коментарів
CREATE TABLE comments (
    comment_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    post_id INT REFERENCES posts(post_id),
    user_id INT REFERENCES users(user_id),
    text TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW()
);

-- Складний запит для отримання посту з коментарями
SELECT
    p.post_id,
    p.title,
    p.content,
    u.username as author,
    c.name as category,
    array_agg(DISTINCT t.name) as tags,
    COUNT(DISTINCT cm.comment_id) as comments_count
FROM posts p
JOIN users u ON p.user_id = u.user_id
JOIN categories c ON p.category_id = c.category_id
LEFT JOIN post_tags pt ON p.post_id = pt.post_id
LEFT JOIN tags t ON pt.tag_id = t.tag_id
LEFT JOIN comments cm ON p.post_id = cm.post_id
WHERE p.status = 'published'
GROUP BY p.post_id, u.username, c.name;
```

```json
// Одна колекція з вбудованими даними
{
  _id: ObjectId("..."),
  title: "Назва статті",
  slug: "nazva-statti",
  content: "Текст статті...",
  excerpt: "Короткий опис...",
  author: {
    user_id: ObjectId("..."),
    username: "ivan_developer",
    avatar_url: "..."
  },
  category: {
    category_id: ObjectId("..."),
    name: "Веброзробка"
  },
  tags: ["mongodb", "nosql", "database"],
  comments: [
    {
      comment_id: ObjectId("..."),
      author: { user_id: ObjectId("..."), username: "maria" },
      text: "Коментар...",
      created_at: ISODate("2024-03-15")
    }
  ],
  statistics: {
    views: 542,
    likes: 34,
    comments_count: 5
  },
  status: "published",
  created_at: ISODate("2024-03-10"),
  published_at: ISODate("2024-03-10")
}

// Простий запит без JOIN
db.posts.find({ status: "published" });
```

```javascript
> show collections
< categories
  posts
  users
```

```javascript
> db.posts.findOne({ status: "published" }, { title: 1, author: 1, category: 1, tags: 1, "statistics.comments_count": 1, comments: { $slice: 1 } })
< {
    _id: ObjectId('6b2bcda1a02ccb3f3f828074'),
    title: 'Стаття 32: Цікава тема про програмування',
    author: {
      user_id: ObjectId('6b2bcd97a02ccb3f3f82803e'),
      username: 'user8',
       avatar_url: 'https://api.dicebear.com/9.x/avataaars/svg?seed=7'
    },
    category: {
      category_id: ObjectId('6b2bcd9da02ccb3f3f82804c'),
      name: 'Мобільні додатки'
    },
    tags: [
      'javascript'
    ],
    comments: [
      {
        comment_id: ObjectId('6b2bcdaaa02ccb3f3f82813e'),
        author: {
          user_id: ObjectId('6b2bcd97a02ccb3f3f82803e'),
          username: 'user8'
        },
        text: 'Це коментар 1 до статті. Дуже цікава думка про тему.',
        created_at: ISODate('2027-01-05T04:46:35.120Z'),
        status: 'approved',
        likes: 12
      }
    ],
    statistics: {
      comments_count: 6
    }
  }
```

### Порівняння реляційної та документної моделі

Реляційна схема блог-системи потребує шести таблиць: `users`, `categories`, `posts`, `tags`, `post_tags` (проміжна таблиця зв'язку «багато до багатьох») та `comments`. Щоб отримати пост з автором, категорією, тегами та кількістю коментарів, потрібен запит з кількома `JOIN` і групуванням.

У документній моделі використано три колекції: `users`, `posts`, `categories`. Теги зберігаються масивом у документі посту, коментарі вбудовані в нього ж, а дані автора й категорії частково продубльовано. Той самий результат отримується простим запитом `find()` без з'єднань, що підтверджено запитом до колекції `posts`.

| Критерій | PostgreSQL | MongoDB |
|---|---|---|
| Кількість таблиць/колекцій | 6 таблиць | 3 колекції |
| Складність запитів | Багато JOIN для складних вибірок | Прості `find()` для даних одного документа; `$lookup` для зв'язків між колекціями |
| Продуктивність читання | Залежить від JOIN та індексів | Швидше для типових запитів, під які спроєктовано схему |
| Продуктивність запису | Дані зберігаються в одному місці, оновлення простіші | Оновлення дубльованих даних зачіпає багато документів |
| Гнучкість схеми | Строга, зміни через міграції | Гнучка; за потреби обмежується `$jsonSchema` |
| Цілісність даних | FOREIGN KEY, CHECK, UNIQUE на рівні СУБД | `$jsonSchema`-валідація й унікальні індекси; зовнішніх ключів немає, посилання перевіряє застосунок |
| Масштабованість | Переважно вертикальна | Горизонтальна через вбудований шардинг |
| Консистентність | ACID-транзакції | ACID для операцій над одним документом; багатодокументні транзакції підтримуються |

**Висновки.** Документна модель зручна для блогу, бо пост майже завжди читається разом із коментарями, тегами та автором: один запит замість п'яти з'єднань, а вбудовані лічильники не потрібно обчислювати при кожному читанні. Ціною є дублювання (ім'я автора й назва категорії зберігаються в кожному пості), тому зміна імені автора потребує оновлення всіх його постів, а за великої кількості коментарів вбудований масив може стати завеликим. Реляційна модель надійніша, коли важливі зовнішні ключі та цілісність, а дані мають складні зв'язки й часто змінюються. Наведені відмінності є загальними; вимірювань продуктивності на реляційній схемі в цій роботі не проводилося.





