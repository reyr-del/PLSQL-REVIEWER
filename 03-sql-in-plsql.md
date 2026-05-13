# 3. Writing SQL in PL/SQL

## Overview
This section covers how to embed SQL statements (DML and transaction control) within PL/SQL blocks, use the INTO clause, and manage data modification.

---

## 3.1 DML Statements in PL/SQL

### What is DML?

Data Manipulation Language (DML) statements modify data in the database:
- **SELECT**: Retrieve data
- **INSERT**: Add new rows
- **UPDATE**: Modify existing rows
- **DELETE**: Remove rows

### SELECT Statement

#### Basic SELECT with INTO
```plsql
DECLARE
    v_employee_name employees.employee_name%TYPE;
    v_salary employees.salary%TYPE;
BEGIN
    -- Fetch single row
    SELECT employee_name, salary
    INTO v_employee_name, v_salary
    FROM employees
    WHERE employee_id = 101;
    
    DBMS_OUTPUT.PUT_LINE('Name: ' || v_employee_name);
    DBMS_OUTPUT.PUT_LINE('Salary: ' || v_salary);
END;
/
```

#### SELECT with %ROWTYPE
```plsql
DECLARE
    v_employee employees%ROWTYPE;
BEGIN
    SELECT *
    INTO v_employee
    FROM employees
    WHERE employee_id = 101;
    
    DBMS_OUTPUT.PUT_LINE('ID: ' || v_employee.employee_id);
    DBMS_OUTPUT.PUT_LINE('Name: ' || v_employee.employee_name);
    DBMS_OUTPUT.PUT_LINE('Salary: ' || v_employee.salary);
END;
/
```

### INSERT Statement

#### Basic INSERT
```plsql
DECLARE
    v_emp_id employees.employee_id%TYPE;
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary, hire_date)
    VALUES (999, 'New Employee', 50000, SYSDATE);
    
    DBMS_OUTPUT.PUT_LINE('Employee inserted successfully');
END;
/
```

#### INSERT with RETURNING Clause
```plsql
DECLARE
    v_new_id NUMBER;
    v_new_name VARCHAR2(100);
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (emp_id_seq.NEXTVAL, 'Jane Smith', 55000)
    RETURNING employee_id, employee_name INTO v_new_id, v_new_name;
    
    DBMS_OUTPUT.PUT_LINE('Inserted: ' || v_new_name || ' (ID: ' || v_new_id || ')');
END;
/
```

#### INSERT Multiple Rows
```plsql
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (1001, 'John Smith', 50000);
    
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (1002, 'Jane Doe', 55000);
    
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (1003, 'Bob Johnson', 60000);
    
    DBMS_OUTPUT.PUT_LINE('3 employees inserted');
END;
/
```

### UPDATE Statement

#### Basic UPDATE
```plsql
DECLARE
    v_raise_percent NUMBER := 0.10;  -- 10% raise
    v_affected_rows NUMBER;
BEGIN
    UPDATE employees
    SET salary = salary * (1 + v_raise_percent)
    WHERE department_id = 10;
    
    v_affected_rows := SQL%ROWCOUNT;  -- Get number of updated rows
    DBMS_OUTPUT.PUT_LINE('Updated ' || v_affected_rows || ' employees');
END;
/
```

#### UPDATE with RETURNING
```plsql
DECLARE
    v_old_salary employees.salary%TYPE;
    v_new_salary employees.salary%TYPE;
BEGIN
    SELECT salary INTO v_old_salary
    FROM employees
    WHERE employee_id = 101;
    
    UPDATE employees
    SET salary = salary * 1.15  -- 15% raise
    WHERE employee_id = 101
    RETURNING salary INTO v_new_salary;
    
    DBMS_OUTPUT.PUT_LINE('Old Salary: $' || v_old_salary);
    DBMS_OUTPUT.PUT_LINE('New Salary: $' || v_new_salary);
END;
/
```

### DELETE Statement

#### Basic DELETE
```plsql
BEGIN
    DELETE FROM employees
    WHERE employee_id = 999;
    
    IF SQL%ROWCOUNT = 1 THEN
        DBMS_OUTPUT.PUT_LINE('Employee deleted successfully');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Employee not found');
    END IF;
END;
/
```

