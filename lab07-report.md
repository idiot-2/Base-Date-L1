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



```javascript

```

```javascript

```

```javascript

```

```javascript

```

```javascript

```



















