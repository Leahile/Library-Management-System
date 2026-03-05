# 📚Student Book Tracker (Library-Management-System)

The Student Book Tracker is desktop application built with<b> Python</b>, <b>Tkinter</b>, and <b>SQLite3</b>.

It allows users to:
- Record borrowed books
- Automatically calculate overdue fines
- View all borrowed records
- Search for records
- Delete records
- Track total borrowed books

This project demonstrates GUI development, database integration, and event-driven programming.

## 🛠 Technologies Used
- Python 3
- Tkinter – GUI framework
- SQLite3 – Embedded database
- ttk (Treeview & Combobox) – Styled widgets
- tkcalendar (DateEntry) – Date picker widget
- datetime module – Date handling and fine calculation

## 🗄 Database Structure
The program creates a database file:

library.db

It contains one table:
📌 Table: borrowed_books
Column	Type	Description
id	INTEGER (Primary Key)	Auto-increment record ID
student	TEXT	Student name
book	TEXT	Book title
borrow_date	TEXT	Date borrowed
return_date	TEXT	Due date
fine	REAL	Overdue fine (default = 0.0)

The table is automatically created if it does not already exist.

## 🖥 User Interface Layout
The interface is divided into two main sections:

## 🔹 Left Section – Borrow Book Form
Includes:
- Student Name (Entry)
- Book Selection (Combobox)
- Borrow Date (DateEntry calendar)
- Return Date (DateEntry calendar)
- Buttons:
  - ✅ Add
  - ❌ Delete
  - 🔄 Clear

## 🔹 Right Section – Records & Search
Includes:
- 🔍 Search Bar (Live filtering)
- 📊 Treeview Table displaying all records
- 📌 Total Borrowed Books counter

## ⚙ Features Explained
### 1️⃣ Add Record
- Collects form input.
- Validates required fields.
- Automatically calculates fine:

Fine = (Today - Due Date) × 5

Fine rate =<b> 5 units per overdue day.</b>
- Inserts record into SQLite database.
- Refreshes table display.
- Clears form fields.

### 2️⃣ Delete Record
- Deletes selected record from the table.
- Removes it from the database.
- Refreshes displayed data.

### 3️⃣ Search Function
- Live search triggered on every key press.
- Searches by:
  - Student name
  - Book title
- Uses SQL LIKE query for filtering.

### 4️⃣ Refresh Data
- Clears table.
- Reloads all records from database.
- Updates total borrowed books counter.

### 5️⃣ Clear Fields
- Resets input fields.
- Sets date pickers to today's date.

## ▶ How to Run the Application
### 1️⃣ Install Required Library
You must install tkcalendar:
pip install tkcalendar

### 2️⃣ Run the Script
Save the file as:
student_book_tracker.py

Then run:
python student_book_tracker.py

## 📊 Example Workflow
1. Enter student name.
2. Select a book.
3. Choose borrow and return dates.
4. Click Add.
5. Record appears in the table.
6. If overdue, fine is automatically calculated.
7. Use search bar to find specific records.
8. Select a record and click Delete to remove it.

## 🧠 Concepts Demonstrated

- SQLite database creation and management
- SQL queries (INSERT, SELECT, DELETE)
- Tkinter layout management (Frame, Grid, Pack)
- Treeview data display
- Event binding (<KeyRelease>)
- Date handling and validation
- Exception-free user input validation
- Real-time search filtering

## 🚀 Possible Improvements

- Add update/edit functionality
- Add export to Excel or CSV
- Add user login system
- Add book quantity tracking
- Improve fine calculation logic (calculate only when returning book)
- Add return confirmation feature
- Add sorting by column headers
- Add scrollbars to the table
- Use classes for better structure (OOP redesign)

## 🎯 Learning Outcomes
This project demonstrates:
- GUI-based database application development
- Backend–frontend interaction
- Real-time filtering
- Data validation and processing
- Practical fine calculation logic

The Student Book Tracker is a functional mini-library management system that integrates:

- Database storage

- GUI interaction

- Automatic calculations

- Search and record management

It is an excellent intermediate-level project for understanding how desktop applications interact with databases.
