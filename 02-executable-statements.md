# 2. Writing Executable Statements

## Overview
Executable statements form the logic of a PL/SQL program. This section covers lexical units, built-in functions, data type conversions, nested blocks, and code formatting.

---

## 2.1 Lexical Units in PL/SQL

### What are Lexical Units?

Lexical units are the basic building blocks of PL/SQL code:

| Unit Type | Description | Examples |
|-----------|-------------|----------|
| **Keywords** | Reserved words with special meaning | SELECT, FROM, DECLARE, BEGIN |
| **Identifiers** | Names of variables, functions, procedures | v_salary, my_function |
| **Literals** | Fixed values | 'John', 100, 3.14, SYSDATE |
| **Delimiters** | Special characters | ;  :=  ,  .  ( ) |
| **Comments** | Non-executable text | -- single line, /* multi-line */ |
| **Operators** | Perform operations | +, -, *, /, =, <>, ||, AND, OR |

### Example: Identifying Lexical Units

```plsql
DECLARE
    v_salary NUMBER := 50000;      -- v_salary=identifier, 50000=literal
    v_raise CONSTANT NUMBER := 0.1; -- CONSTANT=keyword, 0.1=literal
BEGIN
    v_salary := v_salary * (1 + v_raise);  -- * and + are operators
    -- This is a comment
    /* This is a
       multi-line comment */
END;
/
```

### Comments

```plsql
-- Single line comment
DECLARE
    v_id NUMBER;  -- Variable to hold employee ID
BEGIN
    /* Multi-line comment
       Can span multiple lines
       Used for detailed explanations */
    
    v_id := 101;
END;
/
```

---

## 2.2 Built-in SQL Functions in PL/SQL

### String Functions

#### SUBSTR - Extract substring
```plsql
DECLARE
    v_name VARCHAR2(50) := 'John Smith';
    v_first_name VARCHAR2(20);
    v_last_name VARCHAR2(20);
BEGIN
    v_first_name := SUBSTR(v_name, 1, 4);       -- Returns 'John'
    v_last_name := SUBSTR(v_name, 6);           -- Returns 'Smith'
    
    DBMS_OUTPUT.PUT_LINE('First: ' || v_first_name);
    DBMS_OUTPUT.PUT_LINE('Last: ' || v_last_name);
END;
/
```

#### LENGTH - String length
```plsql
DECLARE
    v_text VARCHAR2(50) := 'Hello World';
    v_length NUMBER;
BEGIN
    v_length := LENGTH(v_text);                 -- Returns 11
    DBMS_OUTPUT.PUT_LINE('Length: ' || v_length);
END;
/
```

#### UPPER and LOWER - Case conversion
```plsql
DECLARE
    v_input VARCHAR2(50) := 'Hello PL/SQL';
BEGIN
    DBMS_OUTPUT.PUT_LINE(UPPER(v_input));       -- HELLO PL/SQL
    DBMS_OUTPUT.PUT_LINE(LOWER(v_input));       -- hello pl/sql
END;
/
```

#### TRIM, LTRIM, RTRIM - Remove spaces
```plsql
DECLARE
    v_text VARCHAR2(50) := '  spaces everywhere  ';
BEGIN
    DBMS_OUTPUT.PUT_LINE('|' || TRIM(v_text) || '|');        -- No spaces
    DBMS_OUTPUT.PUT_LINE('|' || LTRIM(v_text) || '|');       -- Left only
    DBMS_OUTPUT.PUT_LINE('|' || RTRIM(v_text) || '|');       -- Right only
END;
/
```

#### INSTR - Find substring position
```plsql
DECLARE
    v_email VARCHAR2(50) := 'john.smith@company.com';
    v_position NUMBER;
BEGIN
    v_position := INSTR(v_email, '@');          -- Returns position of @
    DBMS_OUTPUT.PUT_LINE('@ at position: ' || v_position);
END;
/
```

#### CONCATENATION Operators
```plsql
DECLARE
    v_first VARCHAR2(20) := 'John';
    v_last VARCHAR2(20) := 'Smith';
    v_full_name VARCHAR2(50);
BEGIN
    v_full_name := v_first || ' ' || v_last;   -- Concatenation
    DBMS_OUTPUT.PUT_LINE(v_full_name);         -- John Smith
END;
/
```

