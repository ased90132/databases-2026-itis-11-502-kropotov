# HW9. Хранимые процедуры и функции

## 1. Хранимые процедуры

### Процедура 1. Изменение цены товара

```sql
CREATE OR REPLACE PROCEDURE set_product_price(
    p_product_id integer,
    p_new_price numeric
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_new_price < 0 THEN
        RAISE EXCEPTION 'Цена не может быть отрицательной';
    END IF;

    UPDATE product
    SET price = p_new_price
    WHERE product_id = p_product_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Товар с id % не найден', p_product_id;
    END IF;
END;
$$;

CALL set_product_price(1, 999.00);

SELECT 'После вызова процедуры' AS info,
       product_id, product_name, price
FROM product
WHERE product_id = 1;
```

![Результат запроса 1](screenshots/fn-proc-01.png)

### Процедура 2. Изменение остатка товара

```sql
CREATE OR REPLACE PROCEDURE adjust_product_stock(
    p_product_id integer,
    p_quantity_change integer
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE product
    SET stock_quantity = stock_quantity + p_quantity_change
    WHERE product_id = p_product_id
      AND stock_quantity + p_quantity_change >= 0;

    IF NOT FOUND THEN
        RAISE EXCEPTION
            'Товар не найден или остаток не может быть отрицательным';
    END IF;
END;
$$;

CALL adjust_product_stock(
    1,
    1
);

SELECT 'После вызова процедуры' AS info,
       product_id, product_name, price
FROM product
WHERE product_id = 1;
```

![Результат запроса 2](screenshots/fn-proc-02.png)

### Процедура 3. Изменение статуса платежей заказа

```sql
CREATE OR REPLACE PROCEDURE set_order_payment_status(
    p_order_id integer,
    p_new_status varchar
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE payment
    SET payment_status = p_new_status
    WHERE order_id = p_order_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Платежи для заказа % не найдены', p_order_id;
    END IF;
END;
$$;

CALL set_order_payment_status(
    1,
    'paid'
);

SELECT
    payment_id,
    payment_date,
    payment_amount,
    payment_method,
    payment_status,
    order_id
FROM payment
WHERE order_id = 1;
```

![Результат запроса 3](screenshots/fn-proc-03.png)

### Просмотр всех пользовательских процедур

```sql
SELECT
    n.nspname AS schema_name,
    p.proname AS procedure_name,
    pg_get_function_identity_arguments(p.oid) AS arguments
FROM pg_proc AS p
JOIN pg_namespace AS n
    ON n.oid = p.pronamespace
WHERE p.prokind = 'p'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY n.nspname, p.proname;
```

![Результат запроса 4](screenshots/fn-proc-04.png)

---

## 2. Функции

### Функция 1. Количество товаров в категории

```sql
CREATE OR REPLACE FUNCTION product_count_by_category(
    p_category_id integer
)
RETURNS bigint
LANGUAGE sql
AS $$
    SELECT COUNT(*)
    FROM product
    WHERE category_id = p_category_id;
$$;

SELECT product_count_by_category(
    (SELECT MIN(category_id) FROM category)
);
```

![Результат запроса 5](screenshots/fn-proc-05.png)

### Функция 2. Сумма товаров в заказе по текущим ценам

```sql
CREATE OR REPLACE FUNCTION calculate_order_items_total(
    p_order_id integer
)
RETURNS numeric
LANGUAGE sql
AS $$
    SELECT COALESCE(SUM(op.quantity * p.price), 0)
    FROM order_product AS op
    JOIN product AS p
        ON p.product_id = op.product_id
    WHERE op.order_id = p_order_id;
$$;

SELECT
    order_id,
    calculate_order_items_total(order_id) AS items_total
FROM orders
ORDER BY order_id;
```

![Результат запроса 6](screenshots/fn-proc-06.png)

### Функция 3. Количество заказов клиента

```sql
CREATE OR REPLACE FUNCTION order_count_by_client(
    p_client_id integer
)
RETURNS bigint
LANGUAGE sql
AS $$
    SELECT COUNT(*)
    FROM orders
    WHERE client_id = p_client_id;
$$;

SELECT
    client_id,
    first_name,
    surname,
    order_count_by_client(client_id) AS order_count
FROM client
ORDER BY client_id;
```

![Результат запроса 7](screenshots/fn-proc-07.png)

---

## 3. Функции с переменными

### Функция 4. Средняя цена товаров в категории

```sql
CREATE OR REPLACE FUNCTION average_price_by_category(
    p_category_id integer
)
RETURNS numeric
LANGUAGE plpgsql
AS $$
DECLARE
    v_average_price numeric;
BEGIN
    SELECT AVG(price)
    INTO v_average_price
    FROM product
    WHERE category_id = p_category_id;

    RETURN COALESCE(v_average_price, 0);
END;
$$;

SELECT
    category_id,
    category_name,
    average_price_by_category(category_id) AS average_price
FROM category
ORDER BY category_id;
```

![Результат запроса 8](screenshots/fn-proc-08.png)

### Функция 5. Общая сумма заказов клиента

