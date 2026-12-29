Software Engineering Lab

Assignment 2: Library Management System

1. Use Case Diagram

This diagram illustrates the interactions between library members, librarians, and the Library Management System.

flowchart LR
M[Member]
L[Librarian]
subgraph LMS[Library Management System]
A([Borrow Book])
B([Return Book])
C([Search Catalog])
D([Add Book])
end
M --- A
M --- B
M --- C
L --- A
L --- B
L --- D

2. Class Diagram

"View Class Diagram" (assignment-2/class_diagram.md)

3. Activity Diagram

"View Activity Diagram" (assignment-2/activity_diagram.md)

---

Software Engineering Lab – KUA University
