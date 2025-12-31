# Library Management & Fine Calculation System

import datetime
import json
import os

FINE_PER_DAY = 5               # ₹5 per late day
MAX_ALLOWED_FINE = 200         # Block member if fine exceeds this
DATA_FILE = "library_data.json"

# Data Storage

library = {
    "books": {},     # book_id -> details
    "members": {},   # member_id -> details
    "issues": {}     # book_id -> issue details
}

# Utility Functions

def save_data():
    with open(DATA_FILE, "w") as f:
        json.dump(library, f, indent=4)


def load_data():
    global library
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r") as f:
            library = json.load(f)


def today():
    return datetime.date.today()


def input_date(days=14):
    return str(today() + datetime.timedelta(days=days))

# Book Management Module

def add_book():
    book_id = input("Book ID: ")
    title = input("Title: ")
    author = input("Author: ")
    category = input("Category (Fiction/Science/etc): ")

    library['books'][book_id] = {
        "title": title,
        "author": author,
        "category": category,
        "available": True
    }
    print("Book added successfully")


def update_book():
    book_id = input("Enter Book ID to update: ")
    if book_id in library['books']:
        library['books'][book_id]['title'] = input("New Title: ")
        library['books'][book_id]['author'] = input("New Author: ")
        print("Book updated")
    else:
        print("Book not found")


def search_books():
    key = input("Search keyword: ").lower()
    for bid, book in library['books'].items():
        if key in book['title'].lower() or key in book['author'].lower():
            print(bid, book)


def view_books():
    print("--- Available Books ---")
    found = False
    for bid, book in library['books'].items():
        if book['available']:
            print(f"ID: {bid} | Title: {book['title']} | Author: {book['author']} | Category: {book['category']}")
            found = True
    if not found:
        print("No books currently available")

# Member Management Module

def register_member():
    member_id = input("Member ID: ")
    name = input("Name: ")
    library['members'][member_id] = {
        "name": name,
        "issued_books": [],
        "fine": 0,
        "blocked": False
    }
    print("Member registered")


def view_members():
    for mid, m in library['members'].items():
        print(mid, m)

# Issue Book Module

def issue_book():
    book_id = input("Book ID: ")
    member_id = input("Member ID: ")

    if member_id not in library['members']:
        print("Invalid member")
        return

    member = library['members'][member_id]

    if member['blocked']:
        print("Member is BLOCKED due to fine")
        return

    if book_id in library['books'] and library['books'][book_id]['available']:
        library['books'][book_id]['available'] = False
        due = input_date()
        library['issues'][book_id] = {
            "member_id": member_id,
            "issue_date": str(today()),
            "due_date": due
        }
        member['issued_books'].append(book_id)
        print("Book issued. Due date:", due)
    else:
        print("Book unavailable")

# Return & Fine Calculation

def return_book():
    book_id = input("Book ID: ")
    if book_id not in library['issues']:
        print("Book not issued")
        return

    issue = library['issues'][book_id]
    member = library['members'][issue['member_id']]

    due = datetime.date.fromisoformat(issue['due_date'])
    late_days = (today() - due).days

    fine = late_days * FINE_PER_DAY if late_days > 0 else 0
    member['fine'] += fine

    if member['fine'] > MAX_ALLOWED_FINE:
        member['blocked'] = True

    member['issued_books'].remove(book_id)
    library['books'][book_id]['available'] = True
    del library['issues'][book_id]

    print(f"Returned. Late days: {late_days}, Fine: ₹{fine}")

# Reports & Premium Features

def due_reminder():
    print("--- Due Reminders ---")
    for bid, issue in library['issues'].items():
        due = datetime.date.fromisoformat(issue['due_date'])
        if (due - today()).days <= 2:
            print(f"Reminder: Book {bid} due on {due}")


def export_report():
    with open("library_report.txt", "w") as f:
        for mid, m in library['members'].items():
            f.write(f"Member: {m['name']} Fine: {m['fine']}\n")
    print("Report exported (TXT – PDF ready)")

# Main Menu

def main():
    load_data()
    while True:
        print("\n--- Library Management System ---")
        print("1.Add Book 2.Update Book 3.Search Book 4.View Books")
        print("5.Register Member 6.View Members")
        print("7.Issue Book 8.Return Book")
        print("9.Due Reminder 10.Export Report")
        print("0.Exit")

        choice = input("Choice: ")
        if choice == '1': add_book()
        elif choice == '2': update_book()
        elif choice == '3': search_books()
        elif choice == '4': view_books()
        elif choice == '5': register_member()
        elif choice == '6': view_members()
        elif choice == '7': issue_book()
        elif choice == '8': return_book()
        elif choice == '9': due_reminder()
        elif choice == '10': export_report()
        elif choice == '0':
            save_data()
            print("System closed")
            break
        else:
            print("Invalid choice")


if __name__ == '__main__':
    main()
