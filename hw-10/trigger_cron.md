# HW10. Триггеры и запланированные задачи

## Подготовка объектов аудита

```sql
CREATE TABLE IF NOT EXISTS trigger_audit_log (
    audit_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name text NOT NULL,
    operation text NOT NULL,
    trigger_level text NOT NULL,
    old_data jsonb,
    new_data jsonb,
    created_at timestamptz NOT NULL DEFAULT now()
);

SELECT to_regclass('public.trigger_audit_log') AS audit_table;
```

![Результат запроса 1](screenshots/trigger-cron-01.png)

---

## 1. Триггеры с NEW — 2 примера

### Пример 1. Нормализация бренда перед добавлением товара

```sql
CREATE OR REPLACE FUNCTION fn_product_normalize_brand()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.brand := NULLIF(BTRIM(NEW.brand), '');
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER product_normalize_brand_before_insert
BEFORE INSERT ON product
FOR EACH ROW
EXECUTE FUNCTION fn_product_normalize_brand();
```

Проверка: пробелы в `brand` должны преобразоваться в `NULL`. Транзакция отменяется после просмотра результата.

```sql
BEGIN;

INSERT INTO product (
    product_name, price, stock_quantity, category_id, brand
)
SELECT
    'HW10 NEW brand test', 100.00, 1, MIN(category_id), '   '
FROM category
RETURNING product_id, product_name, brand;

SELECT product_id, product_name, brand
FROM product
WHERE product_name = 'HW10 NEW brand test';

ROLLBACK;
```

![Результат запроса 2](screenshots/trigger-cron-02.png)

### Пример 2. Проверка остатка перед обновлением товара

```sql
CREATE OR REPLACE FUNCTION fn_product_check_stock()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.stock_quantity < 0 THEN
        RAISE EXCEPTION 'Остаток товара не может быть отрицательным';
    END IF;

    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER product_check_stock_before_update
BEFORE UPDATE OF stock_quantity ON product
FOR EACH ROW
EXECUTE FUNCTION fn_product_check_stock();
```

Проверка: допустимое изменение остатка проходит; `RETURNING` показывает новое значение.

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity + 1
WHERE product_id = (SELECT MIN(product_id) FROM product)
RETURNING product_id, product_name, stock_quantity;

ROLLBACK;
```

![Результат запроса 3](screenshots/trigger-cron-03.png)

---

## 2. Триггеры с OLD — 2 примера

### Пример 1. Аудит изменения цены товара

```sql
CREATE OR REPLACE FUNCTION fn_audit_product_price_update()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF OLD.price IS DISTINCT FROM NEW.price THEN
        INSERT INTO trigger_audit_log (
            table_name, operation, trigger_level, old_data, new_data
        )
        VALUES (
            'product',
            'UPDATE',
            TG_LEVEL,
            jsonb_build_object(
                'product_id', OLD.product_id,
                'price', OLD.price
            ),
            jsonb_build_object(
                'product_id', NEW.product_id,
                'price', NEW.price
            )
        );
    END IF;

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER product_audit_price_after_update
AFTER UPDATE OF price ON product
FOR EACH ROW
EXECUTE FUNCTION fn_audit_product_price_update();
```

Проверка: изменение цены добавляет в журнал старое и новое значения.

```sql
BEGIN;

UPDATE product
SET price = price + 1
WHERE product_id = (SELECT MIN(product_id) FROM product);

SELECT audit_id, table_name, operation, old_data, new_data, created_at
FROM trigger_audit_log
WHERE table_name = 'product'
  AND operation = 'UPDATE'
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 4](screenshots/trigger-cron-04.png)

### Пример 2. Аудит удаления товара

```sql
CREATE OR REPLACE FUNCTION fn_audit_product_delete()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_audit_log (
        table_name, operation, trigger_level, old_data
    )
    VALUES (
        'product',
        'DELETE',
        TG_LEVEL,
        to_jsonb(OLD)
    );

    RETURN OLD;
END;
$$;

CREATE OR REPLACE TRIGGER product_audit_after_delete
AFTER DELETE ON product
FOR EACH ROW
EXECUTE FUNCTION fn_audit_product_delete();
```

Проверка: тестовый товар удаляется, а его OLD-строка появляется в журнале. Изменения отменяются после проверки.

```sql
BEGIN;

INSERT INTO product (
    product_name, price, stock_quantity, category_id, brand
)
SELECT
    'HW10 OLD delete test', 100.00, 1, MIN(category_id), 'HW10'
FROM category;

DELETE FROM product
WHERE product_name = 'HW10 OLD delete test';

SELECT audit_id, table_name, operation, old_data, created_at
FROM trigger_audit_log
WHERE table_name = 'product'
  AND operation = 'DELETE'
  AND old_data ->> 'product_name' = 'HW10 OLD delete test'
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 5](screenshots/trigger-cron-05.png)

---

## 3. BEFORE-триггеры — 2 примера

### Пример 1. Запрет отрицательной цены

```sql
CREATE OR REPLACE FUNCTION fn_product_validate_price()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.price < 0 THEN
        RAISE EXCEPTION 'Цена товара не может быть отрицательной';
    END IF;

    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER product_validate_price_before_write
