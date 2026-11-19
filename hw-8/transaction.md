### HW8. Транзакции

## 1. COMMIT: создание заказа и позиции

```sql
BEGIN;

INSERT INTO order_product (order_id, product_id, quantity)
VALUES (
    2,
    (SELECT MIN(product_id) FROM product),
    1
);

COMMIT;

SELECT *
FROM orders
WHERE order_id = 2;
```

![Результат запроса 1](screenshots/tx-01.png)

## 2. COMMIT: добавление платежа

```sql
BEGIN;

INSERT INTO payment (
    payment_date,
    payment_amount,
    payment_method,
    payment_status,
    order_id
)
VALUES (
    CURRENT_DATE,
    2000.00,
    'card',
    'paid',
    2
);

UPDATE orders
SET status = 'completed'
WHERE order_id = 2;

COMMIT;

SELECT o.order_id, o.status, p.payment_amount, p.payment_status
FROM orders AS o
LEFT JOIN payment AS p ON p.order_id = o.order_id
WHERE o.order_id = 2;
```

![Результат запроса 2](screenshots/tx-02.png)

## 3. ROLLBACK: отмена создания заказа

```sql
BEGIN;

INSERT INTO orders (client_id, order_date, status, order_total)
VALUES (
    (SELECT MIN(client_id) FROM client),
    CURRENT_DATE,
    'pending',
    777.00
);

ROLLBACK;

SELECT *
FROM orders
WHERE order_total = 777.00;
```

Ожидаемый результат: новая запись отсутствует.

![Результат запроса 3](screenshots/tx-03.png)

## 4. ROLLBACK: отмена нескольких изменений

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity - 1
WHERE product_id = (SELECT MIN(product_id) FROM product);

UPDATE orders
SET status = 'cancelled'
WHERE order_id = 2;

ROLLBACK;

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

SELECT order_id, status
FROM orders
WHERE order_id = 2;
```

![Результат запроса 4](screenshots/tx-04.png)

## 5. ROLLBACK после ошибки

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity - 1
WHERE product_id = (SELECT MIN(product_id) FROM product);

SELECT 1 / 0;

ROLLBACK;

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);
```

Ожидаемый результат: изменение остатка отменено.

![Результат запроса 5](screenshots/tx-05.png)

## 6. ROLLBACK после нарушения ограничения

```sql
BEGIN;

INSERT INTO product (
    product_id,
    product_name,
    price,
    stock_quantity,
    category_id,
    brand
)
VALUES (
    (SELECT MIN(product_id) FROM product),
    'Duplicate transaction product',
    100.00,
    5,
    (SELECT MIN(category_id) FROM category),
    'TransactionBrand'
);

ROLLBACK;

SELECT * FROM product;
```

![Результат запроса 6](screenshots/tx-06.png)

---

## 7. READ UNCOMMITTED

Окно T1:

```sql
BEGIN ISOLATION LEVEL READ UNCOMMITTED;

UPDATE product
SET stock_quantity = stock_quantity + 100
WHERE product_id = (SELECT MIN(product_id) FROM product);

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);
```

Окно T2:

```sql
BEGIN ISOLATION LEVEL READ UNCOMMITTED;

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

ROLLBACK;
```

Окно T1:

```sql
ROLLBACK;
```

`READ UNCOMMITTED` фактически работает как `READ COMMITTED`, поэтому незакоммиченные данные T1 в T2 не видны.

![T1 — незакоммиченное изменение](screenshots/tx-07-t1.png)

![T2 — READ UNCOMMITTED не показывает грязные данные](screenshots/tx-07-t2.png)

## 8. READ COMMITTED: отсутствие грязного чтения

Окно T1:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE product
SET stock_quantity = stock_quantity + 400
WHERE product_id = (SELECT MIN(product_id) FROM product);
```

Окно T2:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);
```

Окно T1:

```sql
COMMIT;
```

Окно T2:

```sql
SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

COMMIT;
```

![T1 — READ COMMITTED до фиксации](screenshots/tx-08-t2-v1.png)

![T2 — READ COMMITTED после фиксации](screenshots/tx-08-t2-v2.png)

## 9. READ COMMITTED: неповторяющееся чтение

Окно T1:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);
```

Окно T2:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE product
SET stock_quantity = stock_quantity + 300
WHERE product_id = (SELECT MIN(product_id) FROM product);

COMMIT;
```

Окно T1:

```sql
SELECT stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

COMMIT;
```

Второе чтение T1 видит новое значение.

