# 🎓 University Management System – Enterprise Edition

[![C](https://img.shields.io/badge/C-99-blue.svg)](https://en.wikipedia.org/wiki/C99)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Build](https://img.shields.io/badge/Build-Makefile-brightgreen.svg)](Makefile)

A fully featured, console-based **University Management System** written in **C**.  
It handles all core academic and administrative operations for a university, including student, faculty, course, exam, grade, and fee management – all with persistent binary file storage.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Compilation](#compilation)
  - [Running the Application](#running-the-application)
- [Usage](#usage)
- [Modules Overview](#modules-overview)
- [Data Persistence](#data-persistence)
- [Algorithms Used](#algorithms-used)
- [Logging](#logging)
- [Input Validation](#input-validation)
- [Future Enhancements](#future-enhancements)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## 📖 Overview
This project implements a complete **University Management System** from scratch in **C**.  
It is designed as a modular, scalable, and robust solution for managing:

- **Students** – registration, attendance, fees, personal details.
- **Faculty** – hiring, department assignment, contact information.
- **Courses** – creation, enrollment, capacity management.
- **Exams** – scheduling, seat assignment, attendance.
- **Grades** – marks entry, grade calculation, grade cards, class ranking.
- **Fees** – fee records, payments, receipts, reminders.

All data is stored in **binary files** (`.dat`) for efficiency and persistence.  
Admin activities are logged in a text file (`admin.log`) for audit trails.

The system is **console‑based** and provides an intuitive menu-driven interface with **input validation** and **error handling**.

---

## ✨ Features

### Core Modules
- ✅ **Student Management**  
  - Add, display, search, update, delete students  
  - Mark daily attendance & generate attendance report  
  - Record fee payments & check fee status  

- ✅ **Faculty Management**  
  - Add, display, search, update, delete faculty  
  - Assign subjects (placeholder)  
  - Department‑wise faculty report  

- ✅ **Course Management**  
  - Add, display, search, update, delete courses  
  - Enroll / drop students  
  - Enrollment statistics (seats occupied)  

- ✅ **Exam Management**  
  - Add, display, search exams  
  - Schedule exams (simulated)  
  - Assign seats & mark exam attendance (simplified)  
  - Exam report  

- ✅ **Grade Management**  
  - Enter marks for exams  
  - Automatic percentage & grade calculation (A‑F)  
  - Update/delete grade entries  
  - Generate grade card (with CGPA)  
  - Class rank calculation  
  - Pass/Fail determination  

- ✅ **Fee Management**  
  - Add fee records (per student)  
  - Display all fees, search by student  
  - Record payments (partial/full)  
  - Pending fee reminders  
  - Revenue summary  
  - Generate receipt  

- ✅ **Admin Dashboard**  
  - Total students / faculty / courses / exams  
  - Total revenue collected  
  - Overall attendance percentage  
  - Overall pass rate  
  - Top 10 performers (by average percentage)

### Technical Highlights
- 💾 **Binary file I/O** – all entity data stored in `.dat` files.  
- 📝 **Activity logging** – every admin action logged to `admin.log`.  
- 🔍 **Search algorithms** – linear search by ID, binary search by roll (if sorted).  
- 📊 **Sorting** – bubble sort used for rank list and grade‑based sorting.  
- 🔐 **Input validation** – email format, phone (10 digits), non‑empty fields, marks range, etc.  
- 🧩 **Modular design** – each module in its own set of functions for clarity.  
- 🆔 **Auto‑increment IDs** – unique IDs generated for each record.

---

## 📁 Project Structure
```
├── university.c # Main source file (all modules combined)
├── Makefile # Build automation
├── README.md # This file
├── students.dat # Binary data (auto‑generated)
├── faculty.dat # Binary data (auto‑generated)
├── courses.dat # Binary data (auto‑generated)
├── exams.dat # Binary data (auto‑generated)
├── grades.dat # Binary data (auto‑generated)
├── fees.dat # Binary data (auto‑generated)
└── admin.log # Activity log (auto‑generated)
```
> **Note:** All `.dat` and `admin.log` files are created automatically on first run.

---

## 🚀 Getting Started

### Prerequisites
- **C compiler** (GCC recommended)
- **Make** (optional, but recommended for easy build)
- **Terminal / Command Prompt** (the application runs in console)

### Compilation

```bash
make
This will produce the executable university.

Manual Compilation
bash
gcc -Wall -Wextra -std=c99 -o university university.c
Running the Application
bash
./university
On Windows (if using MinGW):

bash
university.exe
Clean Build (remove data files and logs)
bash
make clean
🎮 Usage
Once the program starts, you will see the Main Menu:
```
---
========================================
    UNIVERSITY MANAGEMENT SYSTEM
========================================
1. Student Management
2. Faculty Management
3. Course Management
4. Exam Management
5. Grade Management
6. Fee Management
7. Admin Dashboard
8. Exit
Enter choice:
Navigate using the numeric keys. Each module has its own sub‑menu with operations like Add, Display, Search, Update, Delete, and module‑specific actions.

All changes are saved immediately to the respective binary files.
When you select Exit (option 8), all data is automatically saved and the program terminates gracefully.

📦 Modules Overview
Module	Key Functions
Student	addStudent, displayAllStudents, searchStudent, updateStudent, deleteStudent, markAttendance, getAttendanceReport, payFees, feeStatus
Faculty	addFaculty, displayAllFaculty, searchFaculty, updateFaculty, deleteFaculty, assignSubject, facultyReport
Course	addCourse, displayAllCourses, searchCourse, updateCourse, deleteCourse, enrollStudent, dropCourse, courseReport
Exam	addExam, displayAllExams, searchExam, scheduleExam, assignSeat, markExamAttendance, examReport
Grade	enterMarks, calculatePercentage, assignGrade, updateGrade, deleteGrade, getGradeCard, classRank, passingStatus
Fee	addFee, displayAllFees, searchFee, payFee, feeReminder, feeReport, generateReceipt
Admin	totalStudents, totalFaculty, totalCourses, totalExams, revenueReport, attendanceReport, passRate, topPerformers, dashboard

---

## 💾 Data Persistence

All entity data is stored in binary files (*.dat).

fopen with modes "rb", "wb", "ab" are used.

fread and fwrite read/write whole structures at once.

Data is loaded at program start and saved on every modification, as well as on exit.

Files are created automatically if they don’t exist.

---

## 🧮 Algorithms Used

Sorting
Bubble Sort – used to sort students by grade (A–F) and to compute class rank by average percentage.

Student roll‑number sorting – prepared for binary search (though currently linear search is used for simplicity).

Searching
Linear Search – by student ID, faculty ID, course ID, etc.

Binary Search – available for roll number search (if the list is pre‑sorted; the code includes a binary search function).

The project demonstrates both linear and binary search algorithms as required.

---

## 📜 Logging

All administrative actions are logged to admin.log in plain text.
Each entry includes a timestamp and a description of the action, e.g.:

text
[Wed Jun 19 12:34:56 2026] Added new student
[Wed Jun 19 12:35:10 2026] Fee payment recorded
This provides an audit trail for all critical operations.

---

## ✅ Input Validation

The system performs thorough validation on all user inputs:

Student ID – must be unique.

Roll Number – must be unique and non‑empty.

Email – must contain @.

Phone – exactly 10 digits.

Marks – between 0 and maximum marks for that exam.

Fees – positive amounts.

Dates – basic validity check (day/month/year).

Text fields – cannot be empty (name, address, etc.).

Invalid inputs are rejected with clear error messages, ensuring data integrity.

---

## 🚧 Future Enhancements

More detailed attendance tracking – per course, per session.

Full binary search on sorted roll numbers (auto‑sort on save).

Backup & restore functionality for data files.

Export reports to CSV/PDF.

Multi‑user authentication (admin, faculty, student roles).

Graphical user interface (GUI) using a library like GTK or ncurses.

---

## 📄 License

This project is licensed under the MIT License – see the LICENSE file for details.

---

## 🙏 Acknowledgements

This project was developed as a comprehensive exercise in C programming, file handling, and algorithm implementation.

Inspired by real‑world university management requirements.

Happy managing! 🎉

---

