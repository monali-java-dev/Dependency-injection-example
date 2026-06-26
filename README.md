# Dependency Injection Example (Core Java)

## 📌 Project Overview

This project demonstrates the **Dependency Injection (DI)** concept using **Core Java**.

The application shows how one class depends on another class through an interface. Instead of creating dependent objects inside the class, the dependency is injected from outside, resulting in **Loose Coupling** and making the code easier to maintain and extend.

---

## 🚀 Features

* Core Java Implementation
* Dependency Injection
* Interface-Based Programming
* Loose Coupling
* Runtime Polymorphism
* Object Collaboration

---

## 🛠 Technologies Used

* Java
* Eclipse IDE
* Git
* GitHub

---

## 📂 Project Structure

```text
src
 └── com.demo
      ├── IPayment.java
      ├── UpiPayment.java
      ├── DebitCardPayment.java
      ├── CreditCardPayment.java
      ├── PaymentService.java
      └── Test.java
```

---

## 🔄 Dependency Injection Flow

```text
          IPayment
              ▲
      ┌───────┼────────┐
      │       │        │
      ▼       ▼        ▼
UpiPayment  DebitCard  CreditCard
      │
      ▼
PaymentService
      │
      ▼
doPayment()
```

---

## 📚 Concepts Covered

* Dependency Injection
* Loose Coupling
* Interface
* Abstraction
* Runtime Polymorphism
* Object-Oriented Programming (OOP)

---

## ▶️ How to Run

1. Clone the repository.
2. Open the project in Eclipse or IntelliJ IDEA.
3. Run the `Test.java` file.
4. Observe the output for different payment implementations.

---

## 📸 Sample Output

```text
payment is completed using upiPayment
Payment Completed

payment successfully using debitcard payment
Payment Completed

payment successfully debit using creditcardPayment
Payment Completed
```

---

## 👩‍💻 Author

**Monali Babasaheb Palve**