BEFORE INSERT OR UPDATE OF price ON product
FOR EACH ROW
EXECUTE FUNCTION fn_product_validate_price();
```

Проверка: отрицательная цена отклоняется триггером.

```sql
DO $$
BEGIN
    INSERT INTO product (
        product_name, price, stock_quantity, category_id, brand
    )
    SELECT
        'HW10 invalid price test', -1.00, 1, MIN(category_id), 'HW10'
    FROM category;
EXCEPTION
    WHEN raise_exception THEN
        RAISE NOTICE 'Проверка пройдена: отрицательная цена запрещена';
END;
$$;

SELECT product_id, product_name, price
FROM product
WHERE product_name = 'HW10 invalid price test';
```

![Результат запроса 6](screenshots/trigger-cron-06.png)

### Пример 2. Запрет отрицательной суммы заказа

```sql
CREATE OR REPLACE FUNCTION fn_order_validate_total()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.order_total < 0 THEN
        RAISE EXCEPTION 'Сумма заказа не может быть отрицательной';
    END IF;

    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER orders_validate_total_before_write
BEFORE INSERT OR UPDATE OF order_total ON orders
FOR EACH ROW
EXECUTE FUNCTION fn_order_validate_total();
```

Проверка: отрицательная сумма заказа отклоняется триггером.

```sql
DO $$
BEGIN
    INSERT INTO orders (client_id, order_date, status, order_total)
    VALUES (
        (SELECT MIN(client_id) FROM client),
        CURRENT_DATE,
        'pending',
        -1.00
    );
EXCEPTION
    WHEN raise_exception THEN
        RAISE NOTICE 'Проверка пройдена: отрицательная сумма запрещена';
END;
$$;

SELECT order_id, order_total
FROM orders
WHERE order_total < 0;
```

![Результат запроса 7](screenshots/trigger-cron-07.png)

---

## 4. AFTER-триггеры — 2 примера

### Пример 1. Аудит добавления платежа

```sql
CREATE OR REPLACE FUNCTION fn_audit_payment_insert()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_audit_log (
        table_name, operation, trigger_level, new_data
    )
    VALUES (
        'payment',
        'INSERT',
        TG_LEVEL,
        to_jsonb(NEW)
    );

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER payment_audit_after_insert
AFTER INSERT ON payment
FOR EACH ROW
EXECUTE FUNCTION fn_audit_payment_insert();
```

Проверка: вставка платежа добавляет NEW-строку в журнал.

```sql
BEGIN;

INSERT INTO payment (
    payment_date, payment_amount, payment_method, payment_status, order_id
)
SELECT CURRENT_DATE, 1.00, 'test', 'test', MIN(order_id)
FROM orders
HAVING COUNT(*) > 0;

SELECT audit_id, table_name, operation, new_data, created_at
FROM trigger_audit_log
WHERE table_name = 'payment'
  AND operation = 'INSERT'
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 8](screenshots/trigger-cron-08.png)

### Пример 2. Аудит изменения статуса заказа

```sql
CREATE OR REPLACE FUNCTION fn_audit_order_status_update()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF OLD.status IS DISTINCT FROM NEW.status THEN
        INSERT INTO trigger_audit_log (
            table_name, operation, trigger_level, old_data, new_data
        )
        VALUES (
            'orders',
            'UPDATE',
            TG_LEVEL,
            jsonb_build_object(
                'order_id', OLD.order_id,
                'status', OLD.status
            ),
            jsonb_build_object(
                'order_id', NEW.order_id,
                'status', NEW.status
            )
        );
    END IF;

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER orders_audit_status_after_update
AFTER UPDATE OF status ON orders
FOR EACH ROW
EXECUTE FUNCTION fn_audit_order_status_update();
```

Проверка: смена статуса заказа записывается в журнал. Транзакция отменяется после просмотра.

```sql
BEGIN;

UPDATE orders
SET status = COALESCE(status, '') || '_test'
WHERE order_id = (SELECT MIN(order_id) FROM orders);

SELECT audit_id, table_name, operation, old_data, new_data, created_at
FROM trigger_audit_log
WHERE table_name = 'orders'
  AND operation = 'UPDATE'
  AND old_data IS NOT NULL
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 9](screenshots/trigger-cron-09.png)

---

## 5. Row-level-триггеры — 2 примера

### Пример 1. Запись об изменении каждой строки товара

```sql
CREATE OR REPLACE FUNCTION fn_audit_product_row_update()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_audit_log (
        table_name, operation, trigger_level, old_data, new_data
    )
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        TG_LEVEL,
        to_jsonb(OLD),
        to_jsonb(NEW)
    );

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER product_audit_each_updated_row
AFTER UPDATE ON product
FOR EACH ROW
EXECUTE FUNCTION fn_audit_product_row_update();
```

Проверка: обновление всех товаров создаёт отдельную запись журнала для каждой затронутой строки. Транзакция отменяется.

```sql
BEGIN;

