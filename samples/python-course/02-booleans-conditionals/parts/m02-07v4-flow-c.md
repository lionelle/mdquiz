```mermaid
flowchart TD
  A([Start]) --> B[count = 6]
  B --> C{count > 10?}
  C -->|Yes| D[/Print enough/]
  C -->|No| E[/Print not enough/]
```
