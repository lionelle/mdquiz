```mermaid
flowchart TD
  A([Start: items]) --> B{"len(items) == 2?"}
  B -->|Yes| C[/Return not pair/]
  B -->|No| D[/Return pair/]
```