#### DELETE with RETURNING
```plsql
DECLARE
    v_deleted_name employees.employee_name%TYPE;
BEGIN
    DELETE FROM employees
    WHERE employee_id = 101
    RETURNING employee_name INTO v_deleted_name;
    
    DBMS_OUTPUT.PUT_LINE('Deleted employee: ' || v_deleted_name);
END;
/
```

---

## 3.2 The INTO Clause

### Purpose of INTO

The INTO clause captures values returned by SELECT statements and assigns them to variables.

### Syntax
```plsql
SELECT column_list
INTO variable_list
FROM table_name
WHERE conditions;
```

### Single Row SELECT

```plsql
DECLARE
    v_emp_id employees.employee_id%TYPE;
    v_emp_name employees.employee_name%TYPE;
    v_salary employees.salary%TYPE;
BEGIN
    -- INTO clause holds returned values
    SELECT employee_id, employee_name, salary
    INTO v_emp_id, v_emp_name, v_salary
    FROM employees
    WHERE employee_id = 101;
    
    DBMS_OUTPUT.PUT_LINE('ID: ' || v_emp_id);
    DBMS_OUTPUT.PUT_LINE('Name: ' || v_emp_name);
    DBMS_OUTPUT.PUT_LINE('Salary: ' || v_salary);
END;
/
```

### INTO with Expressions

```plsql
DECLARE
    v_annual_salary employees.salary%TYPE;
    v_monthly_salary NUMBER;
BEGIN
    -- Can use expressions
    SELECT salary, (salary / 12)
    INTO v_annual_salary, v_monthly_salary
    FROM employees
    WHERE employee_id = 101;
    
    DBMS_OUTPUT.PUT_LINE('Annual: $' || v_annual_salary);
    DBMS_OUTPUT.PUT_LINE('Monthly: $' || v_monthly_salary);
END;
/
```

### INTO with COUNT, SUM, AVG

```plsql
DECLARE
    v_emp_count NUMBER;
    v_avg_salary NUMBER;
    v_total_salary NUMBER;
BEGIN
    -- Aggregate functions with INTO
    SELECT COUNT(*), AVG(salary), SUM(salary)
    INTO v_emp_count, v_avg_salary, v_total_salary
    FROM employees
    WHERE department_id = 10;
    
    DBMS_OUTPUT.PUT_LINE('Count: ' || v_emp_count);
    DBMS_OUTPUT.PUT_LINE('Average Salary: $' || ROUND(v_avg_salary, 2));
    DBMS_OUTPUT.PUT_LINE('Total Salary: $' || v_total_salary);
END;
/
```

### Common INTO Errors

#### ERROR: Too many rows
```plsql
-- WRONG: SELECT returns multiple rows
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE department_id = 10;  -- Multiple rows returned
END;
/
```

✅ **Correct**: Add WHERE clause to return single row
```plsql
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE employee_id = 101;  -- Unique row
END;
/
```

#### ERROR: No data found
```plsql
-- This will raise NO_DATA_FOUND exception
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE employee_id = 99999;  -- No such employee
END;
/
```

✅ **Correct**: Handle the exception
```plsql
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary
    INTO v_salary
    FROM employees
    WHERE employee_id = 101;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Employee not found');
END;
/
```

---

## 3.3 Transaction Control Statements

### COMMIT

Makes changes permanent in the database.

```plsql
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (2001, 'Test Employee', 50000);
    
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (2002, 'Another Employee', 55000);
    
    COMMIT;  -- Both inserts are now permanent
    
    DBMS_OUTPUT.PUT_LINE('Transaction committed successfully');
END;
/
```

### ROLLBACK

Undoes all changes since the last commit.

```plsql
DECLARE
    v_emp_count NUMBER;
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (2001, 'Test Employee', 50000);
    
    DELETE FROM employees
    WHERE employee_id = 101;
    
    SELECT COUNT(*) INTO v_emp_count FROM employees;
    
    IF v_emp_count < 100 THEN
        ROLLBACK;  -- Undo all changes
        DBMS_OUTPUT.PUT_LINE('Transaction rolled back');
    ELSE
        COMMIT;    -- Keep all changes
        DBMS_OUTPUT.PUT_LINE('Transaction committed');
    END IF;
END;
/
```

