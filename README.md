
# 🚀 API Automation Framework - Rest Assured (Java)

> Comprehensive API Test Automation Framework using **Rest Assured**, **TestNG**, and **Maven** with CRUD operations for **Restful Booker** APIs.

![Java](https://img.shields.io/badge/Java-22+-orange.svg)
![Maven](https://img.shields.io/badge/Maven-Build-red.svg)
![TestNG](https://img.shields.io/badge/TestNG-Framework-green.svg)
![RestAssured](https://img.shields.io/badge/RestAssured-API%20Testing-blue.svg)
![Allure](https://img.shields.io/badge/Allure-Reporting-purple.svg)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red.svg)

## 👨‍💻 Author

**Pramod Dutta**

---

## 📌 Project Overview

This framework demonstrates end-to-end API Automation using Rest Assured with:

✅ CRUD Operations for Restful Booker APIs
✅ TestNG Execution Suite
✅ Hybrid Framework Design
✅ CI/CD Integration with Jenkins
✅ Allure Reporting
✅ Data-Driven Testing Support
✅ Logging and Assertions
✅ Parallel Execution Support

---

## 🏗️ Tech Stack

| Technology        | Purpose                         |
| ----------------- | ------------------------------- |
| ☕ Java (JDK 22+)  | Programming Language            |
| 🔗 Rest Assured   | API Automation                  |
| 🧪 TestNG         | Test Execution Framework        |
| 📦 Maven          | Build Management                |
| 📊 Apache POI     | Excel Data Handling             |
| ✅ AssertJ         | Advanced Assertions             |
| 🔄 Jackson & Gson | Serialization / Deserialization |
| 📝 Log4j          | Logging                         |
| 📈 Allure Report  | Reporting                       |
| ⚙️ Jenkins        | CI/CD Integration               |

---

## 📂 Framework Architecture

### Hybrid Framework Structure

![Framework Architecture](https://github.com/PramodDutta/APIAutomationFramworkATB6x/assets/1409610/98bbc62d-7837-4bdc-900b-b214c675af6d)

### Project Structure

```text
src
├── main
│   ├── java
│   └── resources
│
├── test
│   ├── java
│   │   ├── tests
│   │   ├── modules
│   │   ├── listeners
│   │   └── utils
│   │
│   └── resources
│
reports
allure-results
allure-report
testng.xml
pom.xml
```

---

## 📸 Framework Execution

### Test Execution

```bash
mvn test -Dsurefire.suiteXmlFiles=testng.xml
```

![Execution Screenshot](https://github.com/PramodDutta/APIAutomationRestAssured/assets/1409610/69f398b3-8798-4fba-a091-3b1e321dcc7d)

---

## 🚀 Running Tests

### 1️⃣ Configure Maven Surefire Plugin

Add the following plugin to your `pom.xml`:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.3.0</version>

            <configuration>
                <suiteXmlFiles>
                    <suiteXmlFile>${suiteXmlFile}</suiteXmlFile>
                </suiteXmlFiles>
            </configuration>

        </plugin>
    </plugins>
</build>
```

### 2️⃣ Execute Test Suite

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

---

## ⚡ Parallel Execution

Enable parallel execution in your `testng.xml`:

```xml
<suite name="All Test Suite"
       parallel="methods"
       thread-count="2">
```

Run:

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

---

## 🔄 Integration Test Execution

### Complete Booking Lifecycle

✔ Create Token
✔ Create Booking
✔ Update Booking
✔ Get Booking
✔ Delete Booking

Execute:

```bash
mvn clean test -DsuiteXmlFile=testng-integration.xml
```

---

## 📊 Allure Reporting

### Install Allure

#### macOS

```bash
brew install allure
```

#### Verify Installation

```bash
allure --version
```

---

### Add Dependency

```xml
<dependency>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-testng</artifactId>
    <version>2.13.0</version>
</dependency>
```

### Add Maven Plugin

```xml
<plugin>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-maven</artifactId>
    <version>2.10.0</version>

    <configuration>
        <reportVersion>2.13.0</reportVersion>
    </configuration>
</plugin>
```

---

### Generate Report

```bash
allure generate target/allure-results --clean -o allure-report
```

### Open Report

```bash
allure open allure-report
```

### Quick Launch

```bash
allure serve allure-results
```

![Allure Report](https://github.com/PramodDutta/APIAutomationFramworkATB6x/assets/1409610/79ba2093-a1b7-4b36-ba16-9a6827af7afe)

---

## ⚙️ CI/CD Pipeline

Framework supports Jenkins Pipeline integration.

### Jenkins Execution

![Jenkins Pipeline](https://github.com/PramodDutta/APIAutomationRestAssured/assets/1409610/2d58bf82-0ffb-4fcb-a2d9-cf26920fa7b5)

### Sample Command

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

---

## 🎯 API Test Coverage

### CRUD Operations

| Operation            | Status |
| -------------------- | ------ |
| Create Booking       | ✅      |
| Get Booking          | ✅      |
| Update Booking       | ✅      |
| Delete Booking       | ✅      |
| Authentication Token | ✅      |

---

## 📝 Postman Practice Assignments

### Assignment 1 - Restful Booker

#### Scenario 1

* Create Booking
* Update Booking Name
* Get Booking by ID
* Verify Response

#### Scenario 2

* Create Booking
* Delete Booking
* Verify using GET Request

#### Scenario 3

* Fetch Existing Booking
* Update Booking
* Verify Updated Data

#### Scenario 4

* Create Booking
* Delete Booking

#### Scenario 5

* Invalid Payload Testing
* Wrong JSON Validation

#### Scenario 6

* Update Deleted Booking
* Verify Error Response

---

## 🧪 Validation Checklist

### Verify

* ✅ Response Body
* ✅ Status Code
* ✅ Response Headers
* ✅ Schema Validation
* ✅ Authentication
* ✅ Business Logic

---

## 📚 Future Enhancements

* 🔹 Docker Support
* 🔹 GitHub Actions Integration
* 🔹 Extent Reports
* 🔹 Contract Testing
* 🔹 API Mocking
* 🔹 Database Validation
* 🔹 Environment Profiles

---

## ⭐ If this project helped you

Give it a ⭐ on GitHub and share it with fellow Automation Engineers.

---

### Happy Testing 🚀