```sql
CREATE OR REPLACE FUNCTION total_spent_by_client(
    p_client_id integer
)
RETURNS numeric
LANGUAGE plpgsql
AS $$
DECLARE
    v_total_spent numeric;
BEGIN
    SELECT SUM(order_total)
    INTO v_total_spent
    FROM orders
    WHERE client_id = p_client_id;

    RETURN COALESCE(v_total_spent, 0);
END;
$$;

SELECT
    client_id,
    first_name,
    surname,
    total_spent_by_client(client_id) AS total_spent
FROM client
ORDER BY client_id;
```

![Результат запроса 9](screenshots/fn-proc-09.png)

### Функция 6. Стоимость остатков товаров

```sql
CREATE OR REPLACE FUNCTION product_stock_value(
    p_product_id integer
)
RETURNS numeric
LANGUAGE plpgsql
AS $$
DECLARE
    v_stock_value numeric;
BEGIN
    SELECT price * stock_quantity
    INTO v_stock_value
    FROM product
    WHERE product_id = p_product_id;

    RETURN COALESCE(v_stock_value, 0);
END;
$$;

SELECT
    product_id,
    product_name,
    product_stock_value(product_id) AS stock_value
FROM product
ORDER BY product_id;
```

![Результат запроса 10](screenshots/fn-proc-10.png)

### Просмотр всех пользовательских функций

```sql
SELECT
    n.nspname AS schema_name,
    p.proname AS function_name,
    pg_get_function_identity_arguments(p.oid) AS arguments,
    pg_get_function_result(p.oid) AS return_type
FROM pg_proc AS p
JOIN pg_namespace AS n
    ON n.oid = p.pronamespace
WHERE p.prokind = 'f'
  AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY n.nspname, p.proname;
```

![Результат запроса 11](screenshots/fn-proc-11.png)

---

## 4. Анонимный блок DO

### Вычисление стоимости всех товаров на складе

```sql
DO $$
DECLARE
    v_total_value numeric;
BEGIN
    SELECT COALESCE(SUM(price * stock_quantity), 0)
    INTO v_total_value
    FROM product;

    RAISE NOTICE 'Общая стоимость остатков товаров: %', v_total_value;
END;
$$;
```

![Результат запроса 12](screenshots/fn-proc-12.png)

---

## 5. Условный оператор IF

### Функция, определяющая наличие товара на складе

```sql
CREATE OR REPLACE FUNCTION product_stock_status(
    p_product_id integer
)
RETURNS text
LANGUAGE plpgsql
AS $$
DECLARE
    v_stock_quantity integer;
BEGIN
    SELECT stock_quantity
    INTO v_stock_quantity
    FROM product
    WHERE product_id = p_product_id;

    IF NOT FOUND THEN
        RETURN 'Товар не найден';
    ELSIF v_stock_quantity = 0 THEN
        RETURN 'Нет в наличии';
    ELSE
        RETURN 'Есть в наличии';
    END IF;
END;
$$;

SELECT
    product_id,
    product_name,
    product_stock_status(product_id) AS stock_status
FROM product
ORDER BY product_id;
```

![Результат запроса 13](screenshots/fn-proc-13.png)

---

## 6. Оператор CASE

### Функция, определяющая ценовую категорию товара

```sql
CREATE OR REPLACE FUNCTION product_price_group(
    p_price numeric
)
RETURNS text
LANGUAGE plpgsql
AS $$
BEGIN
    CASE
        WHEN p_price < 1000 THEN
            RETURN 'Бюджетный';
        WHEN p_price < 10000 THEN
            RETURN 'Средний';
        ELSE
            RETURN 'Премиум';
    END CASE;
END;
$$;

SELECT
    product_id,
    product_name,
    price,
    product_price_group(price) AS price_group
FROM product
ORDER BY price;
```

![Результат запроса 14](screenshots/fn-proc-14.png)

---

## 7. Цикл WHILE

### Вывод последовательности чисел от 1 до 5

```sql
DO $$
DECLARE
    v_counter integer := 1;
BEGIN
    WHILE v_counter <= 5 LOOP
        RAISE NOTICE 'Итерация %', v_counter;
        v_counter := v_counter + 1;
    END LOOP;
END;
$$;
```

![Результат запроса 15](screenshots/fn-proc-15.png)

---

## 8. Обработка исключения EXCEPTION

### Обработка деления на ноль

```sql
DO $$
DECLARE
    v_result numeric;
BEGIN
    BEGIN
        v_result := 10 / 0;
    EXCEPTION
        WHEN division_by_zero THEN
            RAISE NOTICE 'Обнаружено деление на ноль';
            v_result := NULL;
    END;

    RAISE NOTICE 'Результат вычисления: %', v_result;
END;
$$;
```

![Результат запроса 16](screenshots/fn-proc-16.png)

---

## 9. Оператор RAISE

### Вывод сообщения с количеством товаров

```sql
DO $$
DECLARE
    v_product_count bigint;
BEGIN
    SELECT COUNT(*)
    INTO v_product_count
    FROM product;

    RAISE NOTICE 'В каталоге товаров: %', v_product_count;
    RAISE WARNING 'Проверьте актуальность остатков на складе';
END;
$$;
```

![Результат запроса 17](screenshots/fn-proc-17.png)
