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

```

```javascript

```

```javascript

```

```javascript

```



















