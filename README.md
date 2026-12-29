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

