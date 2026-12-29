# Software Engineering Lab

## Assignment 2

### UML Diagrams

#### 1. Use Case Diagram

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
## 2. CLASS DIAGRAM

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
