# Лабораторна робота 03 Модифікація даних та транзакції

## Загальна інформація

**Здобувач освіти:** Терещук Дмитро Олександрович
**Група:** ІПЗ-31
**Обраний рівень складності:** 3

**Мета роботи:** Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності та каскадними операціями при зміні взаємопов'язаних записів.

## Виконання завдань

<img width="332" height="40" alt="image" src="https://github.com/user-attachments/assets/2aecd7a0-fd47-4ac0-8d68-fe17c87524e2" />


## Рівень 1

### Крок 1. Створення структури бази даних
<img width="700" height="846" alt="image" src="https://github.com/user-attachments/assets/06bf173d-acf1-4fe8-81f3-a83ffb0f3394" />

Створено таблиці authors, books, readers, lendings з обмеженнями цілісності.

### Крок 2. Додавання тестових даних
<img width="684" height="485" alt="image" src="https://github.com/user-attachments/assets/dc1fd3c9-4c71-4be4-bbc7-b2eb426e7b45" />

Додано тестових авторів, книги та читачів.

### Крок 3. Безпечне оновлення записів
<img width="358" height="346" alt="image" src="https://github.com/user-attachments/assets/0fe2c6c5-9d70-43db-9b30-697a381c97bb" />

Оновлено кількість примірників з умовою WHERE та перевірено результат.

### Крок 4. Операції з транзакціями
<img width="399" height="360" alt="image" src="https://github.com/user-attachments/assets/de7cca0f-1f2d-4a2a-ad04-973a3522f0c3" />

Видачу книги та зміну кількості примірників виконано однією транзакцією.

### Крок 5. Демонстрація ROLLBACK
<img width="675" height="322" alt="image" src="https://github.com/user-attachments/assets/946acd5c-216c-441b-8b59-b5b45dc9f6f0" />

Видалення автора з книгами заборонене зовнішнім ключем, транзакцію відкочено.

### Крок 6. Безпечне видалення
<img width="514" height="256" alt="image" src="https://github.com/user-attachments/assets/c11bb529-601a-416d-9dc0-c97565a56b05" />

Видалено неактивного читача без неповернених книг.


## Рівень 2

### Крок 1. Додавання нових таблиць
<img width="735" height="458" alt="image" src="https://github.com/user-attachments/assets/c8ebab07-5743-4a03-a3ab-9e61227debd5" />

Додано таблиці reservations та audit_log.

### Крок 2. Складні транзакції
<img width="574" height="605" alt="image" src="https://github.com/user-attachments/assets/55bfd828-90f1-4e14-bb2c-00b645c85dc6" />

Повернення книги з оновленням пов'язаних таблиць виконано транзакцією.

### Крок 3. Використання SAVEPOINT
<img width="696" height="492" alt="image" src="https://github.com/user-attachments/assets/d5276f2d-afee-4887-bd35-96c86512d025" />

SAVEPOINT дозволив відкотити лише частину транзакції.

### Крок 4. Каскадні операції
<img width="693" height="503" alt="image" src="https://github.com/user-attachments/assets/bf7ea14e-83d5-4d75-b847-c1862d89560e" />

Разом із книгою автоматично видалилися її бронювання (ON DELETE CASCADE).

### Крок 5. Тригери для аудиту
<img width="690" height="679" alt="image" src="https://github.com/user-attachments/assets/d0ff378e-be4a-466a-bf60-003281ba6e73" />

Тригер записує зміни таблиці books в audit_log.

### Крок 6. Блокування записів
<img width="542" height="391" alt="image" src="https://github.com/user-attachments/assets/960c27b7-d390-4acc-ae3d-5802d9e7c366" />

FOR UPDATE блокує рядок до завершення транзакції.


## Рівень 3

### Крок 1. Система версіонування
<img width="531" height="865" alt="image" src="https://github.com/user-attachments/assets/a065ff0a-5106-443e-896e-c4dbb63598d4" />

Тригер зберігає версії записів книг.

### Крок 2. Відкладені операції
<img width="564" height="885" alt="image" src="https://github.com/user-attachments/assets/a3378aa0-c4a8-4665-bc98-9254c4c56058" />

Створено таблицю відкладених операцій та функцію їх виконання.

<img width="678" height="81" alt="image" src="https://github.com/user-attachments/assets/2877c26f-a55f-4025-a275-c2645d787f3d" />

Після виклику execute_scheduled_operations() обидві операції, час яких настав, отримали статус Executed.

### Крок 3. Складна бізнес-логіка
<img width="606" height="840" alt="image" src="https://github.com/user-attachments/assets/b42c3d42-dd80-43e1-abf3-b3251faab91b" />

Функція extend_lending перевіряє читача перед продовженням терміну.

### Крок 4. Система прав доступу
<img width="519" height="623" alt="image" src="https://github.com/user-attachments/assets/5a46ef78-5db8-495c-abc6-e655a57da58c" />

Ролі обмежують права на читання та зміну даних.

### Крок 5. Автоматичне відновлення
<img width="489" height="886" alt="image" src="https://github.com/user-attachments/assets/12a6e0f3-d7b2-4002-bba3-1b9fa35bf44a" />

Створено контрольну точку зі знімком даних; функція відновлення є спрощеною.

### Крок 6. Інтерфейс перегляду історії
<img width="718" height="780" alt="image" src="https://github.com/user-attachments/assets/510cedf4-60ad-48ab-9233-2b98efd6c9f3" />

Представлення та функція показують історію змін.

## Висновки

**Самооцінка:** 3

**Обґрунтування:** виконано завдання рівнів 1–3. Транзакції дають змогу зберегти всі зміни разом (COMMIT) або скасувати їх (ROLLBACK, SAVEPOINT). Обмеження CHECK, UNIQUE та FOREIGN KEY не допускають некоректних даних. Також реалізовано тригери, блокування, версіонування, ролі та контрольні точки.
