```mermaid
flowchart TD
  A([Start: n]) --> B[steps = 0]
  B --> C{n <= 100?}
  C -->|Yes| D[n = n * 2]
  D --> E[steps = steps + 1]
  E --> C
  C -->|No| F[/Return steps/]
```
