DROP TABLE IF EXISTS etl_prepared;
CREATE TEMP TABLE etl_prepared AS
WITH normalized AS (
    SELECT
        src,
        line_no,
        upper(btrim(code_text)) AS entity_code,
        CASE
            WHEN src = 'A' THEN
                split_part(btrim(date_text), '.', 3) || '-' ||
                split_part(btrim(date_text), '.', 2) || '-' ||
                split_part(btrim(date_text), '.', 1)
            ELSE btrim(date_text)
        END AS iso_date,
        CASE
            WHEN NULLIF(btrim(amount_text), '') IS NULL THEN NULL
            WHEN src = 'B' THEN replace(btrim(amount_text), ',', '.')::numeric / 60
            ELSE replace(btrim(amount_text), ',', '.')::numeric
        END AS amount_val,
        CASE
            WHEN src = 'A' AND btrim(status_text) IN ('принята', 'выполнена') THEN btrim(status_text)
            WHEN src = 'B' AND btrim(status_text) = 'OPEN' THEN 'принята'
            WHEN src = 'B' AND btrim(status_text) = 'DONE' THEN 'выполнена'
            ELSE NULL
        END AS state_val
    FROM etl_raw
),
validated AS (
    SELECT
        src,
        line_no,
        entity_code,
        pg_temp.etl_iso_date(iso_date) AS event_date,
        amount_val AS amount,
        state_val AS state,
        CASE
            WHEN pg_temp.etl_iso_date(iso_date) IS NULL THEN 'bad_date'
            WHEN amount_val IS NULL THEN 'missing_amount'
            WHEN amount_val <= 0 THEN 'nonpositive_amount'
            WHEN state_val IS NULL THEN 'unknown_status'
            ELSE NULL
        END AS reason
    FROM normalized
)
SELECT src, line_no, entity_code, event_date, amount, state, reason
FROM validated;

SELECT * FROM etl_prepared ORDER BY entity_code, src, line_no;
-- ============================================================================
-- ШАГ 1. Две таблицы в разных схемах и заполнение исходными данными (Вариант 15)
-- ============================================================================
-- Примечание: если работаете в общей учебной БД, добавьте суффикс к etl_a и etl_b.
DROP SCHEMA IF EXISTS etl_a CASCADE;
DROP SCHEMA IF EXISTS etl_b CASCADE;

CREATE SCHEMA etl_a;
CREATE SCHEMA etl_b;

CREATE TABLE etl_a.records (
    line_no     integer PRIMARY KEY,
    code_text   text NOT NULL,
    date_text   text NOT NULL,
    amount_text text,
    status_text text NOT NULL
);

CREATE TABLE etl_b.records (
    LIKE etl_a.records INCLUDING ALL
);

-- Заполнение источника A (6 строк, единицы: минуты, статусы: принята / выполнена)
INSERT INTO etl_a.records (line_no, code_text, date_text, amount_text, status_text) VALUES
(1, ' gs-01 ', '10.11.2026', '10', 'выполнена'),
(2, 'GS-01',   '10.11.2026', '10', 'выполнена'),
(3, 'GS-02',   '10.11.2026', '20', 'принята'),
(4, 'GS-03',   '11.11.2026', '45', 'принята'),
(5, 'GS-04',   '11.11.2026', ' ',  'принята'),
(6, 'GS-05',   '31.11.2026', '10', 'принята');

-- Заполнение источника B (5 строк, единицы: секунды = минуты * 60, статусы: OPEN / DONE)
INSERT INTO etl_b.records (line_no, code_text, date_text, amount_text, status_text) VALUES
(1, 'GS-01', '2026-11-10', '600',  'DONE'),
(2, 'GS-02', '2026-11-10', '1200', 'DONE'),
(3, 'GS-06', '2026-11-11', '600',  'OTHER'),
(4, 'GS-07', '2026-11-11', '1800', 'OPEN'),
(5, 'GS-08', '2026-11-11', '-600', 'OPEN');


-- ============================================================================
-- ШАГ 2. Извлечение и первичный анализ
-- ============================================================================
DROP TABLE IF EXISTS etl_raw;
CREATE TEMP TABLE etl_raw AS
SELECT 'A'::text AS src, line_no, code_text, date_text, amount_text, status_text
FROM etl_a.records
UNION ALL
SELECT 'B'::text AS src, line_no, code_text, date_text, amount_text, status_text
FROM etl_b.records;

-- Проверка 2.1: Сколько строк пришло из каждого источника (ожидается A=6, B=5)
SELECT src, count(*) AS row_count
FROM etl_raw
GROUP BY src
ORDER BY src;

-- Проверка 2.2: Где пропущено числовое значение (ожидается A:5)
SELECT src, line_no, code_text, amount_text
FROM etl_raw
WHERE NULLIF(btrim(amount_text), '') IS NULL;

-- Проверка 2.3: Какие статусы встречаются в каждом источнике
SELECT DISTINCT src, status_text
FROM etl_raw
ORDER BY src, status_text;

-- Проверка 2.4: Повторяющиеся коды после нормализации (ожидаются GS-01 и GS-02)
SELECT *
FROM etl_raw
WHERE upper(btrim(code_text)) IN (
    SELECT upper(btrim(code_text))
    FROM etl_raw
    GROUP BY upper(btrim(code_text))
    HAVING count(*) > 1
)
ORDER BY upper(btrim(code_text)), src, line_no;


-- ============================================================================
-- ШАГ 3. Преобразование и проверка
-- ============================================================================
-- Вспомогательная функция безопасного разбора даты (работает во всех версиях PostgreSQL)
CREATE OR REPLACE FUNCTION pg_temp.etl_iso_date(value_text text)
RETURNS date
LANGUAGE plpgsql
STRICT
AS $function$
BEGIN
    IF value_text !~ '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' THEN
        RETURN NULL;
    END IF;
    RETURN value_text::date;
