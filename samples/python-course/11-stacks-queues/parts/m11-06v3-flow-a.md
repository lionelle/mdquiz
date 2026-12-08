```mermaid
flowchart TD
  A([Start: top, capacity]) --> B{"top == capacity - 1?"}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
