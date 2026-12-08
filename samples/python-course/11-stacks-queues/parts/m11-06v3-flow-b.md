```mermaid
flowchart TD
  A([Start: top, capacity]) --> B{"top == capacity - 1?"}
  B -->|Yes| C[/Return False/]
  B -->|No| D[/Return True/]
```
