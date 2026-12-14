# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

**Здобувач освіти:** 
**Група:** ІПЗ-31
**Обраний рівень складності:** 2

**Мета роботи:** набути практичних навичок з'єднання таблиць, агрегації, групування, написання підзапитів та використання віконних функцій у PostgreSQL (Supabase).

## Виконання завдань

## Рівень 1

### 1. З'єднання таблиць

#### 1.1. INNER JOIN: товари з категоріями та постачальниками

```sql
SELECT p.product_name, c.category_name, s.company_name, p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```

Результат: отримано 25 записів. Для кожного товару виведено категорію, постачальника та ціну.

<img width="575" height="555" alt="image" src="https://github.com/user-attachments/assets/4233b509-0041-49c5-94f9-79ae40ed3694" />


**Складність:** O(n log n) через сортування; з'єднання хешуванням виконується за лінійний час.
**Оптимізація:** індекси на `products(category_id)` та `products(supplier_id)`.

#### 1.2. LEFT JOIN: усі клієнти та кількість їхніх замовлень

```sql
SELECT c.contact_name, c.customer_type, r.region_name,
       COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.customer_type, r.region_name
ORDER BY order_count DESC;
```

Результат: отримано __ клієнтів. Клієнти без замовлень також потрапляють у результат зі значенням 0.

_(скріншот)_

**Складність:** O(C + O) для з'єднання та O(C log C) для сортування, де C — клієнти, O — замовлення.
**Оптимізація:** індекс на `orders(customer_id)`.

#### 1.3. Множинне з'єднання: деталі замовлень

```sql
SELECT o.order_id, o.order_date, o.order_status,
       c.contact_name, p.product_name, cat.category_name,
       oi.quantity, oi.unit_price, oi.discount
FROM orders o
JOIN customers c    ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p     ON oi.product_id = p.product_id
JOIN categories cat ON p.category_id = cat.category_id
ORDER BY o.order_date, o.order_id;
```