EXCEPTION
    WHEN invalid_datetime_format OR datetime_field_overflow THEN
        RETURN NULL;
END;
$function$;

DROP TABLE IF EXISTS etl_prepared;
CREATE TEMP TABLE etl_prepared AS
WITH normalized AS (
    SELECT
        src,
        line_no,
        upper(btrim(code_text)) AS entity_code,
        CASE
            WHEN src = 'A' THEN
                split_part(btrim(date_text), '.', 3) || '-' ||
                split_part(btrim(date_text), '.', 2) || '-' ||
                split_part(btrim(date_text), '.', 1)
            ELSE btrim(date_text)
        END AS iso_date,
        CASE
            WHEN NULLIF(btrim(amount_text), '') IS NULL THEN NULL
            WHEN src = 'B' THEN replace(btrim(amount_text), ',', '.')::numeric / 60
            ELSE replace(btrim(amount_text), ',', '.')::numeric
        END AS amount_val,
        CASE
            WHEN src = 'A' AND btrim(status_text) IN ('принята', 'выполнена') THEN btrim(status_text)
            WHEN src = 'B' AND btrim(status_text) = 'OPEN' THEN 'принята'
            WHEN src = 'B' AND btrim(status_text) = 'DONE' THEN 'выполнена'
            ELSE NULL
        END AS state_val
    FROM etl_raw
),
validated AS (
    SELECT
        src,
        line_no,
        entity_code,
        pg_temp.etl_iso_date(iso_date) AS event_date,
        amount_val AS amount,
        state_val AS state,
        CASE
            WHEN pg_temp.etl_iso_date(iso_date) IS NULL THEN 'bad_date'
            WHEN amount_val IS NULL THEN 'missing_amount'
            WHEN amount_val  0),
    state       text NOT NULL,
    src         text NOT NULL,
    line_no     integer NOT NULL
);

DROP TABLE IF EXISTS etl_log;
CREATE TEMP TABLE etl_log (
    src         text NOT NULL,
    line_no     integer NOT NULL,
    entity_code text NOT NULL,
    outcome     text NOT NULL
        CHECK (outcome IN ('ready', 'duplicate', 'superseded', 'invalid')),
    reason      text,
    PRIMARY KEY (src, line_no),
    CHECK ((outcome = 'invalid' AND reason IS NOT NULL) OR
           (outcome <> 'invalid' AND reason IS NULL))
);

-- Первая транзакция загрузки
BEGIN;

INSERT INTO etl_result (entity_code, event_date, amount, state, src, line_no)
SELECT entity_code, event_date, amount, state, src, line_no
FROM etl_selected
ON CONFLICT (entity_code) DO NOTHING;

INSERT INTO etl_log (src, line_no, entity_code, outcome, reason)
SELECT
    p.src,
    p.line_no,
    p.entity_code,
    CASE
        WHEN p.reason IS NOT NULL THEN 'invalid'
        WHEN p.src = s.src AND p.line_no = s.line_no THEN 'ready'
        WHEN p.event_date = s.event_date
         AND p.amount = s.amount
         AND p.state = s.state THEN 'duplicate'
        ELSE 'superseded'
    END AS outcome,
    p.reason
FROM etl_prepared p
LEFT JOIN etl_selected s ON s.entity_code = p.entity_code
ON CONFLICT (src, line_no) DO NOTHING;

COMMIT;

-- Повторная транзакция загрузки (проверка защиты от дублей при повторном запуске)
BEGIN;

INSERT INTO etl_result (entity_code, event_date, amount, state, src, line_no)
SELECT entity_code, event_date, amount, state, src, line_no
FROM etl_selected
ON CONFLICT (entity_code) DO NOTHING;

INSERT INTO etl_log (src, line_no, entity_code, outcome, reason)
SELECT
    p.src,
    p.line_no,
    p.entity_code,
    CASE
        WHEN p.reason IS NOT NULL THEN 'invalid'
        WHEN p.src = s.src AND p.line_no = s.line_no THEN 'ready'
        WHEN p.event_date = s.event_date
         AND p.amount = s.amount
         AND p.state = s.state THEN 'duplicate'
        ELSE 'superseded'
    END AS outcome,
    p.reason
FROM etl_prepared p
LEFT JOIN etl_selected s ON s.entity_code = p.entity_code
ON CONFLICT (src, line_no) DO NOTHING;

COMMIT;

-- ============================================================================
-- КОНТРОЛЬНЫЕ ЗАПРОСЫ ДЛЯ ПРОВЕРКИ
-- ============================================================================
-- 1. Итоговый реестр (ожидается 4 строки: GS-01, GS-02, GS-03, GS-07)
SELECT entity_code, event_date, amount, state, src, line_no
FROM etl_result
ORDER BY entity_code;

-- 2. Контрольная сумма (ожидается result_rows = 4, check_total = 105)
SELECT count(*) AS result_rows, sum(amount) AS check_total
FROM etl_result;

-- 3. Сводка по журналу (duplicate=2, invalid=4, ready=4, superseded=1)
SELECT outcome, count(*) AS row_count
FROM etl_log
GROUP BY outcome
ORDER BY outcome;

-- 4. Отклонённые строки с причинами
SELECT r.src, r.line_no, r.code_text, r.date_text,
       r.amount_text, r.status_text, l.reason
FROM etl_raw r
JOIN etl_log l USING (src, line_no)
WHERE l.outcome = 'invalid'
ORDER BY r.src, r.line_no;
