```mermaid
flowchart TD
  A([Start]) --> B[x = 7]
  B --> C{x % 2 == 0?}
  C -->|Yes| D[/Print even/]
  C -->|No| E[/Print odd/]
```
