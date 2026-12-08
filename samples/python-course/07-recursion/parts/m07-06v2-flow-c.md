```mermaid
flowchart TD
  A([Start: n]) --> B{n < 1?}
  B -->|Yes| C[/Return 1 + third_steps of n // 3/]
  B -->|No| D[/Return 0/]
```
