# OOP Programming Laboratory 3  
219114 Programming I

## Lab Overview
This lab extends the concepts learned in OOP Lab 2 by introducing a simple in-memory database system implemented using Python classes.  
You will work with CSV data, store multiple tables inside a database, perform filtering and aggregations on data, and finally implement an **inner join** between tables based on a common key.

The goal of this lab is to simulate how relational databases work at a very basic level using OOP principles such as:
- Encapsulation  
- Composition  
- Polymorphism (in aggregations)  
- Reusability through class design  

---

## Project Structure
project\
│── DataLoader.py # Loads CSV files into Python lists of dictionaries\
│── DB.py # Database class that stores and retrieves tables\
│── Table.py # Table class with filter, aggregate, join operations\
│── Cities.csv # Dataset of European cities\
│── Countries.csv # Dataset of European countries\
│── main.py # Contains test and demonstration code\
│── README.md # You are here


---

## Design Overview

### **1. DataLoader Class**
Responsible for loading CSV files and converting them into a list of dictionaries (each row = dict).

**Key method:**
- `load_csv(filename)`  
  Returns: `List[Dict]`

---

### **2. Table Class**
Represents a table with rows stored as dictionaries.  
Supports:
- Filtering  
- Aggregation  
- Inner joining  

**Attributes:**
- `name`: table name  
- `table`: list of dictionaries  

**Key methods:**
- `filter(condition_fn)`  
  Returns a new Table containing rows where `condition_fn(row)` is True.

- `aggregate(agg_fn, key)`  
  Extracts a column and applies the provided aggregation function.

- `join(other_table, key)`  
  Performs an INNER JOIN between two tables using a shared attribute.  
  Each matching row is merged using:
  ```python
  {**row1, **row2}

---

### **3. DB Class (Database)**

Stores multiple Table objects and allows searching by name.

Attributes:

database: dictionary mapping names → Table objects

Key methods:

insert(table) — adds a new table

search(name) — retrieves table by name

This simulates a basic relational database where tables can be stored and retrieved.

---
### **How to Run the Program**

Ensure the dataset files are in the same directory:

Cities.csv

Countries.csv

Run the test file:

```python
python3 main.py
```

Expected output should match the output provided in the lab instructions (joined tables, filters, aggregations, etc.).