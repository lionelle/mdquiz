```mermaid
flowchart TD
  A([Start: start, end, capacity]) --> B{"(start - 1) % capacity == end?"}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
