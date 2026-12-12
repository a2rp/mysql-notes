# Chapter 065 - Choose MySQL Data Types

| [Previous: Use Prepared Statements](./064-use-prepared-statements.md) | [Next: Use MySQL Functions](./066-use-mysql-functions.md) |
| --- | ---: |

**Course section:** MySQL data design and built-in tools
**Prerequisites:** Chapter 064
**Core idea:** Choose MySQL Data Types using practical examples and solved practice.

## The idea

A column's data type determines which values it can store and how MySQL compares, sorts, calculates, and represents those values. Choose the narrowest type that safely fits the real data, while leaving reasonable room for growth.

## Integer types

Integer types store whole numbers. Signed columns allow negative and positive values; UNSIGNED allows zero and positive values only, with a larger positive range.

| Type | Signed range | Unsigned range |
| --- | ---: | ---: |
| TINYINT | -128 to 127 | 0 to 255 |
| SMALLINT | -32,768 to 32,767 | 0 to 65,535 |
| MEDIUMINT | -8,388,608 to 8,388,607 | 0 to 16,777,215 |
| INT | about -2.1 billion to 2.1 billion | 0 to about 4.29 billion |
| BIGINT | about -9.22 quintillion to 9.22 quintillion | 0 to about 18.45 quintillion |

~~~sql
CREATE TABLE inventory (
  product_id INT UNSIGNED,
  quantity SMALLINT UNSIGNED
);
~~~

Choose UNSIGNED only when negative values are impossible by definition.

## Exact and approximate numbers

Use DECIMAL for exact values such as prices. DECIMAL(M,D) allows M total digits, D of them after the decimal point:

~~~sql
price DECIMAL(10, 2)
~~~

This permits up to 8 digits before and 2 after the decimal point. FLOAT and DOUBLE store approximate binary floating-point values, useful for scientific measurements where tiny rounding differences are acceptable.

~~~sql
CREATE TABLE measurements (
  exact_price DECIMAL(9, 2),
  temperature FLOAT,
  scientific_value DOUBLE
);
~~~

Avoid FLOAT for currency totals where exact decimal arithmetic is expected.

## Text and binary data

- CHAR(n) stores fixed-length text, such as a short code.
- VARCHAR(n) stores variable-length text up to a chosen limit.
- TEXT types hold longer text.
- BINARY and VARBINARY hold binary bytes.
- BLOB types hold larger binary data such as file content.

~~~sql
CREATE TABLE profiles (
  country_code CHAR(2),
  display_name VARCHAR(100),
  biography TEXT,
  avatar_bytes BLOB
);
~~~

Use a suitable character set and collation for the languages and comparisons your application needs.

## Dates and times

- DATE stores a calendar date.
- TIME stores a time or duration.
- DATETIME stores a date and time.
- TIMESTAMP stores a date and time with session/server timezone conversion behavior.
- YEAR stores a year.

~~~sql
CREATE TABLE appointments (
  appointment_date DATE,
  starts_at TIME,
  created_at DATETIME,
  updated_at TIMESTAMP
);
~~~

Use temporal columns rather than text when the value represents a date or time.

## Other useful types

~~~sql
CREATE TABLE content_settings (
  is_published BOOLEAN NOT NULL DEFAULT FALSE,
  visibility ENUM('private', 'team', 'public') NOT NULL,
  labels SET('new', 'featured', 'archived'),
  metadata JSON
);
~~~

BOOLEAN is a synonym for TINYINT(1); use it for true/false intent, while remembering it is stored numerically. ENUM limits a column to one listed value and SET permits multiple listed values. These can be convenient for small stable choices, but changing the allowed values requires schema changes. JSON stores valid JSON documents and is useful for flexible structured data; frequently filtered properties may deserve ordinary columns or generated/indexed columns.

## Match types across relationships

Related key columns should use compatible types. For example, a parent INT UNSIGNED identifier should have a compatible child foreign-key column.

~~~sql
CREATE TABLE departments (
  department_id INT UNSIGNED PRIMARY KEY,
  department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
  employee_id INT UNSIGNED PRIMARY KEY,
  department_id INT UNSIGNED,
  FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
);
~~~

## Common mistakes

- Storing money in FLOAT when exact decimal values are needed.
- Choosing an integer type that can overflow as data grows.
- Using text columns for dates and then losing date arithmetic and validation.
- Making every column VARCHAR, even when its meaning has a dedicated type.
- Treating BOOLEAN as a separate storage family instead of a numeric alias.

## Questions with answers

1. Which type is usually suitable for a price? DECIMAL with a scale chosen for the currency and business rules.
2. What is the main difference between FLOAT and DECIMAL? FLOAT is approximate; DECIMAL stores exact decimal digits.
3. When should a date be stored as DATE? When the value represents a calendar date without a time.
4. Does UNSIGNED allow negative values? No.
5. What does VARCHAR(100) describe? Variable-length text limited to 100 characters under the column's character definition.

## Exercises with solutions

1. Choose a type for a positive quantity from 0 through 5000.

**Solution:** SMALLINT UNSIGNED safely holds the values.

~~~sql
quantity SMALLINT UNSIGNED NOT NULL
~~~

2. Choose types for a person's display name, birth date, and wallet amount with cents.

**Solution:** VARCHAR for the name, DATE for the birth date, and DECIMAL for the exact amount.

~~~sql
display_name VARCHAR(100),
birth_date DATE,
wallet_amount DECIMAL(12, 2)
~~~

3. Choose a type for a yes/no email-confirmation flag.

**Solution:** BOOLEAN communicates intent clearly.

~~~sql
email_confirmed BOOLEAN NOT NULL DEFAULT FALSE
~~~

## Coding challenge: design an event registration table

Create a table with a generated-size integer identifier, a required name, an optional email, a required seat count from 1 through 8, an exact fee, and a registration timestamp.

~~~sql
CREATE TABLE event_registrations (
  registration_id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  attendee_name VARCHAR(120) NOT NULL,
  email VARCHAR(254),
  seats TINYINT UNSIGNED NOT NULL,
  fee DECIMAL(8, 2) NOT NULL,
  registered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT chk_registration_seats CHECK (seats BETWEEN 1 AND 8),
  CONSTRAINT chk_registration_fee CHECK (fee >= 0)
);
~~~

The types express each field's meaning, and the constraints enforce the permitted ranges.

| [Previous: Use Prepared Statements](./064-use-prepared-statements.md) | [Next: Use MySQL Functions](./066-use-mysql-functions.md) |
## References

- [Data types](https://dev.mysql.com/doc/refman/8.4/en/data-types.html)
