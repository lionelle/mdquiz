```mermaid
flowchart TD
  A([Start: n]) --> B{n <= 1?}
  B -->|Yes| C[/Return 0/]
  B -->|No| D[/Return 1 + quarter_steps of n // 4/]
```
