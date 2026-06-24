# 🏥 Hospital Management System (C++)

A comprehensive console-based **Hospital Management System** built in **C++** with **Object-Oriented Programming** and **file handling** (data persisted to text files via `fstream`).

## 🧩 Features
- **Doctors** — add, view & remove doctor details (OPD & emergency)
- **Patients** — registration and records
- **Pharmacy** — medicines inventory & sales
- **Blood bank** — blood stock details & orders
- **Ambulance** — drivers & ambulance management
- **Equipment** — hospital equipment inventory & sales
- **Lab reports**, **rooms**, **feedback** and **receipts**
- **Admin login** (credentials stored in a file)
- **File handling** — all records saved to / loaded from `.txt` files so data persists between runs

> ℹ️ The `.txt` data files are generated automatically when you run the program. (Sample records containing personal data were intentionally **not** committed for privacy.)

## 🛠️ Tech
- **Language:** C++
- **Concepts:** OOP (classes, inheritance, encapsulation), file handling (`fstream`), data persistence
- See **`UML_class_diagram.png`** for the class design.

## ▶️ Build & Run
```bash
g++ hospital_management.cpp -o hospital
./hospital
```
**Default admin login:** `admin` / `123`

---
🎓 University project — Object-Oriented Programming (group project).
