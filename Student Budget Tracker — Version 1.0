from datetime import datetime

# ==========================================
#       STUDENT BUDGET TRACKER V1.0
# ==========================================

FILE_NAME = "budget_report.txt"


# ==========================================
# FUNCTION: GET A VALID POSITIVE NUMBER
# ==========================================

def get_positive_number(message):

    while True:

        try:

            value = float(input(message))

            if value > 0:
                return value

            print("Value must be greater than zero.")

        except ValueError:

            print("Invalid input! Enter a number.")


# ==========================================
# FUNCTION: GET A VALID POSITIVE INTEGER
# ==========================================

def get_positive_integer(message):

    while True:

        try:

            value = int(input(message))

            if value > 0:
                return value

            print("Enter a number greater than zero.")

        except ValueError:

            print("Please enter a whole number.")


# ==========================================
# FUNCTION: RECORD EXPENSES
# ==========================================

def record_expenses():

    print("\n===== NEW BUDGET =====")

    budget = get_positive_number(
        "Enter your budget: ₦"
    )

    number = get_positive_integer(
        "How many expenses do you want to enter? "
    )

    expenses = []

    # RECORD EXPENSES

    for i in range(number):

        print("\nExpense", i + 1)

        category = input("Enter category: ").strip()

        while category == "":

            print("Category cannot be empty.")

            category = input("Enter category: ").strip()

        amount = get_positive_number(
            "Enter amount: ₦"
        )

        expense = {
            "category": category.title(),
            "amount": amount
        }

        expenses.append(expense)

    # ==========================================
    # CALCULATE TOTAL SPENDING
    # ==========================================

    total_spent = 0

    for expense in expenses:

        total_spent += expense["amount"]

    # ==========================================
    # CALCULATE AVERAGE EXPENSE
    # ==========================================

    average_expense = total_spent / len(expenses)

    # ==========================================
    # CALCULATE REMAINING MONEY
    # ==========================================

    remaining = budget - total_spent

    # ==========================================
    # CALCULATE CATEGORY TOTALS
    # ==========================================

    category_totals = {}

    for expense in expenses:

        category = expense["category"]

        amount = expense["amount"]

        if category in category_totals:

            category_totals[category] += amount

        else:

            category_totals[category] = amount

    # ==========================================
    # GET DATE AND TIME
    # ==========================================

    current_time = datetime.now()

    formatted_time = current_time.strftime(
        "%d-%m-%Y %I:%M %p"
    )

    # ==========================================
    # DISPLAY BUDGET SUMMARY
    # ==========================================

    print("\n===== BUDGET SUMMARY =====")

    print("Date:", formatted_time)

    print("Starting budget: ₦", round(budget, 2))

    print("\nYour expenses:")

    for expense in expenses:

        print(
            expense["category"],
            ": ₦",
            round(expense["amount"], 2)
        )

    print("\nTotal spent: ₦", round(total_spent, 2))

    print(
        "Average expense: ₦",
        round(average_expense, 2)
    )

    print("Money remaining: ₦", round(remaining, 2))

    # ==========================================
    # BUDGET STATUS
    # ==========================================

    if remaining > 0:

        print("Status: You are within your budget!")

    elif remaining == 0:

        print("Status: You used your entire budget.")

    else:

        print("WARNING: You exceeded your budget!")

    # ==========================================
    # CATEGORY SUMMARY AND USER-SET LIMITS
    # ==========================================

    print("\n===== CATEGORY SUMMARY =====")

    category_limits = {}

    for category in category_totals:

        amount = category_totals[category]

        print("\nCategory:", category)

        print("Amount spent: ₦", round(amount, 2))

        limit = get_positive_number(
            "Set your spending limit for "
            + category
            + ": ₦"
        )

        category_limits[category] = limit

        if amount > limit:

            excess = amount - limit

            print("WARNING: You exceeded your limit!")

            print("Exceeded by: ₦", round(excess, 2))

        elif amount == limit:

            print("You have reached your spending limit.")

        else:

            remaining_limit = limit - amount

            print("You are within your limit.")

            print(
                "You can still spend: ₦",
                round(remaining_limit, 2)
            )

    # ==========================================
    # SAVE REPORT
    # ==========================================

    with open(FILE_NAME, "a", encoding="utf-8") as file:

        file.write("\n\n===== BUDGET REPORT =====\n")

        file.write(
            "Date and time: "
            + formatted_time
            + "\n"
        )

        file.write(
            "Starting budget: ₦"
            + str(budget)
            + "\n"
        )

        file.write("\nYour expenses:\n")

        for expense in expenses:

            file.write(
                expense["category"]
                + ": ₦"
                + str(expense["amount"])
                + "\n"
            )

        # SAVE CATEGORY SUMMARY

        file.write("\nCategory summary:\n")

        for category in category_totals:

            file.write(
                category
                + ": ₦"
                + str(category_totals[category])
                + "\n"
            )

            file.write(
                "Spending limit: ₦"
                + str(category_limits[category])
                + "\n"
            )

            if category_totals[category] > category_limits[category]:

                file.write("WARNING: Limit exceeded!\n")

            elif category_totals[category] == category_limits[category]:

                file.write("Status: Limit reached\n")

            else:

                file.write("Status: Within limit\n")

        # SAVE TOTALS

        file.write(
            "\nTotal spent: ₦"
            + str(total_spent)
            + "\n"
        )

        file.write(
            "Average expense: ₦"
            + str(round(average_expense, 2))
            + "\n"
        )

        file.write(
            "Money remaining: ₦"
            + str(remaining)
            + "\n"
        )

        # SAVE BUDGET STATUS

        if remaining > 0:

            file.write("Status: Within budget\n")

        elif remaining == 0:

            file.write("Status: Budget fully used\n")

        else:

            file.write("Status: Budget exceeded\n")

    print("\nYour report has been saved successfully!")


# ==========================================
# FUNCTION: VIEW PREVIOUS REPORTS
# ==========================================

def view_reports():

    print("\n===== SAVED BUDGET REPORTS =====")

    try:

        with open(FILE_NAME, "r", encoding="utf-8") as file:

            information = file.read()

            if information.strip() == "":

                print("No reports found.")

            else:

                print(information)

    except FileNotFoundError:

        print("You haven't saved any reports yet.")


# ==========================================
# MAIN MENU
# ==========================================

def main():

    while True:

        print("\n==============================")

        print("   STUDENT BUDGET TRACKER")

        print("==============================")

        print("1. Create a new budget report")

        print("2. View previous reports")

        print("3. Exit")

        choice = input("\nChoose an option: ").strip()

        if choice == "1":

            record_expenses()

        elif choice == "2":

            view_reports()

        elif choice == "3":

            print(
                "\nThank you for using "
                "Student Budget Tracker!"
            )

            break

        else:

            print("Invalid option. Choose 1, 2, or 3.")


# ==========================================
# RUN PROGRAM
# ==========================================

main()