UPDATE product
SET stock_quantity = stock_quantity
WHERE product_id IN (
    SELECT product_id FROM product ORDER BY product_id LIMIT 2
);

SELECT audit_id, table_name, operation, trigger_level, old_data, new_data
FROM trigger_audit_log
WHERE table_name = 'product'
  AND operation = 'UPDATE'
ORDER BY audit_id DESC
LIMIT 2;

ROLLBACK;
```

![Результат запроса 10](screenshots/trigger-cron-10.png)

### Пример 2. Запись об изменении каждой строки платежа

```sql
CREATE OR REPLACE FUNCTION fn_audit_payment_row_update()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_audit_log (
        table_name, operation, trigger_level, old_data, new_data
    )
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        TG_LEVEL,
        to_jsonb(OLD),
        to_jsonb(NEW)
    );

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER payment_audit_each_updated_row
AFTER UPDATE ON payment
FOR EACH ROW
EXECUTE FUNCTION fn_audit_payment_row_update();
```

Проверка: обновление платежей создаёт отдельную запись журнала для каждой строки.

```sql
BEGIN;

INSERT INTO payment (
    payment_date, payment_amount, payment_method, payment_status, order_id
)
SELECT
    CURRENT_DATE, 1.00, 'test', 'test', MIN(order_id)
FROM orders
HAVING COUNT(*) > 0;

UPDATE payment
SET payment_status = payment_status || '_checked'
WHERE payment_id = (SELECT MAX(payment_id) FROM payment);

SELECT audit_id, table_name, operation, trigger_level, old_data, new_data
FROM trigger_audit_log
WHERE table_name = 'payment'
  AND operation = 'UPDATE'
  AND old_data IS NOT NULL
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 11](screenshots/trigger-cron-11.png)

---

## 6. Statement-level-триггеры — 2 примера

### Пример 1. Запись о каждом операторе добавления товаров

```sql
CREATE OR REPLACE FUNCTION fn_audit_product_insert_statement()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_audit_log (
        table_name, operation, trigger_level
    )
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        TG_LEVEL
    );

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER product_audit_insert_statement
AFTER INSERT ON product
FOR EACH STATEMENT
EXECUTE FUNCTION fn_audit_product_insert_statement();
```

Проверка: один многострочный INSERT создаёт одну запись statement-level в журнале.

```sql
BEGIN;

INSERT INTO product (
    product_name, price, stock_quantity, category_id, brand
)
SELECT v.product_name, v.price, v.stock_quantity, c.category_id, v.brand
FROM (VALUES
    ('HW10 statement test A', 100.00, 1, 'HW10'),
    ('HW10 statement test B', 200.00, 1, 'HW10')
) AS v(product_name, price, stock_quantity, brand)
CROSS JOIN (SELECT MIN(category_id) AS category_id FROM category) AS c;

SELECT audit_id, table_name, operation, trigger_level, created_at
FROM trigger_audit_log
WHERE table_name = 'product'
  AND operation = 'INSERT'
  AND trigger_level = 'STATEMENT'
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 12](screenshots/trigger-cron-12.png)

### Пример 2. Запись о каждом операторе обновления заказов

```sql
CREATE OR REPLACE FUNCTION fn_audit_order_update_statement()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO trigger_audit_log (
        table_name, operation, trigger_level
    )
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        TG_LEVEL
    );

    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER orders_audit_update_statement
AFTER UPDATE ON orders
FOR EACH STATEMENT
EXECUTE FUNCTION fn_audit_order_update_statement();
```

Проверка: один UPDATE, затрагивающий несколько заказов, создаёт одну запись statement-level.

```sql
BEGIN;

UPDATE orders
SET status = status
WHERE order_id IN (
    SELECT order_id FROM orders ORDER BY order_id LIMIT 2
);

SELECT audit_id, table_name, operation, trigger_level, created_at
FROM trigger_audit_log
WHERE table_name = 'orders'
  AND operation = 'UPDATE'
  AND trigger_level = 'STATEMENT'
ORDER BY audit_id DESC
LIMIT 1;

ROLLBACK;
```

![Результат запроса 13](screenshots/trigger-cron-13.png)

### Просмотр триггеров пользовательской схемы

```sql
SELECT
    event_object_schema AS schema_name,
    event_object_table AS table_name,
    trigger_name,
    event_manipulation AS event,
    action_timing AS timing,
    action_orientation AS level
FROM information_schema.triggers
WHERE event_object_schema = 'public'
ORDER BY event_object_table, trigger_name, event_manipulation;
```

![Результат запроса 14](screenshots/trigger-cron-14.png)


