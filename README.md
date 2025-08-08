# Cd-books-
Commandline 
Books = { }
Def add_book():
    Title=input(“enter title “)
    Author=input(“enter author”)
    Books[title] = {“author”: author, “available”: True}
    Print(f”Book ‘{title}’ added.”)

Def view_books():
    For title, book in books.items():
        Status = “Available” if book[“available”] else “Borrowed”
        Print(f”{title} by {book[‘author’]} – {status}”)

Def borrow_book(title):
    If title in books and books[title][“available”]:
        Books[title][“available”] = False
        Print(f”Book ‘{title}’ borrowed.”)
    Else:
        Print(f”Book ‘{title}’ not found or not available.”)

Def return_book(title):
    If title in books and not books[title][“available”]:
        Books[title][“available”] = True
        Print(f”Book ‘{title}’ returned.”)
    Else:
        Print(f”Book ‘{title}’ not found or not borrowed.”)

Def main():
    

    While True:
        Print(“\nLibrary Menu:”)
        Print(“1. View Books”)
        Print(“2. Borrow Book”)
        Print(“3. Return Book”)
        Print(“4. Add book”)
        Choice = input(“Enter your choice: “)
        If choice == “1”:
            View_books()
        Elif choice == “2”:
            Title = input(“Enter book title to borrow: “)
            Borrow_book(title)
        Elif choice == “3”:
            Title = input(“Enter book title to return: “)
            Return_book(title)
        Elif choice == “4”:
            
            Add_book()
        Else:
            Print(“Invalid choice.”)
            
Main()


