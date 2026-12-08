```mermaid
flowchart TD
  A([Start: start, end, capacity]) --> B{"(end + 1) % capacity == start?"}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
