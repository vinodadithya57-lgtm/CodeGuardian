# 🛡️ CodeGuardian – C++ Source Code Security Analyzer

## 📌 Overview
CodeGuardian is a C++ based static code analysis tool that scans source code files to detect structure, identify risky coding practices, and generate a security score with a detailed report.

It helps developers and students understand code quality and improve secure coding practices.

---

## 🚀 Features
- 📊 Counts total lines of code
- 🔧 Detects functions in code
- 🏛️ Identifies classes
- 💬 Counts comments
- ⚠️ Detects risky functions like:
  - gets()
  - strcpy()
  - system()
- 🔐 Generates security score (0–100)
- 📄 Creates detailed report file (report.txt)

---

## 🛠️ Technologies Used
- C++
- File Handling
- String Processing
- Console Application

---

## 📂 How to Run

1. Open Cxxdroid or any C++ compiler
2. Compile `main.cpp`
3. Run the program
4. Enter the file name (example: `test.cpp`)

---

## 📊 Output Example
- Console shows analysis report
- A file named `report.txt` is generated with full details

---

## 🔐 Security Score System
- 80–100 → SAFE CODE ✅  
- 50–79 → MODERATE RISK ⚠️  
- Below 50 → HIGH RISK ❌  

---

## 📁 Project Structure
