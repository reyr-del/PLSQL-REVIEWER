# 1. Declaring PL/SQL Variables

## Overview
Variables are named data storage locations that hold values throughout PL/SQL program execution. Understanding variable declaration, naming conventions, and data types is fundamental to PL/SQL programming.

---

## 1.1 Valid and Invalid Identifiers

### Rules for Valid Identifiers

| Rule | Description | Example |
|------|-------------|----------|
| Start Character | Must start with letter (A-Z, a-z) or underscore (_) | `v_age`, `_name`, `salary` |
| Characters | Can contain letters, digits (0-9), underscores, and dollar signs | `emp_id_1`, `sal$`, `v_2024_val` |
| Length | Maximum 30 characters | `v_employee_salary_total` |
| Case | NOT case-sensitive (treated as uppercase) | `v_name` = `V_NAME` = `v_NaMe` |
| Reserved Words | Cannot be PL/SQL reserved words | ❌ `SELECT`, `FROM`, `WHERE` |
| Uniqueness | Must be unique within scope | Each variable needs unique name |

### Valid Identifiers ✅

```plsql
DECLARE
    v_salary          NUMBER;        -- Standard naming convention
    employee_name     VARCHAR2(50);  -- Uses underscore
    emp_id_001        NUMBER;        -- Contains digits
    _private_var      NUMBER;        -- Starts with underscore
    salary$amount     NUMBER;        -- Contains dollar sign
BEGIN
    NULL;
END;
/
```

### Invalid Identifiers ❌

```plsql
DECLARE
    -- 123salary      NUMBER;    -- ERROR: Cannot start with digit
    -- v-salary       NUMBER;    -- ERROR: Cannot contain hyphen
    -- emp name       NUMBER;    -- ERROR: Cannot contain space
    -- SELECT         NUMBER;    -- ERROR: Reserved word
    -- v_salary-2024  NUMBER;    -- ERROR: Invalid character
BEGIN
    NULL;
END;
/
```

---

## 1.2 Uses of Variables

### Why Use Variables?

1. **Store Data**: Hold values retrieved from database or user input
2. **Manipulate Data**: Perform calculations and transformations
3. **Control Flow**: Use in conditional statements
4. **Pass Values**: Between procedures and functions
5. **Temporary Storage**: Hold intermediate results

### Example: Variable Uses

```plsql
DECLARE
    -- Storing data
    v_employee_name    VARCHAR2(100);
    v_salary           NUMBER;
    
    -- Calculation purposes
    v_annual_bonus     NUMBER;
    v_total_salary     NUMBER;
    
    -- Control flow
    v_status           VARCHAR2(20);
    
BEGIN
    -- Store data
    v_employee_name := 'John Smith';
    v_salary := 50000;
    
    -- Manipulate data
    v_annual_bonus := v_salary * 0.10;        -- 10% bonus
    v_total_salary := v_salary + v_annual_bonus;
    
    -- Use in control flow
    IF v_total_salary > 60000 THEN
        v_status := 'HIGH EARNER';
    ELSE
        v_status := 'STANDARD';
    END IF;
    
    DBMS_OUTPUT.PUT_LINE(v_employee_name || ' - ' || v_status);
END;
/
```

---

## 1.3 Variable Declaration and Initialization

### Syntax

```plsql
DECLARE
    identifier [CONSTANT] datatype [NOT NULL] [:= initial_value];
BEGIN
    -- Executable statements
END;
/
```

### Components

| Component | Purpose | Required? |
|-----------|---------|----------|
| identifier | Variable name | Yes |
| CONSTANT | Makes variable unchangeable | No |
| datatype | Data type (VARCHAR2, NUMBER, etc.) | Yes |
| NOT NULL | Variable must have a value | No |
| := | Assignment operator (initialization) | No |
| initial_value | Default value at declaration | No |

### Examples

#### Basic Declaration (No Initialization)
```plsql
DECLARE
    v_name VARCHAR2(50);           -- Declared, NULL initially
    v_age NUMBER;                  -- Declared, NULL initially
    v_hire_date DATE;              -- Declared, NULL initially
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_name);  -- Prints nothing (NULL)
END;
/
```

