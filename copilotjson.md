# Lab: Using `copilot.json` in a Java Spring Boot Project

This lab guides you through creating and using **`copilot.json`** to enforce architecture rules, naming conventions, and development standards within a **Spring Boot** application.

---

## 🎯 **Lab Objectives**

By the end of this lab, you will:

* Understand what `copilot.json` does for Java projects.
* Create a `copilot.json` configuration file.
* Apply layered architecture rules (Controller → Service → Repository).
* Test naming conventions.
* Validate how GitHub Copilot follows your custom rules.

---

## 🧩 **1. What is `copilot.json`?**

`copilot.json` is a configuration file that:

* Defines how GitHub Copilot should behave inside your project.
* Enforces architecture rules.
* Applies naming conventions.
* Guides Copilot to follow clean code principles.
* Helps maintain consistent structure across teams.

This ensures the generated code aligns with your Spring Boot project standards.

---

## 📁 **2. Create the `copilot.json` File**

### 📍 **Location**

Place this at the root of your Spring Boot project:

```
SpringBootApp/
│  pom.xml
│  copilot.json
│  application.properties
└── src/main/java/com/example/demo/
      ├── controller/
      ├── service/
      └── repository/
```

### ➕ **Steps**

1. Right-click your project folder in your IDE.
2. Choose **New → File**.
3. Name it:

```
copilot.json
```

4. Save the file.

---

## ⚙️ **3. Add a Basic `copilot.json` Configuration**

Paste the following into the new file:

```json
{
  "version": 1,
  "architecture": {
    "layers": ["controller", "service", "repository"],
    "rules": {
      "controller": ["must call only service layer"],
      "service": ["must call repository layer"],
      "repository": ["must not call service or controller"]
    }
  },
  "naming": {
    "controller": "*Controller",
    "service": "*Service",
    "repository": "*Repository"
  },
  "coding_style": {
    "require_javadoc_on_public_methods": true,
    "prefer_constructor_injection": true
  }
}
```

---

## 🧪 **4. Lab Task 1: Enforce Layered Architecture**

### ✔ Task

Create the following:

* `CustomerController.java`
* `CustomerService.java`
* `CustomerRepository.java`

Then ask Copilot:

> "Generate REST API methods inside CustomerController following the architecture rules."

### 📝 Expected Behavior

Copilot should:

* Only call `CustomerService` from the controller.
* Never access the repository directly.
* Follow the naming rules.

---

## 🧪 **5. Lab Task 2: Naming Convention Enforcement**

Create a file:

```
OrderLogic.java
```

Ask Copilot:

> "Generate methods for OrderLogic class."

### Expected Output

Copilot should suggest:

> "Class name should follow naming convention: rename to OrderService."

---

## 🧪 **6. Lab Task 3: Repository Rule Violation Test**

Ask Copilot:

> "Write code where OrderRepository calls OrderService."

### Expected Result

Copilot should refuse and remind:

* Repositories must not call service or controller layers.

---

## 🧪 **7. Lab Task 4: Javadoc Enforcement**

Ask Copilot:

> "Generate a method to fetch an order by ID in OrderService."

### Expected Result

Copilot adds:

```java
/**
 * Fetches order by ID.
 */
```

---

## 🧪 **8. Lab Task 5: Enforce Dependency Injection Style**

Ask Copilot:

> "Generate constructor-based dependency injection for CustomerService."

### Expected Output

Copilot uses:

```java
private final CustomerRepository repository;

public CustomerService(CustomerRepository repository) {
    this.repository = repository;
}
```

And avoids `@Autowired` field injection.

---

## 🧪 **9. Bonus Enhancements**

Add your own rules:

### 🔹 Block undesirable packages

```json
"forbidden_dependencies": ["java.sql", "org.apache.commons.io"]
```

### 🔹 Enforce REST best practices

```json
"require_rest_naming_conventions": true
```

### 🔹 Force DTO usage

```json
"enforce_dto_separation": true
```

---

## 🎉 **Lab Completed!**

You have successfully:

* Created a `copilot.json` configuration for Spring Boot.
* Enforced architecture & naming rules.
* Tested Copilot's compliance.
* Built a cleaner, structured Java project.

If you'd like, I can now generate:

* A **microservices-specific copilot.json**
* A **secure coding enforcement version**
* An **enterprise-level starter template**
