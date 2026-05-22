# 🚗 Vehicle Management System (Django OOP Project)

## 📌 Description
This project demonstrates Object-Oriented Programming (OOP) concepts in Django using **inheritance, method overriding, and polymorphism**.

It models a simple vehicle system with a base `Vehicle` class and two child classes: `Car` and `Motorcycle`.

---

## 🧠 OOP Concepts Used

### ✔ Inheritance
- `Car` and `Motorcycle` inherit from `Vehicle`

### ✔ Method Overriding
- Each child class overrides the `vehicle_info()` method

### ✔ Polymorphism
- Same method name (`vehicle_info()`) behaves differently depending on object type

---

## 🏗️ Project Setup

### 1. Create Project
```bash
django-admin startproject vehicle_project
cd vehicle_project