#### Declaration with Initialization
```plsql
DECLARE
    v_name VARCHAR2(50) := 'John';         -- Initialized with string
    v_age NUMBER := 30;                     -- Initialized with number
    v_salary NUMBER := 50000.50;            -- Decimal number
    v_hire_date DATE := SYSDATE;            -- Current system date
    v_is_active BOOLEAN := TRUE;            -- Boolean value
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_name);           -- Prints: John
END;
/
```

#### NOT NULL Constraint
```plsql
DECLARE
    v_employee_id NUMBER NOT NULL := 1001;  -- Must have value
    v_name VARCHAR2(50) NOT NULL := 'Default';
BEGIN
    -- v_employee_id := NULL;  -- ERROR: NOT NULL constraint
    v_employee_id := 1002;      -- OK: Valid assignment
END;
/
```

#### CONSTANT Declaration
```plsql
DECLARE
    c_pi CONSTANT NUMBER := 3.14159;       -- Cannot be changed
    c_company_name CONSTANT VARCHAR2(50) := 'TechCorp';
    c_max_salary CONSTANT NUMBER NOT NULL := 150000;
BEGIN
    DBMS_OUTPUT.PUT_LINE(c_pi);            -- Prints: 3.14159
    -- c_pi := 3.14;                       -- ERROR: Cannot change constant
END;
/
```

---

## 1.4 Bind Variables

### What are Bind Variables?

Bind variables are variables created in SQL*Plus/SQL Developer that can be referenced in PL/SQL blocks. They persist beyond the current execution.

### Creating Bind Variables

```sql
-- Syntax
VARIABLE variable_name datatype;

-- Examples
VARIABLE v_emp_name VARCHAR2(50);
VARIABLE v_emp_id NUMBER;
VARIABLE v_salary NUMBER;
```

### Using Bind Variables

```sql
VARIABLE v_emp_name VARCHAR2(50);
VARIABLE v_salary NUMBER;

/  -- Execute the block
BEGIN
    :v_emp_name := 'John Smith';
    :v_salary := 75000;
    DBMS_OUTPUT.PUT_LINE('Employee: ' || :v_emp_name);
    DBMS_OUTPUT.PUT_LINE('Salary: $' || :v_salary);
END;
/

-- Access the bind variable
PRINT v_emp_name;
PRINT v_salary;
```

### Bind Variable Example

```sql
VARIABLE p_employee_id NUMBER;
VARIABLE p_employee_name VARCHAR2(50);

DECLARE
    v_salary NUMBER;
BEGIN
    -- Set bind variables
    :p_employee_id := 101;
    :p_employee_name := 'Alice Johnson';
    
    -- Use in SELECT statement
    SELECT salary INTO v_salary
    FROM employees
    WHERE employee_id = :p_employee_id;
    
    DBMS_OUTPUT.PUT_LINE('Name: ' || :p_employee_name);
    DBMS_OUTPUT.PUT_LINE('Salary: ' || v_salary);
END;
/

PRINT p_employee_id;
PRINT p_employee_name;
```

### Differences: Local vs Bind Variables

| Aspect | Local Variable | Bind Variable |
|--------|---|---|
| Scope | Within PL/SQL block only | Across multiple blocks |
| Declaration | DECLARE section | VARIABLE command |
| Prefix | None (v_) | Colon (:) |
| Persistence | Expires after block ends | Persists in session |
| Session Level | Block scope | Session scope |
| Usage | Internal processing | Input/output with users |

---

## 1.5 Data Types

### Scalar Data Types

#### VARCHAR2
```plsql
DECLARE
    v_employee_name VARCHAR2(50) := 'John Smith';
    v_address VARCHAR2(100);
    v_description VARCHAR2(4000);  -- Up to 4000 characters
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_employee_name);
END;
/
```

#### NUMBER
```plsql
DECLARE
    v_salary NUMBER;                    -- Any number
    v_percentage NUMBER(3,2);           -- 3 digits, 2 decimals (9.99)
    v_age NUMBER(3);                    -- 3 digits (0-999)
    v_count NUMBER(10,0);               -- 10 digits, no decimals
BEGIN
    v_salary := 50000.75;
    v_percentage := 9.99;
    v_age := 25;
    DBMS_OUTPUT.PUT_LINE(v_salary);
END;
/
```

