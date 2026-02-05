# 📘 TestNG Annotations – Introduction (Lecture 78)

---

## 🔹 What are TestNG Annotations?

- **TestNG annotations** are special keywords attached to **Java methods**.
- They are used to **control the execution flow** of test cases.
- Annotations define:
  - When a method should execute
  - What role the method plays (setup, test, teardown, etc.)
- All TestNG annotations start with **`@` (at the rate symbol)**.

👉 TestNG annotations are directly attached to **test methods (business logic)**.

---

## 🔹 Purpose of TestNG Annotations

- Control and design **test execution flow**
- Decide:
  - Which code runs first
  - Which code runs last
  - What runs before/after tests, classes, groups, or methods
- Eliminate the need for `main()` method in TestNG tests

---

## 🔹 Basic Structure of TestNG Project

```
Test Suite
 ├── Test Class 1
 │     ├── Test Method 1
 │     ├── Test Method 2
 ├── Test Class 2
 │     ├── Test Method 3
 │     ├── Test Method 4
```

- **Suite** → Contains multiple test classes
- **Test Class** → Java class
- **Test Methods** → Actual test cases

---

## 🔹 @BeforeSuite Annotation

- Executes **before any test case** in the entire test suite.
- Used for **global prerequisites**.

### Examples:
- Database connection setup
- Browser configuration
- Environment setup

---

## 🔹 @AfterSuite Annotation

- Executes **after all test cases** in the suite are completed.
- Used for **global cleanup**.

### Examples:
- Closing DB connection
- Generating final reports
- Clearing resources

---

## 🔹 Key Point – TestNG Execution

- No `main()` method is required.
- Methods run automatically based on annotations.
- Execution is done via:
  - Right-click → Run as → **TestNG Test**

---

## 🔹 Importing TestNG Annotations

- Every annotation must be imported from:

```java
org.testng.annotations
```

- Best practice:

```java
import org.testng.annotations.*;
```

---

## 🔹 @BeforeTest Annotation

- Executes **before a specific test class**.
- Runs once before all test methods of that class.

### Use case:
- Class-level setup

---

## 🔹 @AfterTest Annotation

- Executes **after all test methods** of a test class are executed.
- Used for class-level cleanup.

---

## 🔹 Difference: @BeforeSuite vs @BeforeTest

| Annotation | Execution Level |
|----------|----------------|
| @BeforeSuite | Once before entire suite |
| @BeforeTest | Before each test class |

---

## 🔹 @BeforeGroups Annotation

- Executes **before a specific test group**.
- Groups are logical categories of test cases.

### Common groups:
- Smoke
- Regression
- Sanity
- Functional
- End-to-End

---

## 🔹 @AfterGroups Annotation

- Executes **after all test cases of a group** are completed.

---

## 🔹 @BeforeMethod Annotation

- Executes **before every test method**.
- Runs before each `@Test`.

### Use cases:
- Browser launch
- Test data initialization
- Pre-test logging

---

## 🔹 @AfterMethod Annotation

- Executes **after every test method**.
- Runs after each `@Test`.

### Use cases:
- Clearing logs
- Closing browser
- Memory cleanup

---

## 🔹 @DataProvider Annotation

- Used for **data-driven testing**.
- Supplies multiple sets of data to a test method.
- Test method must reference the data provider by name.

👉 One test method → multiple executions with different data.

---

## 🔹 @Listeners Annotation

- Attached at **class level**, not method level.
- Used for:
  - Capturing events
  - Logging
  - Reporting
  - Screenshot on failure

---

## 🔹 @Parameters Annotation

- Used to pass **key–value data** from TestNG configuration.
- Similar to Java `Properties` file.
- Values are typically defined in **TestNG XML file**.

---

## 🔹 @Test Annotation (Most Important)

- Marks a method as a **test case**.
- Every test method **must** have `@Test`.

```java
@Test
public void loginTest() {
    // test logic
}
```

---

## ⭐ Summary – Important Annotations

| Annotation | Purpose |
|----------|--------|
| @BeforeSuite | Before entire suite |
| @AfterSuite | After entire suite |
| @BeforeTest | Before test class |
| @AfterTest | After test class |
| @BeforeGroups | Before test group |
| @AfterGroups | After test group |
| @BeforeMethod | Before each test |
| @AfterMethod | After each test |
| @DataProvider | Data-driven testing |
| @Listeners | Test event handling |
| @Parameters | External data input |
| @Test | Defines test case |

---

## 💡 Interview Tip

👉 **Execution flow control is the biggest advantage of TestNG over JUnit.**  
TestNG provides:
- Better lifecycle control
- Parallel execution
- Grouping
- Data-driven testing

---
