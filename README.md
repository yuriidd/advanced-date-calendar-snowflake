# Building an Advanced Date Calendar in Snowflake

#snowflake #sql #calendar

![](calendar-pexels-273153.jpg)

When I started learning SQL, like many others, I encountered dates and functions on them. It's more convenient (and logical) to have a calendar with ready-made, calculated date attributes on hand.

I really liked the solution [Building an Advanced Date Calendar in PostgreSQL: A Step-by-Step Guide](https://medium.com/justdataplease/building-a-dynamic-date-calendar-in-postgresql-a-step-by-step-guide-20c8edfc3bf7) and that's why the code has been rewritten to Snowflake syntax.

## Creating tha Date Calendar Table

Choose your database and schema first, then create a table.

```sql
CREATE OR REPLACE TABLE date_calendar (
    date_id INT NOT NULL,
    date DATE NOT NULL,
    epoch INT NOT NULL,
    day_suffix VARCHAR(3) NOT NULL,
    day_suffix_us VARCHAR(3) NOT NULL,
    day_name VARCHAR(9) NOT NULL,
    day_name_abbr VARCHAR(3) NOT NULL,
    day_of_week INT NOT NULL,
    day_of_week_us INT NOT NULL,
    day_of_month INT NOT NULL,
    day_of_quarter INT NOT NULL,
    day_of_year INT NOT NULL,
    week_of_month INT NOT NULL,
    week_of_year INT NOT NULL,
    week_of_year_iso VARCHAR(10) NOT NULL,
    month_ INT NOT NULL,
    month_name VARCHAR(9) NOT NULL,
    month_name_abbr VARCHAR(3) NOT NULL,
    quarter_ INT NOT NULL,
    quarter_name VARCHAR(9) NOT NULL,
    year_ INT NOT NULL,
    start_of_week DATE NOT NULL,
    start_of_month DATE NOT NULL,
    start_of_midmonth DATE NOT NULL,
    start_of_quarter DATE NOT NULL,
    start_of_year DATE NOT NULL,
    end_of_week DATE NOT NULL,
    end_of_month DATE NOT NULL,
    end_of_quarter DATE NOT NULL,
    end_of_year DATE NOT NULL,
    yyyymm VARCHAR NOT NULL,
    yyyymmdd VARCHAR NOT NULL,
    "Year" VARCHAR NOT NULL,
    "Month" VARCHAR NOT NULL,
    "Quarter" VARCHAR NOT NULL,
    "Week Monday" VARCHAR NOT NULL,
    is_weekend INT NOT NULL
);
```

## Populating the Date Calendar Table 

```sql
INSERT INTO date_calendar
SELECT 
    TO_CHAR(datum, 'yyyymmdd')::INT AS date_id
    , datum AS date
    , EXTRACT(epoch FROM datum) AS epoch
    , DECODE(
        EXTRACT(dayofweek FROM datum), 
        0, '7th',
        1, '1st',
        2, '2nd', 
        3, '3rd', 
        4, '4th',
        5, '5th',
        6, '6th'
    ) AS day_suffix
    , DECODE(
        EXTRACT(dayofweek FROM datum), 
        0, '1st',
        1, '2nd', 
        2, '3rd', 
        3, '4th',
        4, '5th',
        5, '6th',
        6, '7th'
    ) AS day_suffix_us
    , DECODE(
        EXTRACT(dayofweek FROM datum), 
        0, 'Sunday',
        1, 'Monday', 
        2, 'Tuesday', 
        3, 'Wednesday',
        4, 'Thursday',
        5, 'Friday',
        6, 'Saturday'
    ) AS day_name
    , DAYNAME(datum) AS day_name_abbr
    , EXTRACT(dayofweekiso FROM datum) AS day_of_week
    , EXTRACT(dayofweek FROM datum) AS day_of_week_us
    , EXTRACT(day FROM datum) AS day_of_month
    , datum - DATE_TRUNC('quarter', datum)::DATE + 1 AS day_of_quarter
    , EXTRACT(dayofyear FROM datum) AS day_of_year
    , IFF(
        DAYOFMONTH(datum) = 1 
        AND DAYNAME(datum) = 'Sun', 
        0, 
        FLOOR((DAY(datum) + 6.1) / 7, 0)
    ) AS week_of_month
    , EXTRACT(week FROM datum) AS week_of_year
    , TO_CHAR(datum, 'YYYY') || '-W' 
        || IFF(
                LEN(EXTRACT(week FROM datum))::INT = 1,  
                CAST('0' || EXTRACT(week FROM datum) AS TEXT),
                EXTRACT(week FROM datum)::TEXT
            )
        || '-' || EXTRACT(dayofweekiso FROM datum) AS week_of_year_iso
    , EXTRACT(month FROM datum) AS month_
    , TO_CHAR(datum, 'MMMM') AS month_name
    , TO_CHAR(datum, 'MON') AS month_name_abbr
    , EXTRACT(quarter FROM datum) AS quarter_
    , CONCAT('Q', EXTRACT(quarter FROM datum)) AS quarter_name
    , EXTRACT(year FROM datum) AS year_
    , DATE_TRUNC('week', datum)::DATE AS start_of_week
    , DATE_TRUNC('month', datum)::DATE AS start_of_month
    , CASE 
        WHEN EXTRACT(day FROM datum) < 15 
        THEN DATE_TRUNC('month', datum)::DATE
        ELSE DATE_TRUNC('month', datum)::DATE + INTERVAL '14 days'
    END AS start_of_midmonth 
    , DATE_TRUNC('quarter', datum)::DATE AS start_of_quarter
    , DATE_TRUNC('year', datum)::DATE AS start_of_year
    , (
        DATE_TRUNC('week', datum) 
        + INTERVAL '1 week' 
        - INTERVAL '1 day'
    )::DATE AS end_of_week
    , (
        DATE_TRUNC('month', datum) 
        + INTERVAL '1 month' 
        - INTERVAL '1 day'
    )::DATE AS end_of_month
    , (
        DATE_TRUNC('quarter', datum) 
        + INTERVAL '3 month' 
        - INTERVAL '1 day'
    )::DATE AS end_of_quarter
    , (
        DATE_TRUNC('year', datum)::DATE 
        + INTERVAL '1 year' 
        - INTERVAL '1 day'
    )::DATE AS end_of_year
    , TO_CHAR(datum, 'yyyymm') AS yyyymm
    , TO_CHAR(datum, 'yyyymmdd') AS yyyymmdd
    , EXTRACT(YEAR FROM datum) AS "Year"
    , CONCAT(YEAR(datum), '-', TO_CHAR(datum, 'Mon')) AS "Month"
    , CONCAT(YEAR(datum), '-Q', EXTRACT(quarter FROM datum)) AS "Quarter"
    , DATE_TRUNC('week', datum)::DATE AS "Week Monday" 
    , CASE 
        WHEN EXTRACT(dayofweekiso FROM datum) IN (6,7) 
        THEN 1 
        ELSE 0 
    END AS is_weekend 
FROM (
    SELECT DATEADD(DAY, SEQ4(), '2020-01-01')::DATE AS datum
    FROM TABLE(GENERATOR(ROWCOUNT => 4017))
) AS dates_series;
```

It generates dates from `January 1, 2020`, to `December 31, 2030` and populates `date_calendar` table.