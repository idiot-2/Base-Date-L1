# Лабораторна робота 06 Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро

**Група:** ІПЗ-31

**Обраний рівень складності:** 1-2

**Мета роботи:** Освоїти принципи роботи з NoSQL документо-орієнтованою базою даних MongoDB, навчитися виконувати базові операції створення, читання, оновлення та видалення документів, опанувати механізми запитів та індексування, розвинути розуміння відмінностей між реляційним та документним підходами до зберігання даних.

## Виконання завдань

## Рівень 1

### Крок 1. Встановлення MongoDB

<img width="497" height="288" alt="image" src="https://github.com/user-attachments/assets/b7fac136-e013-481c-887d-f45f0c9772d7" />

----

<img width="288" height="41" alt="image" src="https://github.com/user-attachments/assets/07691d67-4abf-4da1-a016-5b55a4708e6d" />

----

Було завантажено та встановлено MongoDB Community Edition версії 9.0 з офіційного сайту, а також графічний клієнт MongoDB Compass, MongoDB Shell (mongosh) та MongoDB Database Tools. Службу MongoDB встановлено як сервіс Windows. Працездатність перевірено командами mongod --version та mongosh --version, підключення до сервера mongodb://localhost:27017 виконано через MongoDB Compass


---
### Крок 2. Підключення до MongoDB

Підключення до сервера виконано через MongoDB Compass за адресою mongodb://localhost:27017 та через консоль mongosh, вбудовану в Compass. Працездатність з'єднання перевірено командою db.runCommand({ ping: 1 }), яка повернула ok: 1.

---
### Крок 3. Створення бази даних та колекцій

<img width="263" height="101" alt="image" src="https://github.com/user-attachments/assets/1d33bc91-798f-4170-9a11-49aa59c3387d" />

----

<img width="577" height="510" alt="image" src="https://github.com/user-attachments/assets/dd7bed85-719a-4072-8cde-fa1ebd47b1c1" />

----

<img width="552" height="458" alt="image" src="https://github.com/user-attachments/assets/af9061dc-f643-40a7-a532-9561bb642661" />

----

<img width="293" height="159" alt="image" src="https://github.com/user-attachments/assets/b29ae16c-daba-49a7-bfd6-1a33d46cf721" />

----

Створено базу даних library з трьома колекціями: books, authors, users. Для колекції books задано правила валідації документів за допомогою $jsonSchema: обов'язкові поля title, author, publication_year, тип publication_year і pages — ціле число, genres — масив рядків, available — булеве значення. База даних і колекції створюються в MongoDB автоматично при першому зверненні, а попередню версію бази перед початком було видалено командою db.dropDatabase().


---
### Крок 4. Заповнення колекцій даними

<img width="398" height="362" alt="image" src="https://github.com/user-attachments/assets/72aaa3c3-01f4-495c-bf9b-9e18c8a1aa76" />

----

<img width="394" height="362" alt="image" src="https://github.com/user-attachments/assets/807784c9-c46a-4f64-8d0d-9f8747648469" />

----

<img width="386" height="358" alt="image" src="https://github.com/user-attachments/assets/cf853a5d-1051-4a83-b35e-a1a455bf0919" />

----

<img width="890" height="242" alt="image" src="https://github.com/user-attachments/assets/46b37795-1367-4e85-9f41-8f54b2eeb7d9" />

<img width="439" height="289" alt="image" src="https://github.com/user-attachments/assets/1af286a1-3676-4386-bcd9-bed260811c30" />

----

<img width="1549" height="345" alt="image" src="https://github.com/user-attachments/assets/ad3f7709-828c-415f-b700-bb456f50e2f2" />

<img width="1558" height="340" alt="image" src="https://github.com/user-attachments/assets/368be178-ab5d-4f5a-bc33-eff8f0d53768" />

<img width="1551" height="338" alt="image" src="https://github.com/user-attachments/assets/425f2be0-981a-41fd-8f4b-4aa7c2587c9c" />

У кожну колекцію додано по 10 документів різної структури. Колекція authors містить прості поля та масив awards, колекція books — масив жанрів genres і вкладений документ publisher, колекція users — масив borrowed_books, поле з датою та вкладений документ address. Вставку виконано командою insertMany, кількість документів перевірено методом countDocuments().


---
### Крок 5. Виконання базових CRUD операцій

#### 5.1. Create

<img width="1365" height="546" alt="image" src="https://github.com/user-attachments/assets/92bd75c8-a440-47eb-a5b2-0c4ce32be44b" />

#### 5.2. Read

<img width="567" height="889" alt="image" src="https://github.com/user-attachments/assets/c4999311-0b30-47ae-b416-21cb2641857b" />

