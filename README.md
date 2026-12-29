# Software Engineering Lab

## Assignment 2

### UML Diagrams

---

## 1. Use Case Diagram

This diagram illustrates the interactions between members, librarians, and the Library Management System.

```mermaid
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
```

---

## 2. Class Diagram

This diagram represents the structure of a To-Do List application and the relationship between users and tasks.

```mermaid
classDiagram
class User {
  +int userId
  +string name
  +string email
  +login()
  +createTask()
}

class Task {
  +int taskId
  +string title
  +string description
  +string dueDate
  +string status
  +updateTask()
  +deleteTask()
  +markCompleted()
}

User "1" --> "*" Task : manages
```

---

## 3. Activity Diagram

This diagram illustrates the login process, including credential verification and error handling.

```mermaid
flowchart TD
A([Start])
B[Enter Username and Password]
C[Submit Login Details]
D{Are credentials valid?}
E[Display Error Message]
F[Open Dashboard]
G([End])

A --> B
B --> C
C --> D
D -- No --> E
E --> B
D -- Yes --> F
F --> G
```
