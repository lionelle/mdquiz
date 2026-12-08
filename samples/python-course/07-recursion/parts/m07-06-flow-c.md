```mermaid
flowchart TD
  A([Start: n]) --> B{n < 1?}
  B -->|Yes| C[/Return 1 + halving_steps of n // 2/]
  B -->|No| D[/Return 0/]
```
