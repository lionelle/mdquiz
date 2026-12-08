```mermaid
flowchart TD
  A([Start: items]) --> B{"len(items) == 2?"}
  B -->|Yes| C[/Return pair/]
  B -->|No| D[/Return not pair/]
```