Результат: отримано __ позицій замовлень (з'єднано 5 таблиць).

_(скріншот)_

**Складність:** O(n log n), де n — кількість позицій замовлень.
**Оптимізація:** індекси на `order_items(order_id)`, `order_items(product_id)`; фільтр за датою, якщо потрібен лише певний період.

### 2. Агрегатні функції

#### 2.1. Статистика товарів за категоріями

```sql
SELECT c.category_name,
       COUNT(p.product_id) AS product_count,
       AVG(p.unit_price) AS avg_price,
       MIN(p.unit_price) AS min_price,
       MAX(p.unit_price) AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```

Результат: отримано __ категорій із кількістю товарів, середньою, мінімальною та максимальною ціною.

_(скріншот)_

**Складність:** O(P + K) для агрегації, де P — товари, K — категорії.
**Оптимізація:** індекс на `products(category_id, unit_price)`.

#### 2.2. Продажі за регіонами

```sql
SELECT r.region_name,
       SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_sales
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN customers cu   ON o.customer_id = cu.customer_id
JOIN regions r      ON cu.region_id = r.region_id
WHERE o.order_status = 'delivered'
GROUP BY r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 1000
ORDER BY total_sales DESC;
```

Результат: отримано __ регіонів із сумою доставлених замовлень понад 1000 грн.

_(скріншот)_

**Складність:** O(n) для з'єднання та агрегації, де n — позиції замовлень.
**Оптимізація:** індекси на `orders(order_status)`, `order_items(order_id)`.

#### 2.3. Постачальники з більш ніж двома товарами

```sql
SELECT s.company_name, COUNT(p.product_id) AS products_count
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2;
```

Результат: отримано __ постачальників.

_(скріншот)_

**Складність:** O(P + S), де S — постачальники.
**Оптимізація:** індекс на `products(supplier_id)`.

### 3. Базові підзапити

#### 3.1. Товари, дорожчі за середню ціну у своїй категорії

```sql
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;
```

Результат: отримано __ товарів.

_(скріншот)_

**Складність:** до O(P²) без індексу, оскільки підзапит виконується для кожного товару.
**Оптимізація:** віконна функція `AVG() OVER (PARTITION BY category_id)` або CTE з попередньо обчисленими середніми.

#### 3.2. Клієнти із замовленнями у 2024 році (IN та EXISTS)

```sql
SELECT contact_name
FROM customers
WHERE customer_id IN (
    SELECT customer_id FROM orders
    WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'
);

SELECT cu.contact_name
FROM customers cu
WHERE EXISTS (
    SELECT 1 FROM orders o
    WHERE o.customer_id = cu.customer_id
      AND o.order_date >= '2024-01-01' AND o.order_date < '2025-01-01'
);
```

Результат: обидва запити повертають однаковий список із __ клієнтів.

_(скріншот)_

**Складність:** зазвичай O(C + O), оскільки PostgreSQL виконує обидва варіанти як semi-join.
**Оптимізація:** індекс на `orders(customer_id, order_date)`.

#### 3.3. Загальна кількість продажів кожного товару (підзапит у SELECT)

```sql
SELECT p.product_name,
       (SELECT COALESCE(SUM(oi.quantity), 0)
        FROM order_items oi
        WHERE oi.product_id = p.product_id) AS total_sold
FROM products p
ORDER BY total_sold DESC;
```

Результат: отримано __ товарів; для товарів без продажів виведено 0.

_(скріншот)_

**Складність:** до O(P × I) без індексу, де I — позиції замовлень.
**Оптимізація:** індекс на `order_items(product_id)` або `LEFT JOIN` з `GROUP BY`.

## Рівень 2

### 4. Складні з'єднання

#### 4.1. RIGHT JOIN: наявність товарів у категоріях

```sql
SELECT c.category_name,
       COUNT(p.product_id) AS products_count,
       COALESCE(AVG(p.unit_price), 0) AS avg_price
FROM products p
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY products_count DESC;
```

Результат: отримано __ категорій, включно з категоріями без товарів (якщо такі є).

_(скріншот)_

**Складність:** O(P + K).
**Оптимізація:** індекс на `products(category_id)`.

#### 4.2. FULL OUTER JOIN: усі категорії та всі товари

```sql
SELECT c.category_name, p.product_name
FROM categories c
FULL OUTER JOIN products p ON c.category_id = p.category_id
ORDER BY c.category_name, p.product_name;
```

Результат: отримано __ записів. Записи без пари з будь-якої сторони містять NULL.

_(скріншот)_

**Складність:** O(n log n) через сортування.
**Оптимізація:** вибирати лише потрібні стовпці; на великих даних обмежувати результат.

#### 4.3. Self-join: співробітники та їхні керівники

```sql
SELECT e1.first_name || ' ' || e1.last_name AS employee,
       e1.title AS employee_title,
       e2.first_name || ' ' || e2.last_name AS manager,
       e2.title AS manager_title
FROM employees e1
LEFT JOIN employees e2 ON e1.reports_to = e2.employee_id
ORDER BY e2.last_name, e1.last_name;
```

Результат: отримано __ співробітників. Для співробітників без керівника поля керівника порожні.

_(скріншот)_

**Складність:** O(E log E), де E — співробітники.
**Оптимізація:** індекс на `employees(reports_to)` корисний для великих таблиць.

#### 4.4. Умовне з'єднання: доставлені замовлення клієнтів

```sql
SELECT cu.contact_name, COUNT(o.order_id) AS delivered_orders
FROM customers cu
LEFT JOIN orders o
       ON o.customer_id = cu.customer_id
      AND o.order_status = 'delivered'
GROUP BY cu.customer_id, cu.contact_name
ORDER BY delivered_orders DESC;
```

Результат: отримано __ клієнтів. Умова в `ON` зберігає клієнтів без доставлених замовлень.

_(скріншот)_

**Складність:** O(C + O) та сортування O(C log C).
**Оптимізація:** індекс на `orders(customer_id, order_status)`.

### 5. Віконні функції

#### 5.1. Ранжування товарів за ціною в категорії

```sql
SELECT p.product_name, c.category_name, p.unit_price,
       RANK()       OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_rank,
       DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_dense_rank,
       ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC, p.product_name) AS row_num
FROM products p
JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC, p.product_name;
```

Результат: отримано __ товарів із трьома видами рангів. `RANK` пропускає номери після однакових значень, `DENSE_RANK` не пропускає, `ROW_NUMBER` завжди унікальний.

_(скріншот)_

**Складність:** O(P log P) через сортування у вікнах.
**Оптимізація:** індекс на `products(category_id, unit_price DESC)`.

#### 5.2. LAG та LEAD: порівняння замовлень клієнта

```sql
WITH order_totals AS (
    SELECT o.order_id, o.customer_id, o.order_date,
           SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS order_total
    FROM orders o
    JOIN order_items oi ON o.order_id = oi.order_id
    GROUP BY o.order_id, o.customer_id, o.order_date
)
SELECT customer_id, order_id, order_date, order_total,
       LAG(order_total)  OVER w AS prev_total,
       LEAD(order_total) OVER w AS next_total,
       order_total - LAG(order_total) OVER w AS diff_from_prev
FROM order_totals
WINDOW w AS (PARTITION BY customer_id ORDER BY order_date, order_id)
ORDER BY customer_id, order_date;
```

Результат: отримано __ замовлень. Для першого замовлення клієнта `prev_total` дорівнює NULL, для останнього `next_total` дорівнює NULL.

_(скріншот)_

**Складність:** O(n) для агрегації та O(O log O) для сортування у вікні.
**Оптимізація:** індекси на `order_items(order_id)` та `orders(customer_id, order_date)`.

## Аналіз продуктивності

Для аналізу використано `EXPLAIN (ANALYZE, BUFFERS)`, наприклад:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT p.product_name,
       (SELECT COALESCE(SUM(oi.quantity), 0)
        FROM order_items oi
        WHERE oi.product_id = p.product_id) AS total_sold
FROM products p;
```

Створені індекси:

```sql
CREATE INDEX IF NOT EXISTS idx_orders_customer_date ON orders(customer_id, order_date);
CREATE INDEX IF NOT EXISTS idx_order_items_order ON order_items(order_id);
CREATE INDEX IF NOT EXISTS idx_order_items_product ON order_items(product_id);
CREATE INDEX IF NOT EXISTS idx_products_category ON products(category_id);
```

| Запит | Час до індексів, мс | Час після індексів, мс |
|---|---|---|
| 3.1. Корельований підзапит | | |
| 3.3. Підзапит у SELECT | | |
| 5.2. LAG / LEAD | | |

_(скріншоти планів виконання)_

На малих таблицях PostgreSQL може й надалі обирати `Seq Scan`, оскільки повне читання дешевше за використання індексу.

## Висновки

**Самооцінка:** 4

**Обґрунтування:** виконано завдання рівнів 1 та 2. Опрацьовано INNER, LEFT, RIGHT, FULL OUTER JOIN та self-join, агрегатні функції з GROUP BY і HAVING, підзапити з IN та EXISTS, віконні функції ранжування та зміщення.