#### DATE
```plsql
DECLARE
    v_hire_date DATE := SYSDATE;        -- Current system date
    v_birth_date DATE := '15-JAN-1990'; -- Literal date
    v_start_date DATE;
BEGIN
    v_start_date := TO_DATE('2024-01-15', 'YYYY-MM-DD');
    DBMS_OUTPUT.PUT_LINE(v_hire_date);
END;
/
```

#### TIMESTAMP
```plsql
DECLARE
    v_created_time TIMESTAMP := SYSTIMESTAMP;
    v_event_time TIMESTAMP WITH TIME ZONE;
BEGIN
    DBMS_OUTPUT.PUT_LINE(v_created_time);
END;
/
```

#### BOOLEAN
```plsql
DECLARE
    v_is_active BOOLEAN := TRUE;
    v_is_manager BOOLEAN := FALSE;
    v_result BOOLEAN;
BEGIN
    IF v_is_active THEN
        DBMS_OUTPUT.PUT_LINE('Employee is active');
    END IF;
END;
/
```

---

## 1.6 %TYPE Attribute

### Purpose
References a column's data type from a table, ensuring variable matches column definition.

### Syntax
```plsql
variable_name table_name.column_name%TYPE;
```

### Example: Without %TYPE (Problematic)
```plsql
DECLARE
    v_emp_id NUMBER(5);               -- Manual type specification
    v_name VARCHAR2(50);              -- If column changes, code breaks
BEGIN
    SELECT employee_id, employee_name
    INTO v_emp_id, v_name
    FROM employees
    WHERE employee_id = 101;
END;
/
```

### Example: With %TYPE (Better)
```plsql
DECLARE
    v_emp_id employees.employee_id%TYPE;           -- Matches column type
    v_name employees.employee_name%TYPE;           -- Matches column type
    v_salary employees.salary%TYPE;                -- Matches column type
BEGIN
    SELECT employee_id, employee_name, salary
    INTO v_emp_id, v_name, v_salary
    FROM employees
    WHERE employee_id = 101;
    
    DBMS_OUTPUT.PUT_LINE('ID: ' || v_emp_id);
    DBMS_OUTPUT.PUT_LINE('Name: ' || v_name);
    DBMS_OUTPUT.PUT_LINE('Salary: ' || v_salary);
END;
/
```

### Benefits of %TYPE

✅ **Automatic Updates**: Column type changes are reflected automatically  
✅ **Type Safety**: Eliminates type mismatch errors  
✅ **Maintainability**: Less code to maintain  
✅ **Consistency**: Always matches database definition  

---

## 1.7 %ROWTYPE Attribute

### Purpose
Defines a record that can hold an entire row from a table.

### Syntax
```plsql
record_name table_name%ROWTYPE;
```

### Example: Fetching Entire Row
```plsql
DECLARE
    v_emp_record employees%ROWTYPE;    -- Entire row structure
BEGIN
    SELECT *
    INTO v_emp_record
    FROM employees
    WHERE employee_id = 101;
    
    DBMS_OUTPUT.PUT_LINE('ID: ' || v_emp_record.employee_id);
    DBMS_OUTPUT.PUT_LINE('Name: ' || v_emp_record.employee_name);
    DBMS_OUTPUT.PUT_LINE('Salary: ' || v_emp_record.salary);
    DBMS_OUTPUT.PUT_LINE('Hire Date: ' || v_emp_record.hire_date);
END;
/
```

### Practical Example: Updating with %ROWTYPE
```plsql
DECLARE
    v_emp_record employees%ROWTYPE;
BEGIN
    -- Fetch employee record
    SELECT * INTO v_emp_record
    FROM employees
    WHERE employee_id = 101;
    
    -- Modify fields
    v_emp_record.salary := v_emp_record.salary * 1.10;  -- 10% raise
    v_emp_record.last_update_date := SYSDATE;
    
    -- Update back to database
    UPDATE employees
    SET ROW = v_emp_record
    WHERE employee_id = v_emp_record.employee_id;
    
    COMMIT;
END;
/
```

### %TYPE vs %ROWTYPE

| Feature | %TYPE | %ROWTYPE |
|---------|-------|----------|
| Purpose | Single column type | Entire row structure |
| Usage | Individual variables | Record structure |
| Syntax | table.column%TYPE | table%ROWTYPE |
| Fields | Single value | Multiple fields |
| Access | Direct variable | variable.field notation |

---

## 1.8 Practice Scenarios

