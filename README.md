# recruitment_system_project
A recruitment system built by integrating python and sql .
Employee Recruitment System

A simple employee recruitment system made using Python and MySQL.

What it does

The program has two types of users:

Admin

* Login / signup
* Add job vacancies
* Search for candidates based on branch, degree and experience
* Select candidates for interviews
* Add interview date and location

Candidate

* Login / signup
* Add personal and educational details
* Update their details
* View available vacancies
* Check their interview status

Technologies Used

* Python
* MySQL
* mysql-connector-python

Setup

First, install the MySQL connector:

pip install mysql-connector-python

Make sure MySQL is running on your computer.

The program currently uses:

Host: localhost
Username: root
Password: root

If your MySQL username or password is different, change it in recruitment_system.py.

Run the Project

Run this in the terminal:

python recruitment_system.py

The program will automatically create the EMP_RECRUIT database and the required tables when it is run for the first time.

Files

recruitment-system/
│
├── recruitment_system.py
└── README.md

About

This was made as a beginner Python + MySQL project to learn how Python can be connected to a database and used to build a basic recruitment system.

Author: Sabrish D
