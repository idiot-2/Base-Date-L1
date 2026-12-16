# Лабораторна робота 06 Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро Олександрович
**Група:** ІПЗ-31
**Обраний рівень складності:** 1-2

**Мета роботи:** Освоїти принципи роботи з NoSQL документо-орієнтованою базою даних MongoDB, навчитися виконувати базові операції створення, читання, оновлення та видалення документів, опанувати механізми запитів та індексування, розвинути розуміння відмінностей між реляційним та документним підходами до зберігання даних.

## Виконання завдань

## Рівень 1

---
### Крок 2. Аналіз продуктивності запитів

<img width="298" height="41" alt="image" src="https://github.com/user-attachments/assets/c27a7a73-d708-442b-9829-284650060f3b" />

---
### Крок 3. Створення бази даних та колекцій

<img width="901" height="294" alt="image" src="https://github.com/user-attachments/assets/c1b864d2-eecc-4649-9adb-0270fce0b28d" />


---
### Крок 4. Заповнення колекцій даними

<img width="853" height="551" alt="image" src="https://github.com/user-attachments/assets/a8c85b4b-67df-4b9b-8c61-481dfc22cfc1" />

<img width="446" height="365" alt="image" src="https://github.com/user-attachments/assets/76c7f2ad-ad3a-48a7-96cf-0506265adf70" />

<img width="889" height="767" alt="image" src="https://github.com/user-attachments/assets/92b43f02-cff3-41ce-9eb3-0f8a6b50fad7" />

<img width="414" height="363" alt="image" src="https://github.com/user-attachments/assets/52f41ebd-307a-48f4-98d9-da10146df7d8" />

<img width="929" height="532" alt="image" src="https://github.com/user-attachments/assets/9646b20e-b2b3-47d4-af42-eee57f66b75b" />

<img width="497" height="364" alt="image" src="https://github.com/user-attachments/assets/60e823f1-bf80-43e7-a1dc-e84ec03ebaa5" />


---
### Крок 5. Виконання базових CRUD операцій

<img width="476" height="821" alt="image" src="https://github.com/user-attachments/assets/2450fde1-bb19-4732-a31e-a09a5b66c7d0" />

<img width="564" height="869" alt="image" src="https://github.com/user-attachments/assets/6612d7b3-6c14-426c-be23-a179aa3eca28" />

<img width="407" height="891" alt="image" src="https://github.com/user-attachments/assets/21ec6bd6-05c7-4d48-a443-70335a7795c9" />

<img width="194" height="177" alt="image" src="https://github.com/user-attachments/assets/6b10885b-8a86-4796-96de-5141bcc0de5d" />

<img width="840" height="406" alt="image" src="https://github.com/user-attachments/assets/82ec965b-cac3-4219-8a50-bc560d3b9dc5" />



---
### Крок 6. Створення індексів

<img width="603" height="348" alt="image" src="https://github.com/user-attachments/assets/80b6411d-4e31-4dd3-bd2f-4167c27ecdd1" />

#### Індекси колекції `books`

Для оптимізації пошуку в колекції `books` створено три індекси:

```javascript
db.books.createIndex({ title: 1 })
db.books.createIndex({ author: 1, publication_year: -1 })
db.books.createIndex({ isbn: 1 }, { unique: true })
```

| Індекс | Тип | Призначення |
|---|---|---|
| `title_1` | простий | швидкий пошук книги за назвою |
| `author_1_publication_year_-1` | складений | пошук книг автора з сортуванням за роком видання |
| `isbn_1` | унікальний | швидкий пошук за ISBN і заборона дублікатів |

![Список індексів](images/lab06_indexes.png)

Окрім трьох створених індексів, у колекції завжди є службовий індекс `_id_`.

### Порівняння продуктивності запитів

На десяти книгах різниця між запитами непомітна, тому для порівняння створено допоміжну колекцію `books_big` зі 100 000 документів (поля `title`, `author`, `publication_year`, `pages`, `isbn`, `available`; 2000 різних авторів). Запит `db.books_big.find({ author: "Автор 500" })` виконано з `explain("executionStats")` спочатку без індексу, потім після створення індексу `db.books_big.createIndex({ author: 1 })`.

| | Без індексу | З індексом |
|---|---|---|
| Тип плану | COLLSCAN | IXSCAN |
| Переглянуто документів | ... | ... |
| Переглянуто ключів індексу | 0 | ... |
| Повернуто документів | 50 | 50 |
| Час виконання, мс | ... | ... |

![Запит без індексу](images/lab06_explain_before.png)
![Запит з індексом](images/lab06_explain_after.png)

Без індексу MongoDB змушена переглянути всю колекцію (100 000 документів), щоб знайти 50 потрібних. З індексом за полем `author` переглядаються лише записи індексу, що відповідають умові, тому кількість прочитаних документів зменшується приблизно в 2000 разів.

#### Складений індекс

Для запиту з двома умовами (`author` і діапазон за `publication_year`) створено складений індекс:

```javascript
db.books_big.createIndex({ author: 1, publication_year: 1 })
```

| | Одиночний індекс `author_1` | Складений індекс |
|---|---|---|
| Використаний індекс | `author_1` | `author_1_publication_year_1` |
| Переглянуто документів | ... | ... |
| Повернуто документів | ... | ... |

![Складений індекс](images/lab06_compound.png)

З одиночним індексом MongoDB знаходить усі документи автора, а потім перевіряє рік видання вже в самих документах. Складений індекс дозволяє відфільтрувати за обома полями ще в індексі, тому кількість переглянутих документів збігається з кількістю знайдених. Виграш у цьому випадку невеликий, бо умова за автором сама по собі вже сильно звужує вибірку.


