# PL/SQL Comprehensive Reviewer & Study Guide

## 📚 Complete Package for Oracle PL/SQL Certification

This comprehensive reviewer covers all essential PL/SQL topics with detailed explanations, real-world examples, and practice scenarios.

### 📖 Table of Contents

1. **[Declaring PL/SQL Variables](./01-declaring-variables.md)**
   - Valid and Invalid Identifiers
   - Variable Declaration and Initialization
   - Bind Variables
   - Data Types and %TYPE/%ROWTYPE Attributes

2. **[Writing Executable Statements](./02-executable-statements.md)**
   - Lexical Units in PL/SQL
   - Built-in SQL Functions
   - Data Type Conversions (Implicit & Explicit)
   - Nested Blocks and Variable Qualification
   - Code Readability and Indentation

3. **[Writing SQL in PL/SQL](./03-sql-in-plsql.md)**
   - DML Statements
   - Transaction Control
   - INTO Clause

4. **[Writing Control Structures](./04-control-structures.md)**
   - IF Statements
   - CASE Statements and Expressions
   - Loop Types (LOOP, WHILE, FOR)
   - EXIT and CONTINUE Statements

5. **[Working with Composite Data Types](./05-composite-data-types.md)**
   - User-Defined Records
   - %ROWTYPE Records
   - INDEX BY Tables and Collections
   - Records vs Collections
   - Initialization of Collections

6. **[Using Explicit Cursors](./06-explicit-cursors.md)**
   - Implicit vs Explicit Cursors
   - SQL Cursor Attributes
   - Cursor Declaration and Control
   - Cursor FOR Loops
   - Cursors with Parameters
   - FOR UPDATE and WHERE CURRENT OF

7. **[Handling Exceptions](./07-exception-handling.md)**
   - Exception Definition
   - Predefined Exceptions
   - User-Defined Exceptions
   - Exception Propagation
   - Exception Handling Best Practices

8. **[Using PL/SQL Subprograms](./08-subprograms.md)**
   - Anonymous Blocks vs Subprograms
   - Procedure Creation and Invocation
   - Benefits of Subprograms

9. **[Creating Procedures and Parameters](./09-procedures.md)**
   - Procedure Syntax
   - IN, OUT, IN OUT Parameters
   - Named Notation
   - Creating, Invoking, Removing Procedures
   - Exception Handling in Procedures

10. **[Creating Functions](./10-functions.md)**
    - Procedure vs Function Differences
    - Function Syntax and Usage
    - Function Creation, Invocation, Removal
    - Return Values

11. **[Creating Packages](./11-packages.md)**
    - Package Benefits and Components
    - Package Specification and Body
    - Package Subprogram Invocation
    - Overloading and Forward Declarations
    - ACCESSIBLE BY Clause

12. **[Working with Packages](./12-working-packages.md)**
    - Package Types and Variables
    - Packaged Constants and Functions in SQL
    - ACCESSIBLE BY Restriction
    - Package Information and Management

13. **[Using Dynamic SQL](./13-dynamic-sql.md)**
    - SQL Execution Flow
    - Native Dynamic SQL (NDS)
    - EXECUTE IMMEDIATE
    - Binding PL/SQL Types

14. **[Design Considerations for PL/SQL Code](./14-design-considerations.md)**
    - Standard Constants and Exceptions
    - Local Subprograms
    - Run-time Privileges
    - Autonomous Transactions
    - NOCOPY Hint
    - Bulk Binding and RETURNING Clause

15. **[Creating Compound, DDL, and Event Database Triggers](./15-triggers.md)**
    - Trigger Types and Uses
    - DDL Triggers
    - System Event Triggers
    - Trigger Syntax and Examples

16. **[Using the PL/SQL Compiler](./16-compiler.md)**
    - PL/SQL Compiler Features
    - Compiler Initialization Parameters
    - Compile Time Warnings

17. **[Managing PL/SQL Code](./17-code-management.md)**
    - Conditional Compilation
    - Code-Based Access Control
    - ACCESSIBLE BY Clause
    - Deprecation

18. **[Managing Dependencies](./18-dependencies.md)**
    - Procedural Dependencies
    - Dependency Tracking
    - Invalid Objects

### 🎯 How to Use This Reviewer

1. **Study by Topic**: Go through each markdown file in order
2. **Learn Concepts**: Read explanations with syntax diagrams
3. **Practice Examples**: Copy and run the code examples
4. **Apply Scenarios**: Work through real-world practice scenarios
5. **Review Summaries**: Check the key points at the end of each section

### 📝 Key Features

- ✅ **Detailed Explanations** for every concept
- ✅ **Real Code Examples** you can copy and test
- ✅ **Practical Scenarios** simulating real-world situations
- ✅ **Common Mistakes** to avoid
- ✅ **Quick Reference Tables** for fast lookup
- ✅ **Practice Questions** with solutions

### 🚀 Quick Start Example

```plsql
-- Your first PL/SQL block
DECLARE
    v_name VARCHAR2(50) := 'PL/SQL';
    v_version NUMBER := 21;
BEGIN
    DBMS_OUTPUT.PUT_LINE('Welcome to ' || v_name || ' ' || v_version);
END;
/
```

### 📋 Topics Covered at a Glance

| Topic | File | Difficulty |
|-------|------|------------|
| Variables & Identifiers | 01 | Beginner |
| Executable Statements | 02 | Beginner |
| SQL in PL/SQL | 03 | Beginner |
| Control Structures | 04 | Intermediate |
| Composite Data Types | 05 | Intermediate |
| Explicit Cursors | 06 | Intermediate |
| Exception Handling | 07 | Intermediate |
| Subprograms | 08 | Advanced |
| Procedures | 09 | Advanced |
| Functions | 10 | Advanced |
| Packages | 11-12 | Advanced |
| Dynamic SQL | 13 | Advanced |
| Design Considerations | 14 | Advanced |
| Triggers | 15 | Advanced |
| Compiler | 16 | Advanced |
| Code Management | 17 | Advanced |
| Dependencies | 18 | Advanced |

---

**Last Updated**: May 2026  
**Status**: Complete Comprehensive Guide  
**Level**: Suitable for Oracle PL/SQL Certification Preparation
