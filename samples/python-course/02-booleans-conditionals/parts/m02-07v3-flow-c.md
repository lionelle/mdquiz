```mermaid
flowchart TD
  A([Start]) --> B[temp = -3]
  B --> C{temp > 0?}
  C -->|Yes| D[/Print below zero/]
  C -->|No| E[/Print zero or above/]
```