### Numeric Functions

#### ROUND - Round number
```plsql
DECLARE
    v_salary NUMBER := 50123.456;
BEGIN
    DBMS_OUTPUT.PUT_LINE(ROUND(v_salary));      -- 50123
    DBMS_OUTPUT.PUT_LINE(ROUND(v_salary, 2));   -- 50123.46
END;
/
```

#### TRUNC - Truncate decimal places
```plsql
DECLARE
    v_salary NUMBER := 50123.456;
BEGIN
    DBMS_OUTPUT.PUT_LINE(TRUNC(v_salary));      -- 50123
    DBMS_OUTPUT.PUT_LINE(TRUNC(v_salary, 1));   -- 50123.4
END;
/
```

#### ABS - Absolute value
```plsql
DECLARE
    v_value NUMBER := -100;
BEGIN
    DBMS_OUTPUT.PUT_LINE(ABS(v_value));         -- 100
END;
/
```

#### MOD - Modulus (remainder)
```plsql
DECLARE
    v_result NUMBER;
BEGIN
    v_result := MOD(17, 5);                     -- Returns 2
    DBMS_OUTPUT.PUT_LINE('17 MOD 5 = ' || v_result);
END;
/
```

#### POWER and SQRT - Exponential and square root
```plsql
DECLARE
    v_result1 NUMBER;
    v_result2 NUMBER;
BEGIN
    v_result1 := POWER(2, 3);                   -- 8 (2^3)
    v_result2 := SQRT(16);                      -- 4
    
    DBMS_OUTPUT.PUT_LINE('2^3 = ' || v_result1);
    DBMS_OUTPUT.PUT_LINE('√16 = ' || v_result2);
END;
/
```

### Date Functions

#### SYSDATE - Current date and time
```plsql
DECLARE
    v_current_date DATE := SYSDATE;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Current Date: ' || v_current_date);
END;
/
```

#### MONTHS_BETWEEN - Months between two dates
```plsql
DECLARE
    v_hire_date DATE := TO_DATE('2020-01-15', 'YYYY-MM-DD');
    v_months NUMBER;
BEGIN
    v_months := MONTHS_BETWEEN(SYSDATE, v_hire_date);
    DBMS_OUTPUT.PUT_LINE('Months employed: ' || ROUND(v_months, 0));
END;
/
```

#### ADD_MONTHS - Add months to date
```plsql
DECLARE
    v_start_date DATE := SYSDATE;
    v_future_date DATE;
BEGIN
    v_future_date := ADD_MONTHS(v_start_date, 6);  -- 6 months from now
    DBMS_OUTPUT.PUT_LINE('6 months from now: ' || v_future_date);
END;
/
```

#### TRUNC (Date) - Truncate date to beginning of period
```plsql
DECLARE
    v_today DATE := SYSDATE;
    v_month_start DATE;
BEGIN
    v_month_start := TRUNC(v_today, 'MM');      -- First day of month
    DBMS_OUTPUT.PUT_LINE('Month starts: ' || v_month_start);
END;
/
```

### NULL Functions

#### NVL - Null Value Substitution
```plsql
DECLARE
    v_commission NUMBER := NULL;
    v_result NUMBER;
BEGIN
    v_result := NVL(v_commission, 0);           -- If NULL, returns 0
    DBMS_OUTPUT.PUT_LINE('Commission: ' || v_result);
END;
/
```

#### COALESCE - Return first non-NULL value
```plsql
DECLARE
    v_result VARCHAR2(50);
BEGIN
    v_result := COALESCE(NULL, NULL, 'Default Value', 'Other Value');
    DBMS_OUTPUT.PUT_LINE(v_result);             -- Default Value
END;
/
```

---

## 2.3 Sequences in PL/SQL Expressions

### Using Sequences

#### Getting the Next Value
```plsql
DECLARE
    v_emp_id NUMBER;
BEGIN
    -- Assume a sequence emp_id_seq exists
    SELECT emp_id_seq.NEXTVAL INTO v_emp_id FROM DUAL;
    DBMS_OUTPUT.PUT_LINE('New Employee ID: ' || v_emp_id);
END;
/
```

