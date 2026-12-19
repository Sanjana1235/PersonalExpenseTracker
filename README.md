# Personal Finance Tracker

A Java-based personal finance tracker that uses SQLite for data storage and Python for data analysis and visualization.

## Features

- Add, view, edit, and delete expenses
- Organize expenses by spending category
- Set and track a budget
- Calculate total spending, remaining budget, and budget usage
- Identify largest and average expenses
- Store expense data in a SQLite database
- Export expense data to CSV
- Analyze spending patterns using Python and pandas
- Visualize spending by category and over time

## Technologies

- Java
- SQLite
- SQL
- JDBC
- Python
- pandas
- Matplotlib
- Git/GitHub

## Project Structure

- `Main.java` — Handles the application menu and user interaction
- `Expense.java` — Represents an individual expense
- `ExpenseManager.java` — Manages expenses, budgets, and database operations
- `ExpenseType.java` — Defines expense categories
- `analysis.py` — Performs data analysis and creates visualizations
- `requirements.txt` — Lists the Python libraries needed for analysis

## How to Run

1. Download or clone this repository, then open a terminal in the project folder.

2. Compile and run the Java application:

   ```bash
   javac -cp ".:sqlite-jdbc-3.53.4.0.jar" *.java
   java -cp ".:sqlite-jdbc-3.53.4.0.jar" Main
   ```

   Add some expenses using the menu. This creates and populates the SQLite database (`expenses.db`).

3. Install the Python libraries:

   ```bash
   pip3 install -r requirements.txt
   ```

4. Run the analysis:

   ```bash
   python3 analysis.py
   ```

   The script reads expenses from `expenses.db` and generates spending summaries and charts.

> On Windows, use `;` instead of `:` in the Java classpath.


### Spending Analysis

![Spending by Category](spending_by_category.png)


## What I Learned

This project helped me practice object-oriented programming, CRUD operations, 
SQL/database integration, JDBC, data analysis with pandas, data visualization, 
and Git/GitHub version control.

