```mermaid
flowchart TD
  A([Start: count, capacity]) --> B{count >= capacity?}
  B -->|Yes| C[/Return False/]
  B -->|No| D[/Return True/]
```