#### Using Sequence in INSERT
```plsql
DECLARE
    v_new_id NUMBER;
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (emp_id_seq.NEXTVAL, 'Jane Doe', 60000)
    RETURNING employee_id INTO v_new_id;
    
    DBMS_OUTPUT.PUT_LINE('New employee ID: ' || v_new_id);
END;
/
```

#### Getting Current Sequence Value
```plsql
DECLARE
    v_current_val NUMBER;
BEGIN
    SELECT emp_id_seq.CURRVAL INTO v_current_val FROM DUAL;
    DBMS_OUTPUT.PUT_LINE('Current sequence value: ' || v_current_val);
END;
/
```

---

## 2.4 Data Type Conversions

### Implicit Type Conversion

Occurs automatically when types are compatible.

#### Example: String to Number
```plsql
DECLARE
    v_text VARCHAR2(10) := '100';
    v_number NUMBER;
    v_result NUMBER;
BEGIN
    v_number := v_text;                         -- Implicit conversion
    v_result := v_text + 50;                    -- Implicit in expression
    DBMS_OUTPUT.PUT_LINE('Result: ' || v_result);  -- 150
END;
/
```

#### Example: Number to String
```plsql
DECLARE
    v_salary NUMBER := 50000;
    v_message VARCHAR2(100);
BEGIN
    v_message := 'Salary is $' || v_salary;     -- Implicit conversion
    DBMS_OUTPUT.PUT_LINE(v_message);
END;
/
```

### Explicit Type Conversion

Manually convert types using functions.

#### TO_CHAR - Convert to string
```plsql
DECLARE
    v_salary NUMBER := 50000.50;
    v_hire_date DATE := SYSDATE;
    v_text VARCHAR2(50);
BEGIN
    v_text := TO_CHAR(v_salary, '$99,999.99');  -- Format: $50,000.50
    DBMS_OUTPUT.PUT_LINE(v_text);
    
    v_text := TO_CHAR(v_hire_date, 'DD-MON-YYYY');
    DBMS_OUTPUT.PUT_LINE(v_text);
END;
/
```

#### TO_NUMBER - Convert to number
```plsql
DECLARE
    v_text VARCHAR2(20) := '12345.50';
    v_number NUMBER;
BEGIN
    v_number := TO_NUMBER(v_text);              -- Convert string to number
    DBMS_OUTPUT.PUT_LINE('Number: ' || v_number);
    
    v_number := TO_NUMBER('$5,000', '$9,999');
    DBMS_OUTPUT.PUT_LINE('Formatted: ' || v_number);
END;
/
```

#### TO_DATE - Convert to date
```plsql
DECLARE
    v_date_string VARCHAR2(20) := '15-JAN-2024';
    v_date DATE;
BEGIN
    v_date := TO_DATE(v_date_string, 'DD-MON-YYYY');
    DBMS_OUTPUT.PUT_LINE('Date: ' || v_date);
END;
/
```

### When to Use Explicit Conversion

✅ **Use Explicit Conversion When:**
- Converting different data types
- Formatting output (dates, numbers with specific formats)
- Handling user input that may have formatting
- Making code more readable and maintainable

---

## 2.5 Nested Blocks and Variable Qualification

### Nested Blocks

Blocks can contain other blocks, creating scopes.

```plsql
DECLARE
    v_outer VARCHAR2(20) := 'Outer';
BEGIN
    DBMS_OUTPUT.PUT_LINE('Outer Block: ' || v_outer);
    
    -- Nested block
    DECLARE
        v_inner VARCHAR2(20) := 'Inner';
    BEGIN
        DBMS_OUTPUT.PUT_LINE('Inner Block: ' || v_inner);
        DBMS_OUTPUT.PUT_LINE('Can access outer: ' || v_outer);
    END;
    
    -- v_inner is not accessible here
END;
/
```

### Variable Scope and Shadowing

```plsql
DECLARE
    v_name VARCHAR2(20) := 'John';
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_name);               -- John
    
    DECLARE
        v_name VARCHAR2(20) := 'Jane';          -- Shadow outer variable
    BEGIN
        DBMS_OUTPUT.PUT_LINE(v_name);           -- Jane (inner block's variable)
    END;
    
    DBMS_OUTPUT.PUT_LINE(v_name);               -- John (back to outer)
END;
/
```