![T1 — первое и повторное чтение](screenshots/tx-09-t1-v1.png)

![T2 — изменение и COMMIT](screenshots/tx-09-t1-v1.png)

## 10. READ COMMITTED: удаление строки

Окно T1:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT order_id, status
FROM orders
WHERE order_id = :order_id;
```

Окно T2:

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

DELETE FROM orders
WHERE order_id = :order_id;

ROLLBACK;
```

Окно T1:

```sql
SELECT order_id, status
FROM orders
WHERE order_id = :order_id;

COMMIT;
```

![T1 — чтение до и после удаления](screenshots/tx-10-t1-v1.png)

![T2 — удаление и ROLLBACK](screenshots/tx-10-t1-v2.png)

## 11. REPEATABLE READ

Окно T1:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);
```

Окно T2:

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity + 400
WHERE product_id = (SELECT MIN(product_id) FROM product);

COMMIT;
```

Окно T1:

```sql
SELECT stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

COMMIT;
```

T1 продолжает видеть снимок данных, созданный в начале транзакции.

![T1 — снимок REPEATABLE READ](screenshots/tx-11-t1-v1.png)

![T2 — изменение данных](screenshots/tx-11-t1-v2.png)

## 12. REPEATABLE READ: вставка строки

Окно T1:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT COUNT(*) AS product_count
FROM product
WHERE brand = 'TransactionBrand';
```

Окно T2:

```sql
BEGIN;

INSERT INTO product (
    product_name,
    price,
    stock_quantity,
    category_id,
    brand
)
VALUES (
    'Transaction Phantom',
    1200.00,
    5,
    (SELECT MIN(category_id) FROM category),
    'TransactionBrand'
);

COMMIT;
```

Окно T1:

```sql
SELECT COUNT(*) AS product_count
FROM product
WHERE brand = 'TransactionBrand';

COMMIT;
```

![T1 — повторное чтение снимка](screenshots/tx-12-t1-v1.png)

![T2 — вставка новой строки](screenshots/tx-12-t1-v2.png)

## 13. SERIALIZABLE: конфликт транзакций

Окно T1:

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*)
FROM product
WHERE category_id = (SELECT MIN(category_id) FROM category);

INSERT INTO product (
    product_name,
    price,
    stock_quantity,
    category_id,
    brand
)
VALUES (
    'Serializable Test 1',
    1000.00,
    5,
    (SELECT MIN(category_id) FROM category),
    'SerializableBrand'
);
```

Окно T2:

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*)
FROM product
WHERE category_id = (SELECT MIN(category_id) FROM category);

INSERT INTO product (
    product_name,
    price,
    stock_quantity,
    category_id,
    brand
)
VALUES (
    'Serializable Test 2',
    1000.00,
    5,
    (SELECT MIN(category_id) FROM category),
    'SerializableBrand'
);
```

Завершил обе транзакции командой `COMMIT`. Вторая получила ошибку сериализации.

![T2 — Ошибка](screenshots/tx-13.png)

## 14. SERIALIZABLE: повтор транзакции

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*) AS order_count,
       COALESCE(SUM(order_total), 0) AS total_sum
FROM orders
WHERE client_id = (SELECT MIN(client_id) FROM client);

COMMIT;
```

![Результат запроса 14](screenshots/tx-14.png)

---

## 15. SAVEPOINT: откат к первой точке

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity - 1
WHERE product_id = (SELECT MIN(product_id) FROM product);

SAVEPOINT first_point;

UPDATE product
SET stock_quantity = stock_quantity - 100
WHERE product_id = (SELECT MIN(product_id) FROM product);

ROLLBACK TO SAVEPOINT first_point;

COMMIT;
```

![Результат запроса 15](screenshots/tx-15.png)

## 16. SAVEPOINT: две точки сохранения

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity - 1
WHERE product_id = (SELECT MIN(product_id) FROM product);

SAVEPOINT first_point;

UPDATE product
SET stock_quantity = stock_quantity - 10
WHERE product_id = (SELECT MIN(product_id) FROM product);

SAVEPOINT second_point;

UPDATE product
SET stock_quantity = stock_quantity - 100
WHERE product_id = (SELECT MIN(product_id) FROM product);

ROLLBACK TO SAVEPOINT second_point;

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

ROLLBACK TO SAVEPOINT first_point;

SELECT product_id, stock_quantity
FROM product
WHERE product_id = (SELECT MIN(product_id) FROM product);

COMMIT;
```

![Результат запроса 16](screenshots/tx-16.png)
