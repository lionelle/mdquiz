```mermaid
flowchart TD
  A([Start: start, end, capacity]) --> B{"(start - 1) % capacity == end?"}
  B -->|Yes| C[/Return False/]
  B -->|No| D[/Return True/]
```
