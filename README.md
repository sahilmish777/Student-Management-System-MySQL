Student Management System – MySQL

📌 Project Description

A beginner-friendly Student Management System built using MySQL. This project manages student records, subjects, marks, and academic information using SQL queries.

🎯 Project Objectives

- Create and manage student records.
- Store subject information.
- Manage student examination marks.
- Retrieve student details using SQL queries.
- Perform JOIN, GROUP BY, aggregate functions, UPDATE and DELETE operations.

🛠️ Technologies Used

- Database: MySQL
- Software: MySQL Workbench
- Language: SQL

🗄️ Database Creation

CREATE DATABASE student_management;
USE student_management;

📋 1. Create Students Table

CREATE TABLE Students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(15),
    course VARCHAR(50),
    admission_date DATE
);

📚 2. Create Subjects Table

CREATE TABLE Subjects (
    subject_id INT PRIMARY KEY AUTO_INCREMENT,
    subject_name VARCHAR(100) NOT NULL,
    total_marks INT
);

📝 3. Create Marks Table

CREATE TABLE Marks (
    mark_id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    subject_id INT,
    marks_obtained INT,
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (subject_id) REFERENCES Subjects(subject_id)
);

👨‍🎓 4. Insert Student Records

INSERT INTO Students
(first_name, last_name, email, phone, course, admission_date)
VALUES
('Rahul', 'Sharma', 'rahul@gmail.com', '9876543210', 'BScIT', '2026-06-10'),
('Amit', 'Patil', 'amit@gmail.com', '9876543211', 'BScIT', '2026-06-11'),
('Priya', 'Singh', 'priya@gmail.com', '9876543212', 'BCA', '2026-06-12'),
('Neha', 'Verma', 'neha@gmail.com', '9876543213', 'BScIT', '2026-06-13'),
('Rohit', 'Kumar', 'rohit@gmail.com', '9876543214', 'BCA', '2026-06-14');

📖 5. Insert Subject Records

INSERT INTO Subjects (subject_name, total_marks)
VALUES
('Database Management', 100),
('Python Programming', 100),
('Web Development', 100);

📊 6. Insert Marks Records

INSERT INTO Marks (student_id, subject_id, marks_obtained)
VALUES
(1, 1, 85),
(1, 2, 90),
(2, 1, 75),
(2, 3, 80),
(3, 1, 95),
(3, 2, 88),
(4, 2, 78),
(4, 3, 82),
(5, 1, 65),
(5, 3, 70);

🔍 7. Display All Records

SELECT * FROM Students;
SELECT * FROM Subjects;
SELECT * FROM Marks;

🔎 8. Search BScIT Students

SELECT * FROM Students
WHERE course = 'BScIT';

🔎 9. Search Student by Name

SELECT * FROM Students
WHERE first_name = 'Rahul';

✏️ 10. Update Student Email

UPDATE Students
SET email = 'rahul.sharma@gmail.com'
WHERE student_id = 1;

🗑️ 11. Delete Student Record

DELETE FROM Marks WHERE student_id = 5;
DELETE FROM Students WHERE student_id = 5;

🔗 12. INNER JOIN Query

SELECT
    Students.first_name,
    Students.last_name,
    Subjects.subject_name,
    Marks.marks_obtained
FROM Marks
INNER JOIN Students
ON Marks.student_id = Students.student_id
INNER JOIN Subjects
ON Marks.subject_id = Subjects.subject_id;

📈 13. Calculate Average Marks

SELECT
    Students.first_name,
    AVG(Marks.marks_obtained) AS average_marks
FROM Students
INNER JOIN Marks
ON Students.student_id = Marks.student_id
GROUP BY Students.student_id, Students.first_name;

🏆 14. Find Highest Marks

SELECT MAX(marks_obtained) AS highest_marks
FROM Marks;

📊 15. Count Students Course-Wise

SELECT
    course,
    COUNT(*) AS total_students
FROM Students
GROUP BY course;

💡 SQL Concepts Covered

- Database Creation
- CREATE TABLE
- INSERT INTO
- SELECT
- WHERE
- UPDATE
- DELETE
- INNER JOIN
- GROUP BY
- COUNT()
- AVG()
- MAX()
- Primary Key
- Foreign Key
- AUTO_INCREMENT
- UNIQUE Constraint

🎓 Learning Outcomes

Through this project, I learned how to create relational databases, manage student information, connect multiple tables using JOIN, and retrieve useful academic information using SQL queries.

👨‍💻 Author

Sahil Mishra

BSc IT Student | Aspiring Backend Developer

⭐ Conclusion

This project demonstrates the practical implementation of MySQL database concepts through a simple Student Management System. It is designed for beginners who want to develop their SQL and database management skills.

---

⭐ If you find this project useful, don't forget to star the repository!