<img width="677" height="220" alt="image" src="https://github.com/user-attachments/assets/53c8f3e5-254d-47f7-b955-d40a2627b268" />

<img width="587" height="508" alt="image" src="https://github.com/user-attachments/assets/738400cd-3aa2-4b04-b16a-0571c4e75391" />

<img width="559" height="359" alt="image" src="https://github.com/user-attachments/assets/c792aa27-eba3-4ccc-816b-69eac6369b1c" />

<img width="996" height="652" alt="image" src="https://github.com/user-attachments/assets/7957a4d2-9884-47d9-b1f7-d8e37341335d" />

<img width="565" height="93" alt="image" src="https://github.com/user-attachments/assets/f7a7eaf7-96f1-470b-9746-15a938efaabc" />

<img width="973" height="312" alt="image" src="https://github.com/user-attachments/assets/b64a6884-8222-4cda-ba54-98436a21e9f0" />

#### 5.3. Update

<img width="587" height="188" alt="image" src="https://github.com/user-attachments/assets/126040de-ab2b-4fad-b13f-a2ee4f6d4e56" />

<img width="1016" height="192" alt="image" src="https://github.com/user-attachments/assets/ea416097-5c48-402e-94b3-933a1495b303" />

<img width="985" height="188" alt="image" src="https://github.com/user-attachments/assets/8320d914-03e9-417e-b36b-bcaf46aee00b" />

<img width="691" height="192" alt="image" src="https://github.com/user-attachments/assets/accd3879-090f-44a1-b08c-2b3bd5ee03c2" />

<img width="1323" height="524" alt="image" src="https://github.com/user-attachments/assets/681c7ea1-ad40-4cdf-83e9-21bea2b4db3c" />

#### 5.4. Delete

<img width="622" height="408" alt="image" src="https://github.com/user-attachments/assets/5d975faf-76ef-4c39-b607-3a087dcc534c" />

----
Виконано базові операції CRUD. Вставка: insertOne і insertMany для книг, insertOne для користувача. Читання: пошук за рівністю, порівнянням ($gt), входженням у масив, логічним оператором $or, регулярним виразом $regex, з проєкцією, сортуванням і обмеженням кількості результатів. Оновлення: $set для одного і кількох документів, $push для додавання елемента в масив ratings, $inc для лічильника. Видалення: deleteOne і deleteMany за умовою; для видалення використовувалися тимчасові документи з полем temp: true, щоб не змінювати основні дані. Результати кожної операції підтверджено скріншотами.

---
### Крок 6. Створення індексів

| Запит | Без індексу | | | З індексом | | | |
|---|---|---|---|---|---|---|---|
| | Етап | Ключів | Документів | Етап | Індекс | Ключів | Документів |
| `isbn = "978-966-03-4421-6"` | COLLSCAN | 0 | 10 | EXPRESS_IXSCAN | `isbn_1` | 1 | 1 |
| `author = "Іван Франко"` | COLLSCAN | 0 | 10 | IXSCAN + FETCH | `author_1_publication_year_-1` | 2 | 2 |
| `title = "Кобзар"` | COLLSCAN | 0 | 10 | IXSCAN + FETCH | `title_1` | 1 | 1 |

----

Продуктивність запитів порівняно за допомогою explain("executionStats"). У колекції books створено три індекси: простий за title, складений за author і publication_year (за спаданням), та унікальний за isbn. Без індексів усі три запити виконувалися повним скануванням колекції (COLLSCAN), при цьому переглядалися всі 10 документів. Після створення індексів запит за isbn використовує індекс isbn_1 і переглядає 1 документ, запит за title використовує індекс title_1 і переглядає 1 документ. Запит за author використовує складений індекс author_1_publication_year_-1, оскільки author є його першим полем, і переглядає 2 документи, які відповідають умові. Через малий обсяг колекції час виконання в усіх випадках менший за 1 мс, тому ефект індексів оцінено за кількістю переглянутих документів. На великих колекціях різниця зростає пропорційно їхньому розміру.

---
## Рівень 2

### Крок 7. Агрегаційні запити

<img width="736" height="408" alt="image" src="https://github.com/user-attachments/assets/f9aefa2b-57bd-4dce-9676-55cded227194" />

<img width="849" height="454" alt="image" src="https://github.com/user-attachments/assets/bdd24ad6-d4d5-4043-a1a6-d48575b8ed0b" />

<img width="857" height="576" alt="image" src="https://github.com/user-attachments/assets/94cecb18-c18c-4074-846d-caf0e76dce51" />

