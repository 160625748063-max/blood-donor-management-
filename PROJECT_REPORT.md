# 🩸 Blood Donor Management System — Project Report

[![Project](https://img.shields.io/badge/Project-Blood%20Donor%20Management-red)](https://github.com/160625748063-max/blood-donor-management-/blob/main/PROJECT_REPORT.md) [![Author](https://img.shields.io/badge/Author-Vaishnavi%20Setty-orange)]() [![Year](https://img.shields.io/badge/Year-2026-blue)]()

## 📚 Project Report

**👩‍💻 Developed by:** Vaishnavi Setty  
**🎓 Academic Year:** 2026  
**🏫 University:** Stanley College of Engineering and Technology for Women

---

## 1. Title 🏷️
**Blood Donor Management System**

*Suggested image:* project title banner or simple logo saying "Blood Donor Management System" (use a red blood-drop icon + project name). 🩸

---

## 2. Aim of the Project 🎯
To build a simple Python application that helps register blood donors, manage donor details, search for matching donors by blood group and location, handle blood requests, and maintain the blood inventory so hospitals or clinics can quickly find donors when needed. ❤️🩺

*Suggested image:* a small graphic showing a donor icon connected to a hospital icon. 🏥➡️🧑‍🦱

---

## 3. Introduction 💬
This project is a console-based Python application to record donor information and manage blood units. It lets users add donors, search donors, create blood requests, match donors to requests, and keep inventory. It is designed for first-year engineering students to practice Python basics, data structures, simple algorithms, and file or database handling. 🐍📂

*Suggested image:* screenshot of a simple console menu or a student entering data on a laptop. 💻

---

## 4. Features of the Project ✨
- 🧾 Donor registration (name, age, gender, blood group, contact, city, last donation date)
- 🔎 Search donors by blood group, city, or name
- 🆘 Create and track blood requests (requester, blood group, units needed, urgency)
- 🤝 Match donors to requests by blood group and optionally by city
- 📦 Maintain blood inventory (increase/decrease units when donated/issued)
- 💾 Save and load data using a JSON file or SQLite database
- ✅ Basic input validation and a friendly console menu

*Suggested image:* icons showing features (clipboard, magnifying glass, database icon, heart/blood drop). 🗂️🔍🧾🩸

---

## 5. How the Project Works ⚙️
- On start, the program shows a menu: Add Donor, List Donors, Search Donor, New Blood Request, Show Inventory, Exit.
- Adding a donor collects data, validates it, and saves it.
- A blood request checks inventory first; if insufficient, it finds matching donors and suggests them.
- Inventory is updated when blood is issued or when a donation is recorded.
- Data persists between runs by saving to a local JSON file or an SQLite database.

*Suggested image:* simple flow diagram: User -> Menu -> Actions -> Storage (file or DB). 🔁

---

## 6. Algorithm 🧠
High-level steps for main tasks:

### A. Donor Registration 📝
1. Display "Add Donor" prompts for fields.
2. Validate inputs (age >= 18, blood group is valid, contact non-empty).
3. Save record to storage.
4. Show confirmation.

### B. Search Donor 🔎
1. Ask for search criteria (blood group, city, name).
2. Filter stored donors by criteria.
3. Display matches.

### C. Handle Blood Request 🚑
1. Collect request info (blood group, units, requester, city).
2. Check inventory for available units.
3. If inventory >= required units, issue and update inventory.
4. If inventory < required units, search donors with matching blood group (and city) and show contacts.
5. Optionally mark request as pending until donors are contacted.

### D. Inventory Update 📦
1. Increase inventory when donation confirmed.
2. Decrease inventory when issuing blood.
3. Save inventory changes.

### Simple Pseudo-code for Matching Donors 🧩
```python
allowed_groups = ["A+", "A-", "B+", "B-", "AB+", "AB-", "O+", "O-"]

def match_donors(request_group, city=None):
    matches = []
    for donor in donors:
        if donor["blood_group"] == request_group:
            if city is None or donor["city"].lower() == city.lower():
                matches.append(donor)
    return matches
```

*Suggested image:* flowchart showing request -> check inventory -> either issue or search donors. 📈

---

## 7. Python Source Code Explanation 🧾

### Project Structure (Recommended)
- `main.py` — entry point and user menu
- `database.py` — read/write functions (JSON or SQLite)
- `donors.py` — Donor class and donor-related functions (add, list, search)
- `requests.py` — BloodRequest class and handling functions
- `inventory.py` — functions to check and update inventory
- `utils.py` — input validation and helper functions

### Key Components (Simple Explanations)

#### A. Data Model (Donor) 🧍‍♀️
Each donor has: `id`, `name`, `age`, `gender`, `blood_group`, `contact`, `city`, `last_donation_date`.
Stored in an SQLite table or as dictionaries inside a JSON list.

#### B. `main.py` (Menu) 🧭
Show numbered options, read user choice, call functions accordingly.
Example: if user enters `1`, call `add_donor()`.

#### C. `add_donor()` ➕
- Ask user for each field
- Validate (age >= 18, blood group in allowed list)
- Save record using `database.save_donor()` or by appending to JSON list and writing file

#### D. `search_donors()` 🔎
- Accept blood group and/or city
- Query database (SQL `WHERE`) or filter the donors list and print matches

#### E. Inventory Handling 📊
Keep a mapping `blood_group -> units` (e.g., `{ "A+": 2, "O+": 5 }`).
Functions: `add_units(group, n)`, `remove_units(group, n)`, `check_units(group)`.

#### F. Persistence 🗄️
- **JSON option:** use `json.load/json.dump` to read and write a data file like `data.json`.
- **SQLite option:** use `sqlite3` to create tables for donors and inventory and run simple SQL queries.

#### G. Error Handling 🚨
- Wrap file and DB operations in `try`/`except` and show friendly errors.
- Validate user inputs and allow retry.

### Short Illustrative Snippet (Conceptual):
```python
def add_donor(db, name, age, blood_group, contact, city, last_donation):
    if age < 18:
        return "Donor must be 18 or older"
    donor = {
        "name": name, 
        "age": age, 
        "blood_group": blood_group,
        "contact": contact, 
        "city": city, 
        "last_donation": last_donation
    }
    db.save_donor(donor)
    return "Donor added successfully"
```

*Suggested image:* code snippet screenshot highlighting the `add_donor` flow. 🖼️

---

## 8. Sample Output 🖨️
Below is a sample console session showing typical interactions:

```
Welcome to Blood Donor Management System ❤️🩸
1. Add Donor
2. List Donors
3. Search Donors
4. New Blood Request
5. Show Inventory
6. Exit
Enter choice: 1

--- Add Donor ---
Name: Vaishnavi Setty
Age: 19
Gender (M/F): F
Blood Group (e.g., A+): O+
Contact: +91-9876543210
City: Hyderabad
Last donation date (YYYY-MM-DD) [optional]: 2025-10-05
Donor added successfully with ID 1. ✅

Enter choice: 5
--- Inventory ---
A+ : 2 units
A- : 0 units
B+ : 3 units
B- : 0 units
AB+: 1 unit
AB- : 0 units
O+ : 5 units
O- : 1 unit

Enter choice: 4
--- New Blood Request ---
Requester name: City Hospital Emergency
Required blood group: O+
Units needed: 2
City (optional): Hyderabad
Inventory has 5 units of O+. Request can be fulfilled. ✅
Issue 2 units to requester. Inventory updated: O+ now 3 units.

Enter choice: 3
--- Search Donors ---
Search by blood group (leave blank for all): O+
Filter by city (leave blank for all): Hyderabad
Matches:
ID: 1 | Name: Vaishnavi Setty | Age: 19 | Contact: +91-9876543210 | Last donation: 2025-10-05

Enter choice: 6
Exiting. Data saved. Goodbye! 👋
```

*Suggested image:* screenshot of the console showing similar output. 🖼️

---

## 9. Applications 🏥
- Hospital and clinic donor management
- College or community blood club donor lists
- Emergency contact list for blood requests
- Learning tool for students to practice Python and database basics

*Suggested image:* hospital scene or community blood drive photo. 🚑

---

## 10. Advantages ✅
- Easy to use and understand
- Helps find matching donors quickly
- Lightweight — runs locally with minimal setup
- Good learning project for CRUD operations and persistence

*Suggested image:* checklist icon or positive-metric graphic. ✔️

---

## 11. Limitations ⚠️
- No secure authentication — not safe for real private data without changes
- Basic matching only (exact blood-group match; does not show advanced compatibility logic beyond basic group match)
- No automated messaging or SMS integration
- Designed for single-machine use unless extended to a server or cloud

*Suggested image:* warning icon and short list of limitations. ❗

---

## 12. Conclusion 🏁
The Blood Donor Management System is a useful beginner-level Python project that demonstrates collecting and storing donor information, searching donors, handling requests, and maintaining inventory. It is an excellent learning exercise for first-year engineering students. With added features (web UI, authentication, automated notifications), it can become a practical tool for small clinics or community drives. 🤝

*Suggested image:* concluding image showing teamwork or a community blood donation. 🤝🩸

---

## Notes and Image Suggestions Summary 📎
- Cover/title: title banner with red droplet logo
- Aim: small graphic linking donor and hospital
- Introduction: console screenshot or student working on laptop
- Features: icon grid (clipboard, magnifier, DB, heart)
- How it works: flow diagram
- Algorithm: flowchart or pseudo-code image
- Code explanation: small code snippet screenshot
- Sample output: console screenshot
- Applications: hospital or blood-drive photo
- Advantages: checklist or thumbs-up icon
- Limitations: warning icon
- Conclusion: teamwork/community photo

---

*Report generated for Stanley College of Engineering and Technology for Women, 2026*
