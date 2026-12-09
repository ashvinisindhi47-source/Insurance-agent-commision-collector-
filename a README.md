# Insurance Agent Commission Collector System

## 📌 Project Overview

The Insurance Agent Commission Collector System is a C++ Object-Oriented Programming (OOP) project that calculates commissions earned by insurance agents based on policies sold. The project demonstrates the use of Inheritance, Virtual Functions, Runtime Polymorphism, Function Overloading, and Constant Data Members.

Different types of insurance agents have different commission rules. The system calculates both first-year and renewal commissions and generates commission reports.

---

## 🎯 Objectives

- Calculate commissions for insurance agents.
- Demonstrate OOP concepts in C++.
- Generate short and detailed commission reports.
- Apply different commission rules for different agent types.

---

## 🚀 Features

- Supports multiple insurance agent types:
  - Life Insurance Agent
  - General Insurance Agent
  - Health Insurance Agent

- Calculates:
  - First-Year Commission
  - Renewal Commission
  - Total Earnings

- Generates:
  - Short Report
  - Detailed Report

- Minimum commission guarantee of ₹500.

---

## 🛠 OOP Concepts Used

### 1. Encapsulation
Data and functions are grouped inside classes.

### 2. Inheritance
Derived classes inherit from the Agent base class.

### 3. Abstraction
Commission calculation is defined through pure virtual functions.

### 4. Polymorphism
Base class pointers call derived class methods at runtime.

### 5. Function Overloading
Multiple versions of report() are implemented.

### 6. Virtual Functions
Different commission calculations are performed based on agent type.

---

## 🏗 Class Structure

```text
                Agent
                  |
      -------------------------
      |           |           |
 LifeAgent   GeneralAgent  HealthAgent
```

---

## 💰 Commission Rules

| Agent Type | First-Year Commission | Renewal Commission |
|------------|----------------------|--------------------|
| Life Agent | 25% | 5% |
| General Agent | 15% | 3% |
| Health Agent | 20% | 4% |

### Minimum Commission

```cpp
static const int MIN_COMMISSION = 500;
```

---

## 📥 Input

- Agent ID
- Agent Name
- Premium Amount
- Agent Type

---

## 📤 Output

- Agent Details
- Policy Type
- Premium Amount
- First-Year Commission
- Renewal Commission
- Total Earnings

---

## ▶️ Compilation

Using G++:

```bash
g++ insurance_agent_commission_collector.cpp -o insurance
```

Run:

```bash
./insurance
```

Windows:

```bash
insurance.exe
```

---

## 📋 Sample Output

```text
Agent ID : 101
Agent Name : Ashvini
Policy Type : Life
Premium : Rs.50000

First Year Commission : Rs.12500
Renewal Commission : Rs.2500
Total Earnings : Rs.15000
```

---

## ✅ Advantages

- Easy commission calculation
- Reduces manual errors
- Demonstrates C++ OOP concepts
- Simple and user-friendly design
- Easily extensible for future enhancements

---

## 🔮 Future Enhancements

- File handling for data storage
- Multiple policy records
- Monthly commission reports
- Database integration
- Graphical User Interface (GUI)

---

## 👨‍💻 Author

**Ashvini Sindhi**

**Project:** Insurance Agent Commission Collector System  
**Language:** C++  
**Concepts:** Inheritance, Virtual Functions, Polymorphism, Function Overloading, Abstraction, Encapsulation

---

## 📌 Conclusion

This project 
