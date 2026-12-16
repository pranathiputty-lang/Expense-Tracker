# Expense-Tracker
Command line application 

Step 1: Create a file named expense_tracker.py.
import csv
import os

FILE_NAME = "expenses.csv"


# Function to add an expense
def add_expense():
    date = input("Enter date (DD-MM-YYYY): ")
    category = input("Enter expense category: ")
    description = input("Enter description: ")
    
    try:
        amount = float(input("Enter amount: "))
    except ValueError:
        print("Please enter a valid amount!")
        return

    file_exists = os.path.exists(FILE_NAME)

    with open(FILE_NAME, "a", newline="") as file:
        writer = csv.writer(file)

        if not file_exists or os.path.getsize(FILE_NAME) == 0:
            writer.writerow(["Date", "Category", "Description", "Amount"])

        writer.writerow([date, category, description, amount])

    print("Expense added successfully!")


# Function to view all expenses
def view_expenses():
    if not os.path.exists(FILE_NAME):
        print("No expenses found!")
        return

    with open(FILE_NAME, "r", newline="") as file:
        reader = csv.reader(file)
        expenses = list(reader)

        if len(expenses) <= 1:
            print("No expenses recorded yet!")
            return

        print("\n------ EXPENSE DETAILS ------")
        for row in expenses:
            print(" | ".join(row))


# Function to calculate total expenses
def total_expenses():
    if not os.path.exists(FILE_NAME):
        print("No expenses found!")
        return

    total = 0

    with open(FILE_NAME, "r", newline="") as file:
        reader = csv.DictReader(file)

        for row in reader:
            total += float(row["Amount"])

    print("\nTotal Expenses: ₹", total)


# Main menu
def main():
    while True:
        print("\n===== EXPENSE TRACKER =====")
        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Calculate Total Expenses")
        print("4. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            total_expenses()

        elif choice == "4":
            print("Thank you for using Expense Tracker!")
            break

        else:
            print("Invalid choice! Please try again.")


# Run the application
if __name__ == "__main__":
    main()
Step 2: Sample Output
===== EXPENSE TRACKER =====
1. Add Expense
2. View Expenses
3. Calculate Total Expenses
4. Exit

Enter your choice: 1

Enter date (DD-MM-YYYY): 16-12-2026
Enter expense category: Food
Enter description: Lunch
Enter amount: 150

Expense added successfully!
View Expenses:
------ EXPENSE DETAILS ------

Date       | Category | Description | Amount
16-12-2026 | Food     | Lunch       | 150.0
Calculate Total:
Total Expenses: ₹ 150.0
Step 3: CSV File
Date,Category,Description,Amount
16-12-2026,Food,Lunch,150.0