### Scenario 1: Employee Information Storage
```plsql
DECLARE
    -- Using %TYPE for individual columns
    v_emp_id employees.employee_id%TYPE;
    v_emp_name employees.employee_name%TYPE;
    v_emp_salary employees.salary%TYPE;
    v_hire_date employees.hire_date%TYPE;
    
    -- Calculated field
    v_annual_bonus NUMBER(10,2);
    
BEGIN
    -- Get employee details
    SELECT employee_id, employee_name, salary, hire_date
    INTO v_emp_id, v_emp_name, v_emp_salary, v_hire_date
    FROM employees
    WHERE employee_id = 101;
    
    -- Calculate bonus
    v_annual_bonus := v_emp_salary * 0.15;
    
    -- Display results
    DBMS_OUTPUT.PUT_LINE('Employee ID: ' || v_emp_id);
    DBMS_OUTPUT.PUT_LINE('Name: ' || v_emp_name);
    DBMS_OUTPUT.PUT_LINE('Salary: $' || v_emp_salary);
    DBMS_OUTPUT.PUT_LINE('Hire Date: ' || v_hire_date);
    DBMS_OUTPUT.PUT_LINE('Annual Bonus (15%): $' || v_annual_bonus);
END;
/
```

### Scenario 2: Using %ROWTYPE for Complete Record
```plsql
DECLARE
    v_employee employees%ROWTYPE;
BEGIN
    -- Fetch complete employee record
    SELECT * INTO v_employee
    FROM employees
    WHERE employee_id = 101;
    
    -- Create a backup record
    INSERT INTO employee_backup
    VALUES v_employee;
    
    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Employee ' || v_employee.employee_name || ' backed up successfully');
END;
/
```

### Scenario 3: Bind Variables for User Input
```sql
VARIABLE p_emp_id NUMBER;
VARIABLE p_new_salary NUMBER;
VARIABLE p_old_salary NUMBER;

DECLARE
    v_emp_record employees%ROWTYPE;
BEGIN
    :p_emp_id := 101;
    
    -- Fetch current salary
    SELECT salary INTO :p_old_salary
    FROM employees
    WHERE employee_id = :p_emp_id;
    
    -- Calculate new salary (10% raise)
    :p_new_salary := :p_old_salary * 1.10;
    
    -- Update in database
    UPDATE employees
    SET salary = :p_new_salary
    WHERE employee_id = :p_emp_id;
    
    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Salary updated from $' || :p_old_salary || ' to $' || :p_new_salary);
END;
/

PRINT p_old_salary;
PRINT p_new_salary;
```

---

## 1.9 Key Points Summary

✅ **Valid Identifiers**: Start with letter/underscore, max 30 characters, unique within scope  
✅ **Variable Declaration**: Declared in DECLARE section with optional initialization  
✅ **NOT NULL Constraint**: Forces variable to always have a value  
✅ **CONSTANT**: Variables that cannot be changed  
✅ **%TYPE**: References column data type from table  
✅ **%ROWTYPE**: Creates record structure matching entire table row  
✅ **Bind Variables**: Session-level variables prefixed with colon (:)  
✅ **Data Types**: VARCHAR2, NUMBER, DATE, TIMESTAMP, BOOLEAN, and more  

---

## 1.10 Common Mistakes to Avoid

❌ **Mistake**: Using reserved words as identifiers  
```plsql
-- WRONG
DECLARE
    SELECT VARCHAR2(50);  -- SELECT is reserved
BEGIN
    NULL;
END;
```

✅ **Correct**:
```plsql
DECLARE
    v_select VARCHAR2(50);
BEGIN
    NULL;
END;
```

❌ **Mistake**: Not initializing NOT NULL variables  
```plsql
-- WRONG
DECLARE
    v_id NUMBER NOT NULL;  -- Must initialize
BEGIN
    NULL;
END;
```

✅ **Correct**:
```plsql
DECLARE
    v_id NUMBER NOT NULL := 1;
BEGIN
    NULL;
END;
```

❌ **Mistake**: Hard-coding data types instead of using %TYPE  
```plsql
-- WRONG (brittle code)
DECLARE
    v_salary NUMBER(10,2);
BEGIN
    NULL;
END;
```

✅ **Correct**:
```plsql
DECLARE
    v_salary employees.salary%TYPE;  -- Always matches column
BEGIN
    NULL;
END;
```
