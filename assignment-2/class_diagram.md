# Class Diagram: To-Do List App

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +addTask()
        +removeTask()
    }
    class Task {
        +int id
        +string description
        +boolean isCompleted
        +markComplete()
    }
    User "1" --> "*" Task : manages

