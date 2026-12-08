```mermaid
flowchart TD
  A([Start]) --> B[x = 10]
  B --> C{x % 3 == 0?}
  C -->|Yes| D[/Print multiple of three/]
  C -->|No| E[/Print not a multiple/]
```
