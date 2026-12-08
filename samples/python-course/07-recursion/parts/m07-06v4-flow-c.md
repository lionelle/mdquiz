```mermaid
flowchart TD
  A([Start: n]) --> B{n < 1?}
  B -->|Yes| C[/Return 1 + eighth_steps of n // 8/]
  B -->|No| D[/Return 0/]
```
