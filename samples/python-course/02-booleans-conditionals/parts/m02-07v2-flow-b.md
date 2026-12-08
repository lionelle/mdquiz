```mermaid
flowchart TD
  A([Start]) --> B[x = 10]
  B --> C{x % 3 == 0?}
  C -->|Yes| D[/Print not a multiple/]
  C -->|No| E[/Print multiple of three/]
```
