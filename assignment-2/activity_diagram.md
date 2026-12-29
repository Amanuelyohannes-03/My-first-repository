# Activity Diagram: User Login

```mermaid
flowchart TD
    A([Start]) --> B[Enter Username and Password]
    B --> C[Validate Credentials]
    C --> D{Are credentials valid?}
    D -->|Yes| E[Access Dashboard]
    D -->|No| F[Show Error Message]
    F --> B
    E --> G([End])