<img width="751" height="411" alt="image" src="https://github.com/user-attachments/assets/981b98f9-999f-4cc2-a7b1-292a1856a603" />

<img width="920" height="599" alt="image" src="https://github.com/user-attachments/assets/94ff36ac-2c0b-4393-8485-fe80784cdf58" />

---

Виконано агрегаційні запити з використанням pipeline. Підрахунок кількості книг за жанрами виконано етапами $unwind, $group з оператором $sum та $sort. Середню кількість сторінок за авторами обчислено оператором $avg в етапі $group. Групування за століттями виконано через $project з обчислюваним полем ($ceil, $divide) і $group з накопиченням унікальних авторів оператором $addToSet. Рейтинг користувачів за кількістю взятих книг побудовано через $project з оператором $size, $sort і $limit. Складний pipeline з п'яти етапів ($match, $unwind, $group, $sort, $limit) демонструє послідовну обробку даних.

---
### Крок 8. Об'єднання колекцій з $lookup

<img width="1028" height="553" alt="image" src="https://github.com/user-attachments/assets/9ee1b793-10d2-4c80-91d8-e0040c1711cb" />

<img width="781" height="504" alt="image" src="https://github.com/user-attachments/assets/925ee41c-840a-4b3e-8faa-7af7a5461011" />

----

<img width="659" height="580" alt="image" src="https://github.com/user-attachments/assets/6a44f8f4-e561-4106-9f8f-fdaa739800db" />

<img width="216" height="140" alt="image" src="https://github.com/user-attachments/assets/482543d5-e62b-4d27-84ea-303252751a91" />

---

Для зв'язку колекцій у документи books додано поле author_id, що містить _id автора з колекції authors. Об'єднання даних виконано оператором $lookup (аналог JOIN у SQL): для кожної книги підтягуються відомості про автора, а у зворотному запиті для кожного автора обчислюється кількість його книг ($size). Автори без книг у колекції books у такому запиті залишаються з нульовим лічильником. Для часто використовуваного запиту створено представлення available_books на основі pipeline з етапами $match і $project; воно використовується як звичайна колекція, але доступне лише для читання і не зберігає даних окремо.

---
### Крок 9. Текстовий пошук

<img width="732" height="47" alt="image" src="https://github.com/user-attachments/assets/78a7ba3c-d03a-438f-98a4-cffcf83add14" />

----

<img width="798" height="315" alt="image" src="https://github.com/user-attachments/assets/545688ae-8f3d-4401-90a3-4364ef64298e" />

----

<img width="1191" height="406" alt="image" src="https://github.com/user-attachments/assets/148f977f-5532-4323-a50e-15def1c0ba96" />

----

<img width="657" height="335" alt="image" src="https://github.com/user-attachments/assets/c3e36991-212d-4061-b164-730ff2067dca" />

---

Для повнотекстового пошуку створено текстовий індекс за полями title та description з параметром default_language: "none", оскільки української мови серед мов текстових індексів MongoDB немає. Виконано пошук за кількома ключовими словами, пошук точної фрази, пошук з виключенням слова та сортування за оцінкою релевантності textScore. Індекс не враховує словоформ: слово «Карпатах» не знаходиться за запитом «Карпати». Для повноцінної підтримки української морфології можна використати MongoDB Atlas Search з аналізатором lucene.ukrainian. Також у колекції може існувати лише один текстовий індекс.


---
## Рівень 3

### Крок 10. Валідація схеми

<img width="1070" height="456" alt="image" src="https://github.com/user-attachments/assets/205a736c-8e67-4108-9c6d-ac8f0c248e7b" />

<img width="750" height="917" alt="image" src="https://github.com/user-attachments/assets/ac4d015a-d31a-4354-acdf-b9686d961747" />

----

<img width="1403" height="363" alt="image" src="https://github.com/user-attachments/assets/25f679b9-c192-479c-a6d1-f5ace17efc7b" />

Для колекції books реалізовано валідацію схеми документів за допомогою $jsonSchema, застосовану командою collMod з validationLevel: "strict". Обов'язковими є поля title, author, publication_year, available. Для рядків задано мінімальну та максимальну довжину, для publication_year — ціле число від 1000 до 2100, для pages — ціле число від 1 до 10000, для isbn — регулярний вираз формату 978-…, для available — булевий тип. Перевірка показала, що документи з роком видання 3000, текстовим значенням кількості сторінок, некоректним ISBN, без поля available або з порожньою назвою відхиляються з помилкою Document failed validation, а коректний документ вставляється успішно. Валідація працює також при оновленні: спроба встановити від'ємну кількість сторінок відхиляється. Додаткові поля (publisher, author_id, ratings) схема не забороняє, що зберігає гнучкість документної моделі.

