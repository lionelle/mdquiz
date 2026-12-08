```mermaid
flowchart TD
  A([Start: n]) --> B{n < 1?}
  B -->|Yes| C[/Return 1 + quarter_steps of n // 4/]
  B -->|No| D[/Return 0/]
```
