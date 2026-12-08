```mermaid
flowchart TD
  A([Start: word, seen]) --> B{"len(seen) == 0?"}
  B -->|Yes| C[/Return repeat/]
  B -->|No| D[/Return new/]
```
