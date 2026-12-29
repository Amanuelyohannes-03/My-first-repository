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

style M fill:#2563eb,stroke:#60a5fa,stroke-width:2px,color:#ffffff
style L fill:#7c3aed,stroke:#a78bfa,stroke-width:2px,color:#ffffff
style LMS fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#38bdf8
style A fill:#059669,stroke:#34d399,stroke-width:2px,color:#ffffff
style B fill:#059669,stroke:#34d399,stroke-width:2px,color:#ffffff
style C fill:#059669,stroke:#34d399,stroke-width:2px,color:#ffffff
style D fill:#d97706,stroke:#fbbf24,stroke-width:2px,color:#ffffff
```

---

## 2. Class Diagram

This diagram represents the structure of a To-Do List application and the relationship between users and tasks.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e3a8a', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#60a5fa', 'lineColor': '#94a3b8', 'secondaryColor': '#064e3b', 'tertiaryColor': '#1e293b'}}}%%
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

style A fill:#059669,stroke:#34d399,stroke-width:2px,color:#ffffff
style B fill:#2563eb,stroke:#60a5fa,stroke-width:2px,color:#ffffff
style C fill:#2563eb,stroke:#60a5fa,stroke-width:2px,color:#ffffff
style D fill:#d97706,stroke:#fbbf24,stroke-width:2px,color:#ffffff
style E fill:#dc2626,stroke:#f87171,stroke-width:2px,color:#ffffff
style F fill:#0d9488,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
style G fill:#4f46e5,stroke:#818cf8,stroke-width:2px,color:#ffffff
```
---

## 4. Laboratory Report

Summary of challenges encountered, solutions, and lessons learned during the laboratory exercises:

📄 **Full Laboratory Report:** [Read Lab_report.md](./Lab_report.md)