### Using Labels to Qualify Variables

```plsql
<<outer_block>>
DECLARE
    v_value NUMBER := 10;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Outer: ' || v_value);  -- 10
    
    <<inner_block>>
    DECLARE
        v_value NUMBER := 20;                    -- Shadow outer
    BEGIN
        DBMS_OUTPUT.PUT_LINE('Inner: ' || v_value);           -- 20
        DBMS_OUTPUT.PUT_LINE('Qualified: ' || outer_block.v_value);  -- 10
    END inner_block;
END outer_block;
/
```

### Benefits of Labels

✅ Access outer scope variables when shadowed  
✅ Make code more readable  
✅ Useful for error handling  
✅ Reference in EXIT statements for loops  

---

## 2.6 Writing Readable Code

### Indentation Standards

```plsql
DECLARE
    v_employee_name     employees.employee_name%TYPE;
    v_salary            employees.salary%TYPE;
    v_annual_bonus      NUMBER;
BEGIN
    -- Align variable declarations
    v_employee_name := 'John Smith';
    v_salary := 50000;
    v_annual_bonus := v_salary * 0.10;
    
    -- Indent nested blocks
    IF v_salary > 40000 THEN
        DBMS_OUTPUT.PUT_LINE('High Earner');
        
        -- Indent loop content
        FOR i IN 1..3 LOOP
            DBMS_OUTPUT.PUT_LINE('Year ' || i);
        END LOOP;
    ELSE
        DBMS_OUTPUT.PUT_LINE('Standard Earner');
    END IF;
END;
/
```

### Naming Conventions

```plsql
DECLARE
    -- Variables: v_ prefix
    v_employee_name VARCHAR2(100);
    v_start_date DATE;
    
    -- Constants: c_ prefix
    c_company_name CONSTANT VARCHAR2(50) := 'TechCorp';
    c_max_salary CONSTANT NUMBER := 150000;
    
    -- Cursors: cur_ prefix
    CURSOR cur_employees IS SELECT * FROM employees;
    
    -- Exceptions: ex_ prefix
    ex_invalid_salary EXCEPTION;
BEGIN
    NULL;
END;
/
```

### Comments Best Practices

```plsql
DECLARE
    -- Variables for employee processing
    v_emp_id employees.employee_id%TYPE;
    v_emp_salary employees.salary%TYPE;
BEGIN
    -- Retrieve employee information from database
    SELECT employee_id, salary
    INTO v_emp_id, v_emp_salary
    FROM employees
    WHERE employee_id = 101;
    
    -- Calculate annual bonus: 15% of annual salary
    -- Used for year-end compensation
    v_annual_bonus := v_emp_salary * 0.15;
    
    DBMS_OUTPUT.PUT_LINE('Bonus: $' || v_annual_bonus);
END;
/
```

---

## 2.7 Practice Scenarios

### Scenario 1: String Processing
```plsql
DECLARE
    v_full_name VARCHAR2(100) := 'John Alexander Smith';
    v_first_name VARCHAR2(50);
    v_middle_name VARCHAR2(50);
    v_last_name VARCHAR2(50);
    v_space_pos1 NUMBER;
    v_space_pos2 NUMBER;
BEGIN
    -- Find positions of spaces
    v_space_pos1 := INSTR(v_full_name, ' ', 1, 1);
    v_space_pos2 := INSTR(v_full_name, ' ', 1, 2);
    
    -- Extract names
    v_first_name := SUBSTR(v_full_name, 1, v_space_pos1 - 1);
    v_middle_name := SUBSTR(v_full_name, v_space_pos1 + 1, 
                             v_space_pos2 - v_space_pos1 - 1);
    v_last_name := SUBSTR(v_full_name, v_space_pos2 + 1);
    
    DBMS_OUTPUT.PUT_LINE('First: ' || v_first_name);
    DBMS_OUTPUT.PUT_LINE('Middle: ' || v_middle_name);
    DBMS_OUTPUT.PUT_LINE('Last: ' || v_last_name);
END;
/
```

