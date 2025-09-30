ROLAP Demo with SQLite, Pandas, and OLAP Operations -Peter kidiga 341

This project demonstrates the concepts of ROLAP (Relational OLAP), MOLAP (Multidimensional OLAP), and HOLAP (Hybrid OLAP) using SQLite for relational storage and Pandas for in-memory aggregations.
It showcases how to perform OLAP operations such as Slice, Dice, Roll-up, and Drill-down and visualize the results.

📖 Table of Contents

Overview

Requirements

Database Connection

Dataset

ROLAP with SQLite

MOLAP with Pandas

HOLAP: Combining ROLAP + MOLAP

OLAP Operations

Slice

Dice

Roll-up

Drill-down

Visualization

How to Run

License

🔍 Overview

ROLAP: Queries run directly on relational tables (SQLite).

MOLAP: Data is loaded into Pandas (in-memory cube-like aggregation).

HOLAP: Combines relational storage with in-memory computation.

This demo is designed for learning purposes and can be extended to larger OLAP-style systems.

⚙️ Requirements

Python 3.9+

Libraries:

sqlite3 (built-in)

pandas

matplotlib or seaborn for visualization

numpy

Install dependencies:

pip install pandas matplotlib seaborn

🗄 Database Connection

We use SQLite as the backend relational database:

import sqlite3

# Connect to SQLite database
conn = sqlite3.connect("employees.db")
cursor = conn.cursor()

📊 Dataset

A simple Employees dataset with:

EmployeeID

Name

Department

Role

Salary

Example creation:

CREATE TABLE Employees (
    EmployeeID INTEGER PRIMARY KEY,
    Name TEXT,
    Department TEXT,
    Role TEXT,
    Salary INTEGER,

);


Load sample data (Python + SQL).

🧩 ROLAP with SQLite

SQL queries for OLAP-like aggregations.

Example:

SELECT Department, AVG(Salary) AS AvgSalary
FROM Employees
GROUP BY Department;

📦 MOLAP with Pandas

Load data into a Pandas DataFrame.

Perform in-memory aggregation (cube-like structure).

import pandas as pd

df = pd.read_sql("SELECT * FROM Employees", conn)
df.groupby("Department")["Salary"].mean()

🔀 HOLAP: Combining ROLAP + MOLAP

Query subsets in SQLite.

Perform advanced slicing/dicing in Pandas for efficiency.

🎛 OLAP Operations
Slice

Select a single dimension (e.g., employees in IT Department).

Dice

Select multiple dimensions (e.g., IT Department AND Salary > 50000).

Roll-up

Aggregate to a higher level (e.g., Department → Company-level salary).

Drill-down

Break down to a lower level (e.g., Department → Role → Individual employee).

📈 Visualization

Use matplotlib or seaborn for charts:

Bar charts of average salary per department

Pie charts of employee distribution

Drill-down visualizations

Example:

import seaborn as sns
sns.barplot(data=df, x="Department", y="Salary")

▶️ How to Run

Clone this repository:

git clone https://github.com/kidigapeet/ROLAPDEMO.git
cd rolap-demo


Run the Python scripts step by step:

python create_database.py
python rolap_demo.py
python molap_demo.py
python holap_demo.py


Explore visualizations:

python visualization.py

📜 License

This project is licensed under the MIT License.