### SAVEPOINT

Creates a point you can rollback to without rolling back the entire transaction.

```plsql
BEGIN
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (2001, 'Employee 1', 50000);
    
    SAVEPOINT sp1;  -- Save point 1
    
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (2002, 'Employee 2', 55000);
    
    SAVEPOINT sp2;  -- Save point 2
    
    DELETE FROM employees WHERE employee_id = 2001;
    
    -- Rollback to sp2 (keeps Employee 1 and 2, removes delete)
    ROLLBACK TO sp2;
    
    COMMIT;  -- Commit remaining changes
    
    DBMS_OUTPUT.PUT_LINE('Transaction completed with savepoint');
END;
/
```

### Transaction Best Practices

```plsql
DECLARE
    v_emp_id employees.employee_id%TYPE;
    v_result VARCHAR2(100);
BEGIN
    -- Insert new employee
    INSERT INTO employees (employee_id, employee_name, salary)
    VALUES (2001, 'New Employee', 50000)
    RETURNING employee_id INTO v_emp_id;
    
    -- Save point after successful insert
    SAVEPOINT insert_done;
    
    -- Try to update
    UPDATE employees
    SET salary = salary * 1.10
    WHERE employee_id = v_emp_id;
    
    IF SQL%ROWCOUNT = 1 THEN
        COMMIT;  -- All successful
        v_result := 'SUCCESS: Employee created and salary updated';
    ELSE
        ROLLBACK TO insert_done;  -- Rollback update, keep insert
        COMMIT;  -- Commit the insert
        v_result := 'WARNING: Employee created but salary update failed';
    END IF;
    
    DBMS_OUTPUT.PUT_LINE(v_result);
END;
/
```

---

## 3.4 SQL%ROWCOUNT and SQL%FOUND

### SQL%ROWCOUNT

Returns the number of rows affected by the most recent DML statement.

```plsql
DECLARE
    v_rows_updated NUMBER;
BEGIN
    UPDATE employees
    SET salary = salary * 1.05
    WHERE department_id = 10;
    
    v_rows_updated := SQL%ROWCOUNT;
    
    DBMS_OUTPUT.PUT_LINE('Updated ' || v_rows_updated || ' employees');
END;
/
```

### SQL%FOUND

Returns TRUE if DML statement affected one or more rows.

```plsql
DECLARE
    v_emp_id NUMBER := 101;
BEGIN
    UPDATE employees
    SET salary = salary * 1.10
    WHERE employee_id = v_emp_id;
    
    IF SQL%FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Salary updated successfully');
        COMMIT;
    ELSE
        DBMS_OUTPUT.PUT_LINE('Employee not found');
        ROLLBACK;
    END IF;
END;
/
```

---

## 3.5 Practice Scenarios

### Scenario 1: Employee Raise Processing
```plsql
DECLARE
    v_emp_id employees.employee_id%TYPE := 101;
    v_old_salary employees.salary%TYPE;
    v_new_salary employees.salary%TYPE;
    v_raise_amount employees.salary%TYPE;
BEGIN
    -- Get current salary
    SELECT salary INTO v_old_salary
    FROM employees
    WHERE employee_id = v_emp_id;
    
    -- Calculate new salary (15% raise)
    v_new_salary := v_old_salary * 1.15;
    v_raise_amount := v_new_salary - v_old_salary;
    
    -- Update salary
    UPDATE employees
    SET salary = v_new_salary
    WHERE employee_id = v_emp_id;
    
    -- Log the change
    INSERT INTO salary_audit (employee_id, old_salary, new_salary, change_date)
    VALUES (v_emp_id, v_old_salary, v_new_salary, SYSDATE);
    
    COMMIT;
    
    DBMS_OUTPUT.PUT_LINE('Employee ' || v_emp_id);
    DBMS_OUTPUT.PUT_LINE('Old Salary: $' || v_old_salary);
    DBMS_OUTPUT.PUT_LINE('New Salary: $' || v_new_salary);
    DBMS_OUTPUT.PUT_LINE('Raise: $' || v_raise_amount);
END;
/
```