### Scenario 2: Date Calculations
```plsql
DECLARE
    v_hire_date DATE := TO_DATE('2020-06-15', 'YYYY-MM-DD');
    v_current_date DATE := SYSDATE;
    v_months_employed NUMBER;
    v_years_employed NUMBER;
    v_anniversary_date DATE;
BEGIN
    -- Calculate employment duration
    v_months_employed := MONTHS_BETWEEN(v_current_date, v_hire_date);
    v_years_employed := TRUNC(v_months_employed / 12);
    
    -- Calculate next anniversary
    v_anniversary_date := ADD_MONTHS(v_hire_date, 5);
    
    DBMS_OUTPUT.PUT_LINE('Years employed: ' || v_years_employed);
    DBMS_OUTPUT.PUT_LINE('Total months: ' || ROUND(v_months_employed, 0));
    DBMS_OUTPUT.PUT_LINE('Next anniversary: ' || v_anniversary_date);
END;
/
```

### Scenario 3: Financial Calculations
```plsql
DECLARE
    v_principal NUMBER := 10000;
    v_interest_rate NUMBER := 0.05;
    v_years NUMBER := 3;
    v_final_amount NUMBER;
    v_formatted_amount VARCHAR2(50);
BEGIN
    -- Calculate compound interest
    v_final_amount := v_principal * POWER(1 + v_interest_rate, v_years);
    
    -- Format for display
    v_formatted_amount := TO_CHAR(v_final_amount, '$9,999.99');
    
    DBMS_OUTPUT.PUT_LINE('Principal: ' || TO_CHAR(v_principal, '$9,999.99'));
    DBMS_OUTPUT.PUT_LINE('Interest Rate: ' || (v_interest_rate * 100) || '%');
    DBMS_OUTPUT.PUT_LINE('Years: ' || v_years);
    DBMS_OUTPUT.PUT_LINE('Final Amount: ' || v_formatted_amount);
END;
/
```

---

## 2.8 Key Points Summary

✅ **Lexical Units**: Keywords, identifiers, literals, delimiters, comments, operators  
✅ **String Functions**: SUBSTR, LENGTH, UPPER, LOWER, TRIM, INSTR  
✅ **Numeric Functions**: ROUND, TRUNC, ABS, MOD, POWER, SQRT  
✅ **Date Functions**: SYSDATE, MONTHS_BETWEEN, ADD_MONTHS, TRUNC  
✅ **Implicit Conversion**: Automatic when types are compatible  
✅ **Explicit Conversion**: TO_CHAR, TO_NUMBER, TO_DATE  
✅ **Nested Blocks**: Provide local scope for variables  
✅ **Labels**: Qualify variables and control flow  
✅ **Code Style**: Consistent indentation, naming, and comments  

---

## 2.9 Common Mistakes to Avoid

❌ **Mistake**: Assuming implicit conversion always works  
```plsql
-- May fail with invalid number
DECLARE
    v_text VARCHAR2(10) := 'ABC123';
    v_number NUMBER;
BEGIN
    v_number := v_text;  -- ERROR: Cannot convert 'ABC123'
END;
```

✅ **Correct**: Use explicit conversion with error handling  
```plsql
DECLARE
    v_text VARCHAR2(10) := '12345';
    v_number NUMBER;
BEGIN
    v_number := TO_NUMBER(v_text);
END;
```

❌ **Mistake**: Shadowing variables without tracking  
```plsql
-- Confusing which v_value is used
DECLARE
    v_value NUMBER := 10;
BEGIN
    DECLARE
        v_value NUMBER := 20;  -- Shadow
    BEGIN
        -- Which v_value is this?
        DBMS_OUTPUT.PUT_LINE(v_value);
    END;
END;
```

✅ **Correct**: Use labels for clarity  
```plsql
<<outer>>
DECLARE
    v_value NUMBER := 10;
BEGIN
    <<inner>>
    DECLARE
        v_value NUMBER := 20;
    BEGIN
        DBMS_OUTPUT.PUT_LINE(inner.v_value);  -- Clear which one
        DBMS_OUTPUT.PUT_LINE(outer.v_value);
    END inner;
END outer;
```
