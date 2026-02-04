## 📘 Generate First Maven Project Using Maven CLI (Study Notes)

---

## 🔹 Overview

In this lecture, we learned:

* Maven Central Repository
* Creating Maven Project using Command Line
* Understanding Project Structure
* Understanding POM.xml
* Importing Maven Project into Eclipse

---

## 🔹 Maven Central Repository

### ✔ What is Maven Central Repository?

* It is a **central storage** that contains:

  * Open-source libraries
  * Third-party dependencies
  * Different versions of libraries

👉 Maven automatically downloads dependencies from this repository.

---

### ✔ How to Use Maven Repository

1. Open Google
2. Search **Maven Central Repository**
3. Search required library (Example: Apache POI, Selenium, JUnit)
4. Select required version
5. Copy dependency details
6. Add dependency into **POM.xml**

---

### ✔ Dependency Structure Example

```xml
<dependency>
   <groupId>org.apache.poi</groupId>
   <artifactId>poi</artifactId>
   <version>4.0.0</version>
</dependency>
```

---

## 🔹 Step 1: Verify Maven Installation

Run command:

```
mvn -version
```

👉 Displays installed Maven version.

---

## 🔹 Step 2: Generate Maven Project Using CLI

Run command:

```
mvn archetype:generate
```

---

### ✔ What This Command Does?

* Downloads project templates
* Downloads required plugins
* Creates basic Maven project structure

---

## 🔹 Step 3: Provide Project Details

During project creation, Maven asks for:

### ✔ Group ID

* Represents **package name**
* Usually company or organization name

Example:

```
com.testing.sample
```

---

### ✔ Artifact ID

* Represents **Project Name**

Example:

```
sample-maven-project
```

---

### ✔ Version

* Project version number
* Default value:

```
1.0-SNAPSHOT
```

---

### ✔ Package Name

* Default same as Group ID

---

### ✔ Confirmation

* Press `Y` to generate project

---

## 🔹 Maven Project Creation Output

After successful creation:

```
BUILD SUCCESS
```

👉 Maven project folder gets created.

---

## 🔹 Maven Project Structure

```
Project Folder
 ├── pom.xml
 └── src
      ├── main
      │    └── java
      └── test
           └── java
```

---

## 🔹 Understanding POM.xml (Heart of Maven Project)

POM.xml contains:

### ✔ Project Identity

* Group ID
* Artifact ID
* Version

---

### ✔ Project Properties

* Encoding details
* Compiler configuration

---

### ✔ Dependencies

* External libraries required for project
* Example: JUnit, Selenium, Apache POI

👉 Default dependency added:

* JUnit (for unit testing)

---

### ✔ Plugins

Examples:

* Maven Clean Plugin
* Maven Compiler Plugin
* Maven Install Plugin
* Maven Deploy Plugin

👉 Plugins help perform build lifecycle tasks.

---

## 🔹 Understanding SRC Folder

### ✔ Main Folder

* Contains **Application / Development Code**

```
src/main/java
```

---

### ✔ Test Folder

* Contains **Unit Testing Code**

```
src/test/java
```

---

## 🔹 Making Maven Project Compatible with Eclipse

Maven CLI project does not contain Eclipse configuration files.

To generate them, run:

```
mvn eclipse:eclipse
```

---

### ✔ What This Command Does?

* Generates Eclipse configuration files:

  * `.project`
  * `.classpath`

---

## 🔹 Import Maven Project into Eclipse

### ✔ Steps

1. Open Eclipse
2. Go to:

   ```
   File → Import
   ```
3. Select:

   ```
   Existing Projects into Workspace
   ```
4. Select Project Folder
5. Click Finish

---

## 🔹 Default Maven Project Output

When project is generated:

* Sample **Hello World Java file** is created
* JUnit dependency automatically added
* Required libraries appear under Reference Libraries

---

## ⭐ Key Takeaways

* Maven Central Repository stores all project dependencies.
* `mvn archetype:generate` creates Maven project.
* POM.xml is the most important file in Maven project.
* Maven automatically manages dependencies and plugins.
* Maven project separates main code and test code.
* `mvn eclipse:eclipse` makes project Eclipse compatible.

---

## 💡 Interview Tips

👉 Difference Between Group ID and Artifact ID

* **Group ID:** Organization or package name
* **Artifact ID:** Project name

---

👉 Common Question:
**Why is POM.xml called heart of Maven project?**

Answer:

> Because it contains project configuration, dependencies, plugins, and build instructions required to run Maven project.

---

## 🚀 Bonus Practical Tip

👉 Always follow naming convention:

* Group ID → Reverse domain format
  Example:

  ```
  com.company.project
  ```

* Artifact ID → Project name
  Example:

  ```
  selenium-framework
  ```

---


