```mermaid
flowchart TD
  A([Start]) --> B[count = 6]
  B --> C{count >= 5?}
  C -->|Yes| D[/Print enough/]
  C -->|No| E[/Print not enough/]
```