---
### Крок 11. Резервне копіювання

<img width="883" height="169" alt="image" src="https://github.com/user-attachments/assets/d245ff0f-6d4b-4828-b12e-7522ff060ea7" />

<img width="824" height="60" alt="image" src="https://github.com/user-attachments/assets/c9fb57b0-f5bf-45fd-853d-aa9a822fe182" />

<img width="532" height="412" alt="image" src="https://github.com/user-attachments/assets/988a9e5e-b233-443a-a5e0-37eec87aa4ff" />

----

<img width="280" height="49" alt="image" src="https://github.com/user-attachments/assets/cfff0368-0341-43fe-b2af-c4b85fb59308" />

<img width="1920" height="387" alt="image" src="https://github.com/user-attachments/assets/d47517f9-c09c-4d30-9d35-c7e6ce1df0e0" />

<img width="891" height="47" alt="image" src="https://github.com/user-attachments/assets/1b6f18b3-00f8-49e3-bbab-c7c5265f568d" />

----

<img width="779" height="57" alt="image" src="https://github.com/user-attachments/assets/61caf439-113f-462e-9fc2-5c7e794ef1cd" />

<img width="1426" height="217" alt="image" src="https://github.com/user-attachments/assets/0936ccc4-2015-47a5-b86e-f27f21112862" />

Резервне копіювання виконано утилітами MongoDB Database Tools. Командою mongodump --db library створено повну резервну копію бази даних, а з параметром --collection books — копію окремої колекції. Відновлення виконано командою mongorestore --nsInclude="library.*" після видалення бази; кількість документів у колекціях після відновлення збіглася з початковою. Додатково виконано експорт колекції books у JSON-файл (mongoexport --jsonArray --pretty) та імпорт з нього (mongoimport).

---
### Крок 12. Порівняльний аналіз

```javascript
{
  _id: ObjectId('6b27da1184e1000c43b358f5'),
  title: 'Кобзар',
  author: 'Тарас Шевченко',
  publication_year: 1840,
  pages: 238,
  isbn: '978-966-03-4421-6',
  genres: [
    'поезія',
    'романтизм'
  ],
  available: false,
  description: 'Збірка віршів Тараса Шевченка',
  publisher: {
    name: 'Дніпро',
    city: 'Київ'
  },
  category: 'класика XIX століття',
  author_id: ObjectId('6b27da0d84e1000c43b358eb')
}
```


```javascript
{
  title: 'Лісова пісня',
  author: 'Леся Українка'
}
{
  title: 'Тіні забутих предків',
  author: 'Михайло Коцюбинський'
}
{
  title: 'Хіба ревуть воли, як ясла повні',
  author: 'Панас Мирний'
}
{
  title: 'Каменярі',
  author: 'Іван Франко'
}
{
  title: 'Конотопська відьма',
  author: "Григорій Квітка-Основ'яненко"
}
{
  title: 'Камінний хрест',
  author: 'Василь Стефаник'
}
{
  title: 'Intermezzo',
  author: 'Михайло Коцюбинський'
}
```

Документний підхід: уся інформація про книгу зберігається в одному документі. Жанри збережено масивом genres, видавця вкладеним документом publisher, а посилання на автора полем author_id. Запит на доступні книги не потребує з'єднань і повернув 7 книг. У реляційній базі ті самі дані довелося б розділити на таблиці authors, books, genres і book_genres, а для отримання книги з автором і жанрами використати JOIN чотирьох таблиць.

| Аспект | Реляційний підхід | Документний підхід |
|---|---|---|
| Нормалізація | Висока, дані розділено на таблиці | Денормалізація, вкладені документи й масиви |
| Запити | JOIN для пов'язаних даних | Прості запити, $lookup лише за потреби |
| Гнучкість схеми | Жорстка, зміни потребують міграцій | Гнучка, документи можуть відрізнятися |
| Масштабованість | Переважно вертикальна | Горизонтальна (шардинг) |
| Транзакції | Повна підтримка ACID | Підтримуються, але складніші |
| Читання | Залежить від кількості JOIN | Швидше при денормалізації |
| Запис | Швидше при нормалізації | Може бути повільніше через дублювання |

Висновок: реляційний підхід краще підходить, коли дані сильно пов'язані, важлива цілісність і структура стабільна. Документний підхід зручніший, коли об'єкти читаються цілком, а структура різниться між записами. У нашій базі ім'я автора продубльовано в кожній книзі, що спрощує читання, але зміна імені потребує оновлення всіх його книг.





