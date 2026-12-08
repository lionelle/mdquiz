```mermaid
flowchart TD
  A([Start: start, end, capacity]) --> B{start == end?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