### Scenario 2: Department Summary
```plsql
DECLARE
    v_dept_id NUMBER := 10;
    v_dept_name departments.department_name%TYPE;
    v_emp_count NUMBER;
    v_total_salary NUMBER;
    v_avg_salary NUMBER;
BEGIN
    -- Get department info
    SELECT department_name INTO v_dept_name
    FROM departments
    WHERE department_id = v_dept_id;
    
    -- Get salary statistics
    SELECT COUNT(*), SUM(salary), AVG(salary)
    INTO v_emp_count, v_total_salary, v_avg_salary
    FROM employees
    WHERE department_id = v_dept_id;
    
    DBMS_OUTPUT.PUT_LINE('Department: ' || v_dept_name);
    DBMS_OUTPUT.PUT_LINE('Employees: ' || v_emp_count);
    DBMS_OUTPUT.PUT_LINE('Total Salary: $' || v_total_salary);
    DBMS_OUTPUT.PUT_LINE('Average Salary: $' || ROUND(v_avg_salary, 2));
END;
/
```

### Scenario 3: Bulk Update with Logging
```plsql
DECLARE
    v_raise_percent NUMBER := 0.05;  -- 5% raise
    v_affected_count NUMBER;
    v_timestamp DATE := SYSDATE;
BEGIN
    -- Update all employees in department
    UPDATE employees
    SET salary = salary * (1 + v_raise_percent),
        last_modified_date = v_timestamp
    WHERE department_id = 20;
    
    v_affected_count := SQL%ROWCOUNT;
    
    -- Log the transaction
    INSERT INTO transaction_log (transaction_type, affected_rows, timestamp)
    VALUES ('SALARY_INCREASE', v_affected_count, v_timestamp);
    
    COMMIT;
    
    DBMS_OUTPUT.PUT_LINE('Processed ' || v_affected_count || ' employees');
    DBMS_OUTPUT.PUT_LINE('Raise percentage: ' || (v_raise_percent * 100) || '%');
END;
/
```

---

## 3.6 Key Points Summary

✅ **SELECT INTO**: Retrieves single row and assigns to variables  
✅ **INSERT**: Adds new rows, can use RETURNING clause  
✅ **UPDATE**: Modifies rows, use RETURNING for before/after values  
✅ **DELETE**: Removes rows, can use RETURNING  
✅ **%ROWTYPE**: Use with INTO for entire row retrieval  
✅ **COMMIT**: Makes changes permanent  
✅ **ROLLBACK**: Undoes all changes  
✅ **SAVEPOINT**: Create rollback points within transaction  
✅ **SQL%ROWCOUNT**: Number of rows affected  
✅ **SQL%FOUND**: TRUE if rows were affected  

---

## 3.7 Common Mistakes to Avoid

❌ **Mistake**: Forgetting COMMIT after DML  
```plsql
BEGIN
    INSERT INTO employees VALUES (...);
    -- Missing COMMIT - changes not saved
END;
```

✅ **Correct**: Always include COMMIT when appropriate  
```plsql
BEGIN
    INSERT INTO employees VALUES (...);
    COMMIT;  -- Explicitly commit
END;
```

❌ **Mistake**: SELECT expecting single row returns multiple  
```plsql
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary INTO v_salary
    FROM employees
    WHERE department_id = 10;  -- ERROR: Multiple rows
END;
```

✅ **Correct**: Use cursor for multiple rows or add WHERE clause  
```plsql
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary INTO v_salary
    FROM employees
    WHERE employee_id = 101;  -- Unique row
END;
```

❌ **Mistake**: Not handling NO_DATA_FOUND  
```plsql
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary INTO v_salary
    FROM employees
    WHERE employee_id = 99999;  -- May not exist
END;
```

✅ **Correct**: Handle the exception  
```plsql
DECLARE
    v_salary NUMBER;
BEGIN
    SELECT salary INTO v_salary
    FROM employees
    WHERE employee_id = 99999;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        v_salary := 0;
END;
```
