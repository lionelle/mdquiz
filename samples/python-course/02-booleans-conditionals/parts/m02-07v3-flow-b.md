```mermaid
flowchart TD
  A([Start]) --> B[temp = -3]
  B --> C{temp < 0?}
  C -->|Yes| D[/Print zero or above/]
  C -->|No| E[/Print below zero/]
```
