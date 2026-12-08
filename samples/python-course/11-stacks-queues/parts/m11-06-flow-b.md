```mermaid
flowchart TD
  A([Start: start, end, capacity]) --> B{"(end + 1) % capacity == start?"}
  B -->|Yes| C[/Return False/]
  B -->|No| D[/Return True/]
```
