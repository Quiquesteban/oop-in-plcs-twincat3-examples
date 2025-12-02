# OOP in PLCs — TwinCAT 3 Examples

This repository contains practical examples of the four core Object-Oriented Programming principles applied to PLC development using **TwinCAT 3**.

All examples are minimal, clean, and exportable PLCopenXML files (`.xml`) that you can import directly into your TwinCAT project.

The goal is to show how **Abstraction, Encapsulation, Inheritance, and Polymorphism** can be applied to build scalable, maintainable and professional PLC architectures.

---

## 📘 Included OOP Principles

### 🔹 1. Abstraction

Defines *what* a motor must do (the interface) while hiding *how* each motor implements that behavior.
Folder: [`01_Abstraction`](01_Abstraction)

### 🔹 2. Encapsulation

Protects internal data using a private variable and a validated setter method.
Folder: [`02_Encapsulation`](02_Encapsulation)

### 🔹 3. Inheritance

All common logic lives in a base FB, reused by multiple derived motor FBs.
Folder: [`03_Inheritance`](03_Inheritance)

### 🔹 4. Polymorphism

Different motor implementations are controlled through the same interface using a generic loop.
Folder: [`04_Polymorphism`](04_Polymorphism)

---

## 📂 Repository Structure

```
oop-in-plcs-twincat3-examples/
│
├── 01_Abstraction/        # Interface + multiple FB implementations
├── 02_Encapsulation/      # Internal variable + validated setter
├── 03_Inheritance/        # Base FB + derived variants
├── 04_Polymorphism/       # Interface array + generic loop
│
├── Slides/                # LinkedIn carousel slides (PNG)
├── LICENSE
└── README.md              # This file
```

Each folder includes:

* PLCopenXML files (`.xml`)
* A short README explaining what the example demonstrates

---

## 🛠️ Importing the XML Files in TwinCAT 3

1. Open your TwinCAT project
2. Right–click on **POUs** → *Import PLCopenXML…*
3. Select the desired `.xml` file
4. The Function Block, Interface or Program will be added automatically

You can freely mix or adapt any of the examples.

---

## 🎯 Purpose

These examples are designed to:

* demonstrate modern PLC software design
* promote clean, modular, reusable architectures
* help engineers move beyond classic structured programming
* offer minimal examples ready to import and test

---

## 🖼️ Slides

If you came from LinkedIn, all slides from the OOP PLC carousel are available here:

📁 [`Slides`](Slides)

---

## 👤 Author

**Enrique D. Esteban Albiach**
PLC & Automation Engineer
TwinCAT 3 Specialist | Industrial Software & Automation

---

## 📄 License

MIT License — feel free to use these examples in your own projects.
