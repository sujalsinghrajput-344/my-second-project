# my-second-project
# Simple Contact Management System
contacts = {}
def add_contact(name, phone):
    contacts[name] = phone
    print("Contact added successfully.")
def view_contacts():
    search_name = input("Enter the name of the contact to view: ")
    if search_name in contacts:
        print(contacts[search_name])
    else:
        print("Contact not found.")
def delete_contact():
    search_name = input("Enter the name of the contact to delete: ")
    if search_name in contacts:
        del contacts[search_name]
        print("Contact deleted successfully.")
    else:
        print("Contact not found.")
print("1. Add Contact")
print("2. View Contact")
print("3. Delete Contact")
choice = input("Enter your choice (1/2/3): ")
if choice == "1":
    name = input("Enter contact name: ")
    phone = input("Enter contact phone number: ")
    add_contact(name, phone)
elif choice == "2":
    view_contacts()
elif choice == "3":
    delete_contact()
else:
    print("Invalid input.")
